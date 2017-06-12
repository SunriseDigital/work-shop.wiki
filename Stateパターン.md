## State パターンとは
state とは、**"状態"** を表す英単語です。  
"状態" をクラスとして表現し、"状態" ごとに振る舞いを切り替えられるようにするパターンです。

## サンプル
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

## メリット
- 複雑な条件分岐を減らせる
- 新しい状態、振る舞いの追加が容易(オープン・クローズドの原則も守られている)

上記の例では、例えば今後さらに "midnight" という状態を追加したい場合に  
新しいサブクラスの追加と、Evening クラスの一部修正のみで済みます。既存の
使用クラスには手を入れる必要がありません。

Stateパターンを使わないコード側を修正する場合、すべてのif文を見直して  
"midnight" の記述を追加していくことが必須になります。

## 雑感
自分の書いているコードにやたら else if 文が多く出てきたり、分岐続きで自分でも処理が  
把握しきれなくなってきたときなど、if文で判定している状態などをクラスに分離ことで  
良い方向に解決できるケースがありそうです。

## おまけ：StateパターンとStrategyパターン
Stateパターンと非常によく似たStrategyパターンというデザインパターンがあります。  
分岐をクラスに分離するという点が似ている点ですが、クラスに分離するものが名前のとおり  
"状態" なのか "戦略" なのかという分離対象の違いによって異なっているようです。