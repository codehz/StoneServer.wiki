![[codehz/StoneServer](https://github.com/CodeHz/StoneServer)](https://img.shields.io/badge/GitHub-codehz%2FStoneServer-green.svg)<br>
![[codehz/stoneserver](https://cloud.docker.com/u/codehz/repository/docker/codehz/stoneserver)](https://img.shields.io/badge/Docker%20Hub-codehz%2Fstoneserver-blue.svg)<br>
You can find `docker-compose.yml` file in the github repo.

This tutorial is written for user that don't want to use Docker (or Archlinux).

# Prerequirement
`git` `cmake` `make or ninja` `jq` `curl` `redis-server`

Minecraft 1.9.0.15 **x86** apk

Linux kernal 4.4+ (and enabled user namespace feature) **WSL is not support**

# Steps
1. `git clone https://github.com/minecraft-linux/mcpelauncher-extract`
2. build it<br>`(cd mcpelauncher-extract && mkdir -p build && cd build && cmake .. && cmake --build . && sudo cmake --build . --target install)`
3. extract apk<br>`mcpelauncher-extract <minecraft>.apk game`
4. *(optional)* clean up<br>only `game` folder is needed
5. download launcher core<br>`curl -fsSL https://stone.codehz.one/dump.sh | bash -eE`
6. extract it<br>`(mkdir -p core/{tmp,proc,dev} && cd core && tar xvf ../dump.tar.gz)`
7. create data folder<br>`mkdir -p data`
8. download `nsroot`<br>`curl -o nsroot https://stone.codehz.one/nsroot && chmod +x nsroot`
9. modify redis config<br>add `unixsocket /tmp/apid.socket` to `/etc/redis.conf`
10. start redis-server daemon<br>`systemctl start redis`
11. start the minecraft server<br>`./nsroot -xr core -w /run -b /tmp -b data:/run/data -b game:/run/game -b /proc -b /dev ./stone`

# Tips
0. It is unstable software (compare to official BDS). And sometime it may destroy your world, so dont forget to backup.
1. If you want to use command, you should install cli tools for StoneServer (see below)
2. To enable the scripting feature, you need to set the `experiment-mode` to `true` in `data/server.properities`
3. Only server side script will work...
4. You can use dump.sh to update the server core. (and re-extract)
5. The extra API for script: https://github.com/codehz/minecraft-scripting-typings-server-side/blob/master/types/stone.d.ts

# Cli tools
## Prerequirement
`node` `npm` `cmake 3.12` `make or ninja` `gcc-8.2.1 or clang 7.0`
## Steps
1. `npm install -g stoneapi-js`<br>add `--unsafe-perm` if you want to install as root user
2. `stonecli`