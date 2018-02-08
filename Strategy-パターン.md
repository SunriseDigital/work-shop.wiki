## Strategyの意味

Strategy とは英語で「戦略」を意味する言葉です。

## Strategy パターンとは 

GoF本では、Strategyパターンの目的は次のように定義されています。

```
アルゴリズムの集合を定義し、各アルゴリズムをカプセル化して、それらを交換可能にする。
Strategyパターンを利用することで、アルゴリズムを、それを利用するクライアントからは
独立に変更することができるようになる。
```

上記の「各アルゴリズム」は「作戦・戦略」、「カプセル化」は「1つのクラスにまとめる」と置き換えることも可能です。  



## 例

### ■ Strategyパターンを使用していない実装

```C#
  /////////DBへの接続クラス/////////
  class Db
  { 
    enum ConnectType
    {
      Mysql, 
      SqlServer, 
      MongoDb,
    }

    public void Connect(ConnectType type)
    {
      if(type == ConnectType.Mysql){
        //Mysqlに接続
      }
      
      if(type == ConnectType.SqlServer){
        //SqlServerに接続
      }

      if(type == ConnectType.MongoDb)｛
        //MongoDbに接続
      }
    }
  }

  /////////クライアント側コード/////////
  class MainApp
  {
    static void Main()
    {
      //Mysqlに接続
      Db db = new Db();
      db.Connect(db.ConnectType.Mysql);
    }
  }
```


Strategyパターンを使用して実装

```csharp
  /////////インターフェース/////////
  interface Base
  {
    void Connect();
  }

  /////////Base実装クラス/////////
  class Mysql : Base
  {
    public void Connect(){
      //Mysqlへの接続処理
    }
  }

  class SqlServer : Base
  {
    public void Connect(){
      //SqlServerへの接続処理
    }
  }

  class MongoDb : Base
  {
    public void Connect(){
      //MongoDbへの接続処理
    }
  }

  /////////クライアント側コード/////////
  class MainApp
  {
    static void Main()
    {
      //Mysqlへ接続
      Base Db = new Mysql();
      Db.Connect();
    }
  }
```

## メリット

* 可読性の向上  
→if文がなくなるので、コードがシンプルになる。
* 保守性の向上  
→新たな処理を追加する場合(上記の例だと新たなDBへの接続処理)に、既存の処理に手を加えなくて済むため
* 動的に処理を切り替えやすくなる。  
→複雑な処理がクラスにまとまっている上、インターフェースが統一されているので、簡単に処理を切り替えることが可能。クライアントコード側が使用するDBに振り回されない=依存関係逆転の原則にも沿っていると言える。

## 本筋から少し外れますが
下記のようにStrategyパターンを使用せず、メソッドに切り分けることでもコードの見通しがよくなり保守性は上がりますが下記のようなデメリットがあります。

* 各DBに関する処理のメソッドが増えるとクラスが肥大化、肥大化が進むごとに保守性が下がってしまう。  
    (肥大化が進むということは、クラスの変更が多いということであり、変更の多いファイル(クラス)ほどバグが多いという統計が確か出ていたと思います。)
* クラスが肥大化することで「単一責任の原則」から外れていってしまう。  
    (単一責任をどこまで限定するかで変わります。例えば「各DBへの操作」という大雑把な意識で責任を区切るなら、上記のクラスでも単一責任を果たしていると言えなくもないです。この辺は難しいところです。)

```C#
  class Db
  { 
    enum ConnectType
    {
      Mysql, 
      SqlServer, 
      MongoDb,
    }

    public void ConnectMysql(ConnectType type)
    {
      //Mysqlに接続
    }
    
    public void ConnectSqlServer(ConnectType type)
    {
      //SqlServerに接続
    }

    public void ConnectMongoDb(ConnectType type)
    {
      //MongoDbに接続
    }
  }
```

## stateパターンとの違い

基本的にはクラス構造はstateパターンもStrategyパターンも変わらない。

では、何が違うのか。

クラスの目的、用途が違う。

良い定義をしている記事があったので下記で引用。

```
Strategy
戦略（アルゴリズム）をクラス化して、実行時にどの戦略を使うかを選択して、選択したクラスのメソッドを使います。
State
状態をクラスにして何通りかの状態のクラスの中で、状態に応じて実行するメソッドを変えます。
```

**各パターンの使いどころ**  
個人的には、変動性があり、パターンがある程度限定的で、かつの多いものに関しての対処はStateパターン。あらゆる状況があり、それらを大局的判断して対処する必要がある場合はStrategyパターンと言った感じなのかなと思いました。


個人的なイメージの話をしますとStrategyパターンが「能動的」な振る舞いの切り替え、Stateパターンが「受動的」な振る舞いの切り替えってイメージです。


戦争を例にすると、
敵兵と現地で1対1で戦闘になったとき、敵兵の攻撃に対応する行動が「Stateパターン」。こちらから攻撃を仕掛ける時が「Strategyパターン」って感じですかねww

言葉で定義するなら

- **「切り替わる」のが state パターン**
- **「切り替える」のが strategy パターン**

と感じました。