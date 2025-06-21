# 並行プログラミング

- [並行処理に特化したプログラミング言語は何ですか?](https://henry-lee.hatenablog.com/entry/2025/03/18/073445)


|言語 | 並行モデル | 適用シーン|
|-- | -- | --|
|Go | Goroutine + Channel | クラウド、マイクロサービス、Web サーバー|
|Rust | スレッドセーフ + async/await | 高性能サーバー、システムプログラミング|
|Java | スレッドプール + CompletableFuture | エンタープライズアプリ、金融システム|
|Kotlin | コルーチン | Android、Web 開発|
|Scala | Akka Actor | ビッグデータ、ストリーム処理|
|Swift | async/await + Actor | iOS 開発|
|C++| async/await + コルーチン||
