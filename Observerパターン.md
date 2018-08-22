「observer」という単語ですが、「observe」が「観察する・監視する」という意味なので「観察者」「監視者」という意味になります。

## Observerパターンとは？

https://ja.wikipedia.org/wiki/Observer_パターン

> Observer パターン（オブザーバ・パターン）とは、プログラム内のオブジェクトの状態を観察（英: observe）するようなプログラムで使われるデザインパターンの一種。

Observerパターンとは、オブジェクトの振る舞いに注目したパターンであると説明されています。  

### ポイントは、「観察」と「通知」です。  

観察の対象となるオブジェクトに変化があったとき、観察者である `observer` に対して通知を行います。  

因みにパターン名が`Observer`とされていますが、「観察者」に対して「通知」を行うまでをパターンとしています。

## サンプルコード

Observerパターンの実装例を紹介します。

* __Subject__ ：観察対象となるオブジェクト
* __Observer__ ：観察者

下記の４つのクラスを用意しました。  
（Observerパターンの紹介でよく使われるクラスです）  

* Subject（抽象クラス）
  * 観察対象のクラスです
  * 内部にObserver型のオブジェクトを持ちます
* ConcreteSubject（具象クラス）
  * Subjectクラスの実装クラスです
  * Observerに通知を行う処理を実装します
* Observer（抽象クラス）
  * 観察を行うクラスです
  * 通知を受けとるためのAPIを定義します
* ConcreteObserver（具象クラス）
  * Observerクラスの実装クラスです
  * 通知を受けとった際の処理を実装します

### 観察対象のクラス（Subject, ConcreteSubject）

観察者である`Observer`のリストをメンバ変数に持ちます。  
`Add`メソッドでは、引数で渡された`Observer`オブジェクトをリストに追加します。  
`Notify`メソッドは、サブクラスで実装された`NotifyObservers`メソッドが呼ばれ、登録されている全ての観察者への通知を行うようになっています。

```csharp
/// <summary>
/// 観察対象の抽象クラス
/// </summary>
public abstract class Subject
{
  // Observerリスト
  protected List<Observer> observers = new List<Observer>();

  // 今回は単純に状態変化を確認してみます
  private string state = "private";

  public string State
  {
    get
    {
      return state;
    }

    set
    {
      state = value;
    }
  }

  // 通知先の観察者を登録します
  public virtual void Add(Observer observer)
  {
    observers.Add(observer);
  }

  // 全ての観察者へ通知を行います
  public void Notify()
  {
    NotifyObservers();
  }

  protected abstract void NotifyObservers();
}

/// <summary>
/// 観察対象の実装クラス
/// </summary>
public class ConcreteSubject : Subject
{
  // 全ての観察者へ通知を行う
  protected override void NotifyObservers()
  {
    observers.ForEach(observer => observer.Notify(this));
  }
}
```

### 観察者のクラス（Observer, ConcreteObserver）

`Subject`からの通知を処理する`notify`メソッドのみ実装しています。

```csharp
/// <summary>
/// 観察者の抽象クラス
/// </summary>
public abstract class Observer
{
  public abstract void Notify(Subject subject);
}

/// <summary>
/// 観察者の実装クラス
/// </summary>
public class ConcreteObserver : Observer
{
  // 通知されたsubjectを受けとり処理を行います
  public override void Notify(Subject subject)
  {
    // オブジェクトの状態を確認してみます
    Console.WriteLine(subject.State);
  }
}
```

### クライアント側コード

`subject`を作成し、観察者である`observer`を登録しています。  
更に`subject`の`State`に変更行います。  
そして、登録した`observer`に対して`Notify()`で通知を行うようにしています。

```csharp
#region 観察者へ通知を行う
{
  Observer observer1 = new ConcreteObserver();
  Observer observer2 = new ConcreteObserver();

  Subject subject = new ConcreteSubject();
  subject.Add(observer1);
  subject.Add(observer2);

  subject.State = "public";

  subject.Notify();

  // 出力結果
  // public
  // public
}
#endregion
```
## サンプルコード（Ruby）
https://paiza.io/projects/M-k8c-lnxCUtrSeZsk8JFA

便利なので、こちらでやってみました。

## Observerパターンのメリットについて

`Subject`と`Observer`は連携はしているものの、依存の度合いがほとんど少ない（疎結合 / 通知部分くらい）ため、それぞれの実装クラス（ConcreteSubject, ConcreteObserver）において拡張・修正などの変更がしやすくなります（オープン・クローズドの原則を意識すると良さそうです => 拡張に対して開き、修正に対して閉じる）  

例えば、新しくConcreteObserverクラスを作成して`Subject`に登録を行ったとしても、SubjectクラスやConcreteSubjectクラスを修正する必要はありません。

## 最後に

Subject側が変更を通知して、Observer側ではその通知を受けとり処理を行う。  
一方通行に流れる様がイメージできるので、Reactで使われているFlux（設計思想）なんかもこのようなパターンを意識して考えらたのではと思いました。（常に監視を行う必要がなく、変更があった時だけ通知を行うのでスマートでシンプルです）
