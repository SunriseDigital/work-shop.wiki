### Iteratorパターンとは
Iteratorとは「反復子」と言われる物で、
配列やそれに類似する集合的データ構造（コレクションあるいはコンテナ）の各要素に対する繰り返し処理の抽象化とされている。
デザインパターンのIteratorは、反復の言葉通り、要素の集まりを保有するオブジェクトの各要素に順番にアクセスする方法を提供するためのパターンです。

ただし、ただ繰り返すだけであれば、
Listや配列にオブジェクトを持たせておき、foreachやforで回して置けば事足ります。
何故Iteratorパターンが必要なんでしょうか？
この辺りに重点をおいて、考えてみました。

[Rubyでサンプル](https://github.com/SunriseDigital/work-shop/wiki/Iterator%E3%83%91%E3%82%BF%E3%83%BC%E3%83%B3#%E8%BF%BD%E5%8A%A0%E3%82%B5%E3%83%B3%E3%83%97%E3%83%AB%E3%82%B3%E3%83%BC%E3%83%89)

### サンプルコード

今回は、デザインパターンを使わないサンプルの全体像は割愛します。
Iteratorパターンを使用したサンプルを挙げながら、利点について、考えていきます。

***Itemクラス***
```C#
class Item
{
  public string Name { get; private set; }
  public void Item(string name)
  {
    Name = name;
  }
}
```
例えば、このようなItemを扱い、順番にリストを表示するような要件があった場合、
複数のItemクラスを、おそらくforeach等で回して、Nameプロパティで名前を表示しますが。

```C#
private List<string> list = new List<Item>();
foreach(Item as list)
{
  Console.WriteLine(list.Name);
}
```

このItemを扱う為Listを別の物に変更せざるを得ない状況になった場合、
このコード自体を変更する必要があります。
このItemクラスを扱って、リスト表示する場所が、上記の場所以外でも同じようにしている箇所があった場合、
その改修コストは計り知れない量になると思います。

そんな場合の為に、オブジェクトを複数連続で扱う際に使用しておくと便利なのが、
Iteratorパターン。という事です。

下記はIteratorパターンを使用したサンプルです。

***クライアントコード***
```C#
class Client
{
  static void Main(string[] args)
  {
    Aggregate agr = new Aggregate();
    agr.addItem(new Item("本"));
    agr.addItem(new Item("パソコン"));
    agr.addItem(new Item(""));

    while (agr.hasNext())
    {
      Console.WriteLine(agr.next());
    }
  } 
}
```

***インターフェイス***
```C#
interface IIterator
{
  bool hasNext();
  string next();
}
```

***Aggregate（集計）クラス***
```C#
class Aggregate : IIterator
{
  private List<Item> aggregate = new List<Item>();
  private int _nextIndex = 0;

  public void addItem(Item item)
  {
    aggregate.Add(item);
  }

  public bool hasNext()
  {
    return this._nextIndex < this.length;
  }

  public string next()
  {
    return aggregate[this._nextIndex++];
  }

  public int length
  {
    get
    {
      return this.aggregate.Count;
    }
  }
}
```

上記のような実装をした後、例えば、Listではない別の物で管理しなければいけなくなった場合、
Aggregateの内部のListの処理部分のみを変更する事で、全体で使用している箇所、全てに改修を適応させる事が出来ます。

Aggregateクラス自体が、全く別の物に変わったとしても、IIteratorのインターフェイスさえインクリメントされたクラスとして改修してしまえば、
やはり、クライアント側の処理を変更する必要はありません。

Itemクラスが別のクラスになる場合も、同様です。
この場合は、クライアント側でaddItemに渡す物を変更する必要は出てしまうものの、
連続で扱う為の実装自体は、やはりAggregateクラス内部でItemクラスを使用する箇所のみ変更するだけで事足ります。

Iteratorパターンの利点は、オブジェクトの扱いを、IIteratorインターフェイスを実装したAggregateクラスで扱うようにしておく事で、
統一された扱いをする事が出来、改修への柔軟な対応をする事が出来る。という事だと思います。

foreachでクライアント側で実装する方が、コード量は圧倒的に少なくなります。
しかし、その後の改修コストの事を考えると、圧倒的にIteratorパターンを使用した方が良いのかと思いました。

### 追加サンプルコード
``` Ruby
# インターフェースの代用
class Iterator
  def next?
    raise NotImplementedError
  end

  def next
    raise NotImplementedError
  end
end

class ParentIterator < Iterator
  def initialize(parent)
    @parent = parent
    @index = 0
  end

  def next?
    @index < @parent.length
  end

  def next
    child = next? ? @parent.child(@index) : nil
    @index += 1
    child
  end
end

class Parent
  def initialize
    @children = []
  end

  def add_child(child)
    @children << child
  end

  def child(index)
    @children[index]
  end

  def length
    @children.length
  end

  def iterator
    ParentIterator.new(self)
  end
end

class Child
  attr_reader :word

  def initialize(word)
    @word = word
  end
end

class Client
  parent = Parent.new
  (1..10).each do |i|
    parent.add_child(Child.new(i))
  end

  iterator = parent.iterator
  while iterator.next?
    p iterator.next.word
  end
end
```
```
1
2
3
4
5
6
7
8
9
10
```

Iteratorパターンの一番メリットは例えばParentクラス内でchildのデータの保持方法を配列ではないものに変えた時でも、
Parentクラスは`next?`と`next`の正しく実装しているIteratorのインスタンスさえ返してくれれば、
クライアントコード側は何も変更をする必要がないというところにあると思います。

変更箇所が多いとバグが生まれる可能性が高くなるという話は過去にも出ている話ですが、Iteratorパターンは上記のルールさえ守っていれば
変更箇所が少なくて済むのでメンテナンス性の向上には繋がるのではないでしょうか。