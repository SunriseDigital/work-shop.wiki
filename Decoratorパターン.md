## Decoratorパターン

### 概要
Decoratorパターンとは「飾り」「装飾」等という意味のある言葉で、その名の通り、Decoratorパターンは、元ある機能を「装飾」する事で元々の挙動に別の動作を付け加えたりする挙動をさせる時に使います。
Decoratorパターンを使う事により、元の機能に何の変更も加えずに、動作を変更させる事が出来ます。

---

### サンプルコード

まずは、Decoratorパターンを使わないサンプルを書いてみました。

下記のサンプルは、お店等のユーザーを表したクラスです。
* Memberクラス
  * 一般ユーザー。支払い金額は、商品の合計値
* SilverMemberクラス
  * シルバー会員。支払い金額は、一般ユーザーの10%引き
* GoldMemberクラス
  * ゴールド会員。支払い金額は、一般ユーザーの30%引き

```C#
public interface IMember
{
    public String GetName();
    public String GetPrice();
}

pubic class Member : IMember
{
  private int total_price;

  public string GetName()
  {
    return "ユーザー様";
  }
  
  public int GetPrice()
  {
    return total_price;
  }
  
  public int AddPrice(int price)
  {
    total_price + price;
  }
}

public class SilverMember : IMember
{
  private int total_price;

  public string GetName()
  {
    return "ユーザー様「シルバー会員」";
  }
  
  public int GetPrice()
  {
    return total_price - total_price * 0.10;
  }
  
  public int AddPrice(int price)
  {
    total_price + price;
  }
}

public class GoldMember : IMember
{
  private int total_price;

  public string GetName()
  {
    return "ユーザー様「ゴールド会員」";
  }
  
  public int GetPrice()
  {
    return total_price - total_price * 0.30;
  }
  
  public int AddPrice(int price)
  {
    total_price + price;
  }
}

```

このように、一般ユーザーに対して、シルバー・ゴールド会員は、一般ユーザーよりも割引された金額の支払いをする事が出来ます。

この状態も可とも思いますが、例えば、シルバー・ゴールド会員に上乗せで、年齢で更に割引がされるような会員が出来る事になったとします。（シルバー会員金額 - 50歳以上だと更に 10%割引等）

このような事になった場合``SeniorSilverMember``や``SeniorGoldMember``等の会員用のクラスが更に増える事になり、クラスが膨大な数に膨れ上がる事が予測されます。

これに対し、Decoratorパターンを使用した場合、下記のような構成になります。

---

### Decoratorパターンサンプル

```C#
public interface IMember
{
    public String GetName();
    public String GetPrice();
}
 
pubic class Member : IMember
{
  public string GetName()
  {
    return "ユーザー様";
  }
  
  public int GetPrice()
  {
    return 10000;
  }
}
 
public class SilverMember : IMember
{
  private IMember member;
  
  public SilverMember(IMember member)
  {
    this.member = member;
  }
  
  public string GetName()
  {
    return member.GetName() + "「シルバー会員」";
  }
  
  public int GetPrice()
  {
    return member.GetPrice() - member.GetPrice() * 0.10;
  }
}

public class GoldMember : IMember
{
  private IMember member;
  
  public GoldMember(IMember member)
  {
    this.member = member;
  }
  
  public string GetName()
  {
    return member.GetName() + "「ゴールド会員」";
  }
  
  public int GetPrice()
  {
    return member.GetPrice() - member.GetPrice() * 0.30;
  }
}

public class SeniorMember : IMember
{
  private IMember member;
  
  public SeniorMember(IMember member)
  {
    this.member = member;
  }
  
  public string GetName()
  {
    return member.GetName() + "「50歳以上」";
  }
  
  public int GetPrice()
  {
    return member.GetPrice() - member.GetPrice() * 0.10;
  }
}
 ```

このように、Decoratorパターンを使用した場合``GetName``と``GetPrice``の中で、それぞれコンストラクタで渡された元の会員クラスの金額に、自分の割引額を割り引くだけの処理で、元の機能を何も変更せずに、新しい会員の金額計算や名前を生成する事が出来ています。

### Decoratorパターンサンプル2
サンプルをもう1つ作ってみました。<br>
デザインパターンの名前のとおり装飾を行うコードです。
```C#
using System;
using System.Collections.Generic;
using System.Linq;

/// <summary>
/// インターフェース
/// </summary>
public interface IComponent
{
  void Write();
}

/// <summary>
/// 具象クラス
/// </summary>
public class PlainComponent : IComponent
{
  public string Text { get; set; }
  public void Write()
  {
    Console.WriteLine(Text);
  }
}

/// <summary>
/// 装飾その1
/// </summary>
public class Decorator1 : IComponent
{
  public IComponent Component { get; set; }
  public void Write()
  {
    Console.WriteLine("--------------");
    Component.Write();
    Console.WriteLine("--------------");
  }
}

/// <summary>
/// 装飾その2
/// </summary>
public class Decorator2 : IComponent
{
  public IComponent Component { get; set; }
  public void Write()
  {
    Console.WriteLine("☆★☆★☆★☆★☆★");
    Component.Write();
    Console.WriteLine("☆★☆★☆★☆★☆★");
  }
}

/// <summary>
/// 装飾その3
/// </summary>
public class Decorator3 : IComponent
{
  public IComponent Component { get; set; }
  public void Write()
  {
    Console.Write("※注：");
    Component.Write();
  }
}

/// <summary>
/// クライアントコード
/// </summary>
class Client
{
  static void Main(string[] args)
  {
    //装飾なしのプレーンな出力
    var plain = new PlainComponent() { Text = "吾輩は猫ではない。"};
    plain.Write();
 
    //装飾パターンその1
    var dec1 = new Decorator1() { Component = plain };
    dec1.Write();
 
    //装飾パターンその2
    var dec2 = new Decorator2() { Component = plain };
    dec2.Write();

    //装飾パターンその3
    var dec3 = new Decorator3() { Component = plain };
    dec3.Write();

    //装飾パターンその1 + その3
    var multiDec = new Decorator1() { Component = dec3 };
    multiDec.Write();

    //gomoさんからお題解答例
    var answer = new Decorator2() { Component = multiDec };
    answer.Write();
  }
}
```

実行結果はこのようになります。<br>
```
吾輩は猫ではない。
--------------
吾輩は猫ではない。
--------------
☆★☆★☆★☆★☆★
吾輩は猫ではない。
☆★☆★☆★☆★☆★
※注：吾輩は猫ではない。
--------------
※注：吾輩は猫ではない。
--------------
☆★☆★☆★☆★☆★
--------------
※注：吾輩は猫ではない。
--------------
☆★☆★☆★☆★☆★
```

paiza.io に上げて実行できるようにしてみました。<br>
https://paiza.io/projects/6OkWEpqIv9csRQg7Ugvc8w

このように、元のインターフェースは変えずに外側にどんどん飾りつけを増やしていける、ということがポイントかと思います。

## まとめ
Decoratorパターンは、このように、機能を上乗せしたい場合や、元の機能に新しく機能を付けたい場合に役立つデザインパターンではないでしょうか。ただし、注意しないとクラスが増えすぎてしまう恐れがあるため、機能の粒度やそもそもこのデザインパターンを使うべきかはケースバイケースで一考の余地があるかと思います。

