## Commandパターン

あるオブジェクトに対して要求を送る場合、そのオブジェクトのメソッドを呼び出してやると思います。  
色々な要求を送ろうとすれば、メソッドの引数の数や種類が増えていくことになり、それには限界があります。  
そこで、その要求自体をオブジェクトにしてしまい、そのオブジェクトを引数に渡すようにします。それがCommandパターンです。  

Commandクラスは、その名の通り、コマンド（動作）や関連するデータをクラス等のオブジェクトにしておく事で、データの保持、後々の改善・変更、動作内での、データの修正や復元等、データの置き場所や処理をまとめる事で、利点を生む為のパターンのようです。

## サンプルコード

``` Ruby
# 各コマンドの親クラス
class Command
  def exec
    raise NotImplementedError
  end

  def receiver=(receiver)
    @receiver = receiver
  end
end

# 文字列を出力するコマンド
class OutputCommand < Command
  def initialize(str)
    @str = str
  end

  def exec
    @receiver.action "あなたが入力した文字列は#{@str}"
  end
end

# 数値を計算するコマンド
class CalcCommand < Command
  def initialize(target, num)
    @target = target
    @num = num
  end

  def exec
    @receiver.action "とりあえず足し算しました！ #{@target + @num}"
  end
end

# コマンドの処理結果を受け取る
class Receiver
  def action(result)
    puts result
  end
end

# コマンドをまとめて管理をするクラス
class ManageCommand < Command
  def initialize
    @commands = []
  end

  def exec
    return puts '実行待ちコマンドはないんやで！' if @commands.empty?
    @commands.each do |command|
      command.exec
    end
  end

  def add_command(command)
    @commands << command
  end

  def undo
    # 最後に追加したコマンドを削除
    @commands.pop()
  end

  def clear
    @commands = []
  end
end
```

### クライアントコード
``` Ruby
class Main
  manage = ManageCommand.new
  receiver = Receiver.new
  manage.receiver= receiver

  str_array = %W[ほげほげ ふがふが]
  str_array.each do |str|
    command = OutputCommand.new(str)
    command.receiver= receiver
    manage.add_command command
  end
  
  calc_command = CalcCommand.new(54, 32)
  calc_command.receiver= receiver
  manage.add_command calc_command
  manage.exec
  # あなたが入力した文字列はほげほげ
  # あなたが入力した文字列はふがふが
  # とりあえず足し算しました！ 86
  
  manage.undo

  new_calc_command = CalcCommand.new(4, 37)
  new_calc_command.receiver= receiver
  manage.add_command new_calc_command

  manage.exec
  # あなたが入力した文字列はほげほげ
  # あなたが入力した文字列はふがふが
  # とりあえず足し算しました！ 41

  manage.clear
  manage.exec
  # 実行待ちコマンドはないんやで！
end
```

### Commandパターンの流れ
クライアントは各コマンド(OutputCommand, CalcCommand)を生成して、管理クラスである`ManageCommand`に生成したコマンドを追加していきます。
最終的に各コマンドを実行するのは`ManageCommand`の役目になります。

ManageCommand内で呼ばれたコマンドは実行結果を`Receiver`に伝えます。
実行結果を受け取った`Receiver`はその結果を元に何かを行う（今回でいうと結果を出力する）というのがCommandパターンの流れになります

## Commandパターンの利点
* Commandクラスは、必要なパラメータの一時格納場所として便利。呼び出しのためのパラメータを集めて、後で使用するために保存しておくことができる。
* クラスは動作に関連したコードとデータを集める場所として便利。Commandクラスはたとえば名前や機能を呼び出したユーザーについての情報を保持し、処理の内容をログに残したり、保持している情報を元に様々な機能を実装する事が出来る。
* 動作をオブジェクトとして扱うことにより、複数の動作を保持するデータ構造を実現できる。
* 動作をオブジェクトとして扱うことで、アンドゥ可能な操作を実現できるようになる。

等、動作やパラメータをオブジェクトにしておく事で生まれる利点が多いので、これを利用して動作を扱いやすくする事が、Commandパターンの考え方のようです。

ただ、Wikiにもありましたが、Commandパターンを使う為にコードを変更すると、記述するコード量が増える事になる為、Commandパターンを使用する場合は、それなりの理由がある場合のみにしておいた方がいい。という記述がありました。

今回のサンプルコードは、正直Commandパターンを理解するには向いていない構造のように思いますが、サンプルコードのようにコードを変更する事で、Commandパターンを実現出来る。という所で、このサンプルを選択させてもらいました。もっと良いサンプルがあれば、変えてみたいと思います。