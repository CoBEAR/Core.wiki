CoBEAR でモジュールを開発する際の概略を説明します。概略なので、諸々省略していますのでご了承ください。
なんとなく、こんな感じなんだ、というのを掴んでいただければと思います。

BEAR.Sunday では Resource を基本的な単位として、Resource に対して get, post, put, delete の4種類の操作を行うことで機能を実現します。

実装では、Resource はクラスに当たり、`onGet()`, `onPost()`, `onPut()`, `onDelete()` の4つのメソッドを用意します（リソースによっては、`onGet()` や `onPost()` しかなかったりします）。

このクラスは、通常の MVC では概ね Model に相当します（注：BEAR.Sunday を知ってる方へ：ここでは App Resource を解説しています）。

例えば、ニュースモジュールの「トピック」を表示するのであれば、次のようなクラスを用意します。

````
class Topic extends ResourceObject
{
  public function onGet($topicId)
  {
    $this->topic = $this->db->fetchOne($topicId);
    return $this;
  }
}
````

何となく分かるかと思いますが、渡された `$topicId` でデータベースから topic オブジェクトを取得し、$this にセットしています。
実際には、この db はまだ何を採用するか決まってませんので、多少書き方は変わるかもしれませんが、こんな感じです。

あとは、テンプレートで $topic を使ってどう表示するかを決めてやります。とても簡単ですね。

POSTされたトピックをサーバに保存する場合はこんなかんじです。さっきの Topic クラスに、`onPost()` メソッドを追加します。

````
class Topic extends ResourceObject
{
  public function onGet($topicId)
  {
    // 省略
  }

  public function onPost($request)
  {
    $topic = $this->db->create();
    $topic->setValues($request)->save();
    $this->topic = $topic;

    $this->code = 204;
    return $this;
  }
}
````

とてもわかり易いですね。現実には、これにバリデーションとかユーザーパーミッションのチェックとか加わるのですが、そこはたぶん DI/AOP を使って別で処理するので、Resource クラスはとてもシンプルに書くことができると思います。