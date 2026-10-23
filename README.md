# renovate-config

mfakane / InfBuild 配下のリポジトリで共有する [Renovate](https://docs.renovatebot.com/) の設定プリセットです。

## 方針

- **最新を追いかけすぎない**: 公開から 7 日経ったバージョンだけを対象にします（`minimumReleaseAge: 7 days`）。公開直後の壊れたリリースや乗っ取られたパッケージを避けるためです。
- **週 1 回まとめてレビュー**: PR を作るのは月曜の朝（日本時間 9 時まで）だけです。自動マージはしません。
- **マイナー・パッチ・digest は 1 つの PR にまとめる**（`groupName: non-major`）。
- **メジャー更新は承認制**: Dependency Dashboard のイシューでチェックを入れたものだけ PR が作られます。
- **ロックファイルのメンテナンスは月 1 回**（毎月 1 日の朝）。
- **脆弱性の修正は即時**: Renovate の `vulnerabilityAlerts` は既定で `schedule` と `minimumReleaseAge` を無視するので、セキュリティ更新は待たずに PR が作られます。`osvVulnerabilityAlerts` も有効にしているので、Dependabot alerts が無効なリポジトリでも OSV データベースをもとに脆弱性の修正 PR が作られます。

ベースには `config:best-practices` を使っています。GitHub Actions や Docker イメージを digest に固定する設定、devDependencies のバージョン固定などが含まれます。

## 使い方

各リポジトリの `renovate.json` で次のように継承します。

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>mfakane/renovate-config"]
}
```

リポジトリ固有のルール（特定の依存の除外やグループ化など）は、そのリポジトリの `packageRules` に追加してください。プリセットのルールより後に評価されるので、上書きできます。

方針を変えるときは、このリポジトリの `default.json` を編集すれば全リポジトリに反映されます。
