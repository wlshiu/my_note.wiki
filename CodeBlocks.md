+ printf chinese
    ```
    settings-->Compiler-->Other compiler options 
    Add:
      -finput-charset=UTF-8
      -fexec-charset=UTF-8
    ```

+ Link `*.DLL`
    - Add `xxx.dll.a`
        > Settings -> Compiler -> Linker settings -> Add `xxx.dll.a`

    - Copy `xxx.dll` to `bin/Debug`

+ reference 

    - [codeblocks 配置交叉编译和调试环境](https://www.cnblogs.com/pang1567/p/3587217.html)
    - [如何設定Code::Blocks遠端除錯Raspberry Pi](http://c8631506.blogspot.com/2017/10/codeblocksraspberry-pi.html)
    - 