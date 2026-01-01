* `#useclang` or `#usegcc` : use clang++ or g++ compile command
* `@command("...")`: add command when compile like:-Os、-m64
* `#overwrite`:make `@command()` overwrite g++ .... or clang++ compile command like `@command("g++ -Os -m64 -nostdlib  -shared   -o dll.dll dll.cpp")` and add "*/" in the end of int main(){..} but you'll need `＠function<</\*>>` to make comment work
*  `#skipcompile` : skip g++/clang++ compile and directly run output
* `import` :import header in c++ and accept import iostream,cstdio,x,y,.....
* `@function<<...>>`: inject everything(void()、int()、bool()、even #define and using namespace) in <<...>> to the space under #include above int main()
   `@inject(...)` :inject everything in (...) to int main(){...}
* `print()`: print content to console like print("12\n"," ",1," ",2.1,true,false," ")
* `input()`: input