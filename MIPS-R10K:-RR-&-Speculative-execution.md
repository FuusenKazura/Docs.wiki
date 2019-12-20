- RISC-VのOoOで先進的な機能を積んでいる(らしい)BOOMのDocument[1]でhevily inspireされたと書かれていたので調べてみた
- 特徴的なアーキテクチャらしくさまざまな場所から参照されていた、実際読んで感動したので読んで良かった

# Architecture

- P6 ArchitectureではCDBを流れる値が多すぎ(Regfile/ROB -> RS -> ROB -> Regfile)[3]
- -> R10KではRegister Renaming(以後RR)を使ってエレガント(?)に解決
- [2]のFigure 2を参照.  Active List(AL), Free Register List(FL), Register Map Tables(RM), Branch Stackが鍵っぽそう

## 通常時発行時

- 一般的なRRの流れ通りRMでOperandを読み出し、destination registerはActive Listにpushする
- 命令がgraduateする時(同じRegisterにデータが書き込まれる時かつ後述のbranch maskがセットされていなければ)にALからFLに移動

## 分岐命令発行時

1. branch命令をdecodeするときにRMをまるごとBranch Stachに保存, 以降そのbranch命令に依存する命令はその分岐命令のBranch Stackに対応するindex([2]ではbranch maskと名付けられている)
2. branch predictionに失敗するとBranch StackからRMに取り出す
	-  これだけで復元が完了できるようにpending状態の分岐命令に依存したレジスタを保存しておくためにALが存在
	-  branch maskに対応する分岐命令がgraduateすると、ALのそれに対応したレジスタもFLに移動
	
## 疑問点/問題点

- 次はRM <-> Branch Stack間と、AL -> FL 間の転送がちょっと面倒
- 32命令先まで見て(Issue Queue内でだろう)命令を発行してるらしいが、愚直な方法だとかなりボトルネックになりそうな気がする。レジスタ番号をone-hotで表現して前から和を取っていくとしても、32回計算する必要があるが大丈夫かな……

# Cites

- [1] The Regents of the University of California, "The Berkeley Out-of-Order Machine (BOOM)", https://docs.boom-core.org/en/latest/, Revision f5e0621c.
- [2] Yeager, Kenneth C.. "The Mips R10000 superscalar microprocessor." IEEE Micro 16 (1996): 28-41.
- [3] Nima Honarmand "MIPS R10000(R10K) Out-of-Order Pipeline", https://compas.cs.stonybrook.edu/~nhonarmand/courses/sp15/cse502/slides/10-R10K.pdf  