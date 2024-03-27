# 用語

## ターミナル・端末

これのこと。基本はこれで操作します。

<img width="1122" alt="%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%BC%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%83%E3%83%88_2024-03-09_11 16 02" src="https://github.com/TanoRoboRCJ/Wiki/assets/47915291/9c90d157-561b-498b-925e-d0efc61e029b">

## ルートディレクトリ

ディレクトリの一番上位階層。

```bash
cd /
```

で移動できる。

## ホームディレクトリ

ユーザー専用のディレクトリ。windowsでいうC:/Users/の中のやつ。Linuxでは

```bash
/home/tanoroborcj
```

にある。よく使うので~と表記されることもある。以下の二つは同義。

```bash
cd ~
cd /home/tanoroborcj
```

## root権限

管理者権限のこと。

# よく使うコマンド

Linuxは基本的に

```bash
コマンド オプション1 オプション2 … オプションn
```

をターミナルに打ち込んで操作する。

## cd [ディレクトリ名]

ディレクトリに移動したいときに使う

```bash
cd [行きたいディレクトリ名]
cd .. # 一個上のディレクトリに戻りたい時
cd /  # ルートディレクトリに戻りたい時
cd ~  # ホームディレクトリに戻りたい時
cd ~/documents # ホームディレクトリの中にあるdocumentsに直行したい時
```

## ls

今いるディレクトリの中身を表示する

<img width="757" alt="%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%BC%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%83%E3%83%88_2024-03-09_11 23 42" src="https://github.com/TanoRoboRCJ/Wiki/assets/47915291/1a4b1fc6-9dc3-425f-aa1f-347bfbc8f8de">

## pwd

今いるディレクトリを表示

<img width="231" alt="%E3%82%B9%E3%82%AF%E3%83%AA%E3%83%BC%E3%83%B3%E3%82%B7%E3%83%A7%E3%83%83%E3%83%88_2024-03-09_11 24 05" src="https://github.com/TanoRoboRCJ/Wiki/assets/47915291/7455f780-1aeb-46ab-a436-515346898c1a">

## sudo

管理者権限欲しいとき。無敵の将軍様になれる。