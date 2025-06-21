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

- [C++20/23 の導入効果 ～従来との比較～](https://qiita.com/sukimaengineer/items/d431cdf334fab2198599)
- [C++/C++03(JIS C++)からC++23への移行の手引](https://ja.wikibooks.org/wiki/C%2B%2B/C%2B%2B03(JIS_C%2B%2B)%E3%81%8B%E3%82%89C%2B%2B23%E3%81%B8%E3%81%AE%E7%A7%BB%E8%A1%8C%E3%81%AE%E6%89%8B%E5%BC%95)
- [20分くらいでわかった気分になれるC++20コルーチン](https://www.docswell.com/s/yohhoy/L57EJK-cpp20coro)
- [サンプルコードによるC++23ジェネレータの紹介](https://www.docswell.com/s/yohhoy/KEXQPG-cpp23gen#p1)

# STM(Software Transaction Memory)

# Actor model
