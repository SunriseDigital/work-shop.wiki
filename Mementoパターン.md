### Mementoパターン
Mementoとは「記念品」「形見」という意味の英語です。  
Mementoパターンとは、ある時点のインスタンスの状態を覚えておいて、後でその状態を復元することを可能にするパターンです。  
状態を覚えておいて、復元するのがどうして「記念品」と繋がってるのかいまいちピンと来ないと思いますが、「記念品」を見るとその時の状況を思い出すということからMementoパターンという名前がついているようです。

### サンプルコード
``` C#
public class Memento 
{
  public string CurrentData { get; private set; }

  public Memento(string textData)
  {
     CurrentData = textData;
  }
}

public class TextEditor 
{
  public string TextData { get; private set; }
  private StringBuilder builder;

  public TextEditor()
  {
    builder = new StringBuilder();
  }

  public void Write(string input)
  {
    TextData = builder.Append(input).ToString();
  }

  public Memento SnapShot()
  {
    return new Memento(TextData);
  }

  public void Undo(Memento memento)
  {
     TextData = memento.CurrentData;
  }

  public void Show()
  {
    Console.WriteLine(TextData);
  }
}

public class Client
{
  public static void Main()
  {
    var editor = new TextEditor();
    editor.Write("最初の書き込み。");
    editor.Write("2番目の書き込み。");
    var memento = editor.SnapShot();
    editor.Show(); //最初の書き込み。2番目の書き込み。
    editor.Write("4番目n、おっと間違えた。。。");
    editor.Show(); //最初の書き込み。2番目の書き込み。4番目n、おっと間違えた。。。
    editor.Undo(memento);
    editor.Show(); //最初の書き込み。2番目の書き込み。
  }
}
```
Undoが呼ばれた時に、mementoに保持しておいたテキストデータからその時の状態が復元されます。

### まとめ
このようにMementoオブジェクトに必要な情報のみを保存しておき、状態を戻したい時には保存しておいたオブジェクト使って戻すのがMementoパターンとなります。
  
また内部状態をもつクラス（TextEditorクラス）と指示を与えるクラス（Clientクラス）を分離することで、それぞれのクラスの役割がはっきりとするため、
例えば一番最初の状態まで戻す機能を追加したいとなった時は、Clientクラスのみを変更しTexteditorクラスに手を入れる必要はありません。

Mementoパターンは今回のサンプルのように、アプリケーションのアンドゥ機能などを実現するのに使われることが多いパターンになるかと思います。