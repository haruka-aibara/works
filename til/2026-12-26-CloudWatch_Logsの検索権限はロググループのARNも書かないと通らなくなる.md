tags: aws, cloudwatch-logs, iam

# CloudWatch Logs の検索権限は、ロググループの ARN も書かないと通らなくなる

2027/4/26 16:00（JST）以降、リージョンごとに順次、IAM の判定が厳密になる。

- ロググループの ARN：`...:log-group:/my-app/web`
- ログストリームの ARN：`...:log-group:/my-app/web:*`

今は `:*` 付きだけでもロググループへの操作が通る。変更後は `:*` なしの ARN が要る。

## どの操作がどちらか

- **ログストリーム**：`PutLogEvents` / `GetLogEvents` / `CreateLogStream` / `DeleteLogStream`
- **ロググループ**：`FilterLogEvents` / `StartQuery` / `DescribeLogStreams` / `CreateLogGroup` など

直し漏れると「ストリームは開けるのに検索だけ失敗する」になる。

## 直し方

直すのは、`:*` 付きだけでロググループの操作を許可しているポリシー。
上の 4 操作だけなら、そのままでいい。

`:*` なしの ARN は置き換えずに**足す**。置き換えると `GetLogEvents` などが通らなくなる。

探すには AWS の[確認用スクリプト](https://github.com/aws-samples/sample-cloudwatch-logs-iam-policy-validator)が使える。
一覧には、直さなくていいものも混ざる。

公式ドキュメントとの突き合わせは未確認。

参考：[DevelopersIO の記事](https://dev.classmethod.jp/articles/cloudwatch-logs-iam-log-group-arn/)
