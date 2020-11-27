raspberry pi
---
    
[pin out](https://pinout.xyz/pinout/ground#)

+ peripheral
    - adapter (mini usb)
    - usb ethernet device
    - Ethernet RJ45 Cable

+ windows side

    - usb ethernet
        > set static ip `192.168.99.2`

    - putty
        1. link `192.168.99.1:22`
        1. account
            > username: `pi`

            > password: `raspberry`

    - samba
        > `\\192.168.99.1`

+ raspberry-pi

    - root

        ```
        $ su
        Password: toor
        ```
    - fix IP eth0

        ```
        $ sudo vi /etc/dhcpcd.conf
        ...
        # It is possible to fall back to a static IP if DHCP fails:
         define static profile
        profile static_eth0
        static ip_address=192.168.99.1
        static routers=192.168.99.254
        static domain_name_servers=192.168.99.254

        # fallback to static profile on eth0
        interface eth0
        fallback static_eth0
        ...
        ```

+ uart
    - [reference](https://blog.csdn.net/qq21497936/article/details/79758975)
    - [pin](https://github.com/Yradex/RaspberryPi3_OS/wiki/%E6%A0%91%E8%8E%93%E6%B4%BE-3-UART-%E5%8F%8A-GPIO-%E9%92%88%E8%84%9A%E5%AE%9A%E4%B9%89)

- spi
    - [reference 1](http://atceiling.blogspot.com/2014/01/raspberry-pigpio.html)
    - [reference 2](https://blog.everlearn.tw/%E7%95%B6-python-%E9%81%87%E4%B8%8A-raspberry-pi/%E5%88%A9%E7%94%A8-raspberry-pi-3-model-b-%E8%88%87-mcp3008-%E9%80%B2%E8%A1%8C%E9%A1%9E%E6%AF%94%E6%95%B8%E4%BD%8D%E8%BD%89%E6%8F%9B)
    - 