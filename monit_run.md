## Monit 基本工作机制
<!-- vim-markdown-toc GFM -->

* [1 Monit 基本流程](#1-monit-基本流程)
* [2 Monit 轮询机制](#2-monit-轮询机制)
* [3 Monit alert 机制：](#3-monit-alert-机制)
* [4 Monit 通信机制：](#4-monit-通信机制)

<!-- vim-markdown-toc -->

## 1 Monit 基本流程

Monit 首先进行初始化操作，然后对命令行 Monit 后的选项进行预处理，最后完成 Monit 操作并退出（-c 选项会停留在 while 循环中作为守护进程继续运行）。//PS：-c 选项可省略，使用上一次的 -c 选项指定的 control file monitrc

## 2 Monit 轮询机制

Monit 正常运行时会停留在 do_default 函数中的一个 while 循环中，循环执行 check 操作，遍历 servicelist 并执行待完成的操作。执行完操作后 sleep daemon time，若 Monit 停止运行则跳出循环。

## 3 Monit alert 机制：

在控制文件 monitrc 中我们设置了 alert 的 smtp 服务器和接受邮箱，当完成特定的操作（如：启动 / 关闭 monit）或 check 项发生异常（如服务 CPU 占用率超过预定的值）时，均会发送 alert 邮件至指定邮箱。默认的 alert 格式可在 monitrc 文件中进行修改

## 4 Monit 通信机制：

Monit 与 M/Monit（Monit 的可视化工具，免费试用，需付费，非开源）之间进行通信使用的是 TcpSocket，传输协议为 HTTP。

Monit 创建 heartbeat 线程定时（间隔为一个轮询周期）向服务器端（M/Monit 端）发送汇报信息。

Monit 编写 xml.c 将 Monit 汇报的信息转换成 xml 格式的字符串，使用 HTTP POST 报文传输至服务器端，接收服务器端的响应报文，传输失败则等待下一个轮询周期进行重传。

Monit 端与 M/Monit 端间使用 Cookie：securitytoken 进行身份验证，M/Monit 端对 Monit 端进行操作时（如停止某个进程），M/Monit 端向 Monit 端发送 POST 报文，报文数据段为：action=<action>&service=xxx&securitytoken:<Cookie>。Monit 端解析数据段报文，完成相应的 action 后返回响应报文并重新设置 Cookie。
