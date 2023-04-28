**MC Particle Proをインストールし、翻訳を日本語にしている前提で話を進めます。**
MC Particle Proの大まかなエクスポートの仕方について解説をしたいと思います。

STEP1：3DViewを開き、 Nキー を押し、Nパネルを表示します。
MCPという右のNパネルが表示されていることを確認します。

STEP2：パーティクルとしてエクスポートしたいオブジェクトを選択します。
特に理由がなければ、最初に表示されている四角形の**メッシュタイプのオブジェクト**を選択しましょう。
![Blender1](https://user-images.githubusercontent.com/39670701/235069639-b534fda4-d716-4512-b875-b42daa2bac75.png)



STEP3：オブジェクトモード時の**NパネルのMCP内の「MC In-Output」メニューのサブメニューの「Export」を開き、
**混合パーティクル書き出し**というボタンを押します。

注意：
この時オブジェクトを何も選択していないと**オブジェクトを選択して下さい**と表示され、ボタンが表示されません。
![Blender2](https://user-images.githubusercontent.com/39670701/235069677-b1485815-c503-4b99-bd50-d0a06903e173.png)



STEP4：ボタン押すと、クリップボードに以下のようなコマンドが保存され、 Ctrl+V で任意の場所にコマンドを貼り付けることが出来ます。
```
# Collection--Cube
particle end_rod ^-1.0 ^1.0 ^1.0 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^-1.0 ^-1.0 ^1.0 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^-1.0 ^1.0 ^-1.0 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^-1.0 ^-1.0 ^-1.0 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^1.0 ^1.0 ^1.0 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^1.0 ^-1.0 ^1.0 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^1.0 ^1.0 ^-1.0 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^1.0 ^-1.0 ^-1.0 0.0 0.0 0.0 0.5 1 normal
```

このコマンドをデータパック内の.mcfunctionに貼り付け、実行することで
パーティクルの落とし込みは完了です。

ただ実際にマインクラフトに読み込ませ、実行してみるとわかりますが、
これだけでは８点のしかない為、**立体的な四角形としては見えにくい**と思います。

STEP5：もう少し工夫したい方はここから少し発展させ、四角形に見えるようにしてみましょう。
方法としてはいくつかありますが、まずは先程の四角形のオブジェクトを選択し、 TABキー を押す事でエディットモードに入ります。
エデイットモード時でないと表示されないボタンを確認できると思います。
上記の画像の位置にある**辺を細分化**を押す事で、辺のみがカットされ、細分化されたと思います。
![Blender3](https://user-images.githubusercontent.com/39670701/235069765-236ae35f-b9a9-4ee2-95c7-c739284b93c8.png)


STEP6：F9キー を押して実行したオペレーターメニューを呼び出すか、左下のオペレーターメニューを使用し、細分化の比率を調整してみましょう。
(画像では細分化を5にしています)
![Blender4](https://user-images.githubusercontent.com/39670701/235069989-5fe1f8cb-0c08-46f9-9074-b67736e747fe.png)




STEP7： TABキー を押し、オブジェクトモードに戻り、再度「MC In-Output」メニューのサブメニューの「Export」を開き、
混合パーティクル書き出しというボタンを押してみた結果、以下のコマンドが書き出されたと思います。
```
# Collection--Cube
particle end_rod ^-1.0 ^1.0 ^1.0 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^-1.0 ^-1.0 ^1.0 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^-1.0 ^1.0 ^-1.0 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^-1.0 ^-1.0 ^-1.0 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^1.0 ^1.0 ^1.0 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^1.0 ^-1.0 ^1.0 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^1.0 ^1.0 ^-1.0 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^1.0 ^-1.0 ^-1.0 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^1.0 ^-1.0 ^0.67 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^1.0 ^-1.0 ^0.33 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^1.0 ^-1.0 ^-0.0 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^1.0 ^-1.0 ^-0.33 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^1.0 ^-1.0 ^-0.67 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^-0.67 ^-1.0 ^1.0 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^-0.33 ^-1.0 ^1.0 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^0.0 ^-1.0 ^1.0 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^0.33 ^-1.0 ^1.0 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^0.67 ^-1.0 ^1.0 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^-1.0 ^0.67 ^1.0 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^-1.0 ^0.33 ^1.0 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^-1.0 ^-0.0 ^1.0 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^-1.0 ^-0.33 ^1.0 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^-1.0 ^-0.67 ^1.0 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^1.0 ^-0.67 ^-1.0 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^1.0 ^-0.33 ^-1.0 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^1.0 ^0.0 ^-1.0 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^1.0 ^0.33 ^-1.0 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^1.0 ^0.67 ^-1.0 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^-1.0 ^0.67 ^-1.0 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^-1.0 ^0.33 ^-1.0 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^-1.0 ^-0.0 ^-1.0 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^-1.0 ^-0.33 ^-1.0 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^-1.0 ^-0.67 ^-1.0 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^1.0 ^0.67 ^1.0 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^1.0 ^0.33 ^1.0 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^1.0 ^-0.0 ^1.0 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^1.0 ^-0.33 ^1.0 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^1.0 ^-0.67 ^1.0 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^-0.67 ^1.0 ^-1.0 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^-0.33 ^1.0 ^-1.0 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^0.0 ^1.0 ^-1.0 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^0.33 ^1.0 ^-1.0 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^0.67 ^1.0 ^-1.0 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^-1.0 ^1.0 ^0.67 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^-1.0 ^1.0 ^0.33 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^-1.0 ^1.0 ^-0.0 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^-1.0 ^1.0 ^-0.33 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^-1.0 ^1.0 ^-0.67 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^0.67 ^-1.0 ^-1.0 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^0.33 ^-1.0 ^-1.0 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^-0.0 ^-1.0 ^-1.0 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^-0.33 ^-1.0 ^-1.0 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^-0.67 ^-1.0 ^-1.0 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^1.0 ^1.0 ^-0.67 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^1.0 ^1.0 ^-0.33 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^1.0 ^1.0 ^0.0 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^1.0 ^1.0 ^0.33 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^1.0 ^1.0 ^0.67 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^0.67 ^1.0 ^1.0 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^0.33 ^1.0 ^1.0 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^-0.0 ^1.0 ^1.0 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^-0.33 ^1.0 ^1.0 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^-0.67 ^1.0 ^1.0 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^-1.0 ^-1.0 ^-0.67 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^-1.0 ^-1.0 ^-0.33 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^-1.0 ^-1.0 ^0.0 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^-1.0 ^-1.0 ^0.33 0.0 0.0 0.0 0.5 1 normal
particle end_rod ^-1.0 ^-1.0 ^0.67 0.0 0.0 0.0 0.5 1 normal

```

簡易的ではありますが、
点と点の間の数の頂点を調整することでマインクラフトに四角いパーティクルを落とし込むことが出来ました。

STEP8：今度はこの制作した四角を Gキー で移動したり、 Rキー で回転させ、その状態で
混合パーティクル書き出しというボタンを押してみて下さい。
このようにオブジェクトの位置や、回転方向を調整することで簡易的にパーティクルの生成座標を調整出来ます。