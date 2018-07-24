## Flyweightパターンとは

Flyweightとは、ボクシングの「フライ級」を意味する言葉で、もっとも体重制限が低くされていて、軽い物を意味する言葉という扱いだそうで、この名前が付いている様に、デザインパターンでは、メモリーの使用量等のリソースを無駄に使用しないように、軽量化を目的としたパターンとして定義されているようです。

具体的には、
* ***同じインスタンスを利用する事で、メモリの使用量を抑える。***
* ***一度取得したデータ等を再取得しないようにする。***

というような動作をします。

Flyweightパターンは、生成されるクラスとそのインスタンスを生成・管理するファクトリに分かれます。

以下のような役割になります。

__クライアント側__
* 特定のクラスのインスタンスが必要になった場合、ファクトリに生成を依頼し、インスタンスを取得します

__ファクトリ側__
* 生成したインスタンスを内部に保持します
* 再び生成の依頼を受けた場合、その保持したインスタンスを返します
* １度生成したインスタンスは使いまわすようにします

Flyweightパターンとは、このように一度生成したインスタンスを共有する（使いまわす）ことで、無駄なインスタンスを生成しないようにして、メモリの節約やメモリ以外のリソース（インスタンスを都度生成した際に発生する時間など）も節約することができる、プログラムを軽くすることを目的としたパターンです。

---

## サンプルコード

ポイント履歴のカウントをお店毎に取得して集めておく動作をサンプルにしてみました。

まずは、デザインパターンを利用しない場合のコードです。
```C#

public class PointHistoryCount
{
  private int Shop_id;
  public PointHistoryCount(shop_id)
  {
    Shop_id = shop_id;
  }

  public int Get
  {
    get
    {
      var db = Conn.Adapter;
      var select = db.CreateSelect();
      var tPointCoupon = new PointCoupon();
      select.AddFrom(tPointCoupon, cPointCoupon =>
      {
        cPointCoupon
          .Where.Add('shop_id', Shop_id)
          .AddGroup("shop_id");
      });

      return Conn.CountRow(select);
    }
  }
}

class ClientPage
{
  private Dictionary<int, int> shop_counts = new Dictionary<int, int>();

  shop_counts.Add(1394, new PointHistoryCount(1394).Get);
  shop_counts.Add(2148, new PointHistoryCount(2148).Get);
  shop_counts.Add(5298, new PointHistoryCount(5298).Get);
  shop_counts.Add(1394, new PointHistoryCount(1394).Get);
  shop_counts.Add(4921, new PointHistoryCount(4921).Get);
  shop_counts.Add(87, new PointHistoryCount(87).Get);
　　　　　　　　　　　　　　　・
　　　　　　　　　　　　　　　・
　　　　　　　　　　　　　　　・
  　　　　　以下省略
}
```

わざとらしい位に単純なクラス構造にするとこのようになります。
カウントを取得する度に、PointHistoryCountクラスのインスタンスを生成して、カウント数を取得しています。
そして、同じshop_idが引数に渡された場合も、内部の処理でSQLが発行され、同じカウント数を取得するSQLが発行されます。

意図的にしている事もあり、相当無駄な処理になっていますし、
全てのお店のカウントを取得するとなった場合、相当なリソースの無駄遣いをする事になりそうです。

後述しますが、このように単純な動作を大量に繰り返す処理に、Flyweightパターンは向いているそうです。
（というより、こういう場合しか使ってはいけないとの事）

次に、Flyweightパターンを使って実装した場合のサンプルです。

```C#
sealed class PointHistoryCountFactory
{
  private Dictionary<int, int> counts = new Dictionary<int, int>();

  private static readonly PointHistoryCountFactory singleton = new PointHistoryCountFactory();
  private PointHistoryCountFactory() {}
  public PointHistoryCountFactory getInstance()
  {
    return singleton;
  }

  public int getCount(int shop_id)
  {
    if(counts.ContainsKey(shop_id))
    {
      return counts[shop_id];
    }

    var db = Conn.Adapter;
    var select = db.CreateSelect();
    var tPointCoupon = new PointCoupon();
    select.AddFrom(tPointCoupon, cPointCoupon =>
    {
      cPointCoupon
        .Where.Add('shop_id', shop_id)
        .AddGroup("shop_id");
    });
    var count = Conn.CountRow(select);
    counts.Add(shop_id, count);

    return count;
  }
}

class ClientPage
{
  private Dictionary<int, int> shop_counts = new Dictionary<int, int>();
  var factory = PointHistoryCountFactory.getInstance();

  shop_counts.Add(1394, factory.getCount(1394));
  shop_counts.Add(2148, factory.getCount(2148));
  shop_counts.Add(5298, factory.getCount(5298));
  shop_counts.Add(1394, factory.getCount(1394));
  shop_counts.Add(4921, factory.getCount(4921));
  shop_counts.Add(87, factory.getCount(87));
　　　　　　　　　　　　　　　・
　　　　　　　　　　　　　　　・
　　　　　　　　　　　　　　　・
  　　　　　以下省略
}
```

最初のサンプルでは、何度も同じクラスのインスタンスを生成していましたが、
Singletonパターンを使用する等して、一度生成したインスタンスを、次の処理でも再利用し、無駄にメモリを使用しないようにしています。

同じく、引数に同じshop_idが渡されてきた場合も、
一度処理されたshop_idに対するカウント数は、保持するようにしておき、同じSQLが発行されないようにする事で、こちらも軽量を図っています。

これら、内部ではリソースの無駄遣いをなくしていますが、
使っている側からは、内部での動きを意識する事無く、必要な呼び出しを行うだけで使用出来るのも、Flyweightパターンの特徴の１つでもあるようです。

---

## サンプルコード by Ruby

使用するクラスは以下の２クラスです。

__Flyweightクラス__
* インスタンス化したいクラス

__FlyweightFactoryクラス__
* インスタンスの生成や管理を行うクラス

```ruby
# Flyweightクラス
class Character
  attr_reader :character

  def initialize(character)
    @character = character
  end
end

# FlyweightFactoryクラス
class CharacterFactory
  def initialize
    @pool = {}
  end

  def find_character(char)
    if @pool.has_key?(char)
      character = @pool[char]
      puts "shared: #{character.character}"
    else
      character = create_character(char)
      @pool[char] = character
    end
    character
  end

  private

    def create_character(character)
      Character.new(character)
    end
end
```

### クライアントコードの説明

* ファクトリにFlyweightクラスのインスタンス生成を依頼します
* ファクトリは生成したインスタンスを内部に保持します
* ファクトリは再度同じインスタンス生成の依頼を受けたら、保持しているインスタンスを返します

```ruby
# Clientコード

chaf = CharacterFactory.new

document = []
document << chaf.find_character('s')
document << chaf.find_character('u')
document << chaf.find_character('n')
document << chaf.find_character('r')
document << chaf.find_character('i')
document << chaf.find_character('s') # shared
document << chaf.find_character('e')
document << chaf.find_character(' ')
document << chaf.find_character('d')
document << chaf.find_character('i') # shared
document << chaf.find_character('g')
document << chaf.find_character('i') # shared
document << chaf.find_character('t')
document << chaf.find_character('a')
document << chaf.find_character('l')

output = document.inject('') do |printed, character|
  printed << character.character
end

puts output
```

出力結果は、以下のオンライン実行環境より確認してみてください  
https://paiza.io/projects/Re5aNXuACX2_P43FBzy0lg

## 特記事項・注意点等

Flyweightパターンを利用するタイミングや、注意点等がありましたので、抜粋します。

```
Flyweightパターンを採用すべき典型的な例は、
不変なクラスを扱う場合であり、
不変なクラスとはインスタンスが生成された後にそのインスタンスの状態が変化しないようなクラス
```
との事です。
下記のような文章も同じ事を言ってるのだと思います。
```
Flyweight パターンは、ひとつのインスタンスを各所で共有することになりますので、
共有されるインスタンスが本質的(intrinsic)な情報のみを持つ場合にのみ利用するべきです。
非本質的(extrinsic)な情報は、どこかの誰かが変更する可能性のあるものであり、
共有するインスタンスを勝手に誰かが変更することで、
そこかしこに影響を与えることになりかねません。
```

このように内部でSingleton等を使用して、共用する事になっている為、
インスタンスの状態を変更されるような状況下で使うと、思わぬ場所で問題が生じる事があるので、
インスタンスの状態が全く変わらずに、複数の処理を沢山行う場合に、Flyweightパターンを利用すると良い。
という事なのかと感じました。

他にも、Flyweightパターンは、ゲーム業界では当たり前のように使われているパターンとの事です。
考えてみれば確かにそうですね。無駄なデータを何度も取得したりしていては、重たくて仕方ありません。

Webでも、デザインパターンを利用するかはともかく、無駄な物を作らない・取得しないという概念は、とても重要だと再認識しました。

---

## 他のパターンとの関連

他のデザインパターンとの関連性についての記載を見つけたので、貼っておきます。

* ***Proxy*** (Proxyパターンとの違い)
  - Flyweightパターン:インスタンスの生成に時間がかかる場合、インスタンスの共有によって処理スピードが上がります。
  - Proxyパターン:代理人を立てることによって処理スピードが上がります。
  - Proxyパターンの内部でFlyweightパターンが用いられる。
* ***Composite***
  - Flyweightパターンは、Compositeパターンと併用されることが多い。
* ***Singleton***
  - Flyweightパターンは、ファクトリクラスでSingletonを用いている。
* ***State、Strategy***
  - Flyweightパターンと併用すると効率的な実装が出来る場合が多いパターンです。
