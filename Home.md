# 開発ノート

## サーボモータデバイスID取得

参考: Raspberry Pi でI2C: 温度センサーを使う - 猫ぱーんち！ http://d.hatena.ne.jp/penkoba/20131215/1387119945

```
$ sudo /usr/sbin/i2cdetect -y 0
```
or
```
$ sudo /usr/sbin/i2cdetect -y 1
```


## ライブラリ等セットアップ方法

```
$ sudo apt-get install i2c-tools
$ npm install i2c
$ npm install pca9685
```


## SG-90 パルス

![SG-90_pulse.jpg](https://raw.githubusercontent.com/nikken7101/susuwatari/master/images/SG-90_pulse.jpg)


## チャネルマッピング

![channel_mapping.jpg](https://raw.githubusercontent.com/nikken7101/susuwatari/master/images/channel_mapping.jpg)


## オーディオ (音声入力) セッティング

![audio_setting.jpg](https://raw.githubusercontent.com/nikken7101/susuwatari/master/images/audio_setting.jpg)