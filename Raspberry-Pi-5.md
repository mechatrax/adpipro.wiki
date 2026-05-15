## 概要
Raspberry Pi 5 上での ADPi Pro の動作状況をまとめています。  
社内で継続的に動作検証を行っており、安定して動作することを確認しています。  
なお、特定のソフトウェア環境での動作に制限があります。詳細は以下をご覧ください。  

## ハードウェア

ハードウェアに起因する問題は確認されていません。  

## ソフトウェア

### 動作確認済み環境

[Raspberry Pi OS Lite](https://www.raspberrypi.com/software/operating-systems/)
> Release date: May 13th 2025  
System: 32-bit / 64-bit  
Kernel version: 6.12  
Debian version: 12 (bookworm)  

### 32-bit 環境での注意点
Raspberry Pi 5 は、64-bit カーネルのみをサポートしており、32-bit カーネルを使用できません。  
そのため、32-bit 環境上で 64-bit カーネル向けのモジュールをクロスコンパイルする必要があります。  
しかしながら、Raspberry Pi OS 32-bit では adpi-dkms パッケージ中でクロスコンパイルすることが困難です。  
よって、32-bit 環境での IIO サブシステムの利用は非対応としています。  

32-bit 環境を使用する場合は、[SPI パッケージ](https://github.com/mechatrax/adpipro/wiki/%E3%83%91%E3%83%83%E3%82%B1%E3%83%BC%E3%82%B8#1-spi-%E3%82%92%E5%88%A9%E7%94%A8%E3%81%99%E3%82%8B%E5%A0%B4%E5%90%88)の利用をご検討ください。  

### 64-bit 環境での注意点
特筆すべき問題は確認されていません。  

## 他製品の動作確認状況

4GPi は[こちら](https://github.com/mechatrax/4gpi/wiki/Raspberry-Pi-5)

slee-Pi 3 は[こちら](https://github.com/mechatrax/slee-pi3/wiki/Raspberry-Pi-5)
