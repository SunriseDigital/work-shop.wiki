# 良いCSSとは

良いCSSを設計する指針として、Philip Waltonのブログにある
[CSS Architecture](https://philipwalton.com/articles/css-architecture/)という記事の下記の４つが有名です。

 * 予測しやすい
 * 再利用しやすい
 * 保守しやすい
 * 拡張しやすい
 
 これらの指針はプログラミングをしている人は馴染みのある聞き慣れた言葉ではないでしょうか。  
 
 さて、これらがどうゆう事なのかを説明していきます。  
 
 ## 予測しやすい
 
 予測しやすいとは、期待通りに振る舞うかどうか、とういう事です。  
 他のルールが影響して記述した通りの振る舞いや見栄えにならない  
 または追加したルールが他のルールに影響を与える事がないようにする。  
 
## 再利用しやすい

CSSのルールを抽象化し再利用できるようにする事で  
コピペで膨らみ続けるカオスなCSSを作らないようにする。  

## 保守しやすい

新しいルールを追加・更新する時に、既存のルールの変更を必要としない事。  
ルールXを追加した時に既存ルールYが壊れてはいけません。  

## 拡張しやすい

サイトの規模が大きくなるにつれて、拡張しやすい設計になっているという事。    
そのサイトに関わる作業者全員がメンテナンス・管理しやすい状態になっているのが理想的です。    

***

# 破綻しやすいCSS・悪い習慣

## HTMLの構造に依存する

```html
<section>
  <h2>...</h2>
  <p>...</p>
</section>
```

```css
section h2 {
  background-color: #ffffff;
  font-size: 2rem;
}
```
このように要素を指定した方法で書いてしまうと  
要素の変更があった場合に壊れてしまいます。  

これはクラス名を指定する事で回避できます。  

```html
<section class="blog">
  <h2 class="blog-title">...</h2>
  <p class="blog-content">...</p>
</section>
```

```css
.blog-title {
  background-color: #ffffff;
  font-size: 2rem;
}
```

## 親のセレクタに依存する

例えばウィジェットを作ったとして  
ブログページやムービーページでもそのウィジェットを使いたいといった時に  
下記のように親が誰であるかに基づいてセレクタを指定した場合  

```css
.widget {
  width: 100px;
  background-color: blue;
  color: white;
}

.blog .widget {
  width: 200px;
}

.movie .widget {
  background-color: white;
  color: black;
}

```


作った本人はブログやムービー内にウィジェットを配置した時は  
特定の親を指定する事で見た目が変わる事を予想できますが、他作業者はそれを予測できません。  
この場合、ウィジェットのマークアップが全く同じにもかかわらず見た目が違います。  

そして、他の箇所でウィジェットを使いたいケースが出てきた場合  
また同じようにコピペで複製して、また新しい親を指定してやる必要があります。  
これでは再利用性も拡張性もありません。  

こういったケースの場合は以下のように名前空間をクラス名に持たすこで  
予測する事が出来て、再利用する事・拡張する事も容易になります。  
再利用・拡張可能な実装方法につきましてはここでは割愛します。  

```css
.widget { }
.widget-blog { }
.widget-movie  { }
```

## 抽象的・一般的すぎるクラス名

どこでも使われそうな抽象的過ぎる名前をつけると  
後々になって困るケースが出来てきます。

```html
<section class="blog">
  <h2 class="title">title</h2>
  <p class="content">content</p>
</section>
```

```css
.blog { }
.blog .title { color: red;}
.blog .content { }
```

上記サンプルでは、親の`.widget`に小要素の`.title`を指定する事で  
`.title`が`.widget`に束縛されるので安全になってるように見えますが  
`.title`が単体でむきだしになってる事にかわりはありません。   
`.blog`以外の場所で`.title`というクラス名が使われる可能性は非常に高いですし  
HTMLの構造が変わったりしたりした際にも影響が出ることも予想されます。  
そして、CSSの基本でも説明した通り、詳細度の関係もありますので    
この`.title`はいくらでも壊される可能性がある事がわかります。    

```html
<div class="main">
  <section class="blog">
    <h2 class="title">title</h2>
    <p class="content">content</p>
  </section>
<div>
```

```css
.blog { }
.blog .title { color: red;}
.blog .content { }

//上書きされちゃう
.main .title { color: blue;}
```

[親のセレクタに依存する](https://github.com/SunriseDigital/work-shop/wiki/%E8%89%AF%E3%81%84CSS%E3%81%A8%E6%82%AA%E3%81%84CSS#%E8%A6%AA%E3%81%AE%E3%82%BB%E3%83%AC%E3%82%AF%E3%82%BF%E3%81%AB%E4%BE%9D%E5%AD%98%E3%81%99%E3%82%8B)でもあったように  
クラス名に名前空間を持たせる事で  
影響範囲を最小限に保つ事が出来ます。  

```html
<div class="main">
  <section class="blog">
    <h2 class="blog-title">title</h2>
    <p class="blog-content">content</p>
  </section>
<div>
```

```css
.blog { }
.blog-title { color: red;}
.blog-content { }
```