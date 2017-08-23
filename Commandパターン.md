## Commandパターン

Commandクラスは、その名の通り、コマンド（動作）とそれに付随するパラメータをクラスにして、動作させたい処理をクラスとする事で、データの保持、後々の改善・変更、動作内での、データの修正や復元等、データの扱いをクラスにまとめる事で、利点を生む為のパターンのようです。

## サンプルコード

下記にサンプルコードを示します。

お店ページでクーポンデータを取得し、そのクーポンに対して、エントリーを行う動作をするとした場合のコードになります。
ポイント関連のデータを取得する動作は、全てAPI経由なので、NpulApiというクラス使ってリクエストを投げます。

```
public class Controller
{
    public void ShopPage()
    {
        //ポイントクーポンをこの店の分全権取得
        NplusApi Api = new NplusApi("GetPointCouponList");
        Api.SetParamShopId("1394");
        Api.Request();

        //ポイントエントリー
        NplusApi Api2 = new NplusApi("PointEntry");
        Api.SetParamShopId("1394");
        Api.SetParamCouponId("12345");
        Api.SetParamUserId("7777");
        Api.SetParamUsePoint("10000");
        Api.Request();
    }
}

public class NplusApi
{
    private Fzdb.Api.Nplus nplus = Fzdb.Api.Nplus.Create(Fzdb.Config.IsTestServer || Fzdb.Config.IsLocalServer);

    Public NplusApi(string type)
    {
        if(type == "GetPointCouponList")
        {
            nplus.Url.AddParam("function", "get-point-coupon-list");
            nplus.Url.AddParam("db_id", Fzdb.Config.NukinaviChihouID);
            nplus.Url.AddParam("data_needed[]", "for_list");
            nplus.Url.AddParam("data_needed[]", "detail");
            nplus.Url.AddParam("stat", "1");
        }

        if(type == "PointEntry")
        {
            nplus.Url.AddParam("function", "point-entry");
            nplus.Url.AddParam("client_id", Fzdb.Config.ClientId);
        }
    }

    public void SetParamShopId(int shopId)
    {
        nplus.Url.AddParam("shop[id]", shopId);
    }

    public void SetParamCouponId(int couponId)
    {
        nplus.Url.AddParam("coupon_id", couponId);
    }

    public void SetParamUserId(int userId)
    {
        nplus.Url.AddParam("user_id", userId);
    }

    public void SetParamUsePoint(int point)
    {
        nplus.Url.AddParam("use_point", point);
    }

    public Sdx.Data.TreeJson Request()
    {
        return nplus.SendRequest();
    }
}
```

この状態から、もしも、お店ページでユーザーが現在持っているポイントを取得しなければいけなくなった場合を考えてみます。

この場合、勿論所持ポイントを取得する為、NplusApiを使用する事になりますが、今回のポイント取得APIに問い合わせる動作が無い為、ControllerクラスとNpApiに処理を追加します。

```
public class Controller
{
    public void ShopPage()
    {
    	//省略
    	
        //所持ポイント取得
        NplusApi Api3 = new NplusApi("GetPointData");
        Api.SetParamUserId("7777");
        Api.Execute();
    }
}

public class NplusApi
{
    Fzdb.Api.Nplus nplus = Fzdb.Api.Nplus.Create(Fzdb.Config.IsTestServer || Fzdb.Config.IsLocalServer);

    Public NplusApi(string type)
    {
       //省略
       
        else if(type == "GetPointData")
        {
            nplus.Url.AddParam("function", "get-point-data");
            nplus.Url.AddParam("client_id", Fzdb.Config.ClientId);
        }
    }
}
```

このような処理を追加する事になりますが、呼び出しをするController側の修正は当然ですが、呼び出されるNplusApi側も変更を加える事になり、変更が入る事で動作に不備が出るかもしれません。
このような場合にCommandパターンを使って処理をCommandクラスと呼べる、必要な情報を集めておくクラスを用意しておく事で、後々Commandクラスから必要なデータを呼び出して使ったり、動作のベースになる処理部分に手を加えずに、機能の追加をする事が出来るようになります。

下記は、Commandパターンを使った場合のサンプルになります。

## サンプルコード（Commandパターン）

```
public class Controller
{
    public void ShopPage()
    {
        //ポイントクーポンをこの店の分全権取得
        NplusApi Api = new NplusApiPointCoupon();
        Api.SetParamShopId("1394");
        Api.Execute();

        //ポイントエントリー
        NplusApi Api2 = new NplusApiPointEntry();
        Api2.SetParamShopId("1394");
        Api2.SetParamCouponId("12345");
        Api2.SetParamUserId("7777");
        Api2.SetParamUsePoint("10000");
        Api2.Execute();

        //所持ポイント取得
        NplusApi Api3 = new NplusApiGetPointData();
        Api3.SetParamUserId("7777");
        Api3.Execute();
    }
}

//Commandクラスの基底になる親クラス
public abstract class Base
{
    protected Fzdb.Api.Nplus nplus = Fzdb.Api.Nplus.Create(Fzdb.Config.IsTestServer || Fzdb.Config.IsLocalServer);

    public void SetParamShopId(int shopId)
    {
        nplus.Url.AddParam("shop[id]", shopId);
    }

    public void SetParamCouponId(int couponId)
    {
        nplus.Url.AddParam("coupon_id", couponId);
    }

    public void SetParamUserId(int userId)
    {
        nplus.Url.AddParam("user_id", userId);
    }

    public void SetParamUsePoint(int point)
    {
        nplus.Url.AddParam("use_point", point);
    }

    public Sdx.Data.TreeJson Request()
    {
        return nplus.SendRequest();
    }
}

public class NplusApiPointCoupon : Base
{
    Public NplusApiPointCoupon(string type)
    {
        nplus.Url.AddParam("function", "get-point-coupon-list");
        nplus.Url.AddParam("client_id", Fzdb.Config.ClientId);
        nplus.Url.AddParam("data_needed[]", "for_list");
        nplus.Url.AddParam("data_needed[]", "detail");
        nplus.Url.AddParam("stat", "1");
    }
}

public class NplusApiPointEntry : Base
{
    Public NplusApiPointEntry(string type)
    {
        nplus.Url.AddParam("function", "point-entry");
        nplus.Url.AddParam("client_id", Fzdb.Config.ClientId);
    }
}

public class NplusApiGetPointData : Base
{
    Public NplusApiGetPointData(string type)
    {
        nplus.Url.AddParam("function", "get-point-data");
        nplus.Url.AddParam("client_id", Fzdb.Config.ClientId);
    }
}
```

Baseクラスの処理がしっかり出来上がっていれば、新しいAPIへのリクエストが増えても、Baseクラスへの変更は必要なく、追加分のクラスを新しく追加すれば良いだけになります。
Commandパターンの利点は、動作とそこに必要なパラメータをカプセル化する事で、別の動作が生まれた際に元のコードを変更しないで済むようになる事が利点の１つのようです。

この他にも、Commandパターンには特性上生まれる利点がいくつかあるようなので、下記に記載します。

## Commandパターンの利点
* Commandクラスは、必要なパラメータの一時格納場所として便利。呼び出しのためのパラメータを集めて、後で使用するために保存しておくことができる。
* クラスは動作に関連したコードとデータを集める場所として便利である。Commandクラスはたとえば名前や機能を呼び出したユーザーについての情報を保持し、予測時間などの処理についての質問に答えることを可能にする。
* 動作をオブジェクトとして扱うことにより、複数の動作を保持するデータ構造を実現できる。
* 動作をオブジェクトとして扱うことで、保存されていればアンドゥ可能な操作を実現できるようになる。

正直今回のサンプルコードがCommandパターンを理解する上で、良い題材とは思えませんが、利点については理解出来たものの、使用箇所がやはり難しいと感じました。

Wikiにもありましたが、Commandパターンを使う為にコードを変更すると、記述するコード量が増える事になる為、Commandパターンを使用する場合は、それなりの理由がある場合のみにしておいた方がいい。という記述がありました。


