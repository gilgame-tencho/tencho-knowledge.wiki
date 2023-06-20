## 結論としては、API利用は無償ではできない

### コマンド例
`curl -X POST https://api.openai.com/v1/chat/completions -H "Content-Type: application/json" -H "Authorization: Bea
rer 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" -d '{"model":"gpt-3.5-turbo", "message":"Hello!"}'`

無料でできるのはジョークをGETすることくらい。
`curl https://api.chucknorris.io/jokes/random`


### 参考
* https://platform.openai.com/docs/guides/images/introduction
* https://platform.openai.com/examples
* https://api.chucknorris.io/jokes/categories

> Chuck Norris APIの利用方法を説明します。
> APIエンドポイントのURL：
> Chuck Norris APIのベースURLは https://api.chucknorris.io です。
> カテゴリー一覧の取得：
> ベースURLに /jokes/categories を追加してGETリクエストを送信すると、利用可能なジョークのカテゴリーリストを取得できます。例えば、https://api.chucknorris.io/jokes/categories にGETリクエストを送信します。
> ランダムなジョークの取得：
> ベースURLに /jokes/random を追加してGETリクエストを送信すると、ランダムなチャック・ノリスのジョークを取得できます。例えば、https://api.chucknorris.io/jokes/random にGETリクエストを送信します。
> 特定のカテゴリーのジョークの取得：
> ベースURLに /jokes/random?category={category} を追加してGETリクエストを送信すると、指定したカテゴリーのジョークを取得できます。{category} の部分にはカテゴリー名を指定します。例えば、https://api.chucknorris.io/jokes/random?category=dev にGETリクエストを送信します。
> これらのエンドポイントにGETリクエストを送信すると、JSON形式でジョークのデータが返されます。返されたデータからジョークのテキストを抽出して使用することができます。
> なお、Chuck Norris APIの詳細やその他のエンドポイントについては、公式のドキュメント（[https://api.chucknorris.io/）を参照することをおすすめします。](https://api.chucknorris.io/%EF%BC%89%E3%82%92%E5%8F%82%E7%85%A7%E3%81%99%E3%82%8B%E3%81%93%E3%81%A8%E3%82%92%E3%81%8A%E3%81%99%E3%81%99%E3%82%81%E3%81%97%E3%81%BE%E3%81%99%E3%80%82)













