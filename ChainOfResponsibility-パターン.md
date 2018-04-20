### ChainOfResponsibility パターン
chainは「鎖」、Responsibilityは「責任」という意味。<br>
ChainOfResponsibilityは「責任の鎖」という意味になり、複数のオブジェクトを鎖のようにつなぎ目的の処理を決めるパターン。

### サンプルコード
``` C#
public abstract class Employee
{
  protected Employee employee;
  
  public string Name { get; set; }
  
  public Employee(string name)
  {
    Name = name;
  }
  
  public Employee SetNext(Employee next)
  {
    employee = next;
    return employee;
  }
  
  public void Result(Item item)
  {
    if(Decide(item))
    {
      Permit(item);
    }
    else if(employee != null)
    {
      employee.Result(item);
    }
    else
    {
      Rejected(item);
    }
  }
  
  protected abstract bool Decide(Item item);
  
  private void Permit(Item item)
  {
    Console.WriteLine(string.Format("{0}が{1}円の{2}の購入を許可をしました", Name, item.Price, item.Name));
  }
  
  private void Rejected(Item item)
  {
    Console.WriteLine(string.Format("{0}円の{1}は購入の許可が降りませんでした", item.Price, item.Name));
  }
}

public class Staff : Employee
{
  public Staff(string name) : base(name)
  {
　  
  }
    
  protected override bool Decide(Item item)
  {
    if(item.Price <= 500)
    {
      return true;
    }
    
    return false;
  }
}

public class Director : Employee
{
  public Director(string name) : base(name)
  {
    
  }
  
  protected override bool Decide(Item item)
  {
    if(item.Price <= 50000)
    {
      return true;
    }
    
    return false;
  }
}

public class President : Employee
{
  public President(string name) : base(name)
  {
    
  }
  
  protected override bool Decide(Item item)
  {
    if(item.Price <= 100000 || item.Name == "マッサージチェア")
    {
      return true;
    }
    
    return false;
  }
}
```

``` C#
public class Item
{
  public string Name { get; private set; }
  
  public int Price{ get; private set; }
  
  public Item(string name, int price)
  {
    Name = name;  
    Price = price;
  }
}
```

クライアントコード
``` C#
public class Applｙ
{
  //購入したいItem
  private static Dictionary<string, int> items = new Dictionary<string, int>()
  {
    { "お菓子", 350 },
    { "カメラ", 25000 },
    { "車", 2000000 },
    { "マッサージチェア", 250000 }
  };
  
  public static void Main()
  {
    Employee john = new Staff("John");
    Employee amy = new Director("Amy");
    Employee david = new President("David");

    john.SetNext(amy).SetNext(david);
    
    foreach(KeyValuePair<string,int> nvc in items)
    {
      john.Result(new Item(nvc.Key, nvc.Value)); 
    }
  }
}
```

実行結果は下記の通りです。
```
Johnが350円のお菓子の購入を許可をしました
Amyが25000円のカメラの購入を許可をしました
2000000円の車は購入の許可が降りませんでした
Davidが250000円のマッサージチェアの購入を許可をしました
```

### Chain Of Responsibilityパターンのメリット
各クラスは自分の責任で判断できるものを処理し、処理できないものに関しては次の責任者に判断を任せるという役割が明確になる。<br>
要求を処理するオブジェクトを自動で割り当てることができるので、クライアントコード側は特に各オブジェクトの責任を意識することなく、処理したい要求を投げるだけで良い。

もし、Chain Of Responsibilityパターンを使わずに上記実行結果のように **どのアイテムの購入が許可されたのか、それぞれ誰が許可を出したのか** を出力しようとするなら、

- 担当者の分岐
- 担当者毎による判定
- 各item分のループ

を1箇所でまとめて書くことになる。そうなるととif文やループのネストが深くなりることが想像に難くない。<br>
複雑な条件分岐を責任者を分けることによってわかりやすくする手法とも言えると考えました。

### 注意点
連鎖が深くなると、どのオブジェクトがどの処理を行なっているのかわかりにくくなり返って可読性や保守性が落ちることもある。