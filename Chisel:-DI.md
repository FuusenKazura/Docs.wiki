- こうすることでテスト時に外部からモジュールを挿入できるのでテストが楽
    - 例えばテスト用の命令が入った命令メモリを注入してみるとか
- 例としてParentにChildを注入する例を定義してみせる。

## Bundle

- ChiselにはBundleというInterfaceを定義する機能がある。
- まずはChildモジュールのIO Interfaceを定義する

``` scala
class ChildIO extends Bundle {
  val in = Input(UInt(32.W))
  val out = Output(UInt(32.W))
}
```

## HasIOトレイト

- コイツはモジュールがM型のIOポートを備えていることを保証するために使う

``` scala
trait HasIO[M <: Record] {
  val io: M
}
```

## 子モジュール

- `HasIO[RegFileIO]` で `RegFileIO` 型のIO Interfaceを備えていることを明示

```scala
class Child extends Module with HasIO[ChildIO] {
  val io: RegFileIO = IO(new RegFileIO)
  val cnt = RegInit(0.U(32.W))
  cnt := cnt + io.in
  io.out := cnt
}
```

## 親モジュール

- `HasIO[Child]` 型のIO Interfaceを備えたモジュールを受け取ることを定義
- Chiselはインスタンス化の際に環境のコンテクストで回路を生成するので、Class型を受け取って内部でインスタンス化している。

``` scala
class Parent[M <: Module with HasIO[ChildIO]](RF: Class[M]) extends Module {
  val io = IO(new Bundle {
    val in = Input(UInt(32.W))
    val out = Output(UInt(32.W))
  })
  val child = Module(RF.newInstance())
  child.io.in := in
  child.io.out := out
}
```

## 生成

- このままだとパラメタライズできないので薄いWrapperでも作るか考えている。

```scala
object Main extends App {
  chisel3.Driver.execute(Array[String](), () => new Parent(classOf[Child]))
}
```

## 余談

- Parentのコンストラクタの引数をimplicitにすることでコードが簡潔になる？
- 正直これが簡潔かどうか議論の余地がある
- implicitでかさんで地獄になった上に、DIしたい場面があまりなかったので不必要な気がしてきた

``` scala
class Parent[M <: Module with HasIO[ChildIO]](implicit val RF: ClassTag[M]) extends Module {
  val io = IO(new Bundle {
    val in = Input(UInt(32.W))
    val out = Output(UInt(32.W))
  })
  val child = Module(M.runtimeClass.newInstance().asInstanceOf[M])
  child.io.in := in
  child.io.out := out
}
```

```scala
object Main extends App {
  chisel3.Driver.execute(Array[String](), () => new Parent[Child])
}
```