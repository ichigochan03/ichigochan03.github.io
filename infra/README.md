# ichigochannel.com を AWS で公開する手順

構成：S3（ファイル置き場）＋ CloudFront（配信と HTTPS）＋ Route 53（DNS）＋ GitHub Actions（自動デプロイ）

- `01-dns.yaml`：Route 53 の DNS（Google Workspace のメール設定を含む）と請求アラート
- `02-site.yaml`：証明書、S3、CloudFront、DNS レコード、GitHub から AWS へ鍵なしでつなぐ設定（OIDC）
- `03-youtube.yaml`：YouTube の最新動画（ショートを除く6本）を1時間ごとに `data/videos.json` に書き出す Lambda
- `../.github/workflows/deploy-aws.yml`：main に push したら S3 に反映し、キャッシュを消す（`data/` は Lambda が書くので消さない）

コマンドはすべて **AWS CloudShell（バージニア北部 = us-east-1）** で実行します。

---

## 0. 準備（最初に1回だけ）

1. AWS のルートアカウントに MFA（二段階認証）を設定する
   右上のアカウント名 →「セキュリティ認証情報」→「MFA を割り当てる」
2. 画面右上のリージョンを「米国東部（バージニア北部）us-east-1」にする
3. 画面左下（または上部）の CloudShell アイコンから CloudShell を開く

## 1. DNS と請求アラートを作る（今あるサイトやメールには影響しません）

```bash
REF=main
curl -fsSO https://raw.githubusercontent.com/ichigochan03/ichigochan03.github.io/$REF/infra/01-dns.yaml
aws cloudformation deploy --region us-east-1 \
  --stack-name ichigochannel-dns \
  --template-file 01-dns.yaml \
  --parameter-overrides AlertEmail=ここに通知先メールアドレス MonthlyBudgetUSD=5
aws cloudformation describe-stacks --region us-east-1 --stack-name ichigochannel-dns \
  --query "Stacks[0].Outputs" --output table
```

最後に表示される **NameServers の4つ**を控えておきます。

## 2. Squarespace で DNSSEC をオフにする（重要）

このドメインは DNSSEC がオンになっています。オンのままネームサーバーを変えると、
**サイトもメールも届かなくなります。**

1. Squarespace → ドメイン → ichigochannel.com → DNS → DNSSEC をオフにする
2. **24〜48時間待つ**（世界中の DNS から古い署名情報が消えるのを待つ）

## 3. Squarespace でネームサーバーを Route 53 に変える

1. Squarespace → ドメイン → ichigochannel.com → DNS → ネームサーバー →「カスタムネームサーバーを使用」
2. 手順1で控えた4つを入力して保存する
3. 切り替わるまで数時間〜最大48時間かかります。この間もメールは届きます
   （Route 53 側にも同じメール設定を入れてあるため）

## 4. サイト本体を作る

ネームサーバーの切り替えが終わってから実行します（証明書の発行に必要なため）。

```bash
REF=main
curl -fsSO https://raw.githubusercontent.com/ichigochan03/ichigochan03.github.io/$REF/infra/02-site.yaml
aws cloudformation deploy --region us-east-1 \
  --stack-name ichigochannel-site \
  --template-file 02-site.yaml \
  --capabilities CAPABILITY_IAM
aws cloudformation describe-stacks --region us-east-1 --stack-name ichigochannel-site \
  --query "Stacks[0].Outputs" --output table
```

完了まで 10〜30 分ほどかかります（CloudFront の配布に時間がかかるため）。

## 5. GitHub に変数を登録して、初回のデプロイをする

GitHub のリポジトリ → Settings → Secrets and variables → Actions → **Variables** タブで、
手順4の出力をもとに次の3つを登録します（鍵ではないので Variables で大丈夫です）。

| 変数名 | 値（手順4の出力） |
|---|---|
| `AWS_ROLE_ARN` | `RoleArn` |
| `S3_BUCKET` | `BucketName` |
| `CLOUDFRONT_DISTRIBUTION_ID` | `DistributionId` |

そのあと Actions タブ →「Deploy to AWS (ichigochannel.com)」→「Run workflow」で初回のデプロイをします。
以降は main に push するたびに自動で反映されます。

## 6. 確認と切り替え

- `https://ichigochannel.com/` と `https://www.ichigochannel.com/`（`ichigochannel.com` に転送される）が開くか
- `https://ichigochannel.com/app-ads.txt` が表示されるか
- 外部のアドレスから `@ichigochannel.com` 宛てにメールを送って届くか、こちらからも送れるか
- すべて OK なら、App Store Connect・Google Play・AdMob に登録している URL を新しいドメインに変える

## 7. YouTube の最新動画を表示する

YouTube の公開フィード（API キー不要）を Lambda が1時間ごとに読み、
トップページの「最新の動画」に通常動画の最新6本を表示します。

```bash
CH=$(curl -s https://www.youtube.com/@ichigochannel | grep -o 'channel_id=UC[A-Za-z0-9_-]\{22\}' | head -1 | cut -d= -f2); echo "CH=$CH"
```

`CH=UC...` と表示されたら：

```bash
curl -fsS -o 03-youtube.yaml https://raw.githubusercontent.com/ichigochan03/ichigochan03.github.io/main/infra/03-youtube.yaml && aws cloudformation deploy --region us-east-1 --stack-name ichigochannel-youtube --template-file 03-youtube.yaml --capabilities CAPABILITY_IAM --parameter-overrides ChannelId=$CH
```

すぐに1回動かして確認する：

```bash
aws lambda invoke --region us-east-1 --function-name ichigochannel-youtube-feed --no-cli-pager out.json && cat out.json
```

`{"count": 6, ...}` と出れば成功です。`https://ichigochannel.com/data/videos.json` に動画の一覧が入ります。

## 費用の目安

Route 53 が月 $0.50、S3・CloudFront はこの規模ならほぼ無料枠に収まります。
請求額が予算の 80% を超えたとき、または月末に予算を超えそうなときにメールが届きます。

## うまくいかないとき

- `aws cloudformation deploy` が失敗したとき：
  `aws cloudformation describe-stack-events --region us-east-1 --stack-name スタック名 --max-items 15`
  の結果を Claude に貼ってください
- CloudFront の作成で「アカウントの確認が必要」と出たとき：
  作ったばかりの AWS アカウントでは起きることがあります。AWS サポートに確認を依頼すると解除されます
