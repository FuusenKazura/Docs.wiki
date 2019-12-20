## Chisel/FIRRTL

- Chiselの位置づけは複雑だけど、高位合成系ではなくどちらかというとVerilogトランスパイラ。いろいろメリットはあるけど、わたしは強力なモジュールシステムの存在がうれしい。
- FIRRTLはVerilogを出力する上でのバックエンドと中間表現を指す。今回は意識しなくて良いのかな？
- だいたいはChisel公式のWikiを読めば解決するはず。
- [公式サイト](https://www.chisel-lang.org/)
- [API Documentation](https://www.chisel-lang.org/api/latest/)
- [Wiki](https://github.com/freechipsproject/chisel3/wiki/Short-Users-Guide-to-Chisel)

## Cheatsheet

公式がチートシートを出してるので、アレなんだったっけ？ってときに使うといい。

- [Cheatsheet](https://github.com/freechipsproject/chisel-cheatsheet/releases/latest/download/chisel_cheatsheet.pdf)

## Tips

- 出力ポートはどの条件時にも出力があるようにする
- 出力にVecを混ぜるとおかしな出力を出す時がある、気をつけよう
- 出力が使用されないなど条件によっては最適化により生成物からモジュールがごっそり削除されていたりする。テストを書こう。
- Chiselは同一パッケージ内にChisel2のモジュールとchisel3のパッケージが混在しているので、IDEの補完を雑にやると面倒なエラーが出る。気をつけよう。
- Chiselの生成したVerilogのコードは「論理合成したら動かなくなった〜TT」みたいなことが起こりづらくてうれしい
- `chisel3.util` 以下に使い勝手の良いモジュールが定義されているので、目を通しておくと良いかも