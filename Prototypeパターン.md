Prototype（プロトタイプ）という言葉は「原型」「試作品」といった意味になります。

## Prototypeパターンとは？

https://ja.wikipedia.org/wiki/Prototype_%E3%83%91%E3%82%BF%E3%83%BC%E3%83%B3

> Prototype パターン（英: Prototype pattern、プロトタイプ・パターン）とは、ソフトウェア開発で用いられる、生成に関するデザインパターンの1つである。生成されるオブジェクトの種別がプロトタイプ（典型）的なインスタンスであるときに使用され、このプロトタイプを複製して新しいオブジェクトを生成する。

Prototypeパターンは、オブジェクトを作成する際にオブジェクトの「原型」を用意しておき、それをコピーして新しいオブジェクトを生成するようなパターンです。

### 具体例で説明してみます

* 色々と状態が更新されたオブジェクトがあるとします
* このオブジェクトと同じオブジェクトを生成したいと思った場合、どのようにすべきでしょうか
* new 演算子を使用して１からオブジェクトを生成し同じ状態になるように更新を行って用意するのはかなり面倒な作業です
* こういう場合は、対象のオブジェクトを「プロトタイプ」としてコピーし、新しいオブジェクトを生成する方がとても簡単だと思います

## サンプルコード
[Rubyサンプルコード](https://github.com/SunriseDigital/work-shop/wiki/Prototype%E3%83%91%E3%82%BF%E3%83%BC%E3%83%B3#%E3%82%B5%E3%83%B3%E3%83%97%E3%83%AB%E3%82%B3%E3%83%BC%E3%83%89ruby)

Prototypeパターンの特徴は、クラスが自身のクローンを返すメソッドを持っていることです。

```csharp
public interface ICloneable
{
  object Clone();
}

public abstract class Prototype : ICloneable
{    
  public Prototype()
  {
  }

  public abstract object Clone();
}

public class PrototypeGirl : Prototype
{
  public string Name { get; set; }
  public int Age { get; set; }
  public string Style { get; set; }

  public PrototypeGirl()
  {
  }

  public override Object Clone()
  {
    // Shallowコピー
    return this.MemberwiseClone();
  }
}
```

[Object.MemberwiseClone() とは？](https://msdn.microsoft.com/ja-jp/library/system.object.memberwiseclone%28v=vs.110%29.aspx)

> シャロー コピーを作成して新しいオブジェクトの作成を新しいオブジェクトに現在のオブジェクトの非静的フィールドをコピーします。

### クライアントコード

```csharp
PrototypeGirl girl = new PrototypeGirl();

girl.Name = "ももこ";
girl.Age = 22;
girl.Style = "ぽちゃぽちゃ";

PrototypeGirl copyGirl = girl.Clone() as PrototypeGirl;

Console.WriteLine("copy girl => Name:{0}, Age:{1}, Style:{2}", copyGirl.Name, copyGirl.Age, copyGirl.Style);
// copy girl => Name:ももこ, Age:22, Style:ぽちゃぽちゃ

girl.Name = "ジュリア";
girl.Age = 32;
girl.Style = "グラマー";

Console.WriteLine("girl => Name:{0}, Age:{1}, Style:{2}", girl.Name, girl.Age, girl.Style);
// girl => Name:ジュリア, Age:32, Style:グラマー

Console.WriteLine("copy girl => Name:{0}, Age:{1}, Style:{2}", copyGirl.Name, copyGirl.Age, copyGirl.Style);
// copy girl => Name:ももこ, Age:22, Style:ぽちゃぽちゃ
```

MemberwiseCloneメソッドが返すオブジェクトはコピー元とは異なるインスタンスらしいので、コピー元（girl）を変更してもコピー先（copyGirl）には影響しないことが上記のコードでわかります。

## サンプルコード(Ruby)
``` ruby
class Human
  attr_accessor :name, :country

  def create_clone
    clone
  end
end

class Main
  # プロトタイプ
  prototype = Human.new
  prototype.name = '太郎'
  prototype.country = '日本'
  # プロトタイプのコピー
  clone_human = prototype.create_clone

  puts clone_human.inspect

  clone_human.name = '花子'

  puts prototype.inspect
  puts clone_human.inspect
end
```

https://paiza.io/projects/j6QuH7K1IQbk44Jh8MQQxA

## メリットについて

* 複雑なオブジェクトと同じオブジェクトが必要になった場合、コピーするだけなので簡単に生成できる
* 様々な種類のオブジェクトをプロトタイプとして用意しておき必要に応じて生成することができる
* クライアントに対してオブジェクトの生成処理を隠蔽することができる

## どのような場合に使用できるか

複雑な値を持つインスタンスを作成したい場合、  
そのインスタンスを使用する度にいちいち実装するのは結構面倒な話しだと思いますが、そんな時にそのインスタンス（プロトタイプ）のコピーを作ることで複雑なインスタンスを簡単にたくさん生成することができる。そのようなケースにPrototypeパターンが適していると思われます。
