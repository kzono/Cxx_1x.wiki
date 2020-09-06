# C++ 11/14/17/20 のお勉強
C++は　11 以降で大きく変わっている。仕様が広汎でムズカシイので、全部を理解しようとは思わない（汗。よく使いそうで便利な機能は使えるようになりたい。

# 気になる項目
- [契約に基づくプログラミング](https://cpprefjp.github.io/lang/cpp23/contract-based_programming.html) 20には入らず、23に延期されたらしい。
- [コルーチン](https://cpprefjp.github.io/lang/cpp20/coroutines.html)マルチスレッド・分散システムで有効なもの？
- [コンセプト](https://cpprefjp.github.io/lang/cpp20/concepts.html) Haskell の型クラス制約、Rust の traits に相当するものらしい。
- [一貫比較](https://cpprefjp.github.io/lang/cpp20/consistent_comparison.html) Haskell の Eq, Ord な型クラスに相当するのか？
- [丸カッコの値リストからの集成体初期化を許可](https://cpprefjp.github.io/lang/cpp20/allow_initializing_aggregates_from_a_parenthesized_list_of_values.html)　波括弧初期化との使い分け基準がムズカシクてよくわからない。。。
- [初期化式をともなう範囲for文](https://cpprefjp.github.io/lang/cpp20/range-based_for_statements_with_initializer.html)わかりやすい。
- [指示付き初期化](https://cpprefjp.github.io/lang/cpp20/designated_initialization.html) Rustに似てる？
- [fallthrough属性](https://cpprefjp.github.io/lang/cpp17/fallthrough.html)コンパイラに意図を伝えられる。
- [構造化束縛](https://cpprefjp.github.io/lang/cpp17/structured_bindings.html)　複数の値を戻り値として返せる。
- [2進数リテラル](https://cpprefjp.github.io/lang/cpp14/binary_literals.html)14で仕様になっていたらしい。
- [数値リテラルの桁区切り文](https://cpprefjp.github.io/lang/cpp14/digit_separators.html)桁数が多いと便利。Java だと_。
- [非静的メンバ変数の初期化](https://cpprefjp.github.io/lang/cpp11/non_static_data_member_initializers.html)コンストラクタが楽になりそう。
- [関数のdefault／delete宣言](https://cpprefjp.github.io/lang/cpp11/defaulted_and_deleted_functions.html)設計意図が明確になり、安全になる。
- [継承コンストラクタ](https://cpprefjp.github.io/lang/cpp11/inheriting_constructors.html)コンストラクタが楽になる。
- [範囲for文](https://cpprefjp.github.io/lang/cpp11/range_based_for.html)とても便利。
- [戻り値の型を後置する関数宣言構文](https://cpprefjp.github.io/lang/cpp11/trailing_return_types.html)モダンな言語っぽい！
- [右辺値参照・ムーブセマンティクス](https://cpprefjp.github.io/lang/cpp11/rvalue_ref_and_move_semantics.html)重要！
- [初期化子リスト](https://cpprefjp.github.io/lang/cpp11/initializer_lists.html)よく使いそう。
- [一様初期化](https://cpprefjp.github.io/lang/cpp11/uniform_initialization.html)よく使いそう。
- [ラムダ式](https://cpprefjp.github.io/lang/cpp11/lambda_expressions.html)重要！
- [スコープを持つ列挙型](https://cpprefjp.github.io/lang/cpp11/scoped_enum.html)名前の衝突を避けられる。
- [エイリアステンプレート](https://cpprefjp.github.io/lang/cpp11/alias_templates.html)
- [overrideとfinal](https://cpprefjp.github.io/lang/cpp11/override_final.html)設計意図を明確にし、事故を防げる。
- [nullptr](https://cpprefjp.github.io/lang/cpp11/nullptr.html)よく使う。
- [decltype](https://cpprefjp.github.io/lang/cpp11/decltype.html)タイピング量を減らせる。
- [constexpr](https://cpprefjp.github.io/lang/cpp11/constexpr.html)実は奥が深いらしい。
- [auto](https://cpprefjp.github.io/lang/cpp11/auto.html)重要！
- [UTF-8文字列リテラル](https://cpprefjp.github.io/lang/cpp11/utf8_string_literals.html)


# 参考URL
- [cpprefjp - C++日本語リファレンス](https://cpprefjp.github.io/)
- [江添亮のC++入門](https://ezoeryou.github.io/cpp-intro/)
- [添亮の詳説C++17](https://ezoeryou.github.io/cpp17book/)
- [C++ の歩き方 | CppMap¶](https://cppmap.github.io/)