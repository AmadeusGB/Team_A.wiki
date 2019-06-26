## 第一节：什么是宏，为什么使用宏
### 1.宏就是用代码生成代码的技术
> * c #define
> * lisp defmacro
> * babel bable_macro_plugin
### 2.为什么使用macro
> * 少写样板式代码
> * 支持DSL领域特定语言
> * 可以实现在编译期间的检查和运算
```
fn main() {
      println!("number1 {} number2 {}");
}
```
error:2 positional arguments in format string,but no arguments were given.
## 第二节：编译过程简介
### 1.平时很少写处理代码的逻辑
### 2.简单的介绍一下和宏有关系的编译理论
### 3.编译有两个大的过程
> * 第一过程：分析过程

处理对象：源代码

输出对象：中间代码

每种语言有对应单独分析器，跑在不同的电脑构架上。

> * 第二过程：合成过程

处理对象：中间代码

输出对象：机器代码

合成器只处理一种中间语言，每种机器不同构架写不同的合成器。

## 第三节：编译流水管架构

7个步骤：源程序-词法分析、语法分析、语义分析、中间代码生成、代码优化、目标代码生成-目标程序

跟rust宏有关系是词法分析和语法分析。

> * 词法分析阶段，标记化的过程token tree
> * 语法分析阶段，语法树化的过程syntax tree

## 第四节：Rust宏的特点-强大和卫生
> * rust宏的执行是发生在语法分析的过程中，就是在生成语法树之后
> * 编译器以及生成了语法树，所以rust宏知道它的上下文环境，可以很聪明，避免错误
```c
#define SWITCH(a,b) { temp = b;b = a;a = temp; }
int main() {
      int x = 1;
      int y = 2;
      int temp = 3;
      SWITCH(x,y);
      printf("x is now %d,y is now %d.temp is now %d\n",x,y,temp);
}

# x is now 2.y is now 1.temp is now 2
```

## 第五节：Rust宏的特点-卫生
```rust
macro_rules! switch {
      ($a:expr,$b:expr) => {
            temp = $b;$b = $a;$a = temp;
      };
}
fn main() {
      let x = 1;
      let y = 2;
      let temp = 3;
      switch!(x,y);
}

# error[E0425]:cannot find value temp in this scope
-> src/main.rs:3:9
```
说明Rust不会更改在main里面定义temp的值，该代码直接报错，无法运行
## 第六节：Rust宏的分类
> * 声明宏
> * 程序宏

声明宏

Vec[1,1,1]

九种方式
```rust
vec![1,1,1] vec!(1,1,1) vec!{1,1,1}
vec![1,1,1,] vec!(1,1,1,1) vec!{1,1,1,}
vec![1:3] vec!(1:3) vec!{1:3}
```
## 第七节：Rust宏的分类-程序宏
> * derive macro
```rust
#[derive(Debug)]
struct Test();
```
> * attribute macro rocket webframework
```rust
#[get("/hello/<name>/<age>")]
fn hello(name: String,age: u8) -> String {
      format!("Hello,{} year old named {}!",age,name)
}
```
> * function like mac
```rust
decl_storage! {
      trait Store for Module<T:Trait> as Example {
            Foo get(foo) config(): u32=12;
      }
}
```

## 第八节：声明宏讲解
> * rust对声明宏支持比较早，格式也比较稳定
> * rust std库里面的宏大都是声明宏，substrate的早期版本也都是申明宏，现在开始用程序宏重构
### 声明宏的骨架代码
```rust
macro_rule! name {
      pattern => block;
      pattern => block;
      pattern => block;
}

# pattern = 固定字符加变量($x:变量类型)
```
所有的声明宏都是从macro_rule开始，名字就是name，宏里面类似匹配的语法，定义pattern模式，对应block代码；如果Pattern被匹配，block就会被输出，block存储都是rust标准代码。
## 声明宏变量类型
> * ident:譬如元组，结构体，函数等等的名字；
> * expr:表达式，譬如1,a+1,foo;
> * stmt:语句，譬如let x = 1,1,foo
> * block:块
> * vis
> * lifetime 'a'ctx'foo
> * item:静态变量、常亮、函数、trait、类型、模块
> * pat:模式
> * ty:a type
> * tt:tt代表了一个单一的token tree.标示树可以是一个单独token(1,+,or "foo bar")或者放在(),[],or {}的几个token
> * path:限定名 譬如 ::std::mem::replace
> * meta:就是在#[...] and #![...]attributes里面的东西
## 第九节：Repeater

vec![1,2,3,4,5]

pattern的书写办法-$(<重复元素的模式>)<可选分隔符><重复次数标示>

重复元素模式=固定字符加变量($x:变量类型)

重复次数标示=*,+,?  (*代表0次或多次，+代表至少一次，?代表至多一次）

pattern = ($x:expr),*
## 第十节：声明宏实例
```rust
macro_rules! vec {
    ($elem:expr; $n:expr) => (                         \\vec![1;3]
        $crate::vec::from_elem($elem,$n)
    );
    ($($x:expr),*) => (                                \\vec![1,1,1]
        <[_]>::into_vec(box [$($x),*]
    );
    ($($x:expr,)*) => (vec![$($x),*])                  \\vec![1,1,1,]
}
```
## 第十一节：Decl_module
* 用户自定义函数
> * create_kitty
> * transfer_kitty
* 系统保留函数
> * deposit_event
> * on_initialize
> * on_finalize
> * offchain_worker
```rust
decl_module! {
    pub struct Module<T: Trait> for enum Call where origin: T::Origin {
        fn my_privileged_function() -> Result {
            //Your implementation
            Ok(())
        }
        fn my_function(origin) -> Result {
            ensure_root(origin);
            //Your implementation
            Ok(())
        }
    }
}
```
### decl_module主要做了两件事：
> * 定义module的struct，定义Call的enum
> * 会把一些函数放在struct和Call里面，即外部通过调用module里面的函数跟区块链进行交互
## 第十二节：Decl_module(续1）
> * Decl_module宏的定义文件/srml/support/src/dispatch.rs
> * 主代码将近800行，定义了30多个pattern => block
```rust
//1号分支
(
    $(#[$attr:meta])*
  //pub struct Module  <T     : Trait
    pub struct $mod_type:ident<$trait_instance:ident:$trait_name:ident$(<I>,I:$instantiable:path $(=module_default
  //
)


```