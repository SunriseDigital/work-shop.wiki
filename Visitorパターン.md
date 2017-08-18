## Visitor
Visitorとは、英語で｢訪問者｣あるいは｢外来者｣という意味です。  
例えば、野球やサッカーの球場でアウェー側の応援席をビジターシートと呼ぶこともあり、  
会員制のカラオケ屋で、会員以外のお客さんをビジターと呼ぶことがあります。  
なんとなく言葉のイメージはついたのでは？と思います。  

## Visitor パターン
Visitor パターンとは、訪問者を受け入れ、訪問者に何かを処理してもらう、というデザインパターンです。  
訪問する側のクラスを **Visitor** と呼びます。逆に訪問者を受け入れるの役割を持つクラスは **Acceptor** と呼びます。  
Acceptor は受け入れ口を持っているだけで、具体的な処理は訪問してきた Visitor に任せます。  
これにより、受け入れ側は何も変更せずに Visitor 側だけで処理の追加や変更を実現することが可能です。  

## サンプルコード
簡単な例を作ってみます。

### Visitor
まずVisitorを作っていきます。  
どちらも会社に訪問しますが、訪問後に行う仕事が異なります。
```C#
interface IVisitor
{
  void Visit(CorpSd corp);
  void Visit(CorpMd corp);
}

class Askul : IVisitor
{
  void Visit(CorpSd corp)
  {
    //corp にコピー用紙をセットする
  }

  void Visit(CorpMd corp)
  {
    //corp にペーパータオルをセットする
  }
}

class Glico : IVisitor
{
  void Visit(CorpSd corp)
  {
    //corp へお茶をセットする
  }

  void Visit(CorpMd corp)
  {
    //corp へアイスをセットする
  }
}
```

### Acceptor
今度は Acceptor を作っていきます。  
IVisitor を実装したクラスなら何でも受け入れます。  
受け入れるだけで、具体的な処理はVisitorが行ってくれます。  
```C#
interface IAcceptor
{
  void Accept(IVisitor visitor);
}

class SdCorp : IAccepter
{
  void Accept(IVisitor visitor)
  {
    visitor.Visit(this);
  }
}

class MdCorp : IAccepter
{
  void Accept(IVisitor visitor)
  {
    visitor.Visit(this);
  }
}
```

## 使いどころ
これが非常に難しいところです。  
この場合、訪問先が増えた場合には結局Accepterの追加プラス、全Visitorへ増えた訪問先の処理を追加しなければいけません。  
ただし、Visitorの仕事が増えただけであればAccepterの変更は一切発生しないことは確かです。  
そのため、結論としては **構造は変わらないが振る舞いだけが変わりうる** という場面では適しているのではないかと思います。  
