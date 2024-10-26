# sample-playwright-bdd 

---

### タスクコマンド一覧 (task command list)

```shell
$ task

task: [default] task -l
task: Available tasks for this project:
* bdd:                     Gherkin(*.feature)からテストコード生成しplaywrightでテストを実施してレポートを表示する
* bdd-only:                テストコード生成のみ Gherkin(*.feature)からテストコード生成のみ実施
* bdd-report:              レポートサーバーを起動してレポートを表示する(バックグラウンド起動)
* bdd-report-stop:         レポートサーバーを停止する(バックグラウンド起動)
* bdd-snap:                スナップショット更新 Gherkin(*.feature)からテストコード生成しplaywrightでテストを実施(画像比較用のスナップショットを更新する)
* bdd-steps:               stepsでサポート(実装)している記述の一覧を表示
* bdd-steps-verbose:       stepsでサポート(実装)している記述の一覧を表示(詳細表示)
* bdd-test:                成功時はレポートを表示しない Gherkin(*.feature)からテストコード生成しplaywrightでテストを実施(成功時はレポートを表示しない)
* bdd-test-only:           テスト実施のみ playwrightでテストを実施(成功時はレポートを表示しない)
* default:                 guide tasks
* pl-code:                 playwrightのコード生成機能を起動(ファイルは tests/bdd/sample/.ts に保存)
```

