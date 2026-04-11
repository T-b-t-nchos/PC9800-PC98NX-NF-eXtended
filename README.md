# [PC9800 PC98NX NF eXtended] build script

## 概要
本スクリプトは、NEC PC98 シリーズのROMファイルより、  
Nerd Fontが合成されたttfファイルを生成するスクリプトです。  

名前の由来は、「PC-98NX」シリーズと、
[N]erd Font e[X]tendedの組み合わせです。  
<sub>なお、PC-98NXとは関係ありません。あくまで名前のみです。</sub>

> [!WARNING]
> 本スクリプトはFONT.ROMを同梱していません。  
> 各自でFONT.ROMを取得して、指定のフォルダーに配置してください。

## 必要なもの
- FONT.ROM ([こちら](https://akiyuki.boy.jp/old/t98next/download.html) より、実機から抽出を行ってください。)
- aptパッケージマネージャーと、bashが使用可能なLinux環境  
(wslも可)

## 使い方
```bash
# Cloneと移動
git clone https://github.com/T-b-t-nchos/PC9800-PC98NX-NF-eXtended.git
cd PC9800-PC98NX-NF-eXtended

# FONT.ROMをコピー
cp /path/to/FONT.ROM ./rom/FONT.ROM

# 実行
chmod +x ./run.sh
./run.sh
```

## 生成されるファイル
- PC98NX-Regular.ttf
- PC98NX-Bold.ttf
- PC98NXbs-Regular.ttf
- PC98NXbs-Bold.ttf

bsがついているフォントは、"\\" (U+005C)にバックスラッシュが割り当てられているフォントです。

## ライセンス/使用するソフトウェア など
- PC-9800 は、日本電気株式会社の登録商標です。
- PC-98NX は、日本電気株式会社の登録商標です。
<br>

- 本ソフトウェアで使用されているソフトウェアは、各ソフトウェアのライセンスに基づき配布されています。
- 本ソフトウェアのライセンスについては、LICENSEを参照してください。
- 使用ソフトウェアのライセンスなどについては、NOTICEを参照してください。

