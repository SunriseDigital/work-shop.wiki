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

節約時には食事はおにぎりで、飲み物はお茶を買うお金も惜しいのでお水だけで済ませるというメソッドを作成することができました。  
あとは SavingMoney クラスのインスタンスを生成して RunDietMeal メソッドを呼ぶだけで簡単にお金のかからない質素な食事を実現してくれます。たまにはコーヒーくらい飲みたいです。  

## サンプル2

車を動かすための流れをクラスにしてみました。

```Ruby
class CarSystem
  def initialize
    @accelerator = Accelerator.new
    @engine = Engine.new
    @shaft = Shaft.new
    @tire = Tire.new
  end
  
  def engine_on
    @engine.start
  end
  
  def accelerator_push
    @accelerator.push do
      if @engine.started?
        @engine.running
        @shaft.move
        @tire.rotation
      end
    end
  end

  def engine_off
    @engine.stop
  end
end

class Engine
  def initialize
    @started = false
  end

  def start
    @started = true
    # エンジン開始動作
  end
  
  def stop
    @started = false
    # エンジン停止動作
  end

  def running
    suction.compression.combustion.exhaust
  end
  
  def started?
    @started
  end
  
  private
    def suction
      # 吸気行程
    end
    
    def compression
      # 圧縮行程
    end
    
    def combustion
      # 燃焼行程
    end
    
    def exhaust
      # 排気行程
    end
end

class Accelerator
  def push
    # アクセルを踏んだ時の動作
  end
end

# アクセル
class Accelerator
  def push
    # アクセルを踏んだ時の動作
  end
end

# シャフト
class Shaft
  def move
    # 車のシャフトが回る。
  end
end

# タイヤ
class Tire
  def rotation
    # タイヤが回転する。
  end
end
```

車の動作も、運転する人が、車の中の動作を知る・考える必要はなく、
1. エンジンをスタート
2. アクセルを踏む

これだけの動作を呼び出せば、車は前に進みます。
車を下りる時も、中の様子等気にする必要はなく「エンジンを切る」だけです。

## メリット
シンプルすぎる例ではありますが、ここでのポイントはSavingMoneyクラス・Carクラスの使用者は、特に内部の事を気にする必要無く、ただ単に実行する為に用意されたメソッドをを呼ぶだけで済む、ということです。  
つまり、クラスを使う人が楽になるということがFacadeパターンの大きなメリットです。  

上記のサンプルは食事だけの例でしたが、例えばここに食事の前には必ず手を洗う、食事のあとは必ず歯を磨く、ということを守らせたい場合はその動作を組み込んだ``RunXXXXXX``メソッドを作るだけで実現することができます。順番を強制することができるのもこのデザインパターンのメリットです。
  
## まとめ
Facadeパターンとは、動作の呼び出しや、順序を一貫して処理する事が出来る、簡単な呼び出し口を持っているオブジェクトを提供する事で、使用者が内部構造等を把握する必要なく、難しい事を考えなくても済むようにする為のデザインパターンのようです。
