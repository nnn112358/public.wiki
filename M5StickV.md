** Semantic Segmentatio

M5StickVでセグメンテーションモデルを動かしてみた
https://shintarof.hatenablog.com/entry/2020/06/13/094057

M5StickVでセグメンテーションモデルを動かそうとして断念した話
https://shintarof.hatenablog.com/entry/2020/06/10/222353

M5StickVでSemantic Segmentationやってみた(2)

https://www.shtsno24.tokyo/2020/06/

**YOLOv3
https://github.com/zhen8838/K210_Yolo_framework
https://github.com/zhen8838/K210-yolo3

**microPython

https://docs.python.org/ja/3/library/array.html
http://docs.micropython.org/en/v1.9.3/pyboard/library/array.html

https://github.com/baorepo/mp/blob/ac5268564de44a3910e4ddde1eb9c84523f5407b/ports/k210-freertos/docs/demo.md

https://github.com/sipeed/MF1_SDK/blob/dev/projects/MF1/main/face_lib/face_cb.c
https://github.com/sipeed/MF1-User-Manual


M5stickVのバックライトを制御する

https://gist.github.com/Shinichi-Ohki/a87eaf8383cccbfd9312dd702c12de1d


https://github.com/openmv/openmv/blob/master/src/omv/img/cascade.h


mnist_keras_maixpy_colab.ipynb
https://github.com/ashitani/jupyter_examples/blob/master/mnist_keras_maixpy_colab.ipynb

Ghee Sung
https://gist.github.com/gheesung


**nncase
https://github.com/kendryte/nncase


https://qiita.com/yohachi/items/434f0da356161e82c242

```
import tensorflow as tf
converter = tf.lite.TFLiteConverter.from_keras_model_file("keras_model.h5")
tflite_model = converter.convert()
open("converted_model.tflite", "wb").write(tflite_model)
```

*** comments
maixpy-openmv-demos
https://github.com/AIWintermuteAI/maixpy-openmv-demos/blob/master/color_detection.py



---

=||
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
./Miniconda3-latest-Linux-x86_64.sh
||=


=||
conda create -n ml python=3.6 tensorflow=1.14 keras pillow numpy
conda activate ml
cd training
python ./mbnet_keras.py 
||=

=||
python ./mbnet_keras.py 
conda activate ml
python ./mbnet_keras.py 
./convert.sh  logoclassifier.h5 
||=

=||
mkdir ~/ncc
wget https://github.com/kendryte/nncase/releases/download/v0.2.0-alpha1/ncc-linux-x86_64.tar.xz
tar -Jxf ncc-linux-x86_64.tar.xz
||=

=||
 ~/ncc/ncc model.tflite model.kmodel -i tflite -o k210model --dataset dataset-all 
 ~/ncc/ncc compile model.tflite model.kmodel -i tflite -o kmodel -t k210 --dataset dataset-all 
 tflite_convert  --output_file=model.tflite --keras_model_file=logoclassifier.h5
||=

=||
#!/bin/bash
echo "Usage: ./convert.sh keras_modelxxx.h5"
name=`echo $1 | cut -d '.' -f 1`
tflite_out=$name.tflite
kmodel_out=$name.kmodel

#Adjust this
ncc_exe=~/ncc/ncc
tflite_convert_exe=tflite_convert

echo ">> Converting H5 to TFlite"
$tflite_convert_exe --keras_model_file $1 --output_file $tflite_out

echo ">> Converting TFlite to Kmodel"
$ncc_exe -i tflite -o k210model --dataset dataset-all $tflite_out ./$kmodel_out

echo ">> OK. Not if all goes well, copy $kmodel_out to scr folder"
||=
                                                               


Image Recognition With Sipeed MaiX and Arduino IDE/Micropython
https://www.instructables.com/id/Transfer-Learning-With-Sipeed-MaiX-and-Arduino-IDE/
Maix-LogoClassifier
https://github.com/andriyadi/Maix-LogoClassifier
M5-VTraining
https://github.com/MarsTechHAN/M5-VTraining

https://towardsdatascience.com/transfer-learning-using-mobilenet-and-keras-c75daf7ff299
http://www.subsubroutine.com/sub-subroutine/2016/9/30/cats-and-dogs-and-convolutional-neural-networks
https://bbs.sipeed.com/t/topic/682



---


https://gist.github.com/erukiti/c4e3189dda179a0f0b73299fb5787838

https://github.com/andriyadi/Maix-LogoClassifier
https://github.com/MarsTechHAN/M5-VTraining/blob/master/m5TrainingService.py



Sipeed M1 dock suit (Dan Dock) で手書き数字認識（mnist）を動かそうとしたら動かなかった話
https://qiita.com/Ke_N_551/items/97da1dd4d75da76bc4e4

Train, Convert, Run MobileNet on Sipeed MaixPy and MaixDuino !
https://bbs.sipeed.com/t/topic/682

【失敗談】KPUでオリジナルのモデルを楽に動かしたかった
https://qiita.com/t-sho/items/f607809c464ea5c06d69


----------------------------------

Core M5StickV
https://docs.m5stack.com/#/en/core/m5stickv

Quick Start Guide - M5StickV Guide
https://docs.m5stack.com/#/en/quick_start/m5stickv/m5stickv_quick_start

maixpy doc
https://maixpy.sipeed.com/zh/libs/standard/

sipeed github
https://github.com/sipeed

sipeed blog
http://blog.sipeed.com/

sipeed bbs
https://bbs.sipeed.com/c/maix

Sipeed Downloads
http://dl.sipeed.com/



 And here is HAR discussion. 
https://bbs.sipeed.com/t/topic/863

data model is reference from here.
http://www.ruf.rice.edu/~mobile/publications/liu08uwave.pdf

https://github.com/sipeed
https://maixpy.sipeed.com/en/advanced/compile.html
https://wiki.sipeed.com/en/maix/sdk/maixduino.html
https://maixduino.sipeed.com/en/get_started/instal...
https://github.com/sipeed/MaixPy_scripts

dl.sipeed
http://dl.sipeed.com/

リセット後に最初に見たものを1発で学習できるやつ
https://gist.github.com/ksasao/ad8fb722d45a2efa3745f34c1df28bdf


Maixduino
http://www.pwv.co.jp/~take/TakeWiki/index.php?Arduino%E5%8B%89%E5%BC%B7%E4%BC%9A%2F31-MaixDuino
https://github.com/sipeed/Maixduino
K210-yolo3
https://github.com/zhen8838/K210-yolo3

さいとてすやM5StickV
https://scrapbox.io/saitotetsuya/M5StickV

/maixpy_m5stickv
https://github.com/sipeed/MaixPy/blob/master/projects/maixpy_m5stickv/builtin_py/_boot.py


brownie
https://github.com/ksasao/brownie
brownie 1000 class (preview) 
https://github.com/ksasao/brownie/releases/tag/v1.1_1000class_preview

M5StickV_Video_Sample
https://github.com/Phonoscape/M5StickV_Video_Sample/


MaixPy_scripts EXAMPLE
https://github.com/sipeed/MaixPy_scripts


package_Maixduino_k210_index.json
http://dl.sipeed.com/MAIX/Maixduino/

Sipeed Maixduino IDEと顔認識サンプル
https://www.ekesete.net/log/?p=9204

Arduino勉強会/31-MaixDuino 
http://www.pwv.co.jp/~take/TakeWiki/index.php?Arduino%E5%8B%89%E5%BC%B7%E4%BC%9A%2F31-MaixDuino


GITHUB
https://github.com/sipeed/Maixduino



MaixPy Run 20-classes object detection based on tiny-yolov2 in 30 lines
https://bbs.sipeed.com/t/topic/683


MaixPy run face detection (tiny yolo v2)
http://blog.sipeed.com/p/675.html

Train, Convert, Run MobileNet on Sipeed MaixPy and MaixDuino !
http://blog.sipeed.com/p/680.html#more-680


from Maix import GPIO
from fpioa_manager import fm
fm.register(34, fm.fpioa.GPIOHS0, force=True)
pinout34 = GPIO(GPIO.GPIOHS0, GPIO.OUT)
pinout34.value(0)
https://twitter.com/shikarunochi/status/1150267975007473666?s=20

M5StickV で MobileNet を 動かそうとすると、標準の kfpkg に含まれる maixpy.bin が大きすぎる
https://twitter.com/ksasao/status/1149915428749074432?s=20
https://bbs.sipeed.com/t/topic/682

https://twitter.com/ksasao/status/1154776636211859456?s=20

maixpy 覚書
http://ssj.siosalt.tokyo/?p=72

