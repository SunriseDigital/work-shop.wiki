## Abstract Factory パターン

※ [Factory Method パターン](https://github.com/SunriseDigital/work-shop/wiki/Factory-Method%E3%83%91%E3%82%BF%E3%83%BC%E3%83%B3) と合わせてご覧ください。

FactoryMethodパターンはインスタンスの生成方法を親クラスで決めておき、実際のインスタンスの生成は子クラスに委譲するパターンです。  
Abstract Factoryも基本的には同じですが、名前のとおりより抽象化がされるパターンになります。
Factory Method パターンでも抽象化が行われていないわけではないので、このあたりが｢何が違うの？｣と思われる点と思われます。

簡潔にまとめてしまうと以下がこれらの違いと考えます。

- **Factory Method**
  - 生成するインスタンスの抽象化
- **Abstract Factory**
  - さらにFactory Method の使用手順の抽象化

違いをサンプルコードで表現してみます。
クライアントコードの差異で確認するのが一番わかりやすそうなのでクライアントコードで書いてみます。

## サンプルコード
先に具体的な違いを言ってしまいますと、Factory Method での **2種類の人間のインスタンスを生成する** という流れ自体を  
さらに別のクラスに委譲している点が異なります。クライアントコードではFactoryクラスを直接生成しません。
Japaneseのインスタンスを必ず先に生成する、というようなことができるようになります。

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

## このパターンのメリット
複数のオブジェクトの生成動作を1つのクラスに集約できる、Factory Method の隠蔽にもなる、ということで
結果としてはクライアントコードの見通しが良くなることがメリットと考えます。
Factoryメソッドをクライアントで複数呼ぶようなことがある場合にクライアントコード側で
間違って一部だけ変なインスタンスを生成される恐れがなくなるというのもメリットではないでしょうか。