UnlitWF にはマテリアルの設定・調整を行う Unity 拡張ツールが同梱されています。


# 各ツールの起動方法

マテリアルを右クリックして `UnlitWF Material Tools` から各ツールを起動してください。

[![Image from Gyazo](https://i.gyazo.com/6e7cb7c145013ea13cd86cebf18ef791.png)](https://gyazo.com/6e7cb7c145013ea13cd86cebf18ef791)

なお、メニューはデフォルトで英語表記です。日本語表記にはUnityメニューの `Tools` → `UnlitWF` → `メニューの言語を日本語にする` から変更することができます。

[![Image from Gyazo](https://i.gyazo.com/5fd018aa558a3fcdf0175b35c0a6cdee.png)](https://gyazo.com/5fd018aa558a3fcdf0175b35c0a6cdee)

# マテリアル変換系ツール

## Convert UnlitWF material / UnlitWFのマテリアルに変換する

UnlitWF/UnToon のシェーダ **ではない** シェーダを用いているマテリアルを、UnlitWF/UnToon のシェーダに切り替えます。既に UnlitWF のシェーダを使用しているマテリアルは変更されません。
他シェーダからの一括変更や、InternalErrorShader からの復旧にご利用ください。

## Change Mobile shader / モバイル向けシェーダに変換する

マテリアルに使われているシェーダが VRC Quest (ワールド) で動作しないシェーダである場合は、VRC Quest でも動作するシェーダに一括変更します。
既に VRC Quest で動作するシェーダの場合、およびマテリアルが UnlitWF のシェーダではない場合は何もしません。

## Switch DebugView Shader / DebugViewシェーダに切り替える

マテリアルを一時的にデバッグ用シェーダへ変更します。なお、この機能はマテリアルのコンテキストメニュー(Inspectorの歯車マーク)からも呼び出すことができます。

[![Image from Gyazo](https://i.gyazo.com/e16cf2a8112af1d3af991571436ce3ba.png)](https://gyazo.com/e16cf2a8112af1d3af991571436ce3ba)

DebugView では UV や法線など様々な数値を可視化できます。

[![Image from Gyazo](https://i.gyazo.com/bdb9c6da597708fb10a6065828aa16a7.png)](https://gyazo.com/bdb9c6da597708fb10a6065828aa16a7)

シェーダを元に戻すときには `Switch Prev Shader` ボタンを押してください。元のシェーダへと切り替わります。
元のシェーダは UnlitWF/UnToon だけでなく、StandardShader や他シェーダからも切り替え・切り戻し可能です。ご活用ください。

[![Image from Gyazo](https://i.gyazo.com/89e5825fb86399bbaa84017a642fc2fa.png)](https://gyazo.com/89e5825fb86399bbaa84017a642fc2fa)



# マテリアル編集系ツール

## CleanUp material property / マテリアルのクリンナップ

マテリアル内の未使用の設定を消去します。不要なテクスチャ参照や無効化された機能などのクリーンナップにご利用ください。

[![Image from Gyazo](https://i.gyazo.com/e268bc60fa7647edcef162a383a90efd.png)](https://gyazo.com/e268bc60fa7647edcef162a383a90efd)

これと同じ機能が、マテリアルの Inspector 最下部からも利用できます。`マテリアルから不要データを削除` を選択してクリーンナップできます。

[![Image from Gyazo](https://i.gyazo.com/a638eeff96ff9a2d6bf56f4bcd2aaab7.png)](https://gyazo.com/a638eeff96ff9a2d6bf56f4bcd2aaab7)

なお、VRRCSDK3_Avatar にてアバターをビルドする際は、アバターに使用されたマテリアルが自動でクリンナップされます。


## Copy material property / マテリアル設定値のコピー

コピー元マテリアルからコピー先マテリアルへ、プロパティ値をコピーします。コピー範囲は機能ごとに指定できます。異なるシェーダ間の値のコピーも可能です。

[![Image from Gyazo](https://i.gyazo.com/6aa75ba9f6137718dd8351d1da8012c3.png)](https://gyazo.com/6aa75ba9f6137718dd8351d1da8012c3)


## Reset material property / マテリアル設定値のリセット

マテリアルのプロパティ値を初期化する際に使用します。

[![Image from Gyazo](https://i.gyazo.com/f982df12f52127cf117edcf8bfc74b03.png)](https://gyazo.com/f982df12f52127cf117edcf8bfc74b03)


## Migration material / マテリアルを最新に変換する

マテリアルが古いバージョンの UnlitWF/UnToon で作成されていた場合に、新しいバージョンへとマイグレーションします。
古いバージョンのプロパティ値が保存されていない場合はマテリアルは変更されません。

[![Image from Gyazo](https://i.gyazo.com/01baadd05228d7701073382b52f8ba37.png)](https://gyazo.com/01baadd05228d7701073382b52f8ba37)

このツールで行う変更は、シェーダのインスペクタで「このマテリアルは古いバージョンで作成されたようです。最新版に変換しますか？」に **Fix Now** した場合と同じ変更です。このツールでは複数マテリアルを一括選択して変更するために用意されています。

[![Image from Gyazo](https://i.gyazo.com/41630c44caf1cd741fb7fce16e3f53a0.png)](https://gyazo.com/41630c44caf1cd741fb7fce16e3f53a0)
