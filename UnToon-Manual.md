# UnlitWF/UnToon Manual

ここでは UnlitWF/UnToon の設定について解説します。
内容は最新のリリースに基づいて記載しますが、必ずしも最新の状態を反映しているわけではなく細部に違いがある場合もあります。御注意ください。

## General

### カスタムインスペクタの日本語化

インスペクタの最下部に `Editor language` の設定があります。『日本語』にすると設定項目名が日本語化されます。
これはUnityEditorで共通の設定のため、どこかひとつのマテリアルで設定されると他マテリアルでも設定が引き継がれます。

[![Image from Gyazo](https://i.gyazo.com/927ab4976e60cb6f7bbbae2dabbcf2c5.png)](https://gyazo.com/927ab4976e60cb6f7bbbae2dabbcf2c5)

## Main

インスペクタ最上段に `Main Texture` `Color` の設定項目があります。
Culling を操作できるバリアントでは `Cull Mode` も現れます。`Cull Mode` のないバリアントは Cull OFF で描画されます。

[![Image from Gyazo](https://i.gyazo.com/e3de2214ae027d3da8aeb12f45add082.png)](https://gyazo.com/e3de2214ae027d3da8aeb12f45add082)

## Lit

ライトに対する反応の設定です。
- `まぶしさ防止` はライト明度に対する追従度です。初期値 DARK では、暗闇では暗くなるもののテクスチャの濃淡が判別できる程度の調整です。これを BRIGHT にすると暗闇で光る目などの特殊効果も可能です。OFF では Unlit と同じくライト明度に追従しません。
- `ライト色の混合強度` はライト色彩に対する追従度です。0 ではライトの色彩に反応しません。値を大きくするほどライト色彩に影響するマテリアルになります。初期値 0.8 では「ライト色彩の影響は受けるが、Standard Shader と比較すると色付きが穏やか」に調整されています。
- `他の物体に影を落とす` は、SkinnedMeshRenderer の `Cast Shadows` と同様の設定項目です。チェックを外すと影を落としません。

[![Image from Gyazo](https://i.gyazo.com/e2fb497856bcdc81c22f071055e836f8.png)](https://gyazo.com/e2fb497856bcdc81c22f071055e836f8)

## Transparent Alpha

透過についての設定です。
- `アルファソース` では、透過に使用するAlpha値の参照先を指定できます。
  - MAIN_TEX_ALPHA は `Main Texture` および `Color` のAlpha値で透過します。
  - MASK_TEX_RED は `アルファマスク` のRチャンネルを参照します。
  - MASK_TEX_ALPHA は `アルファマスク` のAチャネルを参照します。
- `アルファ強度` は、透過具合の調整用です。0で透明、値が大きくなるほど不透明に近くなります。
- `フレネル強度` は、浅い角度で面をみたときの透過具合を調整します。0では調整なし、値が大きくなるほど浅い角度で不透明に近くなります。

[![Image from Gyazo](https://i.gyazo.com/c753ebb0253f1e5a8d75e8825b1fa77d.png)](https://gyazo.com/c753ebb0253f1e5a8d75e8825b1fa77d)
