## Facade とは
facade(façade) とは「建物の正面」という意味です。  
フランス語が由来の英語のようです。  
読み方は　"ファサード" です。**ファケードではありません。**

## Facadeパターンとは
では、その Facade の名を冠したパターンとはどのようなものかと言いますと、  
既存の複数のクラスを使うための｢窓口｣となるクラスを作って、呼び出し元からは  
｢窓口｣への要求を行うだけで簡単に扱えるようにしようというパターンです。  
ここでいう｢窓口｣が Facade です。

## サンプル
まずは前述した **複数のクラス** のサンプルです。  
Stateパターンの際に使った朝、昼、晩用の食事を例にしたクラスを  
せっかくなので再利用してみます。
```C#
class Morning
{
  public string GetMeal()
  {
    return "おにぎり";
  }

  public string GetDrink()
  {
    return "お茶";
  }
}

class Afternoon
{
  public string GetMeal()
  {
    return "カレー";
  }

  public string GetDrink()
  {
    return "水";
  }
}

class Evening
{
  public string GetMeal()
  {
    return "ラーメン";
  }

  public string GetDrink()
  {
    return "焼酎";
  }

  public string GetOtsumami()
  {
    return "さきいか";
  }
}
```

ここからが窓口となるクラスです。
```C#
class SavingMoney
{
  private Morning morning;
  private Afternoon afternoon;
  private Evening evening;

  public SavingMoney()
  {
    morning = new Morning();
    afternoon = new Afternoon();
    evening = new Evening();
  }

  public void RunDietMeal()
  {
    morning.GetMeal();
    afternoon.GetDrink();
  }
}
```

節約時には食事はおにぎりで、飲み物はお茶を買うお金も惜しいのでお水だけで済ませる  
というメソッドを作成することができました。  
あとは SavingMoney クラスのインスタンスを生成して RunDietMeal メソッドを呼ぶだけで  
簡単にお金のかからない質素な食事を実現してくれます。たまにはコーヒーくらい飲みたいです。  

## メリット
シンプルすぎる例ではありますが、ここでのポイントは SavingMoney クラスの使用者は  
特に節約メニューを考えることなく、ただ単に RunDietMenu を呼ぶだけで済む、ということです。  
つまり、クラスを使う人が楽になる ということが Facade パターンの大きなメリットです。  
  
上記のサンプルは食事だけの例でしたが、例えばここに食事の前には必ず手を洗う、食事のあとは  
必ず歯を磨く、ということを守らせたい場合はその動作を組み込んだ RunXXXXXX メソッドを作るだけで  
システムだけで実現することができます。順番を強制することができるのもこのデザインパターンの  
メリットです。  
  
## まとめ
クラスを使う人に楽をさせよう、というのが Facade パターンであると言えると考えます。  
特にいろんなクラスを呼び出して、様々なことを行う、行いたいという場面で効果を発揮すると思います。  

