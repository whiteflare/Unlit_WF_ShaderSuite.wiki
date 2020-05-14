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

## 顔に影がかかりにくくなるように設定する

[![Image from Gyazo](https://i.gyazo.com/ecd2e63ef4c560c784d5887932981b89.gif)](https://gyazo.com/ecd2e63ef4c560c784d5887932981b89)

## フルカラーのマスクを使用する

Matcap および RimLight のマスクには、フルカラーのテクスチャを使用できます。Matcap や RimLight の色を場所によって変化させることができます。

[![Image from Gyazo](https://i.gyazo.com/d918e4171f4de67a8065e45f00ddf332.png)](https://gyazo.com/d918e4171f4de67a8065e45f00ddf332)
[![Image from Gyazo](https://i.gyazo.com/fe3bbffa9307d5c5e46eff2f4824cc60.png)](https://gyazo.com/fe3bbffa9307d5c5e46eff2f4824cc60)
