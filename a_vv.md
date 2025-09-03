+ [【Jlink】J-Link Commander 命令列指令碼使用例子 下載燒錄 晶片解鎖 晶片加鎖 - 嵌入式單晶片實驗室 - 部落格園](https://www.cnblogs.com/xuejiangqiang/p/16582478.html) 
+ [如何使用JLink Commander或JFlash下載GR5xxx系列SoC的韌體 | 技術文章 | 匯頂科技開發者社區](https://developers.goodix.com/zh/bbs/blog_detail/dec074dacb414d4c9c2114f3029d4d97)

    - `stm32F1_flash.jlink`
        ```
        r
        halt
        loadfile D:\Project.bin 0x08000000
        go # trigger Target-Device run 
        exit
        ```

    - 使用 Command-Line 結合 JLink 自動下載韌體

        ```
        # windows
        > JLink.exe -AutoConnect 1 -Device STM32F103C8 -If SWD -Speed 4000 -CommandFile stm32F1_flash.jlink

        # ubunbu
        $ JLinkExe -AutoConnect 1 -Device STM32F103C8 -If SWD -Speed 4000 -CommandFile stm32F1_flash.jlink
        ```

    - `z_jlink_download.bat`

        ```
        set PATH=D:/Keil_v5/Arm/Segger/; 
        JLink.exe -autoconnect 1 -device STM32F103C8 -If swd -Speed 4000 -CommandFile .\stm32F1_flash.jlink
        ```

