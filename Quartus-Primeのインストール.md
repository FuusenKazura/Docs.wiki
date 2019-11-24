- QuartusはHDLを回路情報に変換したり、書き込んだりできるツールチェイン
- AlteraのFPGAはコレを使ってコードを書き込む

## Ubuntu 

### Quartus Prime Liteのインストール
 
- [ここ](http://fpgasoftware.intel.com/18.1/?edition=lite&platform=linux)からダウンロードした。
- GUIでインストールしようとするとちょっと動きが怪しいのでテキストモードでインストール。
- 私は `/home/eliza/.local/bin/intelFPGA_lite/18.1` にインストールした。
- いい感じにパスを通そう

```bash
./setup.sh --mode text 
```

### libpng12.so.0

- このままでは必要なライブラリが欠けていたのでlibpng12.so.0をインストール
- libpng12.so.0をインストール
- [ここ](https://askubuntu.com/questions/978294/how-to-fix-libpng12-so-0-cannot-open-shared-object-file-no-such-file-or-direc)を参照した。

```bash
wget -q -O /tmp/libpng12.deb http://mirrors.kernel.org/ubuntu/pool/main/libp/libpng/libpng12-0_1.2.54-1ubuntu1_amd64.deb \
  && dpkg -i /tmp/libpng12.deb \
  && rm /tmp/libpng12.deb
```
