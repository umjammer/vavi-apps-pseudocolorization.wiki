# 『「MangaMeeya（マンガミーヤ）」 “自動着色”機能すげぇｗｗｗｗｗｗｗｗｗ』の内情に迫る

RSS を眺めていると表題『』内の記事が目に入りました。[サイト](https://web.archive.org/web/20120607132157/https://alfalfalfa.com/archives/5159386.html)(エロ広告有り注意)を覗いてみるとたしかにすごいです。久々に面白そうな技術だなと思い、内情を調べてみることにしました。

[MangaMeeya](http://mangameeya.blogspot.jp/) は Windows のコミックビューアとして代表的なソフトの一つです。そして MangaMeeya は [AviSynth](https://sourceforge.net/projects/avisynth2/) をプラグインとして使用できるみたいです。AviSynth は様々な動画処理をプラグインを用いて行なう、これも有名なソフトです。私は以前お世話になったことがあります。その AviSynth のプラグインの一つに [GiCoCu](https://avisynth.org.ru/docs/english/externalfilters/gicocu.htm) というものがあり、これが実際の自動着色を行なっていることがわかりました。

まとめると
- GiCoCu ... 自動着色のロジック
- AviSynth ... GiCoCu のフロントエンド
- MangaMeeya ... Avisynth のフロントエンド
ということになります。

ですので MangaMeeya が自動着色を直接やっているわけではありませんでした。すごいのは本来動画処理である AviSynth をプラグインに使用できるようにした発想の方でしょう。動画もフレーム単位で見れば画像処理と変わらないので使えて当たり前なんですが、私には想像できませんでした。すごい！

さて、どうやって自動着色を行なうか見て行きましょう。GiCoCu は[ここ](http://www.avisynth.info/?GiCoCu)を見ると「GIMP の色カーブファイル（\*.cur）を使って、色調補正を行うための AviSynth プラグインです。オプションで、Photoshopのトーンカーブファイル（\*.amp）にも対応しています。」とあります。このサイトを見ると、擬似四色刷りに調整してある色カーブファイルが既に用意されていて、それを GiCoCu で使用して自動着色を行なうようです。 内情はわかりましたが、私はマカーなので MangaMeeya を簡単には使えません。幸い GiCoCu にソースコードが付属してたので Mac でも動くように移植してみました。移植は簡単に終わったのですが blog に掲載可能なスクリーントーンを多用した漫画風のイメージを WEB で探してもなかなかいいものが見つかりません。仕方ないので、うちのキャバ嬢ちゃんたちに出てもらうことにします。

白黒で地味なキャバ嬢ちゃんたちも、

<div style="text-align: center;">
<a data-flickr-embed="true"  href="https://www.flickr.com/photos/52807817@N00/6833729843/" title="KyabaBW"><img src="https://farm8.staticflickr.com/7021/6833729843_c293e64d1b.jpg" width="340" height="340" alt="KyabaBW"></a>
</div>

巻頭カラーだ！
   
<div style="text-align: center;">
<a data-flickr-embed="true"  href="https://www.flickr.com/photos/52807817@N00/6833729967/" title="KyabaColor"><img src="https://farm8.staticflickr.com/7168/6833729967_32959e2d20.jpg" width="340" height="340" alt="KyabaColor"></a>
</div>

### まとめ

キャバ嬢ちゃんたちは元々カラーの絵なので、白黒にしてもトーンが効いてて自動着色の恩恵をモロに受けてますね。受けすぎてちょっと感動が薄いです。やはり[このサイト](https://web.archive.org/web/20130317021821/http://shimz.me/labo/autocolor/)のような、もともと白黒のまさにコミックというイメージに色がつくほうが感動が大きいです。

プログラムはこちらです。
- [ColorCurveOp.java](https://github.com/umjammer/vavi-image-sandbox/blob/master/src/main/java/vavix/awt/image/color/ColorCurveOp.java)
- [ColorCurveOpTest.java](https://github.com/umjammer/vavi-image-sandbox/blob/master/src/test/java/vavix/awt/image/color/ColorCurveOpTest.java)
- [ImageConverter.java](https://github.com/umjammer/vavi-image/blob/master/src/main/java/vavi/imageio/ImageConverter.java)

擬似四色刷りの色カーブファイルはこちら
- [File_56252.zip](http://www1.axfc.net/uploader/File/so/File_56252.zip)

せっかく Java に移植したので Android のコミックビューア作者さんたち、このロジック搭載してみてはいかがでしょうか？GIMP のソースが入ってるため GPL になりますが。

***

### 追記 2017-12-01

- [こんなもの](http://poolytooth.blog.fc2.com/blog-entry-2.html)がwww
- [利用者](https://web.archive.org/web/20150927143921/https://android.undo.jp/wp/?page_id=52)もいた！