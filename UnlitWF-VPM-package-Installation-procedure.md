# UnlitWFのVPM版パッケージ導入手順

UnlitWFをVPMリポジトリ経由でプロジェクトにインポートする手順をご案内します。
1. リポジトリをVCCに追加する
2. UnlitWF Shader をプロジェクトに追加する

## アバター製作者様へのご案内
UnlitWFのインポート手順を他者に伝える場合、このページのURLをご案内いただけると便利です。

# step by step

## 1. リポジトリをVCCに追加する

UnlitWF Shader を配布しているVPMリポジトリをVCCに追加します。

[Add Repository To VCC](https://whiteflare.github.io/vpm-repos/addrepos.html) を開いてください。VCCが起動し、リポジトリ追加のダイアログが表示されます。

![image](https://user-images.githubusercontent.com/44968974/236151861-74eea7f2-d416-4c7b-a6d8-28c749c9d500.png)

`I Understand, Add Repository` ボタンを押すとVCCにリポジトリが追加されます。

すでに追加済みの場合は次のようにエラーが出ますが、この場合は追加が済んでいるので後続の手順に進んでください。

![image](https://user-images.githubusercontent.com/44968974/236152437-2d764a8a-0bea-409f-a785-6cbd09656a83.png)

## 2. UnlitWF Shader をプロジェクトに追加する

VCCにて追加先のプロジェクトの `Manage Project` に進みます。

![image](https://user-images.githubusercontent.com/44968974/236153719-ae5fc4e6-7883-4461-8156-619332d63782.png)

`UnlitWF Shader` の右側の `+` ボタンを押すと、パッケージがプロジェクトに追加されます。

![image](https://user-images.githubusercontent.com/44968974/236154067-034a3545-cd9b-4148-aa44-ce4af511c065.png)

このとき `UnlitWF TexturePack` も同時に追加されます。UnlitWF Shader の Installed Version が `Not Installed` から具体的なバージョン番号に変化すれば導入完了です。

![image](https://user-images.githubusercontent.com/44968974/236155113-46fa0c81-b67d-4191-b8e6-e4cbac9bb886.png)

