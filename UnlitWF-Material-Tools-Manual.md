UnlitWF にはマテリアルの設定・調整を行う Unity 拡張ツールが同梱されています。


# 各ツールの起動方法

ツールはメニューの `Tools` → `UnlitWF` から起動できます。
また、Project の右クリックメニューからも起動できます。マテリアルを選択して起動すると、選択したマテリアルが予め設定された状態でツールウィンドウが開きます。

[![Image from Gyazo](https://i.gyazo.com/764213c1ba2a0afaebce3f9911029e27.png)](https://gyazo.com/764213c1ba2a0afaebce3f9911029e27)


# CleanUp material property

マテリアル内の未使用の設定を消去します。不要なテクスチャ参照や無効化された機能などのクリーンナップにご利用ください。

[![Image from Gyazo](https://i.gyazo.com/b5e20899163fe7a64b87913cc385618a.png)](https://gyazo.com/b5e20899163fe7a64b87913cc385618a)


# Copy material property

コピー元マテリアルからコピー先マテリアルへ、プロパティ値をコピーします。コピー範囲は機能ごとに指定できます。
コピー先は同時に複数指定することができます。ツールを開く際に選択したマテリアルはコピー先にセットされるため「このマテリアルに他から値をコピーしたい」といった際にご利用ください。

[![Image from Gyazo](https://i.gyazo.com/8d6d3a83063b4ac8e0c052438178e14f.png)](https://gyazo.com/8d6d3a83063b4ac8e0c052438178e14f)


# Reset material property

マテリアルのプロパティ値を初期化する際に使用します。

[![Image from Gyazo](https://i.gyazo.com/a5192b72efa70781ad2506191baadc71.png)](https://gyazo.com/a5192b72efa70781ad2506191baadc71)


# Migration material

マテリアルが古いバージョンの UnlitWF/UnToon で作成されていた場合に、新しいバージョンへとマイグレーションします。
古いバージョンのプロパティ値が保存されていない場合はマテリアルは変更されません。

[![Image from Gyazo](https://i.gyazo.com/c18c8a09a95b42601ec8c2d848ea7f70.png)](https://gyazo.com/c18c8a09a95b42601ec8c2d848ea7f70)

このツールで行う変更は、シェーダのインスペクタで「このマテリアルは古いバージョンで作成されたようです。最新版に変換しますか？」に **Fix Now** した場合と同じ変更です。このツールでは複数マテリアルを一括選択して変更するために用意されています。

[![Image from Gyazo](https://i.gyazo.com/41630c44caf1cd741fb7fce16e3f53a0.png)](https://gyazo.com/41630c44caf1cd741fb7fce16e3f53a0)
