__singleton__ とは「一枚札」という意味です。

因みに「一枚札」とは、トランプの持ち札の中で組札ができない孤立した札のことを言います。

## Singletonパターンとは？

あるクラスに対してインスタンスが１つだけしか生成されないことを保証することができるパターンです。

クラスのインスタンスはnew演算子を使って生成されますが、毎回newしてインスタンスを生成していては、都度メモリを確保するために大きなコストがかかってしまいます。

できれば、newでのインスタンス生成は１度きりにして、あとは生成したオブジェクトを使いまわしたいところです。

それを意識せずに行えるようにする為にこのパターンがあります。

## サンプルコード

どのようにして、インスタンスの生成を１回に保証しているのかを以下のコードで説明してみます。

```csharp
/**
 * 実装クラス
 */

public sealed class Singleton
{
  private static Singleton instance;

  private Singleton()
  {
  }

  public static Singleton Instance
  {
    get
    {
      if (instance == null)
      {
        instance = new Singleton();
      }

      return instance;
    }
  }
}
```
- `sealed`修飾子を適用してSingletonクラスを継承できなくしています（明示的なものです）
- instance というstaticなメンバ変数を持つようにしています
- コンストラクタをprivateにしているので、`sealed`修飾子を用いなくても継承すればコンストラクタにアクセスできずコンパイルエラーになります
- また、new演算子でのインスタンス生成もできません
- Instanceプロパティを呼ぶことで生成したインスタンスを返すようにしています
- メンバ変数 instance に生成したインスタンスを代入して返すようにしているので、これによって１度きりの生成が保証されるようになります

Rubyだとこんな感じ
``` Ruby
class SingletonSample
  @@singleton = nil
  #クラスメソッドのプライペート化
  private_class_method:new
  
  class << self
    def instance
      if @@singleton == nil
        @@singleton = new
      end
      @@singleton
    end 
  end
end
```
- クラス変数を宣言して、そこに生成したインスタンスを代入
- private_class_methodにnewを指定することで、クラスメソッドのプライベート化をして外からアクセスできないようにする

```csharp
/**
 * クライアント
 */

Singleton instance = Singleton.Instance;
Singleton instance2 = Singleton.Instance;
// コンパイルエラーになります
Singleton instance3 = new Singleton();

if (instance == instance2)
{
  Console.WriteLine("is equal");
}


```
- Singleton.Instanceプロパティを参照してインスタンスを取得してます
- instance と instance2 にそれぞれSingletonクラスのインスタンスを代入して同一のインスタンスかどうかをチェックしています
- Singletonクラスの外でnew演算子を使用したインスタンス生成はできないようにしている為、instance3へ代入しようとしているコードはエラーになります

Rubyの方の結果はこんな感じ
``` Ruby
singleton1 = SingletonSample.instance
singleton2 = SingletonSample.instance
SingletonSample.new # private method `new' called for Singleton:Class (NoMethodError)
p singleton1 == singleton2 # true 同じインスタンス
```

余談ですがRubyには標準でSingltonライブラリがあるので、実は下記だけで先ほどの例と同じことが実現できます。

https://docs.ruby-lang.org/ja/latest/class/Singleton.html
``` ruby
require ‘singleton’
class SingletonSample
  include ‘Singleton’
end
```

## Singletonパターンの特徴

特徴としては、自分自身のクラス内部にインスタンスを保持して管理している事と、その保持しているインスタンスへのアクセス方法を提供している事です。

提供されているアクセス方法でしかインスタンスの取得ができない為、インスタンスの生成を保証することができるというわけです。

このパターンを使用するメリットとしては、

- インスタンス生成の際に余計なコストをかけなくてすむ
- インスタンスへのアクセスを制御しているので保守しやすそう
- 内部の仕様を変更する必要があった場合でも、呼ぶ側に影響がなくてすむ

といったところでしょうか。
