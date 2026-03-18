 Python
---

+ Install notebook

    ```
    $ pip3 install jupyter notebook
    ```

+ Execute ipython

    ```
    $ jupyter notebook
    ```

+ [Jupyter Notebook 介紹、安裝及使用說明 (2023更新版) - SimpleLearn](https://simplelearn.tw/jupyter-notebook-intro-and-tutorial/)


## Python OpenOCD
+ [Installation — PyOpenocdClient documentation](https://pyopenocdclient.readthedocs.io/en/latest/installing.html)

## Python jLink
+ [PyLink：使用 Python 控制您的 J-Link | 技术文章 | 汇顶科技开发者社区](https://developers.goodix.com/zh/bbs/blog_detail/02f8bfe2978746a7b18aa96d568c8f39)
+ [square/pylink: Python Library for device debugging/programming via J-Link](https://github.com/square/pylink)
+ [PyLink完整教程：用Python玩转SEGGER J-Link嵌入式调试-CSDN博客](https://blog.csdn.net/gitblog_00947/article/details/155960129)
+ [利用JTAG菊花链技术实现多设备精准控制的软件方案-CSDN博客](https://blog.csdn.net/sky77/article/details/150735757?spm=1001.2101.3001.6650.3&utm_medium=distribute.pc_relevant.none-task-blog-2%7Edefault%7EBlogOpenSearchComplete%7ERate-3-150735757-blog-158491195.235%5Ev43%5Epc_blog_bottom_relevance_base4&depth_1-utm_source=distribute.pc_relevant.none-task-blog-2%7Edefault%7EBlogOpenSearchComplete%7ERate-3-150735757-blog-158491195.235%5Ev43%5Epc_blog_bottom_relevance_base4&utm_relevant_index=5)

## FreeSimpleGUI
+ [spyoungtech/FreeSimpleGUI: The free-forever GUI library](https://github.com/spyoungtech/FreeSimpleGUI)
+ [PySimpleGUI](https://www.pysimplegui.com/#notice)
+ [PySimpleGUI 中文手册（常用部分） | Python 技术论坛](https://learnku.com/articles/48962)
+ [Demo Screenshots - PySimpleGUI Documentation](https://docs.pysimplegui.com/en/latest/demo_screenshots/)

+ test-tab
    ```
    #!/usr/bin/env python
    import FreeSimpleGUI as sg
    # Simple example of TabGroup element and the options available to it

    sg.theme('Dark Red')     # Please always add color to your window

    # The tab 1, 2, 3 layouts - what goes inside the tab
    tab1_layout = [[sg.Text('Tab 1')],
                   [sg.Text('Put your layout in here')],
                   [sg.Text('Input something'), sg.Input(size=(12,1), key='-IN-TAB1-')]]

    tab2_layout = [[sg.Text('Tab 2')]]
    tab3_layout = [[sg.Text('Tab 3')]]
    tab4_layout = [[sg.Text('Tab 3')]]

    # The TabgGroup layout - it must contain only Tabs
    tab_group_layout = [[sg.Tab('Tab 1', tab1_layout, font='Courier 15', key='-TAB1-'),
                         sg.Tab('Tab 2', tab2_layout, visible=False, key='-TAB2-'),
                         sg.Tab('Tab 3', tab3_layout, key='-TAB3-'),
                         sg.Tab('Tab 4', tab4_layout, visible=False, key='-TAB4-'),
                         ]]

    # The window layout - defines the entire window
    layout = [[sg.TabGroup(tab_group_layout,
                           enable_events=True,
                           key='-TABGROUP-')],
              [sg.Text('Make tab number'), sg.Input(key='-IN-', size=(3,1)), sg.Button('Invisible'), sg.Button('Visible'), sg.Button('Select')]]

    window = sg.Window('My window with tabs', layout, no_titlebar=False)

    tab_keys = ('-TAB1-','-TAB2-','-TAB3-', '-TAB4-')         # map from an input value to a key

    while True:
        event, values = window.read()       # type: str, dict
        print(event, values)
        if event is None:
            break
        # handle button clicks
        if event == 'Invisible':
            window[tab_keys[int(values['-IN-'])-1]].update(visible=False)
        if event == 'Visible':
            window[tab_keys[int(values['-IN-'])-1]].update(visible=True)
        if event == 'Select':
            # print(tab_keys[int(values['-IN-'])-1])
            # window[tab_keys[int(values['-IN-'])-1]].select()
            window['-TAB3-'].select()

    window.close()
    ```


