## Builder
Builder とは **構築者** あるいは **建築者** という意味です。

## Builder パターン
あるオブジェクトを構築する際に複雑な手順を用いる場合、建築物を部品に分けて建築し、  
それを積み上げて最終的な建築物を作るというデザインパターンです。  
または建築過程を使う人に隠蔽して簡略化するデザインパターン指す場合もあります。

## Builderパターンで登場する役割分担
以下のとおりです。

* **Client (依頼者)**
  * Director に指示を出します。いわゆるクライアントコードです。
* **Diretor (監督者)**
  * ここからが Builder パターン特有の役割です。Builder に提供されているインタフェースのみを使用し、建築を行います。建築過程は Client には見えないよう隠蔽されます。
* **Builder (建築者)**
  * 建築過程の各メソッドのインタフェースを定めます。
* **ConcreteBuilder (具体的な建築者)**
  * Builder が定めたインタフェースを実装したクラスを指します。具体的な動作はここで行われます。
  
## サンプルコード
上記の役割分担に沿って簡単なサンプルを作ってみます。

### 建築(Build)したいもの
例えば下記のようなコメント文字列を最終的に生成したい、とします。
```
件名: 最近のできごと
本文: 10年使ったプリンターを買い換えました。
日時: xxxx年xx月xx日 xx時xx分xx秒
```

### Client(依頼者)
クライアントコードです。
```C#
using System;
using System.Text;
public class Client
{
  public static void Main()
  {
    Director plainDirector = new Director(new PlainTextBuilder());
    Console.Write(plainDirector.Build());
  }
}
```
### Director(監督者)
クライアントからの依頼を受け、作業者へ指示を出します。  
作業は StringBuilder でゴリゴリAppendしているだけなのですが、  
ここではそれが依頼者には見えないのがポイントです。
```C#
public class Director
{
  private IBuilder builder;
    
  public Director(IBuilder builder)
  {
    this.builder = builder;
  }

  public string Build()
  {
    builder.Start();
    builder.GenTitle("最近のできごと");
    builder.GenBody("10年使ったプリンターを買い換えました。");
    builder.GenTimeStamp();
    builder.End();
    return builder.GetResult();
  }
}
```

### Builder(建築者)
建築者のインターフェースを定めています。  
日付、件名、本文それぞれの部品別生成メソッドと最終的な建築物をまとめて返すメソッドです。
```C#
public interface IBuilder
{
  void GenTimeStamp();
  void GenTitle(string str);
  void GenBody(string str);
  void Start();
  void End();
  string GetResult();
}
```
### ConcreteBuilder (具体的な建築者)
実際に建築を行うクラスです。
```C#
public class PlainTextBuilder : IBuilder
{
  private StringBuilder sb = new StringBuilder();

  public void GenTimeStamp()
  {
    sb.Append("日時: " + DateTime.Now.ToString("yyyy年MM月dd日 HH時mm分ss秒") + Environment.NewLine);
  }

  public void GenTitle(string str)
  {
    sb.Append("件名: " + str + Environment.NewLine);
  }

  public void GenBody(string str)
  {
    sb.Append("本文: " + str + Environment.NewLine);
  }

  public void Start()
  {
    sb.Append("======================" + Environment.NewLine);
  }

  public void End()
  {
    sb.Append("======================");
  }

  public string GetResult()
  {
    return sb.ToString();
  }
}
```

## このパターンのメリット
複雑な生成手順を簡略化できます。  
今回のサンプルコードでメリットを説明するならば、例えば **StringBuilder の使い方をよく知らない** という人は  
Director.Build() を呼ぶだけで、中で StringBuilder を使って目的の文字列を生成してくれる という恩恵を享受することができます。

また今回の例でいうとIBuilderのインターフェースを実装しているクラスを増やし、そのクラスに処理の実装を追加すればDirectorクラスには変更を加えずに正しく処理することができます。

``` C#
public class HtmlBuilder : IBuilder
{
  private StringBuilder sb = new StringBuilder();

  public void GenTimeStamp()
  {
    sb.Append("<div>日時: " + DateTime.Now.ToString("yyyy年MM月dd日 HH時mm分ss秒") + "</div>");
  }

  public void GenTitle(string str)
  {
    sb.Append("<head><title>件名: " + str + "</title></head>");
  }

  public void GenBody(string str)
  {
    sb.Append("<body>本文: " + str + "<br>");
  }

  public void Start()
  {
    sb.Append("<html>");
  }

  public void End()
  {
    sb.Append("</body></html>");
  }

  public string GetResult()
  {
    return sb.ToString();
  }
}
```
  
クライアントコードでは新しく追加したHtmlBuilderのインスタンスを生成して、Directorクラスに渡すだけです。
``` C#
public class Client
{
  public static void Main()
  {
    Director plainDirector = new Director(new PlainTextBuilder());
    Director htmlDirector = new Director(new HtmlBuilder());

    Console.Write(plainDirector.Build());
    //======================
    //件名: 最近のできごと
    //本文: 10年使ったプリンターを買い換えました。
    //日時: 2018年03月29日 12時48分36秒
    //======================

    Console.Write(htmlDirector.Build());
    //<html><head><title>件名: 最近のできごと</title></head><body>本文: 10年使ったプリンターを買い換えました。<br><div>日時: 2018年03月30日 00時11分13秒</div></body></html>
  }
}
```

## 雑感
なんとなく [Facadeパターン](https://github.com/SunriseDigital/work-shop/wiki/Facade%E3%83%91%E3%82%BF%E3%83%BC%E3%83%B3) とも近いように感じました。
  
※追記  
サンプルコードのDirectorクラスのRunメソッドはTemplateMethodパターンと似ていると思いました。  
異なる点はTemplateMethodパターンは抽象クラスで処理のアルゴリズムを決めるのに対して、BuilderパターンではDiretorとなるクラスでアルゴリズムが決められていることでしょうか。  
基本的な考え方は同じだと思います。
