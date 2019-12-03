## 进程管理对比

<!-- vim-markdown-toc GFM -->

* [1 supervise](#1-supervise)
    * [1.1 使用](#11-使用)
* [2 supervisord](#2-supervisord)
* [3 monit](#3-monit)
* [4 god](#4-god)
* [5 Frigga](#5-frigga)

<!-- vim-markdown-toc -->

## 1 supervise

supervise 是 daemontools 的一个工具

> * 优点： supervise 可以启动 daemon 程序，对于非 daemon 需要采用 nohup 的方式启动。
> * 缺点：每个进程都要配置自己的 supervise，无法做到统一管理。

### 1.1 使用

[厂内 supervise](https://github.com/lipeng-wei/supervise)

```
CMD="python app.py"
STDOUT="__stdout"
mkdir -p ./status/some-app
./supervise -p ./status/some-app -f "$CMD" 1>>$STDOUT 2>&1
```
PS:./status/some-app 中会记录 supervise 状态以及日志

这个可以和 [run.sh](https://github.com/meetbill/linux_tools/tree/master/14_daemon) 很好的配合使用

> 与 run.sh 对接时注意点
```
需要直接修改 "$MAIN_FILE  1>>$STDOUT 2>&1 &" 
为
"./supervise -p ./status/some-app -f "$CMD" 1>>$STDOUT 2>&1"

而不是修改 $MAIN_FILE 变量
```

## 2 supervisord

supervisord 是 python 写的进程监控工具（http://supervisord.org/）

网上也有很详细的中文教程，提供 2 个工具 supervisord 和 supervisorctl

> * supervisord 用来启动 supervisord
> * supervisorctl start/stop/restart/status [process_name] 对进程进行控制和状态查看，提供一个 http server，能够在浏览器查看和操作进程启停。同时提供 xmlrpc 功能，可以自己编写 CLI 程序远程 call supervisord 的接口

百度对这个做了二次开发，扩展了不少东西，比如监控检测的规则，报警的接口化，对外的探测通知 socket 接口，别的进程也可以通过标准，拿到服务器进程的一些情况。

supervisor 管理进程，通过 fork/exec 的方式把这些被管理的进程进行监控，启动一个 supervisord 可以对多个服务进程进行管理

缺点
> * 不能对 daemon 程序监控
> * supervisord 退出后会使被监管的进程也退出

## 3 monit

monit 的功能基本上和 supervisord 类似，占用内存也非常少，大概在 2M 左右。

优点：
> * 可以监控前台进程和非前台进程——完美的弥补了 supervisor 的致命缺点
> * 除了监控进程还能监控文件、文件系统，甚至系统资源，CPU 利用率，内存使用也是可以的
> * 被监控的进程可以设置依赖，控制启动顺序

缺点：
> * 进程配置语法复杂
> * 对进程监控的状态感知有延时，即精度不够——采用轮询决定了它无法像 supervisor 一样实时感知被监控进程状态

## 4 god

god 的功能和 supervisord、monit 比较类似。 God 是由 ruby 编写的进程监控框架 (http://godrb.com)，安装、配置都很简单。

功能：

> * 启动和控制都使用一个命令： god
> * 可以管理 daemon 和非 daemon 进程
> * 可以设置进程的 uid、env、dir、log 等参数
> * 进程配置文件和 supervisord 类似，但使用 ruby 的语法。支持类似 monit 的，对进程使用资源和各种条件的控制
> * 支持进程配置动态加载功能
> * 支持把多个进程配置拆分成单独的配置文件，类似 include 功能
> * 支持通知功能，包括：Webhook、Email、Twitter、Jabber、Campfire 等多个接口
> * 根据 PID 的方式进行监控，GOD 可以随便升级和重启

缺点：

> * 不提供 web 端和 rpc 接口
> * log 查看 stdrr/stdout 功能似乎不能正常 work，不过我基本上用不到这个功能
> * linux 下采用 2 种方式检测进程 poll 和 event。root 默认启用 event 模式，如果启动的进程错误，它会注册一个 proc_exit 事件，但无法响应。



## 5 Frigga

小米开源的进程监控工具（https://github.com/xiaomi-sa/frigga），Frigga 是一款使用简单、极具扩展的进程监控的框架。她基于开源的 god，修改和添加了 web 界面和 rpc 接口，以满足大集群服务管理的需求。

功能：

> * 集成了 god，用来作为程序的 supervise 程序
> * C/S 结构，并且集成了多种认证方式，以支持大集群运维管理
> * 基本功能均提供 api 接口，方便扩展
> * 支持单机 web 化的 god, 方便查看和管理
> * 支持日志查看
> * 支持添加自定义的 xmlrpc 接口，方便进行二次开发

依赖：

> * Ruby 1.9.3
> * bundle

