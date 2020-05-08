# UnToon Example

ここでは UnlitWF/UnToon を利用した作例と、その設定を一部お見せしたいと思います。

## I-vちゃん

オリジナル: Atelier Alca 作 I-v(アイヴィ) https://booth.pm/ja/items/2023526  
オリジナルで使用しているarktoonシェーダを、UnlitWF/UnToon に換装

![I-vちゃん](https://i.gyazo.com/205e2c74de0fab4396c8c9d87bdd47b7.png)

### Metallic

![I-vちゃんMetallic](https://i.gyazo.com/3c5a429aa3ad31042da549865162eb5f.png)

ポイント
- オリジナルの MetallicMap と RoughnessMap から MetallicSmoothnessMap を作成して適用
- HDR な CubeMap を Metallic Secondary に設定  
使用した CubeMap は、画像素材サイト HDRI heaven が CC0 で配布している [Royal Esplanade](https://hdrihaven.com/hdri/?h=royal_esplanade)

### Outline

![I-vちゃんOutline](https://i.gyazo.com/5971ca9fe7d5f2ca6dc433a782b0ce2a.png)

ポイント
- 線の種類を `EDGE` に設定  
こうするとハードエッジにやたらと強いアウトラインになる
- カメラから少し遠ざけて、被り具合を微調整した




　