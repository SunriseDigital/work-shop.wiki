Mediatorとは日本語で「調停者」「仲介者」といった意味があります。
Mediatorパターンは、複数のオブジェクトからの問い合わせを受け各オブジェクトに指示を出す「仲介者」となるMediatorクラスを利用するパターンです。

### 概要
プログラムでクラスの数が増えるに従って、特に保守やリファクタリングをする時に、クラス間の通信の問題が複雑になり、プログラムの可読性・保守が困難になります。さらに、他のクラスに影響を与える可能性があるため、変更も難しくなる。という問題を解消する事を目的としています。

![](https://lab.tricorn.co.jp/wp-content/uploads/2010/03/21.JPG)

仮に、PersonとGroupというクラスがあり、Person（複数）がGroup（複数）に所属している状態（多対多）を表した図が上記になりますが、見ての通り、非常に複雑です。

しかし、Mediatorパターンを使って、仲介者を立てる事によって、

![](https://lab.tricorn.co.jp/wp-content/uploads/2010/03/3.JPG)

上記の図のように、Personが関係を持つ対象が、Mediatorクラスとの1対1の関係のみになる為、非常にシンプルになり、且つ、上記で出た、他のクラスに影響を与える事も少なく、追加・変更等が容易になるという利点があります。

### サンプルコード
下記は仕事の依頼を行う時は、必ず仲介者となるMediatorを通して仕事を依頼するというサンプルコードです。

``` C#
interface IMediator
{
  void AddColleague(Worker colleague);
  void Consultation(Worker requester, Worker worker);
}

public class Mediator : IMediator
{
  List<string> colleagues = new List<string>();

  public void AddColleague(Worker colleague)
  {
    colleagues.Add(colleague.Name);
  }

  public void Consultation(Worker requester, Worker worker)
  {
    if(colleagues.Contains(worker.Name))
    {
      Console.WriteLine(requester.Name + "から" + worker.Name + "に仕事を依頼しました。");
      colleagues.Remove(worker.Name);
    }
    else
    {
      Console.WriteLine("依頼者は別の仕事中なので、" + requester.Name + "からの仕事依頼は却下されました");
    }
  }
}

interface IColleague
{
  void RequestJob(Worker colleague);
}

public class Worker : IColleague
{
  public string Name { get; private set; }
  public Mediator mediator;

  public Worker(string name)
  {
    Name = name;
  }

  public void SetMediator(Mediator mediator)
  {
    this.mediator = mediator;
  }

  public void RequestJob(Worker worker)
  {
    mediator.Consultation(this, worker);
  }
}

public class MainClass
{
  public static void Main()
  {
    var taro = new Worker("山田太郎");
    var john = new Worker("John Smith");
    var hanako = new Worker("田中花子");

    var mediator = new Mediator();
    mediator.AddColleague(taro);
    mediator.AddColleague(john);

    taro.SetMediator(mediator);
    taro.RequestJob(john);

    john.SetMediator(mediator);
    john.RequestJob(taro);

    hanako.SetMediator(mediator);
    hanako.RequestJob(taro);
  }
}
```

### サンプルコード（Ruby on Rails）
```Ruby
class Mediator
  @colleagues = []
  def add_colleague(colleague)
    @colleagues.push(colleague.name);
  end

  def consultation(requester, worker)
    if @colleagues.include?(worker.name)
      puts "#{requester.name}から#{worker.name}に仕事を依頼しました。" 
      @colleagues.delete(worker.name)
    else
      puts "依頼者は別の仕事中なので#{requester.name}からの仕事依頼は却下されました" 
    end
  end
end

class Worker
  def initialize(name)
    @name = name;
  end

  def set_mediator(mediator)
    @mediator = mediator;
  end

  def request_job(worker)
    @mediator.consultation(self, worker)
  end
end

class Main
  def works
    taro = Worker.new("山田太郎")
    john = Worker.new("John Smith")
    hanako = Worker.new("田中花子")

    mediator = Mediator.new;
    mediator.add_colleague(taro);
    mediator.add_colleague(john);

    taro.set_mediator(mediator);
    taro.request_job(john);

    john.set_mediator(mediator);
    john.request_job(taro);

    hanako.set_mediator(mediator);
    hanako.request_job(taro);
  end
end
```

こちらの実行結果は以下のようになります。
``` 
山田太郎からJohn Smithに仕事を依頼しました。
John Smithから山田太郎に仕事を依頼しました。
依頼者は別の仕事中なので、田中花子からの仕事依頼は却下されました
```

オブジェクト同士のやりとりを行う際は全てMediatorクラスを介して行っています。

### Mediatorパターンのメリット
概要で軽く記述したように、Mediatorパターンのメリットはオブジェクト同士の通信をしないことで、依存関係が軽くなる事です。

このパターンがよく使われる例として、UIで各部品の制約がたくさんあり（例えばログインフォームで、ユーザー名が入力されていないとパスワード入力欄が使えない等の制約）、条件分岐が多い場合に各部品側はMediator側を通してどのような状態であるべきか指示をもらい描画を行うという例があります。

Mediatorパターンを使わない場合、例えばユーザー名とパスワード用のテキストエリアが2つだけの場合はまだいいかもしれませんが、ラジオボタンや、全ての選択が終わっていないと押せないボタンなどをつける場合に条件分岐が多くなり処理が複雑になっていきます。
Mediatorパターンを利用すれば、複雑な処理は全てMediator側に書いておけばいいので保守性の向上につながります。

### MediatorとObserver
今回のMediatorパターンですが、Observerパターンと似ているという記事がいくつかありました。
https://github.com/SunriseDigital/work-shop/wiki/Observer%E3%83%91%E3%82%BF%E3%83%BC%E3%83%B3#%E3%82%AF%E3%83%A9%E3%82%A4%E3%82%A2%E3%83%B3%E3%83%88%E5%81%B4%E3%82%B3%E3%83%BC%E3%83%89
うちのWikiに記述されている上記を見てみると、MediatorのClientコードと、とても良く似ています。

MediatorとObserverの、何が共通で何が違うのか、協議してみると面白いかもしれません。


