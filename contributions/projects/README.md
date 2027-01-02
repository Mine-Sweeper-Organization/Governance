# Project ledgers

各ProjectはGitHub Repositoryの数値Repository IDをディレクトリ名として登録します。

例：`contributions/projects/123456789/`

各Projectディレクトリには、Projectの識別情報を記録する`project.json`と、Contributionイベントを格納する`events/`を置きます。新しいProjectを登録するときは`_template`を複製し、GitHub APIで取得した実データに置き換えてください。

Repository IDを確認できない場合、推測したIDやRepository名をディレクトリ名に使用してはいけません。
