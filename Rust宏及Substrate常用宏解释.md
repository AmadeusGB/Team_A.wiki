## 什么是宏，为什么使用宏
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
## 编译过程简介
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

## 编译流水管架构

7个步骤：源程序-词法分析、语法分析、语义分析、中间代码生成、代码优化、目标代码生成-目标程序

跟rust宏有关系是词法分析和语法分析。

> * 词法分析阶段，标记化的过程token tree
> * 语法分析阶段，语法树化的过程syntax tree

## Rust宏的特点-强大和卫生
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

## Rust宏的特点-卫生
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