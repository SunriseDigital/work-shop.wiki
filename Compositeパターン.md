# Compositeパターン

「Composite」とは「複合物」「合成物」という意味です

## Compositeパターンとは？

単一オブジェクトとその集合のどちらも同じように扱えるようにする為のパターンとされています

https://ja.wikipedia.org/wiki/Composite_パターン

> Composite パターンを用いるとディレクトリとファイルなどのような、木構造を伴う再帰的なデータ構造を表すことができる。

![階層構造](https://eng-entrance.com/wp-content/uploads/2016/08/階層構造.png)

このパターンは、デザインパターンの中でも「構造に関するパターン」に属すると言われています

## Compositeパターンの特徴

Compositeパターンを利用することでクライアントは単一のオブジェクト、または複数のオブジェクトを持つグループオブジェクトに対して同じAPIでアクセスすることが可能になります

ファイルシステムを例に説明すると、ディレクトリだろうがファイルだろうが同じAPIでアクセスできる、つまりは作成・複製・削除などのアクションの際に対象とするオブジェクトが単一オブジェクト（ファイル）なのか、グループオブジェクト（フォルダ）なのかを意識する必要がなく実行できるということです

## サンプルコード

実際にCompositeパターンを使用してどのように実装するのかをフォルダとファイルを構成するクラスをそれぞれ作成してみます

```csharp
// 抽象クラス（構成）
public abstract class TreeEntry
{
  private string name;

  public TreeEntry(string name)
  {
    this.name = name;
  }

  // 引数のオブジェクトを追加するメソッド
  public abstract void Add(TreeEntry entry);

  public string Name
  {
    get
    {
      return this.name;
    }
  }
}
```

* 抽象クラス[TreeEntry]にはAddメソッドを抽象メソッドとして定義しています
* Addメソッドは再帰的な構造を作るために必要であり、引数にTreeEntry型のオブジェクトを指定しているのがポイントです

```csharp
// フォルダクラス
public class Folder : TreeEntry
{
  private List<TreeEntry> list;

  public Folder(string name) : base(name)
  {
    list = new List<TreeEntry>(){};
  }

  public overwride void Add(TreeEntry entry)
  {
    // entryがフォルダでもファイルでもOK
    list.Add(entry);
  }
}
```

* フォルダクラスはTreeEntryクラスを継承して作成します
* フォルダクラスのAddメソッドの実装では、リストにAddするオブジェクトがフォルダなのかファイルなのかを気にする必要がありません

```csharp
// ファイルクラス
public class File : TreeEntry
{
  public File(string name) : base(name)
  {
  }

  public overwride void Add(TreeEntry entry)
  {
    // 怒られます
    throw new Exception("子要素の作成はできません");
  }
}
```

* ファイルクラスも同じくTreeEntryクラスを継承して作成します
* もし、更にファイル以外にシンボリックリンクも対応したいと思った時は同じようにTreeEntryクラスを継承して作成すればOKです

### クライアント側コード

```csharp
Folder subFolder = new Folder("デザインパターン");
subFolder.Add(new File("Stateパターン"));
subFolder.Add(new File("Strategyパターン"));
subFolder.Add(new File("Bridgeパターン"));
subFolder.Add(new File("Compositeパターン"));

Folder rootFolder = new Folder("ワークショップ");
rootFolder.Add(subFolder);
```

* まず「デザインパターン」フォルダを作成して各種パターンファイルをそれぞれ追加します
* 次に「ワークショップ」フォルダを作成して今度は「デザインパターン」フォルダを追加しています

このように追加するオブジェクトがフォルダなのかファイルなのかを意識することなく指定することが可能になりました

### Compositeパターンを用いる際の注意点

データ構造がきちんとツリー構造を保つようにしなければなりません
親子関係が循環してしまった場合、無限ループに陥る可能性があるとのことです（汗）

## 最後に

Compositeパターンのメリットについておさらいします

1. APIが共通なのでクライアント側のコードが書きやすい
1. 再帰的な構造の記述が簡単なのでメンテナンスしやすい

Compositeパターンは、「ポリモーフィズム（Polymorphism）」を活用したパターンであると紹介されていました

ポリモーフィズム
https://ja.wikipedia.org/wiki/ポリモーフィズム

> ポリモーフィズム（英: Polymorphism）とは、プログラミング言語の型システムの性質を表すもので、プログラミング言語の各要素（定数、変数、式、オブジェクト、関数、メソッドなど）についてそれらが複数の型に属することを許すという性質を指す。ポリモルフィズム、多態性、多相性、多様性とも呼ばれる。
