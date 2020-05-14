# UnlitWF/UnToon Tips

ここでは UnlitWF/UnToon の豆知識を紹介していきます。

## 影色を自動で設定する

UnToon には `影色を自動設定する` ボタンがあります。

[![Image from Gyazo](https://i.gyazo.com/0f806c92296b6506b8685d8b4921cc13.png)](https://gyazo.com/0f806c92296b6506b8685d8b4921cc13)

`ベース色` にマテリアルの代表的な色をスポイトし、`APPLY` ボタンを押すと `1影色` および `2影色` が自動設定されます。

[![Image from Gyazo](https://i.gyazo.com/2a1a23863089b3aa7e5362e49c6751fc.png)](https://gyazo.com/2a1a23863089b3aa7e5362e49c6751fc)
[![Image from Gyazo](https://i.gyazo.com/a93461baba7fc6aa6675cc25d4f7d94c.png)](https://gyazo.com/a93461baba7fc6aa6675cc25d4f7d94c)

ベース色にスポイトする色は比較的どのようなものでも問題ありませんが、次のような色がベストです。
- 彩度(S)が低い、淡い色合い。
- 明度(V)が高い、明るい色合い。

このような色がマテリアルに無いときは、スポイト後に調整して淡い色合いにしてからAPPLYするのでも構いません。

[![Image from Gyazo](https://i.gyazo.com/2b6d560b3b8416a7d6e39ba09048b7cd.png)](https://gyazo.com/2b6d560b3b8416a7d6e39ba09048b7cd)

取得したベース色を元に、影色は次のように自動計算されて設定されます。
- 1影色：ベース色から、色相を原色(赤緑青)に近付け、彩度を少し上げた色。
- 2影色：1影色に、さらに明度を少し下げた色。

## 顔に影が掛かりにくくなるように設定する

顔は凹凸が激しいため、とくに横からライトが当たった場合に影が掛かりがちになります。
次の画像は「スノウエルフのお嬢様」の顔の **カスタム法線を無効化** した状態での参考画像です。

[![Image from Gyazo](https://i.gyazo.com/cc93689acc8e7905292cefb5856a3664.png)](https://gyazo.com/cc93689acc8e7905292cefb5856a3664)

UnToon には「アンチシャドウマスク」の機能があり、これで顔の部分を指定することで顔に影が掛かりにくくなるよう設定することができます。
次の画像は、カスタム法線を無効化したまま、アンチシャドウマスクの機能で影をコントロールしています。

[![Image from Gyazo](https://i.gyazo.com/00cc495274142692df127e8f8defcd8f.png)](https://gyazo.com/00cc495274142692df127e8f8defcd8f)

アンチシャドウマスクを設定した状態でも、逆光になる場合は影が掛かります。

[![Image from Gyazo](https://i.gyazo.com/341fe27029c9464963596384249f9db6.png)](https://gyazo.com/341fe27029c9464963596384249f9db6)

設定は ToonShade の一番下から行います。マテリアル全域に設定する場合は、白いマスク画像を設定する代わりに『マスク反転』にチェックを入れるだけで設定できます。

[![Image from Gyazo](https://i.gyazo.com/cb3e99a7124dffd6ba0e08f099452cd8.png)](https://gyazo.com/cb3e99a7124dffd6ba0e08f099452cd8)

## フルカラーのマスクを使用する

Matcap および RimLight のマスクには、フルカラーのテクスチャを使用できます。Matcap や RimLight の色を場所によって変化させることができます。

[![Image from Gyazo](https://i.gyazo.com/d918e4171f4de67a8065e45f00ddf332.png)](https://gyazo.com/d918e4171f4de67a8065e45f00ddf332)
[![Image from Gyazo](https://i.gyazo.com/fe3bbffa9307d5c5e46eff2f4824cc60.png)](https://gyazo.com/fe3bbffa9307d5c5e46eff2f4824cc60)
