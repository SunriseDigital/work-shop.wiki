## Abstract Factory パターン

### 概要

Abstract Factory を直訳すると「抽象的な工場」というような言葉になります。
短めに説明すると、
```
抽象クラスのインスタンス生成を専門に行うクラス（工場）を用意することで、
一連のオブジェクト群を間違いなく生成するためのパターン。
```
という事のようです。

このAbstract Factoryの概要を知るのに、何となく分かりやすそうな例があったので記載してみます。
例えば「車」を作るプログラムをイメージしてみます。

このブログラム上で、下記のように、タイヤとハンドルをセットする部分に注目したとすると。
```C#
car.addTire(new CarTire());
car.addHandle(new CarHandle());
```
このような流れだとしましょう。
たいていの場合問題ないのですが、プログラマーのふとしたミスで、
車を作っているのに、自転車のタイヤを引数に渡してしまったとします。
```C#
car.addTire(new BicycleTire());
car.addHandle(new CarHandle());
```
本当の作業でこんな間違いはそもそもありえませんが、
プログラムを組み立てる上で、このように扱うオブジェクトを間違える可能性は有りえます。
このようなミスを無くす為に、上記のように、carクラスに、Tireクラスをセットする作業自体を、
専用のクラスに任せてしまう。
というのが、AbstractFactoryと呼ばれるデザインパターンの概要のようです。

これ以外にも、Abstract Factoryの特徴として、
```
 「Factory Method + ポリモーフィズム」
```
こんな表現をしている人もいました。

ポリモーフィズムについては[こちら](http://noiselessworld.hatenablog.jp/entry/2017/01/30/002252)等参考にして下さい。

Factory Methodのように、抽象クラスが動作の定義を決めていて、
それに併せて子クラスが実際の動作を決める。という流れに、
更に、複数の異なる型に対して共通のインタフェースを提供することを目的とした物。
のようです。

### サンプルコード

下記で以前記述していたサンプルコードはFactory Methodとの比較用のコードなので、
AbstractFactoryパターン単体のサンプルも書いてみようと思います。
それぞれのメソッド内の処理等は長くなってしまうので、割愛します。代わりに実行結果を記載しています。

```C#
public class Client
{
  public static void Main()
  {
    Human japanese = new Japanese();
    Japanese taro = japanese.setName(new JapaneseName("山田", "太郎"));
    taro.setLanguage(new JapaneseLanguage())
    taro.Speach(); // 私の名前は「山田太郎」です。

    Human american = new American();
    American taro = american.setName(new AmericanName("Smith", "John"));
    taro.setLanguage(new AmericanLanguage())
    taro.Speach(); // My name is "John Smith".
  }
}
```
基本的に、この流れで問題は無いと思います。
ただ、先程のCarクラスのような事が起こると、``My name is "太郎 山田".``というように表示されてしまうと思います。
このような事を防ぐ為にAbstractFactoryパターンを活用して、下記のようなサンプルを書いてみました。

```C#
// Factoryクラス共通のインターフェイス
public interface IHumanFactory
{
  public Language getLanguage();
  public Name getName();
}

public class JapaneseFactory : IHumanFactory
{
  private String first_name;
  private String second_name;
  public static void Main(String firstName, String SecondName)
  {
    first_name = firstName;
    second_name = SecondName;
  }

  public Name getName()
  {
    return new JapaneseName(Name)
  }
	
  public Language getLanguage()
  {
    return new JapaneseLanguage();
  }
}

public class AmericanFactory : IHumanFactory
{
  private String first_name;
  private String second_name;
  public static void Main(String firstName, String SecondName)
  {
    first_name = firstName;
    second_name = SecondName;
  }
	
  public Name getName()
  {
    return new AmericanName(first_name, second_name)
  }

  public Language getLanguage()
  {
    return new AmericanLanguage();
  }
}

public class Client
{
  public static void Main()
  {
    factory = JapaneseFactory("山田", "太郎");
    Human japanese = new Japanese();
    Japanese taro = japanese.setName(factory.getName());
    taro.setLanguage(factory.getLanguage())
    taro.Speach(); // 私の名前は「山田太郎」です。

    factory = JapaneseFactory("Smith", "John");
    Human american = new American();
    American taro = american.setName(factory.getName());
    taro.setLanguage(factory.getLanguage())
    taro.Speach(); // My name is "John Smith".
  }
}
```
このように、国別の人を表すオブジェクトを生成する専用クラスを使う事によって、
国別の仕様を全く気にせず、目的のFactoryクラスを生成するだけで、
挨拶文が間違いなく、確実に作る事が出来るようになりました。

更にコードを見れば分かる通り、複数のクラスが、同じメソッドから別のデータを呼び出している為、
コード部分も複雑にならずに済んでいる上、
複数の動作に共通のインターフェイスを提供する事が出来ているので
先程の「Factory Methodパターン + ポリモーフィズム」という事も、表されているように思います。

---

この他にも、Factory Methodと酷似している為、
下記に２つのデザインパターンの違いを記載していますので、参考にしてください。

### Factory Method パターンとの違い

Abstruct Factory メソッドの説明をするのに、
Factory Methodパターンと比較して説明されているのをよく見かけます。

※ [Factory Method パターン](https://github.com/SunriseDigital/work-shop/wiki/Factory-Method%E3%83%91%E3%82%BF%E3%83%BC%E3%83%B3) と合わせてご覧ください。

FactoryMethodパターンはインスタンスの生成方法を親クラスで決めておき、実際のインスタンスの生成は子クラスに委譲するパターンです。  
Abstract Factoryも基本的には同じですが、名前の通りより抽象化がされるパターンになります。
簡潔にまとめてしまうと以下がこれらの違いと考えます。

- **Factory Method**
  - 生成するインスタンスの抽象化
- **Abstract Factory**
  - さらにFactory Method の使用手順の抽象化

違いをサンプルコードで表現してみます。
クライアントコードの差異で確認するのが一番わかりやすそうなのでクライアントコードで書いてみます。

### サンプルコード

```C#
/// <summary>
/// Factory Method パターンのクライアントコード
/// </summary>
public class Client
{
  public static void Main()
  {
    Human japanese = new Japanese();
    var taroIntro = japanese.CreateIntroduction("山田太郎");
    var hanakoIntro = japanese.CreateIntroduction("田中花子");
    taroIntro.Print();
    hanakoIntro.Print();
        
    Human american = new American();
    var johnIntro = american.CreateIntroduction("John Smith");
    johnIntro.Print();
  }
}
```
ここまでがFactory Methodパターンの使用する際のコードです。

```C#
/// <summary>
/// Abstract Factory パターンのクライアントコード
/// </summary>
public class Client
{
  public static void Main()
  {
    var creator = new ConcreteHumansCreator();
    Human japanese = creator.CreateFirstHuman();
    var taroIntro = japanese.CreateIntroduction("山田太郎");
    var hanakoIntro = japanese.CreateIntroduction("田中花子");
    taroIntro.Print();
    hanakoIntro.Print();
        
    Human american = creator.CreateSecondHuman();
    var johnIntro = american.CreateIntroduction("John Smith");
    johnIntro.Print();
  }
}

/// <summary>
/// Factoryクラスの呼び出しを行うインターフェース
/// </summary>
public interface IHumansCreator
{
  Human CreateFirstHuman();
  Human CreateSecondHuman();
}

/// <summary>
/// Factoryクラスの呼び出しを行うクラス
/// </summary>
public class ConcreteHumanCreator : IHumansCreator
{
  public Human CreateFirstHuman()
  {
    return new Japanese();
  }
  
  public Human CreateSecondHuman()
  {
    return new American();
  }
}

```

### このパターンのメリット
複数のオブジェクトの生成動作を1つのクラスに集約できる、Factory Method の隠蔽にもなる、ということで
結果としてはクライアントコードの見通しが良くなることがメリットと考えます。
Factoryメソッドをクライアントで複数呼ぶようなことがある場合にクライアントコード側で
間違って一部だけ変なインスタンスを生成される恐れがなくなるというのもメリットではないでしょうか。
