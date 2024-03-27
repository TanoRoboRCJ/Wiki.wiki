# 前提

環境混ざると最悪なのでDocker, Docker Desktop入れてください。VictimDetectionリポジトリはすでにClone済みの前提

# 環境

基本Dockerだからあんまり関係ないと思うけど一応載せておく。そのうちWindowsでも動くことを確認したい。

```bash
shirokuma89dev@shiro89dev.local
-------------------------------
OS: macOS 14.2.1 23C71 arm64
Host: Mac14,2
Kernel: 23.2.0
Uptime: 21 days, 18 hours, 38 mins
Packages: 138 (brew)
Shell: zsh 5.9
Resolution: 1710x1112
DE: Aqua
WM: Quartz Compositor
WM Theme: Blue (Light)
Terminal: iTerm2
Terminal Font: UDEVGothic35NFLG-Regular 16
CPU: Apple M2
GPU: Apple M2
Memory: 4780MiB / 24576MiB
```

# Docker環境構築

## 初回の時

VictimDetectionディレクトリで、とりあえずDockerコンテナをプルする。

```bash
% docker pull sipeed/k210_build
```

プルしたコンテナを起動する。

```bash
% docker run -it --name MaixPy -v `pwd`:/maixpy sipeed/k210_build /bin/bash
```

## 2回目以降

AttachするだけでOK

```bash
docker attach MaixPy
```

😢 **ハマった時は？**
多分Dockerのアプリが起動していないだけなので、一旦メニューバーを確認✅

# ツールチェーンのインストール

初回のみでOK

```bash
pip3 install -r maixpy/requirements.txt
wget http://dl.cdn.sipeed.com/kendryte-toolchain-ubuntu-amd64-8.2.0-20190409.tar.xz
cp ./kendryte-toolchain-ubuntu-amd64-8.2.0-20190409.tar.xz /opt
cd /opt
tar -xvf kendryte-toolchain-ubuntu-amd64-8.2.0-20190409.tar.xz
```

# ビルドの設定

まずM5StickVのところに移動する。ビルドの初期設定を済ませる。

```bash
cd /maixpy/projects/maixpy_m5stickv
python3 project.py --toolchain /opt/kendryte-toolchain/bin --toolchain-prefix riscv64-unknown-elf- config
python3 project.py clean_conf
```

ビルドの設定やファームウェアの詳細をいじるときはこちら。ファームを軽くしたい時とかにやるといい。

```bash
python3 project.py menuconfig
```

<img width="1122" alt="スクリーンショット 2023-12-20 2 41 52" src="https://github.com/TanoRoboRCJ/Wiki/assets/47915291/0ed3a626-80cc-4d87-af64-e53b3df26496">


## ✅ **WS2812Bを使うためには以下の二つの設定が必要。**

Components configuration →

Enbale micropython component　Micropython configurations  →

Modules configurations → Enable Ws2812

Components configuration →

Enable drivers component　Drivers configuration  →

WS2812 → Enable

## 🗑️ **Micropython configurationsのオフにしていいやつ**

- Enable MaixPy IDE protocol support
- Set double buffer for sensor(camera)
- Enable Ws2812
以外の全て

最後にビルドする。このコマンドを実行すると

`/VictimDetection/MaixPy/projects/maixpy_m5stickv`

下にファームウェアがビルドされるはず。

```bash
$ python3 project.py build
```

# アップロード

これはDocker上ではないところで。

[[Kflash(CLI操作)とMaixPy IDEでUnitV AI Cameraの環境構築 - Qiita](https://qiita.com/shirokuma89dev/items/76c18d5aabd26c613d3f)](https://qiita.com/shirokuma89dev/items/76c18d5aabd26c613d3f)

```bash
kflash -b 1500000 -B goE -S ./projects/maixpy_m5stickv/build/maixpy.bin
```

# ファームを改造したい時

とりあえず_bootpyのバーナーをいじれば改造版が書き込めているか確認できる。

# 暫定メモ

内容の正確性は保証しません

- 起動時に./components/micropython/port/src/maixpy_main.cが動いているっぽい
- カメラ系の処理は./components/micropython/port/src/omv/ov7740.c