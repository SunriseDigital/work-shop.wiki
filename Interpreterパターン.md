## Interpreterパターンとは
Interpreter とは、英語で「解釈者・説明者」を意味する単語です。
**何らかのルールのある書式を解析・処理して、その結果に則って何らかの処理を行う機能を提供する**、というそんなデザインパターンです。
｢文法｣と｢その解析者｣という分類で説明されているケースも多いですが、大きな流れだけに留めて説明したいので
今回は単純に書式は文字列というルールで書かれたものを処理して、処理結果に則って何らかの処理を行う、という方向で進めます。

## 今回の主な役割分担
* **Client**
  * クライアントコード
* **Operand**
  * 処理対象の文字列
* **Operator**
  * 処理内容。今回は解析というほどのことはやりませんが、これが解析内容にあたります。

## サンプルコード
### クライアントコード
```C#
  class Program
  {
    static void Main(string[] args)
    {
      Expression expression1 = new Expression(new Join(new Ingredient("foo"),new Ingredient("bar")));
      Console.WriteLine(expression1.GetOperandString());
 
      Expression expression2 = new Expression(new Join(expression1, new Ingredient("hoge")));
      Console.WriteLine(expression2.GetOperandString());
    }
  }

// 実行結果
//   foo --<JOIN>-- bar
//   foo --<JOIN>-- bar --<JOIN>-- hoge
```
文字列を連結して返し、さらにその結果を次の処理に渡しています。
expression1(処理1の結果)をそのままexpression2(処理2)の処理対象として渡せるのがポイントです。
これが、冒頭で記載した **処理結果に則って何らかの処理を行う** という部分に当たります。


### Operand クラス
```C#
  /// <summary>
  /// 処理対象を表すインターフェース
  /// </summary>
  public interface IOperand
  {
    string GetOperandString();
  }
 
  /// <summary>
  /// 実際の処理対象を表すクラス
  /// </summary>
  public class Ingredient : IOperand
  {
    private string operandString = "";
 
    public Ingredient(string operandString)
    {
      this.operandString = operandString;
    }
 
    public string GetOperandString()
    {
      return this.operandString;
    }
  }
 
  /// <summary>
  /// 処理結果を表すクラス
  /// </summary>
  public class Expression : IOperand
  {
    private IOperator operate = null;
 
    public Expression(IOperator operate)
    {
      this.operate = operate;
    }
 
    //これが処理結果になります
    public string GetOperandString()
    {
      return operate.Execute().GetOperandString();
    }
  }
```


Operator クラス
```C#
  /// <summary>
  /// 処理内容のインターフェースです
  /// </summary>
  public interface IOperator
  {
    IOperand Execute();
  }
 
  /// <summary>
  /// 与えられた Operator を "JOIN" という文字で連結するクラスです
  /// </summary>
  public class Join : IOperator
  {
    private IOperand operand1 = null;
    private IOperand operand2 = null;
 
    public Join(IOperand operand1, IOperand operand2)
    {
      this.operand1 = operand1;
      this.operand2 = operand2;
    }
 
    public IOperand Execute()
    {
      return new Ingredient(this.operand1.GetOperandString() + " --<JOIN>-- " + this.operand2.GetOperandString());
    }
  }
```
もし連結以外の処理を増やす場合、IOperator インターフェースを持つクラスを新たに実装するという流れになります。(例えば削除、複製、など。)

## まとめ
プログラミング言語で書かれたソースコードを逐次解釈しながら実行するプログラムのことをインタプリタと呼びます(PHPはこれです)が、これを実装するためのデザインパターンというのが本来の語源のようです。

今回のサンプルコードでは文字列のみなので解析も何もありませんが、例えばこれが文字列ではなく正規表現を渡すようなクラスであった場合、正規表現というルールに基づいた解析を行うことになります。必要な解析役の IOperator をあらかじめ用意しておくことで解析が容易になる、ということや、処理内容・処理対象を追加は各インターフェースを持つクラスの追加だけで済むので容易である、ということがこのデザインパターンにおけるメリットではないかと考えます。