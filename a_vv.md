+ [【Jlink】J-Link Commander 命令列指令碼使用例子 下載燒錄 晶片解鎖 晶片加鎖 - 嵌入式單晶片實驗室 - 部落格園](https://www.cnblogs.com/xuejiangqiang/p/16582478.html) 
+ [如何使用JLink Commander或JFlash下載GR5xxx系列SoC的韌體 | 技術文章 | 匯頂科技開發者社區](https://developers.goodix.com/zh/bbs/blog_detail/dec074dacb414d4c9c2114f3029d4d97)

    - CommandFile 常用指令
        ```
        usb --------連接目標板
        r ----------重啟目標板
        halt -------停止cpu運行的程序
        loadbin ----載入可執行的二進制檔案
        g ----------跳到程式碼段地址執行
        s ----------單步執行（偵錯用）
        setpc -----設定pc暫存器的值（偵錯用）
        setbp -----設定斷點
        Regs -------讀暫存器組織
        wreg -------寫暫存器
        mem --------讀記憶體
        w4 ---------寫記憶體
        power off mmu—關閉mmu，這個對於裸板偵錯很重要
        w4 cpsr,0x0000001f ------切換到系統模式
        speed ------設定jtag的傳輸速率
        q ------Quit
        qc ------Close JLink connection and quit
        ```

        1. `stm32F1_flash.jlink`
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

