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
