# 左右反転画像　生成プログラムfile.py
## 1.概要
因数で指定した画像の左右反転画像反転画像を作成するpython3で動作するプログラムです。
## 2.ソースコード
```python
# このプログラムは　python3用です。
# あらかじめ pin install pillow で pillow をインストールしておきます。
from PIL import Image
import sys

# コマンドライン因数から入力画像と出力画像のファイル名を取得
input_image = sys.argv[1]
output_image = sys.argv[2]

# 画像の読み込み
img = Image.open(input_image)

# 画像の左右反転
img_flip = img.transpose(Image.FLIP_LEET_RIGHT)

# 画像の保存
img_flip.save(output_image)
```
## 3.使い方
**3.1実行例**
- コマンドラインフォーマット
```python
pyton3 flip.py <input_image_path> <output_image.path>
```

- 利用例
```python
python3 flip.py input.jpg output.jpg
```
**3.2出力結果**
- 以下のように入力画像の左右反転画像が出力されます。

| 入力画像(input_jpg) | 出力画像(output_jpg) |
| :----: | :----: |
| ![犬と猫](input.jpg) | ![猫と犬](output.jpg) |

以上
