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

Decoratorパターンは、このように、機能を上乗せしたい場合や、元の機能に新しく機能を付けたい場合に役立つデザインパターンではないでしょうか。

