今のモジュール分割について

repository はやっぱり domain にして、それを data で実装する形がいいのかな。
で、data の中で DI を行う。

依存関係的に、domain が data を使ってる形は良くないよね。
