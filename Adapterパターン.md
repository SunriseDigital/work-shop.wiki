## Adapterパターン

### Adapterパターンとは
Adapterは適合させるものという意味。
互換のないインターフェースをもつメソッド同士のずれを埋めるよう（適合させる）なパターンをAdapterパターンと言います。
継承を使った実装と、委譲を使った実装の２パターン方法があります。

### サンプルコード
下記は運賃を算出する既存クラスです。

```C#
public class Fare {
　 public int BasicFare { get; set; }

   public Fare(int basicFare)
   {
     BasicFare = basicFare;
   }

   public int GetChildFare()
   {
     return BasicFare / 2;
   }
}
```

下記が今回必要なインターフェースです。
```C#
interface IPrintFare {
  void PrintBasicFare();
  void PrintChildFare();
}
```

既存のクラスには手を入れないという仕様になっていると仮定し、上記のインターフェースを実装した料金表示用のクラスを実装します。
料金の算出部分まで1から実装するよりも、算出部分は既存クラスであるFareクラスをそのまま利用したいと思います。

FareクラスはIPrintFareのインタフェースを実装していないので、AdapterとなるFareDataを作成します。

### 継承を使ったサンプルコード
Adapterクラス
```C#
 public class FareData : Fare, IPrintFare {

 public FareData(int basicFare)
  : base(basicFare)
 {
 }

  public void PrintBasicFare()
  {
    Console.WriteLine("通常料金は" + BasicFare + "円です");
  }

  public void PrintChildFare()
  {
    Console.WriteLine("子ども料金は" + GetChildFare() + "円です");
  }
}

public class Print {
  public static void Main()
  {
    IPrintFare printFare = new FareData(500);
    printFare.PrintBasicFare(); //通常料金は500円です
    printFare.PrintChildFare(); //子ども料金は250円です
  }
}
```

### 委譲を使った実装のサンプルコード
対象が抽象クラスの場合、委譲を使ったパターンで実装します。

```C#
public abstract class PrintFare {
  public abstract void PrintBasicFare();
  public abstract void PrintChildFare();
}
```

Adapterクラス
```C#
public class FareData : PrintFare {
  private Fare fare;

  public FareData(int basicFare)
   {
     fare = new Fare(basicFare);
   }

  public override void PrintBasicFare()
  {
    Console.WriteLine("通常料金は" + fare.BasicFare + "円です");
  }

  public override void PrintChildFare()
  {
    Console.WriteLine("子ども料金は" + fare.GetChildFare() + "円です");
  }
}
```

``` C#
public class Print {
  public static void Main()
  {
    IPrintFare printFare = new FareData(500);
    printFare.PrintBasicFare(); //通常料金は500円です
    printFare.PrintChildFare(); //子ども料金は250円です
  }
```


### Adapterパターンのメリット
新しいAPIに対応する必要が出た時に、既存クラスの修正を行うとテストが終わっているクラスでもう一度テストをする必要がありますが、
Adapterパターンを利用することで、既存クラスには手を入れずにAPIに合わせることができます。

### まとめ
繰り返しになりますが、既存のクラスを修正せずに新たなインタフェースを実装したいときに使えるデザインパターンがAdapterパターンです。