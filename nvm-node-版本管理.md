一、下载安装包
https://github.com/coreybutler/nvm-windows/releases

nvm-setup.zip


二、安装
nvm -v


使用
nvm arch [32|64]： 显示node是运行在32位还是64位模式。指定32或64来覆盖默认体系结构。

-nvm install <version> [arch]：该可以是node.js版本或最新稳定版本latest。（可选[arch]）指定安装32位或64位版本（默认为系统arch）。设置[arch]为all以安装32和64位版本。在命令后面添加–insecure，可以绕过远端下载服务器的SSL验证。

nvm list [available]：列出已经安装的node.js版本。可选的available，显示可下载版本的部分列表。这个命令可以简写为nvm ls [available]。

nvm on： 启用node.js版本管理。

nvm off： 禁用node.js版本管理(不卸载任何东西)

nvm proxy [url]： 设置用于下载的代理。留[url]空白，以查看当前的代理。设置[url]为none删除代理。

nvm node_mirror [url]：设置node镜像，默认为https://nodejs.org/dist/.。可以设置为淘宝的镜像https://npm.taobao.org/mirrors/node/
nvm npm_mirror [url]：设置npm镜像，默认为https://github.com/npm/npm/archive/。可以设置为淘宝的镜像https://npm.taobao.org/mirrors/npm/

nvm uninstall <version>： 卸载指定版本的nodejs。

nvm use [version] [arch]： 切换到使用指定的nodejs版本。可以指定32/64位[arch]。 

-nvm use <arch>：将继续使用所选版本，但根据提供的值切换到32/64位模式

nvm root [path]： 设置 nvm 存储node.js不同版本的目录 ,如果未设置，将使用当前目录。 

-nvm version： 显示当前运行的nvm版本，可以简写为nvm v

使用nvm list查看目前已经安装的版本
nvm list available 显示可下载版本的部分列表
nvm install 版本号 安装指定的版本的nodejs
nvm use 版本号 使用指定版本的nodejs

