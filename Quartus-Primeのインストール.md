ちょっと詰まったので。

## Ubuntu

```
# GUIでインストールしようとするとちょっと動きが怪しい。私は `/home/eliza/.local/bin/intelFPGA_lite/18.1` にインストールした。
./setup.sh --mode text 

# libpng12.so.0をインストール
wget -q -O /tmp/libpng12.deb http://mirrors.kernel.org/ubuntu/pool/main/libp/libpng/libpng12-0_1.2.54-1ubuntu1_amd64.deb \
  && dpkg -i /tmp/libpng12.deb \
  && rm /tmp/libpng12.deb
```
