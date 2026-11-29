# ToDoApp

Java標準の`HttpServer`で動作する、SQLite保存のローカルToDoアプリです。画面のURLはポート設定に応じて変わり、既定は`http://localhost:8080/`です。SQLite JDBCドライバーだけを外部依存として使用します。

## ポート設定

プロジェクトフォルダーの`config.properties`を編集して、ポート番号を変更できます。

```properties
port=8081
```

設定ファイルがない場合や`port`がない場合は、従来どおりポート`8080`を使用します。`server.port=8081`という記述にも対応しています。指定できる範囲は`1`から`65535`です。

## 必要なもの

- JDK 21以降
- SQLite JDBCドライバー（次の手順で`lib`に配置）

## ビルドと起動（PowerShell）

プロジェクトのフォルダーで一度だけドライバーをダウンロードし、コンパイルします。

```powershell
New-Item -ItemType Directory -Force lib, out | Out-Null
Invoke-WebRequest -Uri "https://repo1.maven.org/maven2/org/xerial/sqlite-jdbc/3.41.2.2/sqlite-jdbc-3.41.2.2.jar" -OutFile "lib/sqlite-jdbc.jar"
javac --add-modules jdk.httpserver -encoding UTF-8 -cp "lib/sqlite-jdbc.jar" -d out ToDoApp.java
```

サーバーを起動します。

```powershell
java --add-modules jdk.httpserver -cp "out;lib/sqlite-jdbc.jar" ToDoApp
```

表示された`http://localhost:8080/`をブラウザーで開きます。終了は`Ctrl+C`です。タスクとカテゴリは、実行時のフォルダーに作られる`todo.db`に保存されます。

## バッチファイルから起動

初回セットアップ（JDKとSQLite JDBCドライバーの配置）が済んだ後は、`run.bat`を実行するだけで起動できます。バッチファイル自身の場所を基準にコンパイル・起動するため、プロジェクトフォルダー以外の場所からでも実行できます。ソースに変更があれば、起動時に自動で再コンパイルします。

エクスプローラーから`run.bat`をダブルクリックするか、任意の場所で次のように実行してください。

```powershell
& "C:\work\toDoApp\run.bat"
```

起動後に表示されたURLをブラウザーで開き、終了するときはバッチファイルのコンソールで`Ctrl+C`を押します。

## 機能

- タスクの追加、一覧、編集、完了切り替え、削除
- ステータス（未着手、作業中、一時停止、ほぼ完了、完了、中止）の選択・保存
- 未完了タスクだけの表示（画面起動時はオン）
- ID・期限日・入力日・完了日の昇順／降順ソート
- カテゴリ・ステータス・優先度・重要度による一覧の絞り込み
- 未完了タスクの期限日表示（期限日が昨日または今日は黄色、期限超過はピンク）
- 標準カテゴリの選択と、新しいカテゴリの登録
- 入力日・IDの自動採番、期限日の7日後初期値
- SQLiteによる永続化
