### Mediatorパターン
Mediatorとは日本語で「調停者」「仲介者」といった意味があります。
Mediatorパターンは、複数のオブジェクトからの問い合わせを受け各オブジェクトに指示を出す「仲介者」となるMediatorクラスを利用するパターンです。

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

こちらの実行結果は以下のようになります。
``` 
山田太郎からJohn Smithに仕事を依頼しました。
John Smithから山田太郎に仕事を依頼しました。
依頼者は別の仕事中なので、田中花子からの仕事依頼は却下されました
```

オブジェクト同士のやりとりを行う際は全てMediatorクラスを介して行っています。

### Mediatorパターンのメリット
Mediatorパターンのメリットはオブジェクト同士の通信をしないことで、依存関係が削減されます。

このパターンがよく使われる例として、UIで各部品の制約がたくさんあり（例えばログインフォームで、ユーザー名が入力されていないとパスワード入力欄が使えない等の制約）、条件分岐が多い場合に各部品側はMediator側を通してどのような状態であるべきか指示をもらい描画を行うという例があります。

Mediatorパターンを使わない場合、例えばユーザー名とパスワード用のテキストエリアが2つだけの場合はまだいいかもしれませんがラジオボタンや、全ての選択が終わっていないと押せないボタンなどをつける場合に条件分岐が多くなり処理が複雑になっていきます。
Mediatorパターンを利用すれば、複雑な処理は全てMediator側に書いておけばいいので保守性の向上につながります。
