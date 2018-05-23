## Commandパターン

あるオブジェクトに対して要求を送る場合、そのオブジェクトのメソッドを呼び出してやると思います。  
色々な要求を送ろうとすれば、メソッドの引数の数や種類が増えていくことになり、それには限界があります。  
そこで、その要求自体をオブジェクトにしてしまい、そのオブジェクトを引数に渡すようにします。それがCommandパターンです。  

Commandクラスは、その名の通り、コマンド（動作）や関連するデータをクラス等のオブジェクトにしておく事で、データの保持、後々の改善・変更、動作内での、データの修正や復元等、データの置き場所や処理をまとめる事で、利点を生む為のパターンのようです。

## サンプルコード

下記にサンプルコードを示します。

お店ページでクーポンデータを取得する動作、クーポンに対してエントリーを行う動作をするとした場合のコードになります。
ポイント関連のデータを取得する動作は、全てAPI経由なので、Apiというクラス使ってリクエストを投げます。

```C#
public class Controller
{
    protected Dictionary<string, Sdx.Tree.Json> Result = new Dictionary<string, Sdx.Tree.Json>();

    public void ShopPage()
    {
        //ポイントクーポンをこの店の分全権取得
        Api Api = new Api("GetPointCouponList");
        Api.SetSearchCondition(Request.QueryString);
        Result["point_coupon_list"] = Api.Request();

        //ポイントエントリー
        Api Api2 = new Api("PointEntry");
        Result["point_entry"] = Api.Request();
    }
}

public class Api
{
    private string Type { get; set; };
    private Fzdb.Api api = Fzdb.Api.Create(Fzdb.Config.IsTestServer || Fzdb.Config.IsLocalServer);

    Public Api(string type)
    {
        Type = type;
        if(Type == "GetPointCouponList")
        {
            api.Url.AddParam("function", "get-point-coupon-list");
            api.Url.AddParam("db_id", Fzdb.Config.NukinaviChihouID);
            api.Url.AddParam("data_needed[]", "for_list");
            api.Url.AddParam("data_needed[]", "detail");
            api.Url.AddParam("stat", "1");
            api.Url.AddParam("shop_id", "1394");
        }
        else if(Type == "PointEntry")
        {
            api.Url.AddParam("function", "point-entry");
            api.Url.AddParam("client_id", Fzdb.Config.ClientId);
            api.Url.AddParam("shop_id", "1394");
            api.Url.AddParam("coupon_id", "12345");
            api.Url.AddParam("user_id", "7777");
            api.Url.AddParam("use_point", "10000");
        }
    }

    public void SetSearchCondition(NameValueCorection queryString)
    {
        //検索条件の設定
    }

    public Sdx.Data.TreeJson Request()
    {
        var result = api.SendRequest();

        //Type毎にAPIからのレスポンスに何か特殊な処理をする等がある場合はここで処理する。
        if (Type == "GetPointCouponList")
        {
            //Type毎の処理
        }

        return result;
    }
}
```

この状態から、もしも、お店ページでユーザーが現在持っているポイントを取得しなければいけなくなった場合を考えてみます。

この場合、勿論所持ポイントを取得する為、Apiを使用する事になりますが、今回のポイント取得APIに問い合わせる動作が無い為、ControllerクラスとApiに処理を追加します。

```c#
public class Controller
{
    public void ShopPage()
    {
    	//省略

        //所持ポイント取得
        Api Api3 = new Api("GetPointData");
        Result["point_data"] = Api.Request();
    }
}

public class Api
{
    Fzdb.Api api = Fzdb.Api.Create(Fzdb.Config.IsTestServer || Fzdb.Config.IsLocalServer);

    Public Api(string type)
    {
       //省略

        else if(Type == "GetPointData")
        {
            api.Url.AddParam("function", "get-point-data");
            api.Url.AddParam("client_id", Fzdb.Config.ClientId);
            api.Url.AddParam("user_id", "7777");
        }
    }
}
```

このような処理を追加する事になりますが、呼び出しをするController側の修正は当然ですが、呼び出されるApi側も変更を加える事になり、変更が入る事で動作に不備が出るかもしれません。
このような場合にCommandパターンを使って処理をCommandクラスと呼ばれる、必要な情報を集めておくクラスを用意しておく事で、後々Commandクラスから必要なデータを呼び出して使ったり、動作のベースになる処理部分に手を加えずに、機能の追加をする事が出来るようになります。

下記は、Commandパターンを使った場合のサンプルになります。

## サンプルコード（Commandパターン）

```c#
public class Controller
{
    protected Dictionary<string, Sdx.Tree.Json> Result = new Dictionary<string, Sdx.Tree.Json>();

    public void ShopPage()
    {
        //ポイントクーポンをこの店の分全権取得
        Api Api = new ApiPointCoupon();
        Api.SetSearchCondition(Request.QueryString);
        Result["point_coupon_list"] = Api.Request();

        //ポイントエントリー
        Api Api2 = new ApiPointEntry();
        Result["point_entry"] = Api.Request();

        //所持ポイント取得
        Api Api3 = new ApiGetPointData();
        Result["point_data"] = Api.Request();
    }
}

//Commandクラスの基底になる親クラス
public abstract class Base
{
    protected Fzdb.Api api = Fzdb.Api.Create(Fzdb.Config.IsTestServer || Fzdb.Config.IsLocalServer);

    public abstract Sdx.Data.TreeJson Request();

    public void SetSearchCondition(NameValueCorection queryString)
    {
        //検索条件の設定
    }
}

public class ApiPointCoupon : Base
{
    Public ApiPointCoupon()
    {
        api.Url.AddParam("function", "get-point-coupon-list");
        api.Url.AddParam("db_id", Fzdb.Config.NukinaviChihouID);
        api.Url.AddParam("data_needed[]", "for_list");
        api.Url.AddParam("data_needed[]", "detail");
        api.Url.AddParam("stat", "1");
        api.Url.AddParam("shop_id", "1394");
    }

    public Sdx.Data.TreeJson Request()
    {
        var result = api.SendRequest();

        //ポイントクーポン取得時のAPIからのレスポンスデータを使用して特殊な処理をする場合はここに記述

        return result;
    }
}

public class ApiPointEntry : Base
{
    Public ApiPointEntry()
    {
        api.Url.AddParam("function", "point-entry");
        api.Url.AddParam("client_id", Fzdb.Config.ClientId);
        api.Url.AddParam("shop_id", "1394");
        api.Url.AddParam("coupon_id", "12345");
        api.Url.AddParam("user_id", "7777");
        api.Url.AddParam("use_point", "10000");
    }

    public Sdx.Data.TreeJson Request()
    {
        var result = api.SendRequest();

        //エントリー時のAPIからのレスポンスデータを使用して特殊な処理をする場合はここに記述

        return result;
    }
}

public class ApiGetPointData : Base
{
    Public ApiGetPointData()
    {
        api.Url.AddParam("function", "get-point-data");
        api.Url.AddParam("client_id", Fzdb.Config.ClientId);
        api.Url.AddParam("user_id", "7777");
    }

    public Sdx.Data.TreeJson Request()
    {
        var result = api.SendRequest();

        //ポイントデータ取得時のAPIからのレスポンスデータを使用して特殊な処理をする場合はここに記述

        return result;
    }
}
```

Baseクラスの処理がしっかり出来上がっていれば、新しいAPIへのリクエストが増えても、Baseクラスへの変更は必要なく、追加分のクラスを新しく追加すれば良いだけになります。
Commandパターンの利点は、動作とそこに必要なパラメータをカプセル化する事で、別の動作が生まれた際に元のコードを変更しないで済むようになる事が利点の１つのようです。

この他にも、Commandパターンには特性上生まれる利点がいくつかあるようなので、下記に記載します。

## サンプルコード（Ruby編）

主人がリモコンを通じて家事手伝いロボットに命令を行うというコードでCommandパターンを説明してみます。

登場人物 | クラス
:-|:-
主人|Master (Client)
リモコン|Controller (Invoker)
ロボット|Robot (Receiver)
命令|Command (Concreate Command)

* 主人は、リモコンを操作してロボットに料理や洗濯を実行させます
* リモコンは、主人からの要求を受けて命令（コマンド）を実行します
* ロボットは、命令通りに動作します

### Robotクラス

```ruby
class Robot
  def do_cooking
    # 料理をつくる
  end

  def do_washing
    # 洗濯をする
  end

  def cancel_cooking
    # 料理をやめる
  end

  def cancel_washing
    # 洗濯をやめる
  end
end
```

### Commandクラス

このパターンのメインとなるクラスです。  
ロボットに命令（コマンド）を実行させます。  
ここには色々な動作を定義することができます。料理や洗濯以外の動作もオブジェクトとして扱うことが可能です。

```ruby
class Command
  def initialize
    @robot = Robbot.new()
  end

  def do; end
  def cancel; end
end

class CookingCommand < Command
  def do
    @robot.do_cooking
  end

  def cancel
    @robot.cancel_cooking
  end
end

class WashingCommand < Command
  def do
    @robot.do_washing
  end

  def cancel
    @robot.cancel_washing
  end
end
```

### Controllerクラス

主人から受け取った要求を実行するクラスです。  
要求自体をオブジェクトにして、そのオブジェクトを引数に渡すようにしています。これがCommandパターンです。

```ruby
class Controller
  def cooking
    command = CookingCommand.new
    do(commnd)
  end

  def washing
    command = WashingCommand.new
    do(command)
  end

  def cancel
    @previous_command.cancel
  end

  private
    def do(command)
      command.do
      @previous_command = command
    end
end
```

### Masterクラス

主人がコントローラを操作するクラスです。

```ruby
class Master
  def initialize
    @controller = Controller.new
  end

  def cooking
    @controller.cooking
  end

  def washing
    @controller.washing
  end

  def cancel
    @controller.cancel
  end
end
```

* 上記のサンプルは要求の呼び出しと実行を別々のオブジェクトで管理しているのでメンテナンスのしやすさを実現しています。
* 複数のコマンドオブジェクトを組み合わせて命令を実行することが可能になります。
* また、新しいコマンドを簡単に追加することが可能です。

## Commandパターンの利点
* Commandクラスは、必要なパラメータの一時格納場所として便利。呼び出しのためのパラメータを集めて、後で使用するために保存しておくことができる。
* クラスは動作に関連したコードとデータを集める場所として便利。Commandクラスはたとえば名前や機能を呼び出したユーザーについての情報を保持し、処理の内容をログに残したり、保持している情報を元に様々な機能を実装する事が出来る。
* 動作をオブジェクトとして扱うことにより、複数の動作を保持するデータ構造を実現できる。
* 動作をオブジェクトとして扱うことで、アンドゥ可能な操作を実現できるようになる。

等、動作やパラメータをオブジェクトにしておく事で生まれる利点が多いので、これを利用して動作を扱いやすくする事が、Commandパターンの考え方のようです。

ただ、Wikiにもありましたが、Commandパターンを使う為にコードを変更すると、記述するコード量が増える事になる為、Commandパターンを使用する場合は、それなりの理由がある場合のみにしておいた方がいい。という記述がありました。

今回のサンプルコードは、正直Commandパターンを理解するには向いていない構造のように思いますが、サンプルコードのようにコードを変更する事で、Commandパターンを実現出来る。という所で、このサンプルを選択させてもらいました。もっと良いサンプルがあれば、変えてみたいと思います。