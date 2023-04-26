**MC Particle Proをインストールし、翻訳を日本語にしている前提で話を進めます。**

3DViewを開き、 Nキー を押し、Nパネルを表示します。
MCPという右のNパネルが表示されていることを確認します。

その後、パーティクルとしてエクスポートしたいオブジェクトを選択します。
特に理由がなければ、最初に表示されている四角形の**メッシュタイプのオブジェクト**を選択しましょう。
![Blender1](https://user-images.githubusercontent.com/39670701/234480716-82fb146f-cde4-453e-ba21-cd257973d72e.png)


次に**オブジェクトモード時の**NパネルのMCP内の「MC In-Output」メニューのサブメニューの「Export」を開き、
**混合パーティクル書き出し**というボタンを押します。
この時オブジェクトを何も選択していないと**オブジェクトを選択して下さい**と表示され、ボタンが表示されません。
![Blender2](https://user-images.githubusercontent.com/39670701/234481300-799f68ae-8cbb-490d-af07-827c1623c7ab.png)


ボタン押すと、クリップボードに以下のようなコマンドが保存され、 Ctrl+V で任意の場所にコマンドを貼り付けることが出来ます。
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

もう少し工夫したい方はここから少し発展させ、四角形に見えるようにしてみましょう。
方法としてはいくつかありますが、まずは先程の四角形のオブジェクトを選択し、 TABキー を押す事でエディットモードに入ります。
エデイットモード時でないと表示されないボタンを確認できると思います。
![Blender3](https://user-images.githubusercontent.com/39670701/234483012-2aa1ea2f-a65c-4d3a-bbec-aab13d3b3943.png)

上記の画像の位置にある**面を削除**を押す事で、面が削除され、骨組みのような状態になったかと思います。
その後 辺と点だけになった四角形をAキーを押すことで全体選択し、その後以下の画像の場所にある**細分化**を実行してみましょう。
![Blender4](https://user-images.githubusercontent.com/39670701/234484278-dfb24016-7251-47a7-ba61-28d415803270.png)

F9キー を押して実行したオペレーターメニューを呼び出すか、左下のオペレーターメニューを使用し、細分化の比率を調整してみましょう。
(画像では細分化を5にしています)
![Blender5](https://user-images.githubusercontent.com/39670701/234485287-bb5ba8bf-aee7-4310-b57d-ad9f71ab2816.png)


その後 TABキー を押し、オブジェクトモードに戻り、再度「MC In-Output」メニューのサブメニューの「Export」を開き、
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

では今度はこの制作した四角を Gキー で移動したり、 Rキー で回転させ、その状態で
混合パーティクル書き出しというボタンを押してみて下さい。
オブジェクトの回転や移動に応じてパーティクルの生成位置が変化しているのがわかりますね？

これにてMC Particle Proの大まかな仕組みとエクスポートの仕方については凡そは理解できたと思います。