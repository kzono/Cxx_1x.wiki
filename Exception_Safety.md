# C++ の例外安全
例外安全は難しい。以上。

- [More Effective C++](https://www.amazon.co.jp/%E6%96%B0%E8%A8%82%E7%89%88MORE-EFFECTIVE-ADDISON%E3%83%BCWESLEY-PROFESSIONAL-CO/dp/4621066064)
- [例外安全と例外中立](https://qiita.com/Kokudori/items/987073d59529b6c9a37c)
- [5.3 例外安全に気を配ろう](https://www.cloverfield.co.jp/%E7%B5%84%E8%BE%BC%E3%81%BF%E7%8F%BE%E5%A0%B4%E3%81%AE%E3%80%8CC++%E3%80%8D%E3%83%97%E3%83%AD%E3%82%B0%E3%83%A9%E3%83%9F%E3%83%B3%E3%82%B0%20%E6%98%8E%E6%97%A5%E3%81%8B%E3%82%89%E4%BD%BF%E3%81%88%E3%82%8B%E5%BE%B9%E5%BA%95%E5%85%A5%E9%96%80/5.3%20%E4%BE%8B%E5%A4%96%E5%AE%89%E5%85%A8%E3%81%AB%E6%B0%97%E3%82%92%E9%85%8D%E3%82%8D%E3%81%86.html)

C++17 から optional を使えるため、「例外を使わないエラー処理」を実装できる。 Rust はそれが標準。