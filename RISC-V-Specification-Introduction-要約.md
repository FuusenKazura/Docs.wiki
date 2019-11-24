# RV32I Ver2.1

- 原文はRISC-V Specification <https://riscv.org/specifications/#>
- 私が必要そうなところだけ要約したものなので、足りない情報があれば原典を当たって欲しい。
- たまに英文を生で引用してるのは翻訳するのがめんどくさかったところ、下に日本語で要約を書いた。
- 訳は怪しい

# Memory

- A RISC-V hart has a single byte-addressable address space of 2^XLENbytes for all memory accesses.Awordof memory is defined as 32 bits (4 bytes). Correspondingly, ahalfwordis 16 bits (2 bytes), adoublewordis 64 bits (8 bytes), and aquadwordis 128 bits (16 bytes). The memory address space iscircular, so that the byte at address 2^XLEN−1 is adjacent to the byte at address zero. Accordingly,memory address computations done by the hardware ignore overflow and instead wrap roundmodulo 2^XLEN.
    - RISC-Vは最小で8bitアクセス(MIPSと同じ)
    - メモリ空間は円形であるため、アドレスのオーバーフローはmod 2^XLENで行う

# Base Instruction-Length Encoding

- The base RISC-V ISA has fixed-length 32-bit instructions that must be naturally aligned on 32-bitboundaries.  However, the standard RISC-V encoding scheme is designed to support ISA extensionswith variable-length instructions, where each instruction can be any number of 16-bit instructionparcelsin length and parcels are naturally aligned on 16-bit boundaries.  The standard compressedISA extension described in Chapter 16 reduces code size by providing compressed 16-bit instructionsand relaxes the alignment constraints to allow all instructions (16 bit and 32 bit) to be aligned onany 16-bit boundary to improve code density.
    - 命令は16bitか32bitで整列
    - 原典16章に圧縮16bit命令についての定義がある、これをつかうとメモリ空間あたりの命令密度を向上できる。
    - 後述のB形式命令が16bit単位でアクセスできるのはこのため。

# RV32I

![RISC-V base unprivileged integer register state.](https://i.imgur.com/KFIyBMo.png)

- RV32IはRISC-Vの複数あるうちの一番基本の命令セット、ここにオプションを積んでいって拡張していく。Iは多分Integer(整数)のI。
- RV32Iでは `XLEN=32` として考える。
- Register x0は常に `0`
- 余談
    - 大体のユーザはx1をリターンアドレス, x5を代替リンクレジスタ、x2をスタックポインタとして扱う。
    - 圧縮16bit命令はx1をリターンアドレス、x2をスタックポインタとして使うように設計されている。
    - パタへネにレジスタを何に使うかの慣例の表があったのであれを引用したい。

# 拡張について

- F, D, Q, L拡張(Float, Double, Quad, L?)
    - 浮動小数命令を追加、ボスがクソめんどくさいっていってたからあんまりやる気がない。やるならソフト的に実装しても良いかも。
- C拡張(Compact)
    - 16bit命令を追加、ほとんどの命令はコレに圧縮できるのでメモリあたりの命令密度が上がって良いらしい。
- M拡張(Multiplex)
    - 乗除命令を追加、Out-of-Orderでやるなら追加してもいいかも。
- A拡張(Atomic)
    - アトミックな操作を追加、OSを積むか複数のhartsを積むならほしい。
- V拡張(Vector)
    - ヴェクトル演算ができる。SIMD命令みたいなのだけど、固定長じゃない点がちょっとちがう。RVVって言うらしい。
- B拡張(Bit)
    - Bit操作ができる。
- ほか多数

- ちなみに、RustはTier2(ビルドの保証)に `riscv32imac`, `riscv32imc`, `riscv64gc`, `riscv64imac`, Tier3(ビルドできるか分からん)に `riscv32i` のバックエンドが存在している。(バイナリを一応生成できる。)
