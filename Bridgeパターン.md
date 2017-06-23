## Bridgeパターン

### 概要
Bridgeパターンとは、「Bridge」すなわち「橋」の役割をするパターンで。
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
