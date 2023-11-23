+ printf chinese
    ```
    settings-->Compiler-->Other compiler options 
    Add:
      -finput-charset=UTF-8
      -fexec-charset=UTF-8
    ```
+ Link `*.lib`
    > 當成 `*.a` 連接

+ Link `*.DLL`
    - Add `xxx.dll.a`
        > Settings -> Compiler -> Linker settings -> Add `xxx.dll.a`

    - Copy `xxx.dll` to `bin/Debug`

+ External tool
   - `Name`: npp
   - `Executable`: C:\tool_portable\Notepad++\notepad++.exe
   - `Parameters`: ${ACTIVE_EDITOR_FILENAME}
   - `Working Directory`: empty
   - select `Launch tool visible detached (without output redirection)`


+ [轉換 msvc `*.lib` 成 MinGW `*.a`的方法](https://blog.csdn.net/wanggang999/article/details/3284539)
    > 使用 mingw 的拓展工具 [`mingw-utils -> reimp`](https://sourceforge.net/projects/mingw/files/MinGW/Extension/mingw-utils/mingw-utils-0.4-1/)
    ```
    $ reimp d3d8.lib # 就會生成一個 libd3d8.a 檔案
    ```

+ [CodeBlcoks Debug STM32](https://loserembedded.blogspot.com/2016/08/stm32.html)

+ reference 

    - [codeblocks 配置交叉编译和调试环境](https://www.cnblogs.com/pang1567/p/3587217.html)
    - [如何設定Code::Blocks遠端除錯Raspberry Pi](http://c8631506.blogspot.com/2017/10/codeblocksraspberry-pi.html)
    - 