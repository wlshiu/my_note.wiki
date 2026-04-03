

# Docker commands

+ pull from docker-hub
    ```
    PS > docker pull oldiy/dosgame-web-docker
    ```

+ Run image with docker

    - execute docker server

        ```
        PS > docker run -d --name dosgame -p 262:262 oldiy/dosgame-web-docker:latest
        ```
        1. `-p 262:262` port mapping
            > `host-port`:`docker-port`

    - Link to docker on host-side

        ```
        http://localhost:262/
        ```


# [Docker Hub](https://hub.docker.com/)
+ [dos-game-web-docker - Docker Image](https://hub.docker.com/r/oldiy/dosgame-web-docker)

# Reference
+ [Docker 實作全集 #1\~#5｜25分鐘一次學會 Docker 新手完整教學 - YouTube](https://www.youtube.com/watch?v=2BRioIP79SA)