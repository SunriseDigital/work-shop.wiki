### Factory Methodパターン
「Factory」は工場や製造という意味です。
FactoryMethodパターンはインスタンスの生成方法を親クラスで決めておき、実際のインスタンスの生成は子クラスに委譲するパターンです。

### サンプルコード
`BuildSpeach()` が FactoryMethod になります。
これを使ってインスタンスを生成する、という流れを親クラスで定義し、BuildSpeachの具体的な動作は子クラスが担当しています。

``` C#
public abstract class Human
{
    public Introduction CreateIntroduction(string name)
    {
        Introduction introduction = BuildSpeach(name);
        return introduction;
    }

    protected abstract Introduction BuildSpeach(string name);
}

public class Japanese : Human
{
    protected override Introduction BuildSpeach(string name)
    {
        Introduction introduction = new JapaneseIntroduction(name);
        return introduction;
    }
}

public class American : Human
{
    protected override Introduction BuildSpeach(string name)
    {
        Introduction introduction = new EnglishIntroduction(name);
        return introduction;
    }
}

public abstract class Introduction
{
    public string Name { get; private set; }
    
    public Introduction(string name)
    {
        Name = name;
    }

    public abstract void Print();
}

public class JapaneseIntroduction : Introduction
{
    public JapaneseIntroduction(string name) : base(name)
    {
        
    }
    
    public override void Print()
    {
        Console.WriteLine("私の名前は" + Name + "です");
    }
}

public class EnglishIntroduction : Introduction
{
    public EnglishIntroduction(string name) : base(name)
    {
        
    }
    
    public override void Print()
    {
        Console.WriteLine("My Name is " + Name);
    }
}
```

クライアントコード
``` C#
public class Client{
    public static void Main(){
        Human japanese = new Japanese();
        var taroIntro = japanese.CreateIntroduction("山田太郎");
        var hanakoIntro = japanese.CreateIntroduction("田中花子");
        taroIntro.Print();
        hanakoIntro.Print();
        
        Human american = new American();
        var johnIntro = american.CreateIntroduction("John Smith");
        johnIntro.Print();
    }
}
```

実行結果
```
私の名前は山田太郎です
私の名前は田中花子です
My Name is John Smith
```

JapaneseとAmericanの親クラスであるHumanクラスで具体的な処理だけを決めておき、どのクラスのインスタンスを生成するかは日本人の場合とアメリカ人の場合で自己紹介の言語が異なるため、各子クラスに実装を任せています。


### まとめ
以前にやった [TempleteMethod パターン](https://github.com/SunriseDigital/work-shop/wiki/TemplateMethod%E3%83%91%E3%82%BF%E3%83%BC%E3%83%B3) と考え方は同じかと感じました。TemplateMethodパターンでオブジェクトの生成動作を行わせるのがFactoryMethodパターンとも言えるのではないでしょうか。  

FactoryMethodパターンでは、インスタンスの生成と具体的な処理を分離するため、何か具体的な処理を追加したい時の変更が容易になるのがメリットなのかなと思いました。
今回でいうと下記の部分に何か処理を足したいときに、どのインスタンスが生成されるかを気にすることなく処理を足せるようなります。
``` C#
    public Introduction CreateIntroduction(string name)
    {
        Introduction introduction = BuildSpeach(name);
        return introduction;
    }
```

具体的のどのような時に使うパターンなのか考えてみましたが、今回のサンプルのように出力方法を変えたり、計算方法を変えたりしたい時に使えるパターンということになるのでしょうか。