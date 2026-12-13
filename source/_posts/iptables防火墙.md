---
title: iptables防火墙
date: 2026-12-05 12:04:54
tags:
- iptables
- linux
- daily
- security
---

iptables是运行在用户空间的应用软件，通过控制Linux内核netfilter模块，来管理网络数据包的处理和转发。

<!-- more -->

## Netfilter钩子函数和报文流向

> 真正实现防火墙功能的是netfilter，它是Linux内核中实现包过滤的内部结构。而iptables本质上是操作的netfilter实现的功能。

`Netfilter`在内核中选取了5个位置放置了hook函数

- INPUT
- OUTPUT
- FORWARD
- PREROUTING
- POSTROUTING

这其实也是对应了iptables中的5种链（chain）

### 数据的流向

![数据流向示意图](https://cdn.jsdelivr.net/gh/P000Q-QQ/image@main/image/20261205131701344.png)

## iptables

### 表（table），链（chain）结构

- 表中有链，链中有规则
- 我们在某个表的某个链中配置规则，当流量经过这个规则时就会触发

![表链关系](https://cdn.jsdelivr.net/gh/P000Q-QQ/image@main/image/20261205132945318.png)

### 加上表后的数据流向图

![加上表后的数据流向图](https://cdn.jsdelivr.net/gh/P000Q-QQ/image@main/image/20261205153647335.png)

**注意**：

- 表的作用：规定了如何处理数据包
- 链的作用：容纳各种防火墙规则
- 规则作用：对数据进行过滤

- 表中有链，链中有规则

我们需要做的就是在指定的表的链中定义各种规则，在不同的位置进行拦截

- **raw表**：用于配置连接追踪
- **mangle表**：用于修改数据包的特定字段（例如：TTL等）
- **nat表**：用于网络地址转换
- **filter表**：用于过滤数据包，默认也是最常使用的表。

### iptables命令

> iptables命令用来编写规则，规则就是指向标，对不同的连接和数据包做过滤，或者允许它们去向什么地方

```bash
iptables [ -t 表名 ] 命令选项 [ 链名 ] [ 条件匹配 ] [ -j 目标动作或跳转 ]

# [ -t 表名 ] 用来指定要操作的表。默认使用的是filter表
# 命令选项 告诉程序该做什么，比如插入一条规则还是追加一条规则，或者是删除一条规则
# [ 链名 ] 指定链
# [ 条件匹配 ] 来根据包的特点来匹配数据包，其中会细致地描述包的某个特点，比如来源 IP 地址，网络接口，端口，协议类型等，以使这个包区别于其它所有的包。
# [ -j 目标动作或跳转 ] 说明了对 match 到的数据包做什么操作，或者告诉数据包它应该去往何处
```

#### table

##### raw

> raw表的优先级最高，他支持一个特定的target，`TRACE`，使用内核记录下每条匹配该包的对应 iptables规则信息。利用这个target，可以实现对iptables规则的跟踪调试。

```bash
iptables -t raw -A OUTPUT -p icmp -j TRACE
```

使用 raw 表添加了 iptables 规则后，将不经过连接跟踪模块，一般是为了不让 iptables 做数据包连接追踪来达到提高性能的目的。比如一台访问量比较高的 web 服务器，可以让 80 端口不再经过 iptables 做数据包的链接跟踪处理，以提高用户的访问速度。

在 raw 表的规则处理完后，将跳过 nat 表和 nf_conntrack 处理，即不再做地址转换和数据包的链接跟踪处理。

```bash
iptables -t raw -I PREROUTING -p tcp --dport 80 -j ACCEPT
```

##### mangle

在 mangle 表中可以进行高级路由信息数据包的修改。不建议在这个表里做任何过滤性的操作。

##### nat

在 nat 表中主要用来实现网络地址转换，它处理源、目标 IP 和端口的转换。

##### **filter**

在 filter 表中匹配并过滤数据包，也是默认使用的表，我们会使用这个表对数据进行过滤

#### 常用命令选项

| 命令 | 含义 |
| --- | --- |
| -A | **在指定的链末尾追加一条新的规则** |
| -D | **删除指定链中的一条规则** |
| -I | **在指定的链中插入一条新的规则** |
| -R | 修改或替换指定链中的一条规则 |
| -L | **列出指定链中的所有规则** |
| -F | **清空指定链中的所有规则** |
| -N | 新建一条用户自定义的规则链 |
| -X | 删除指定表中用户自定义的规则链 |
| -P | 设置指定链的默认策略 |
| -n | 以数字形式显示输出结果 |
| -v | 查看规则列表时显示详细信息 |
| -V | 查看iptables 版本信息 |
| -h | 查看帮助信息 |
| -line-number | 查看规则列表时，显示规则在链中的顺序号 |

#### chain

- PREROUTING：进入 netfilter 后的数据包在进入路由判断前执行的规则
- INPUT：路由判断后，目的地是本机，要进入本机内部获取本地服务资源
- FORWARD：路由判断后目的地不是本机，经过本机做转发的数据包而执行的规则。与本机没有关联。
- OUTPUT：由本机产生，需向外发的数据包执行的规则
- POSTROUTING：路由判断后发送到网卡接口前，数据包准备离开 netfilter 时执行的规则

#### match

> 匹配模式分为通用匹配和扩展匹配

##### 通用匹配

| 参数名 | 含义 |
| --- | --- |
| -p | 指定规则协议，tcp udp icmp all |
| -s | 指定数据包的源地址，ip hostname |
| -d | 指定目的地址 |
| -i | 输入接口 |
| -o | 输出接口 |

##### 隐式拓展匹配

> 当使用 -p {tcp|udp|icmp} 中的一种时，可以使用扩展专用参数选项

| 扩展条件 | 扩展选项 | 说明 |
| --- | --- | --- |
| -p tcp，--protocol tcp | --sport，--source-port | 来源端口，可以是连续的，例如 1024:65535 |
| | --dport，--destination-port | 目的端口 |
| | --tcp-flags | tcp 标志位 |
| | --syn | 第一次握手 |
| -p udp，--protocol udp | --sport，--source-port | 来源端口 |
| | --dport，--destination-port | 目的端口 |
| -p icmp，--protocol icmp | --icmp-type | icmp 类型 |

##### 显式拓展匹配

> 显式扩展必须使用 `-m` 或 `--match` 选项指明是由哪个模块进行的扩展

###### -m state

> 状态拓展，配合 `--state`匹配连接的状态

- NEW: 匹配新连接发起的请求
- ESTABLISHED: 已经建立的连接
- INVALID: 非法连接请求
- RELATED: 相关连的连接

```bash
iptables -t filter -I INPUT -p tcp --dport 22 -m state --state NEW -j ACCEPT
# 将与本机新建立 ssh 连接的数据包放行
iptables -t filter -I INPUT -p tcp --dport 22 -m state --state NEW,ESTABLISHED -j ACCEPT
# 状态为 NEW 或 ESTABLISHED 的 ssh 连接都放行
```

###### -m multiport

> 多端口拓展

- `--source-ports`/`--sports`:指定多个源端口
- `--destination-ports`/`--dports`:指定多个目的端口

```bash
iptables -t filter -I INPUT -p tcp -m multiport --dports 21,22,80 -j ACCEPT
```

###### -m iprange

> IP范围拓展

- `--src-range`:匹配源 IP 范围
- `--dst-range`:匹配目的 IP 范围

```bash
iptables -t filter -I INPUT -m iprange --src-range 172.16.10.1-172.16.10.100 -j ACCEPT
```

###### -m connlimit

> 连接数量限制

- `--connlimit-above num`:匹配连接数达到num

```bash
iptables -A INPUT -s 172.16.10.1 -p tcp --dport 80 -m connlimit --connlimit-above 5 -j DROP
# 同
iptables -A INPUT -s 172.16.10.1 -p tcp --dport 80 -m connlimit ! --connlimit-above 5 -j ACCEPT
```

###### -m limit

> 一般用来限制单位时间内的数据包数量

- `--limit num[/second|/minute|/hour|/day]`:3/secode表示每秒3个数据包
- `--limit-burst`:匹配峰值

```bash
iptables -A INPUT -s 172.16.10.1 -p tcp -m limit --limit -j ACCEPT
```

###### -m time

> 基于时间做访问控制，限制时段访问

- `--datestart` YYYY[-MM][-DD[Thh[:mm[:ss]]]] 起始日期
- `--datestop` YYYY[-MM][-DD[Thh[:mm[:ss]]]] 终止日期
- `--timestart` hh:mm[:ss] 起始时间
- `--timestop` hh:mm[:ss] 终止时间
- `--weekdays` Sa[,Su] 一周中的哪些天

```bash
iptables -I INPUT -d 172.16.10.1 -p tcp --dport 80 -m time --timestart 09:00 --timestop 18:00 --weekdays Mon,Tue,Wed,Thu,Fri -j ACCEPT
```

###### -m mac

> 基于MAC地址做访问控制

###### -m string

> 匹配请求的报文中的字符串

#### target

| target | 含义 |
| --- | --- |
| ACCEPT | 允许数据包通过 |
| DROP | 直接丢弃数据包，不给出任何回应信息 |
| REJECT | 拒绝数据包通过，会给数据发送端一个响应信息 |
| RETURN | 防火墙停止执行当前链中的后续Rules，并返回到调用链 |

### iptables常用命令

```bash
# 删除iptables现有规则
iptables -F

# 查看iptables规则
iptables -L 
iptables -L -v -n

# 增加一条规则到最后
iptables -A INPUT -i eth0 -p tcp --dport 80 -m state --state NEW,ESTABLISHED -j ACCEPT

# 添加一条规则到指定位置
iptables -I INPUT 2 -i eth0 -p tcp --dport 80 -m state --state NEW,ESTABLISHED -j ACCEPT

# 删除一条规则
iptables -D INPUT 2

# 设置默认策略
iptables -P INPUT DROP

# 允许远程主机进行ssh连接
iptables -A INPUT -i eth0 -p tcp --dport 22 -m state --state NEW,ESTABLISHED -j ACCEPT

# 允许HTTP请求
iptables -A INPUT -i eth0 -p tcp --dport 80 -m state --state NEW,ESTABLISHED -j ACCEPT

# 限制ping 172.16.10.1主机的数据包数，平均2/s，最多不能超过3个
iptables -A INPUT -i eth0 -d 172.16.10.1 -p icmp --icmp-type 8 -m limit --limit 2/second --limit-burst 3 -j ACCEPT

# 限制ssh连接速率（默认策略是DROP）
iptables -I INPUT 1 -p tcp --dport 22 -d 172.16.10.1 -m state --state ESTABLISHED -j ACCEPT
iptables -I INPUT 2 -p tcp --dport 22 -d 172.16.10.1 -m limit --limit 2/minute --limit-burst 2 -m state --state NEW -j ACCEPT

# 显示单个IP的访问量
iptables -I INPUT -p tcp --dport 80 -m connlimit --connlimit-above 30 -j DROP

```

### iptables配合ping敲门

> 一种简单的玩法，我们可以构造一个ping的敲门来确保我们总能够开放22端口，避免由于防火墙的配置导致22端口无法连接到情况（只是一种玩法）

```bash
# 发送大小为6666字节的ping数据包5次
ping 172.16.10.1 -c 5 -s 6666
```

```bash
# ICMP报文结构:IP头部 20Bytes + ICMP头部 8Bytes + 数据部分Data
# 所以ping发送6666Byte的数据，iptables中就需要指定6666+20+8
iptables -A INPUT -p icmp -m icmp --icmp-type 8 -m length --length 6694 -m recent --name sshKeyList --set -j ACCEPT
# 可以通过cat /proc/net/xt_recent/sshKeyList中查看敲门成功的IP
iptables -A INPUT -p tcp --dport 22 -m recent --name sshKeyList --rcheck --seconds 30 --hitcount 1 -j ACCEPT
iptables -A INPUT -p tcp --dport 22 -m recent --name sshKeyList --rcheck --seconds 30 --hitcount 10 -j DROP

# 对于已建立SSH的连接放行
iptables -A INPUT -m state --state ESTABLISHED -p tcp -m tcp --dport 22 -j ACCEPT

# 禁止正常的ping数据包
iptables -A INPUT -p icmp --icmp-type 8 -j DROP
# 禁止22端口的访问
iptables -A INPUT -p tcp -m tcp --dport 22 -j DROP
```

## 引用和参考学习

[Linux防火墙基础 【iptables】](https://juejin.cn/post/7370963861645836297)

[学习使用iptables](https://linuxgeeks.github.io/2017/03/10/094107-%E5%AD%A6%E4%B9%A0%E4%BD%BF%E7%94%A8iptables/)

[Netfilter官方站点](http://www.netfilter.org/)

[iptables 入门](https://tuxknight-notes.readthedocs.io/en/latest/iptables/iptables.html)

[Iptables实践](https://desistdaydream.github.io/docs/1.%E6%93%8D%E4%BD%9C%E7%B3%BB%E7%BB%9F/Kernel/Network/Linux-%E7%BD%91%E7%BB%9C%E6%B5%81%E9%87%8F%E6%8E%A7%E5%88%B6/Netfilter/iptables/%E6%9C%80%E4%BD%B3%E5%AE%9E%E8%B7%B5/)

[JoyLau's Blog](https://blog.joylau.cn/2025/01/10/Linux-SSH-Iptables-Knock/)
