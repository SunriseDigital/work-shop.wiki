### Templateとは
https://ja.wikipedia.org/wiki/テンプレート<br>
文書などのコンピュータデータを作成する上で雛形となるデータ

### TemplateMethodパターンとは、どのようなデザインパターンか。
- 処理を共通化したい時に使うことの多いパターン
- 継承を利用したデザインパターン
- ある処理のアルゴリズムを抽象クラスでおおまかに決めておき（テンプレートメソッド）、そのアルゴリズムの具体的な振る舞いは具象クラスに任せることを目的としている。

### 簡単な例
下記はstringの配列を渡すとHTMLを生成して表示するクラス(ArrayToHtml)と、同じくstringの配列を渡すとXMLを生成するクラス(ArrayToXml)です。

TemplateMethodパターンを使用する前の実装
``` C#
public class ArrayToHtml
{
  private string[] items;
  public ArrayToHtml(string[] array)
  {
    items = array;
  }
    
  public void StartTag()
  {
     System.Console.WriteLine("<table>");
  }
  
  public void BuildBody()
  {
    foreach(var item in items)
    {
      System.Console.WriteLine("<tr>\r\n<td>" + item + "</td>\r\n</tr>");
    }
  }
  
  public void EndTag()
  {
    System.Console.WriteLine("</table>");
  }
}

public class ArrayToXml
{
  private string[] items;
  
  public ArrayToXml(string[] array)
  {
    items = array;
  }
  
  public void StartTag()
  {
     System.Console.WriteLine("<root>");
  }
  
  public void BuildBody()
  {
     foreach(var item in items)
     {
       System.Console.WriteLine("<body>" + item  + "</body>");
     }
  }
  
  public void EndTag()
  {
     System.Console.WriteLine("</root>");
  }
}


public class Test{
    public static void Main(){
      string[] array = new string[]{"foo","bar"};
      
      //html形式での表示
      ArrayToHtml html = new ArrayToHtml(array);
      html.StartTag();
      html.BuildBody();
      html.EndTag();
      
      //xml形式での表示
      ArrayToXml xml = new ArrayToXml(array);
      xml.StartTag();
      xml.BuildBody();
      xml.EndTag();
    }
}
```

呼び出し側の処理と、実行結果は下記のようになります。
``` C#
public class Test{
    public static void Main(){
      string[] array = new string[]{"foo","bar"};
      
      //html形式での表示
      ArrayToHtml html = new ArrayToHtml(array);
      html.StartTag();
      html.BuildBody();
      html.EndTag();
      
      //xml形式での表示
      ArrayToXml xml = new ArrayToXml(array);
      xml.StartTag();
      xml.BuildBody();
      xml.EndTag();
    }
}

<table>
<tr>
<td>foo</td>
</tr>
<tr>
<td>bar</td>
</tr>
</table>
<root>
<body>foo</body>
<body>bar</body>
</root>
```

先ほどの2つのクラスでは内部の処理がほとんど共通しています。
このように異なる複数のクラスで同じような処理をしていて、流れを共通化したい場合に使えるのが、 TemplateMethodパターンです。
実際にTemplateMethodパターンを使用して、先ほどのクラスを実装し直してみます。

TemplateMethodパターンを使った実装
``` C#
public abstract class AbstractBuilder
{
  protected string[] items;
  
  public AbstractClass(string[] array)
  {
    this.array = array;
  }
    
  protected abstract void StartTag();
  protected abstract void BuildBody();
  protected abstract void EndTag();
  
  public void Display()
  {
    StartTag();
    BuildBody();
    EndTag();
  }
}

public class ArrayToHtml : AbstractBuilder
{
  public ArrayToHtml(string[] array) : base(array)
  {
     
  }
    
  protected override void StartTag()
  {
     System.Console.WriteLine("<table>");
  }
  
  protected override void BuildBody()
  {
    foreach(var item in array)
    {
      System.Console.WriteLine("<tr>\r\n<td>" + item + "</td>\r\n</tr>");
    }
  }
  
  protected override void EndTag()
  {
    System.Console.WriteLine("</table>");
  }
}

public class ArrayToXml : AbstractBuilder
{
  public ArrayToXml(string[] array) : base(array)
  {
     
  }
  
  protected override void StartTag()
  {
     System.Console.WriteLine("<root>");
  }
  
  protected override void BuildBody()
  {
     foreach(var item in array)
     {
       System.Console.WriteLine("<body>" + item  + "</body>");
     }
  }
  
  protected override void EndTag()
  {
     System.Console.WriteLine("</root>");
  }
}
```

呼び出し側の処理と、実行結果は下記のようになります。
もちろん実行結果はさきほどと変わりません。
``` C#
public class Test{
    public static void Main(){
        string[] array = new string[]{"aaaa","bbbb"};
        AbstractBuilder xml = new ArrayToXml(array);
        xml.Display();
        AbstractBuilder html = new ArrayToHtml(array);
        html.Display();
    }
}

<table>
<tr>
<td>foo</td>
</tr>
<tr>
<td>bar</td>
</tr>
</table>
<root>
<body>foo</body>
<body>bar</body>
</root>
```


- 同じ処理は抽象クラスに移動して共通化してしまう(ある処理のアルゴリズムを抽象クラスでおおまかに決めておき)
- ArrayToHtmlクラス、ArrayToXmlクラスはそれぞれ抽象クラスを継承し異なる部分だけを実装する。(そのアルゴリズムの具体的な振る舞いは具象クラスに任せる)
<br>上記のような実装方法がTemplateMethodパターンです。

ちなみにですが今の例では、実行クラスで`AbstractBuilder xml = new ArrayToXml(array);`としている記述を`ArrayToXml xml = new ArrayToXml(array);`と変えても正しく動作します。<br>
つまりオブジェクト指向の原則の1つであるリスコフの置換原則が守られています。

### TemplateMethodパターンのメリット
- ロジックを共通化できる。
- 抽象クラスを継承した具象クラスで具体的な処理内容を変更できる
- 抽象クラスにアルゴリズムが記述されているので、具象クラスではアルゴリズムを記述する必要がない。
- メンテナンスの際には、テンプレートメソッドを修正すればよいため保守性が向上する。