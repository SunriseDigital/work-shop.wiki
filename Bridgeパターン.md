## Bridgeパターン

### 概要
Bridgeパターンとは、「Bridge」すなわち「橋」の役割をするパターンです。  
Bridgeパターンを利用することで、機能と実装を分離して、それぞれを独立に拡張することが出来る。

### サンプルコード

例えば、
下記のような図形を描画するクラスを作成しました。
その後、立体の図形を描画する機能が必要になった為、ThreeDimensionalDiagramクラスを作ったとします。

#### 図形描画クラス
```C#
  public abstract class Diagram
  {
    public abstract void Drawing();
  }

  public class Circle : Diagram
  {
    public void Drawing(){ /** 描画 **/ }
  }

  public class Triangle : Diagram
  {
    public void Drawing(){ /** 描画 **/ }
  }
```

#### 立体図形描画用クラス
```C#
  public abstract class ThreeDimensionalDiagram : Diagram
  {

  }

  public class Circle : ThreeDimensionalDiagram
  {
    public void Drawing() { /** 描画 **/ }
  }

  public class Triangle : ThreeDimensionalDiagram
  {
    public void Drawing() { /** 描画 **/ }
  }
```

見てすぐに分かると思いますが、
同じ描画する動作を、2箇所に書く事になりました。
このように、同じ動作のコードが、2箇所に記述している事自体良くないし、仮に「四角形」を追加する場合、更にクラスが増える事になります。
次第に無駄なコードが増えていってしまう事になってしまいそうです。

このような状態を回避する為に、
機能を分割して実装しておく事で
後々の機能追加の際に、必要最低限の実装で、新機能を実装出来るようにする。
というのが、Bridgeパターンを使った、下記のコードです。

```C#
  //橋渡しされる、機能を実装したクラス。
  public class Drawer
  {
    public abstract void Drawing();
  }

  // 二次元描画をするクラス
  public abstract class Diagram
  {
    private Drawer drawer;

    public Diagram(Drawer drawer)
    {
      this.drawer = drawer;
    }

    public void Drawing()
    {
      drawer.Drawing();
    }
  }

  // Drawerを継承するように変更されている。
  public class Circle : Drawer
  {
    public void Drawing() { /** 描画 **/ }
  }

  // Drawerを継承するように変更されている。
  public class Triangle : Drawer
  {
    public void Drawing() { /** 描画 **/ }
  }
```

```C#
  // 3次元描画をするクラス
  public class ThreeDimensionalDiagram : Diagram
  {
    //drawerを橋渡しして、別の処理を適用させる。
    public ThreeDimensionalDiagram(Drawer drawer)
      : base(drawer)
    {

    }

    public void ThreeDimensionalDrawing()
    {
      Drawing();
    }
  }
```

Drawerクラスを橋渡しする事で、
2次元描画と3次元描画で、同じ動作処理を個別にコーディングする必要がなくなり、
コード自体の無駄が減り、拡張が比較的楽に出来るようになります。

## サンプルコード（Ruby編）

まずは、Bridgeパターンを使用しない場合のコードを紹介します

```ruby
# 抽象クラス
class Charactor
  def battle
    raise '戦いを実装しなさい！'
  end
end

class Fighter < Charactor
  def battle
    puts '剣でこうげき'
  end
end

class Wizard < Charactor
  def battle
    puts 'メラを唱える'
  end
end
```

`Charactor` という抽象クラスを継承して、ファイターと魔法使いのサブクラスを作成します。 `battle` は抽象メソッドなのでサブクラスで実装を行っています。

```ruby
### 呼び出し側 ###
figher = Fighter.new
figher.battle
# 剣でこうげき

wizard = Wizard.new
wizard.battle
# メラを唱える
```

さらに「攻撃」以外に「回復」もできる新たなキャラクターを作成したくなったので、 `Charactor` クラスを拡張した `NewCharactor` クラスを作成してやります。

```ruby
class NewCharactor < Charactor
  def heal
    raise '回復を実装しなさい！'
  end
end
```

この `NewCharactor` クラスに `battle` の実装はできませんので、  `NewCharactor` クラスを拡張する `NewFighter`, `NewWizard` クラスを作成してやることにします。

```ruby
class NewFighter < NewCharactor
  def battle
    puts '剣でこうげき'
  end

  def heal
    puts 'やくそうで回復'
  end
end

class NewWizard < NewCharactor
  def battle
    puts 'メラを唱える'
  end

  def heal
    puts 'ホイミを唱える'
  end
end
```

呼び出し側はこんな感じになりました。

```ruby
fighter = NewFighter.new
fighter.battle
fighter.heal
# 剣でこうげき
# やくそうで回復

wizard = NewWizard.new
wizard.battle
wizard.heal
# メラを唱える
# ホイミを唱える
```

そして、今度は「逃げる」というアクションをもった新しいキャラクターを作成したくなったので `NewCharactor` を拡張する新たなクラスを作成してやることにします。

というように、これではキャラクターが進化していく度に新しいクラスをどんどん増やしていかなければならなくなり、いただけないのは明白です。

そのような場合に __Bridgeパターン__ が有効になります。

> Bridgeパターンを利用することで、機能と実装を分離して、それぞれを独立に拡張することが出来る。

ここからは、Bridgeパターンを利用して「機能のクラス」と「実装のクラス」をそれぞれ別々に管理して複数のクラスで継承が混在しないようにしてみたいと思います。

```ruby
### 機能クラス ###
class Charactor
  # インスタンス変数を初期化
  def initialize(implementor)
    # implementorオブジェクト（実装者）を委譲しています
    # この委譲が「機能」と「実装」を結ぶ架け橋となるため
    # Bridgeパターンと呼ばれます
    @implementor = implementor
  end
end

# 機能クラスでは使用する機能（インターフェイス）を管理します
class Fighter < Charactor
  def battle
    @implementor.battle
  end
end

class Wizard < Charactor
  def battle
    @implementor.battle
  end
end

# `NewFighter`は`heal`も使えます
class NewFighter < Charactor
  def battle
    @implementor.battle
  end

  def heal
    @implementor.heal
  end
end

# `NewWizard`は省略します
```

続いて、実装クラスです。

```ruby
### 実装クラス ###
class CharactorImplementor
  def battle
    raise '#battle を実装しなさい！'
  end

  def heal
    raise '#heal を実装しなさい！'
  end

  # 新しい機能が追加されたら、実装クラスにも同じくメソッドを追加します
  def ***
    raise '#*** を実装しなさい！'
  end
end

class FighterImplementor < CharactorImplementor
  def battle
    puts '剣でこうげき'
  end

  def heal
    puts 'やくそうで回復'
  end
end

class WizardImplementor < CharactorImplementor
  def battle
    puts 'メラを唱える'
  end

  def heal
    puts 'ホイミを唱える'
  end
end
```

呼び出し側のコードです。  
機能クラスを`new`する際に実行クラスのオブジェクトを渡してやります。

```ruby
fighter = Fighter.new(FighterImplementor.new)
fighter.battle
# 剣でこうげき

wizard = Wizard.new(WizardImplementor.new)
wizard.battle
wizard.heal #healは使えません
# メラを唱える
# undefined method `heal' for #<Wizard:0x00000000020a7088> (NoMethodError)

newfighter = NewFighter.new(FighterImplementor.new)
newfighter.battle
newfighter.heal
# 剣でこうげき
# やくそうで回復
```

このようにBridgeパターンを利用することで __機能の拡張__ と __実装の拡張__ を分けて考えることができるようになりました。これがこのパターンの特徴です。

## どのような時に使うのか
Bridgeパターンを使う必要があると考えるきっかけとしては
```
「複数の種類の継承が混在し始めたら」
```
という考え方が参考になるかもしれません。

例えば、上記サンプルだと
* 図形の種類（円・三角等）
* 図形の描画（平面描画・立体描画）

この2つの継承が存在している為、それを1つのクラス関係で処理しようとすると、最初のコードのような状態になってしまうので、
「描画」を``Drawer``クラスに移譲する事で、複数の継承を回避するようにしています。

この辺りが、Bridgeパターンの肝になる部分なのかなと思いました。

それにしても[Wiki](https://ja.wikipedia.org/wiki/Bridge_%E3%83%91%E3%82%BF%E3%83%BC%E3%83%B3)が分かりやすいって話出ましたが、まさしくその通りですね・・・。
