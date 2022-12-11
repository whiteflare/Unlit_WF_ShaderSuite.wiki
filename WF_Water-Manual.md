# WF_Water マニュアル

UnlitWF/Water は、水面を描画するシェーダと付属の特殊効果を描画するシェーダで構成される、水シェーダのアセットです。
このページでは WF_Water の設定方法について説明します。

[![Image from Gyazo](https://i.gyazo.com/f1d830529f655b222bb9d1feada38692.jpg)](https://gyazo.com/f1d830529f655b222bb9d1feada38692)

## サンプルマテリアル

設定済みマテリアルが Example の unitypackage 内 `Unlit_WF_ShaderSuite/Examples/Water/WaterMaterials` に収録されています。
複製してご利用ください。

[![Image from Gyazo](https://i.gyazo.com/9b8629254c1706b63c26fd208866afc1.png)](https://gyazo.com/9b8629254c1706b63c26fd208866afc1)

## シェーダの全体構成について

WF_Water では、複数のシェーダとマテリアルの組み合わせで、水を描画します。

[![Image from Gyazo](https://i.gyazo.com/b6a173c43c23616d640d287f0c8d0f85.png)](https://gyazo.com/b6a173c43c23616d640d287f0c8d0f85)

- 水面の描画
  - WF_Water_Surface (Opaque, Transparent, TransparentRefracted)
- コースティクスの描画
  - WF_Water_Caustics (Addition)
- 深度の描画
  - WF_Water_DepthFog (Fade)

## 水面の描画

WF_Water_Surface シェーダが水面を描画します。

[![Image from Gyazo](https://i.gyazo.com/be0ad110773b66b2d9850ed660c743f5.png)](https://gyazo.com/be0ad110773b66b2d9850ed660c743f5)

以下、サンプルとして同梱している `mat_Day_Pool (TransparentRefracted)` を例に設定項目を解説していきます。

### Surface - 基本設定と透過

基本色と透過度の設定を行います。

[![Image from Gyazo](https://i.gyazo.com/606c9b3a300e843dd612ba87f462c0e9.png)](https://gyazo.com/606c9b3a300e843dd612ba87f462c0e9)

### Surface - 波面の生成

水面を移動する波面を生成します。以下の設定が計3セット用意されていて、WF_Water_Surface では最大で3つまでの波面を合成して描画することができます。

[![Image from Gyazo](https://i.gyazo.com/da90527f26e1046683e62fe53f2c9113.png)](https://gyazo.com/da90527f26e1046683e62fe53f2c9113)

`UVタイプ` には UV1, UV2, WORLD_XZ を選ぶことができます。

- UV1: 水面メッシュのUV1を基準に波面を生成します。
- UV2: 水面メッシュのUV2を基準に波面を生成します。
- WORLD_XZ: ワールドXZ平面を基準に波面を生成します。

サンプルでは WORLD_XZ を設定しています。この設定では波の大きさはメッシュの大きさと相関しないため、どの大きさのメッシュにも適用可能です。一方 WORLD_XZ では垂直面が正しく描画されません。
UV 展開したメッシュであれば UV1 や UV2 のほうが適切になるため、適用先のメッシュの都合と合わせて調整してください。

[![Image from Gyazo](https://i.gyazo.com/8524e15d8a644b136af9a34919b45ece.png)](https://gyazo.com/8524e15d8a644b136af9a34919b45ece)