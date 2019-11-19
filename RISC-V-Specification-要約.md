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

# RV32I ISA

![](https://i.imgur.com/A1IdidK.png)

- All are a fixed 32 bits in length and must be aligned on a four-byte boundary in memory.
- RV32I ISAはベースに4つの命令タイプがある: R/I/S/U
- The RISC-V ISA keeps the source (rs1andrs2) and destination (rd) registers at the same positionin all formats to simplify decoding. Except for the5-bit immediates used in CSR instructions(Chapter 9), immediates are always sign-extended, and are generally packed towards the leftmostavailable bits in the instruction and have been allocated to reduce hardware complexity. In partic-ular, the sign bit for all immediates is always in bit 31 of the instruction to speed sign-extensioncircuitry.
    - immが散り散りになってるのは回路を簡単にするため、おかげでどの形式でもrd, rs, rtの位置を固定できた。(うれしいね)

![RISC-V base instruction formats showing immediate variants](https://i.imgur.com/pXWGJKt.png)

- Similarly, the only difference between the U and J formats is that the 20-bit immediate is shiftedleft by 12 bits to form U immediates and by 1 bit to form J immediates.  The location of instructionbits in the U and J format immediates is chosen to maximize overlap with the other formats andwith each other.
    - B形式命令はimmの最下位bit(imm[0])がないため、条件分岐命令は16bitごとのアクセスになる。(MIPSはわざわざハードウェアでシフトしてたけど、RISC-Vだとその必要はない。)

## 整数:レジスタ-即値命令(Integer Register-Immediate Instructions)

- I形式

![addi, sltiu, alti, andi, ori, xori](https://i.imgur.com/laP8z1E.png)

- addi: `rd = rs1 + extend(imm[11:0])`
- sltiu: `rd = if rs1 < imm[11:0] then 1 else 0` (set less than immediate) 
- slti: `rd = if rs1 < extend(imm[11:0]) then 1 else 0`
- andi, ori, xori: `rd = rs1 & extend(imm[11:0])`

![slli, srli, srai](https://i.imgur.com/aMtUpO0.png)

- slli: `rd = rs1 << imm[4:0]` (論理左シフト)
- srli: `rd = rs1 >> imm[4:0]` (論理右シフト)
- srai: `rd= rd >>> imm[4:0]` (算術右シフト)

![lui, auipc](https://i.imgur.com/V4Zz7UJ.png)

- lui: `rd = {imm[31:12], 12'h000}` (load upper immediate)
- auipc: `rd = pc + {imm[31:12], 12'h000}` (add upper immediate to pc)

`auipc` 命令キモくない？

## 整数: レジスタ-レジスタ即値命令(Integer Register-Register Operations)

- R形式

![add, sub, slt, sltu, and, or, xor, sll, srl, sra](https://i.imgur.com/JsVi7dZ.png)

- add, sub: `rd = rs1 + rs2`
- slt, sltu: `rd = if rs1 < rs2 then 1 else` (set less then)
- and, or, xor: `rd = rs1 | rs2`
- sll, srl: `rd = rs1 << rs2` (logical left shift, 論理シフト)
- sra: `rd = rs1 >>> rs2` (arithmetic right shift, 算術シフト)

`sll, srl, sra` 命令のrs2は下5bitしか読まれない(5bitで0-31を表現できるため)

## NOP命令

- I形式

![NOP](https://i.imgur.com/XdTecmN.png)

- nop: addi x0 x0 0に等価

## 転送制御命令(Control Transfer Instructions)

### 無条件jump

- x1: return addr, x5: alternate linkレジスタ推奨
- ±1MiBの範囲でのJumpが可能
- Jump And Linkは呼びだし元のアドレスをrdに格納する命令で、関数呼び出し等に使う。
- The JAL and JALR instructions will generate an instruction-address-misaligned exception if thetarget address is not aligned to a four-byte boundary.
- ~~return-stack address(RAS)を実装する場合~~
    - ~~jal命令で使われたrdがx1かx5の時、return-address stack(RAS)にpush/popする必要があります。~~
    - ~~jalr命令は以下の表のとおりにRASにpush/popする必要があります。~~

![jalr, RAS](https://i.imgur.com/HMuaduP.png)

### Jump And Link

- J形式

![jal](https://i.imgur.com/J6zYFxB.png)

- jal: `rd = pc + 4; pc = extend(imm)` (jump and link)

- J形式が採用している1bitのシフトの存在を忘れずに

### Registered Jump And Link 

- I形式

![jalr](https://i.imgur.com/v5khksv.png)

- jalr: `rd = pc + 4; pc = rs1 + extend(imm)`

### 条件jump命令

- B形式命令なので±4KiBの範囲でのJumpが可能

![beq, bne, blt(u), bge(u)](https://i.imgur.com/EvKZLNU.png)

- beq, bne: `if (src1 == src2) pc = pc + imm[12:0]` (branch equal) 
- blt, bltu: `if (extend(src1) < extend(src2)) pc = pc + imm[12:0]` (branch less than)
- bge, bgeu: `if (extend(src1) < extend(src2)) pc = pc + imm[12:0]` (branch greater than)

## Load-Store命令

- 何度も書くが、RV32Iはバイトオーダーアクセス
- ~~Storeをx0に行うと例外を発生する~~
- ~~Regardless of EEI, loads and stores whose effective addresses are naturally aligned shall not raisean  address-misaligned  exception.   Loads  and  stores  where  the  effective  address  is  not  naturallyaligned to the referenced datatype (i.e., on a four-byte boundary for 32-bit accesses, and a two-byteboundary for 16-bit accesses) have behavior dependent on the EEI.~~
    - ~~32-bitアクセスはfour-byte bounndary, 16-bitアクセスはtwo-byteboundaryでアクセスしてね~~


### Load

- I形式

![load](https://i.imgur.com/PUc9fWY.png)


- lw: `rd = Mem[base + imm[11:0]]` (load word (32bit))
- lh: (load half (16bit, sign-extended))
- lhu: (load half word (16bit, unsign-extended))
- lb: (load byte (8bit, sign-extended))
- lbu: (load byte (8bit, unsigned-extended))

### Store

- S形式

![store](https://i.imgur.com/jmCDqRw.png)

- sw: `rd = Mem[base + imm[11:0]]` (store word (32bit))
- sh: (store half word (16bit))
- sb: (store word (8bit))

## メモリ要求命令(Memory Ordering Instructions)

### FENCE命令

![FENCE](https://i.imgur.com/mimV1QW.png)

- よくわからなくて困ってる
- hardware threadの同期に関する機能っぽい？

## Environment Call and Breakpoints

### SYSTEM INSTRUCTION

![ecall, ebreak](https://i.imgur.com/zP38lFZ.png)

- I形式
- SYSTEM  instructions  are  used  to  access  system  functionality  that  might  require  privileged  ac-cess  and  are  encoded  using  the  I-type  instruction  format.   These  can  be  divided  into  two  mainclasses:  those that atomically read-modify-write control and status registers (CSRs), and all otherpotentially  privileged  instructions.   CSR  instructions  are  described  in  Chapter  9,  and  the  baseunprivileged instructions are described in the following section.


### ecall

- The ECALL instruction is used to make a service request to the execution environment.  The EEIwill define how parameters for the service request are passed, but usually these will be in definedlocations in the integer register file. 
    - 何らかの環境に値を投げるっぽい、割り込み？system call的な使われ方をするのかな？

### ebreak

- The EBREAK instruction is used to return control to a debugging environment
    - デバッガがつかうっぽい。

## HINT

- RV32Iでは、rdにx0を用いる命令をHINT命令とみなす
- HINT命令はNOPと等価？
- RV32I reserves a large encoding space for HINT instructions, which are usually used to commu-nicate performance hints to the microarchitecture.  HINTs are encoded as integer computationalinstructions withrd=x0.  Hence, like the NOP instruction, HINTs do not change any architecturallyvisible state, except for advancing thepcand any applicable performance counters.  Implementa-tions are always allowed to ignore the encoded hints.

## ZiFencei拡張

もしかしたらコレもRV32Iに含まれてるかもしれん、命令メモリを操作するめいれいっぽかった。
