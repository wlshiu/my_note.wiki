 + [如何使用JLink Commander或JFlash下載GR5xxx系列SoC的韌體 | 技術文章 | 匯頂科技開發者社區](https://developers.goodix.com/zh/bbs/blog_detail/dec074dacb414d4c9c2114f3029d4d97)

    - `stm32F1_flash.jlink`
        ```
        r
        halt
        loadfile D:\Project.bin 0x08000000
        ```