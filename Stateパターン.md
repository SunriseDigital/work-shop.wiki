## State パターンとは
state とは、**"状態"** を表す英単語です。  
"状態" をクラスとして表現し、"状態" ごとに振る舞いを切り替えられるようにするパターンです。

## サンプル
[rubyで書いたver](https://github.com/SunriseDigital/work-shop/wiki/State%E3%83%91%E3%82%BF%E3%83%BC%E3%83%B3#ruby%E3%81%A7%E3%82%B5%E3%83%B3%E3%83%97%E3%83%AB%E3%82%B3%E3%83%BC%E3%83%89)

朝、昼、晩という時間帯に応じて食事と飲み物を返してくれるというコードです。
Dictionaryでいいのでは？というツッコミはここではスルーします。

### Stateパターンを使わないやり方
```C#
private string timeZone = "afternoon";

public string GetMeal()
{
  if(timeZone == "morning")
  {
    return "カロリーメイト";
  } 
  else if(timeZone == "afternoon")
  {
    return "菓子パン";
  }
  else if(timeZone == "evening")
  {
    return "ラーメン";
  }
}
 
public string GetDrink()
{
  if(timeZone == "morning")
  {
    return "コーヒー";
  } 
  else if(timeZone == "afternoon")
  {
    return "麦茶";
  }
  else if(timeZone == "evening")
  {
    return "焼酎";
  }
}

public string GetNextTime()
{
  if(timeZone == "morning")
  {
    return "afternoon";
  } 
  else if(timeZone == "afternoon")
  {
    return "evening";
  }
  else if(timeZone == "evening")
  {
    return "morning";
  }
}
```


### Stateパターンを使ったやり方
ベースクラス
```C#
abstract class Base
{
  public virtual string GetMeal();
  public virtual string GetDrink();
  public virtual Base GetNextTime();
}
```

状態別クラス
```C#
class Morning : Base
{
  public override string GetMeal()
  {
    return "カロリーメイト";
  }

  public override string GetDrink()
  {
    return "水";
  }

  public override Base GetNexTime()
  {
    return new Afternoon();
  }
}

class Afternoon : Base
{
  public override string GetMeal()
  {
    return "菓子パン";
  }

  public override string GetDrink()
  {
    return "麦茶";
  }

  public override Base GetNexTime()
  {
    return new Evening();
  }
}

class Evening : Base
{
  public override string GetMeal()
  {
    return "ラーメン";
  }

  public override string GetDrink()
  {
    return "焼酎";
  }

  public override Base GetNexTime()
  {
    return new Morning();
  }
}
```

使用クラス
```C#
private timeZone = new Morning();
 
public string GetMeal()
{
  return timeZone.GetMeal();
}

public string GetDrink()
{
  return timeZone.GetDrink();
}
 
public void NextTime() {
  timeZone = timeZone.GetNextTime();
}
```

## rubyでサンプルコード
社員の給料や勤務時間を返してくれるEmployeeというクラスがあったとします。
``` ruby
class Employee
  def initialize(employment)
    @employment = employment
  end

  def salary
    if @employment == "part-time" #アルバイト
      return "時給950円"
    elsif @employment == "staff" #一般社員
      return "月給20万円"
    elsif @employment == "trial" #試用期間
      return "月給15万円"
    end
  end

  def worktime
    if @employment == "part-time"
      return "4時間"
    elsif @employment == "staff"
      return "8時間"
    elsif @employment == "trial"
      return "7時間半"
    end
  end
end
```
  
上記のクラスにボーナスを取得できるようにしたいという要件が出てきた場合、どうしたらよいでしょうか。  
このままであれば同じようにこんな感じのメソッドを増やすことになりそうです。
``` ruby
def bonus
  if @employment == "part-time"
    return "2万円"
  elsif @employment == "staff"
  ....
end
```

またインターン学生を受け入れることになったので対応しないといけなくなった場合はどうでしょうか。  
各メソッドに下記のようなif文を追加していくことになりそうです。
``` ruby
  elsif @employment == "intern"
    ...
  end
```

このように一つ要件が増えるたびにif文を見直す必要があり、変更するのが大変そうでメンテナンスがしにくいコードになっています。
こんな時に使えるのがStateパターンです。  
先ほどの例をStateパターンを使って、それぞれの状態ごとに振る舞いを切り替えられるようにします。

``` ruby
#親クラス
class BaseState
  def salary
    raise NotImplementedError, "You must implement #{self.class}##{__method__}"
  end

  def worktime
    raise NotImplementedError, "You must implement #{self.class}##{__method__}"
  end
end

#子クラス
class PartTime < BaseState
  def salary
    return "時給950円"
  end

  def worktime
    return "4時間"
  end
end

class Staff < BaseState
  def salary
    return "月給20万円"
  end

  def worktime
    return "8時間"
  end
end

class Trial < BaseState
  def salary
    return "月給15万円"
  end

  def worktime
    return "7時間半"
  end
end

class Employee
  def initialize(employee_state)
    @employee_state = employee_state
  end

  def salary
    @employee_state.salary
  end

  def worktime
    @employee_state.worktime
  end

  def change_state(next_state)
    @employee_state = next_state
  end
end
```
  
Stateパターンを使えば、先ほどのボーナスを取得できるようにしたいという要件を満たす場合は各クラスにbonusメソッドを足す、インターンという新たな状態に対応する場合はインターン用のクラスを用意すればよいということになります。  
状態をクラスとして管理することで、最初の例の1つのクラスにまとめてあるものの条件分岐を見直す時よりも、メンテナンスしやすくなるのではないでしょうか。　　
  
実行結果
``` ruby
tanaka = Employee.new(PartTime.new)
tanaka.salary //時給950円
tanaka.change_state Trial.new
tanaka.salary //月給15万円
```

## メリット
- 複雑な条件分岐を減らせる
- 新しい状態、振る舞いの追加が容易(オープン・クローズドの原則も守られている)

上記の例では、例えば今後さらに別の状態を追加したい場合に  
新しいサブクラスの追加と、状態を管理するクラスの一部修正のみで済みます。既存の
使用クラスには手を入れる必要がありません。

Stateパターンを使わないコード側を修正する場合、すべてのif文を見直して  
新たな状態の記述を追加していくことが必須になります。

## 雑感
自分の書いているコードにやたら else if 文が多く出てきたり、分岐続きで自分でも処理が  
把握しきれなくなってきたときなど、if文で判定している状態などをクラスに分離ことで  
良い方向に解決できるケースがありそうです。

## おまけ：StateパターンとStrategyパターン
Stateパターンと非常によく似たStrategyパターンというデザインパターンがあります。  
分岐をクラスに分離するという点が似ている点ですが、クラスに分離するものが名前のとおり  
"状態" なのか "戦略" なのかという分離対象の違いによって異なっているようです。