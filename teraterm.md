+ Customer BaudRate
    > 直接修改 `TERATERM.IN`

    ```
    ; at TERATERM.IN
    ...
    ;  Baud rate
    BaudRate=115200
    ```

+ `test_wifi_comm.ttl`

    ```
    sendln  'AT+DUT_START=1'
    wait    "AT+DUT_START=OK"

    sendln  'AT+SCAN'
    wait    "end"
    sendln  'AT+ACTIVECONNECT=MH,0938681232'
    wait    "rlt = 0"

    looptimes = 1;

    while 1

        statusbox looptimes ' Access No. ';

        sendln  'AT+WIFIDISCONNECT'
        wait    "WIFI Disconnect"

        sendln  'AT+WIFICONNECT'
        wait    "AT+WIFICONNECT OK"
        pause   1

        looptimes = looptimes + 1

    endwhile
    ```
