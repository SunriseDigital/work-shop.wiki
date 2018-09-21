__Proxy__ とは 「__代理__」 や 「__代理人__」 という意味です。

## Proxyパターンとは？

あるオブジェクトの代理となるオブジェクトを用意して利用する側はその代理オブジェクトにアクセスすることで、オリジナルのオブジェクトにアクセスしているかのように振る舞うのがProxyパターンです。

Proxyパターンは「委譲」を用いたパターンです。  
このパターンを使用すれば、例えばオブジェクトに掛かる負荷を軽減することなんかも可能です。

__負荷を軽減するための具体的な方法について__

- 複雑なオブジェクトの複数コピーが必要となる場合
- 複雑なオブジェクトのインスタンスは１つだけ生成して、代理オブジェクトを複数生成する
- プロキシへの操作はオリジナルのオブジェクトにフォワードする
- __Flyweight__ パターンも使用する必要あり

## サンプルコード

Proxyパターン実装のポイント

- 代理オブジェクトとオリジナルのオブジェクトが共通のインターフェイスを持つ
- 代理オブジェクトはオリジナルのオブジェクトを内部に保持する
- 代理オブジェクトは具体的な処理をオリジナルのオブジェクトへ転送する

イメージ画像の生成にProxyオブジェクトを使用して”prof_02.png”の画像を複数作成します。

### クライアント（Main）

```csharp
Imageable image1 = new GirlImageProxy("prof_01.png");
Imageable image2 = new GirlImageProxy("prof_02.png");

Image profImg1 = image1.GetImage();
Image profImg2 = image2.GetImage();

Image otherImg = image2.GetImage(); // インスタンスの再生成は不要
```

### 実装コードの説明

- __Imageable__ インターフェイスを __GirlImage__ クラスと __GirlImageProxy__ クラスが共に持っています
- __GirlImageProxy__ クラスの __GetImage()__ では、オリジナルの __GirlImage__ オブジェクトを生成して __GetImage()__ を実行しています
- __Flyweight__ パターンを用いて不要なインスタンスの再生成は行わないようにしています

```csharp
public interface Imageable
{
  Image GetImage();
}

// オリジナルクラス
public class GirlImage : Imageable
{
  private string filename;

  public GirlImage(string filename)
  {
    this.filename = filename;
  }

  public Image GetImage()
  {
    return new Bitmap(this.filename);
  }
}

// 代理クラス
public class GirlImageProxy : Imageable
{
  private string filename;
  private GirlImage image;

  public GirlImageProxy(string filename)
  {
    this.filename = filename;
  }

  public Image GetImage()
  {
    // Flyweightパターン
    if (image == null)
    {
      image = new GirlImage(filename);
    }

    return image.GetImage();
  }
}
```

## サンプルコード(Ruby)
### 実行結果
https://paiza.io/projects/ogLkh6Jnh6PY4cjExNuEog
### コード
```ruby
# 今回は特に意味のないクラスなので実装は気にしなくていいですｗ
class BitMap
  attr_reader :name
  def initialize(name)
    puts "#{name} : BitMap instance created."
    @name = name
  end
end

# インターフェースっぽいもの
module ImageInterface
  def file
    raise NotImplementedError
  end
end

# 本体
class Image
  include ImageInterface

  def initialize(name)
    puts "#{name} : Image instance created."
    @file_name = name;
  end

  def file
    BitMap.new(@file_name)
  end
end

# 代理クラス
class ImageProxy
  include ImageInterface

  def initialize(name)
    @file_name = name;
  end

  def file
    @image ||= Image.new(@file_name)
    @file  ||= @image.file
  end
end

##### クライアントコード #####

image1 = Image.new('prof_01.png')
prof_img1 = image1.file
other_img1 = image1.file # BitMap のインスタンスが生成

image2 = ImageProxy.new('prof_02.png')
prof_img2 = image2.file
other_img2 = image2.file # BitMap のインスタンスは生成されない
```

## Proxyパターンの特徴

プロキシパターンを用いると、クライアントはオリジナルのオブジェクトに直接ではなく間接的にアクセスするようになるので、オリジナルにはない機能などを代理オブジェクトに持たせることができるようになります。

例えば、
- 対象となるオブジェクトの呼び出しのタイミングを変えたり
- キャッシュを使用して負荷を下げたり など

「オリジナルにはない機能を代理オブジェクトに持たせることができる」という点では、__Decorator__ パターンに似ていると思いますが

__Decorator__ パターンは  
「元ある機能を『装飾』する事で元々の挙動に別の動作を付け加る」つまり機能を追加するのが目的であるのに対して、

__Proxy__ パターンは  
目的のオブジェクトと共通のインターフェイスを持つ代理オブジェクトを用いるのでオブジェクトの扱いは変えずに呼び出し方などを工夫する（負荷を軽減する）のが目的であると言えます。

## Proxyパターンの種類

Proxyパターンは下記のようにいくつかのパターンに分類されるとありましたので簡単に紹介しておきます

### remote proxy

```
別サーバにあるオブジェクトに対するアクセスを提供するタイプ
```
サンプルを無理やり当てはめるとしたら、例えば Image のインスタンスが別サーバにあり、ImageProxy オブジェクトを使ってImageオブジェクトを操作できるようにするとこのパターンになるかと思います。
ちなみに Ruby の場合、[こんなgem](https://github.com/savonrb/savon) を使って実装することもできるようです。

### virtual proxy

```
コストのかかるオブジェクトの生成のタイミングを調整するタイプ
```
サンプルコードはどちらかというとこれに近いです。

### protection proxy

```
オブジェクトへのアクセスを制御するタイプ
```
サンプルコードで言う ImageProxy クラスに、例えばfile_nameの受け取り時に拡張子をチェックしたりする機能を付けるとこのタイプになります。
