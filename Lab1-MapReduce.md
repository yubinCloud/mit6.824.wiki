# Lab 1: MapReduce 实验记录

完成时间：2023/05/03

## 1. 怎样算是完成 Lab？

在 Linux 中，进入 `./src/main/` 目录下，运行脚本 `test-mr.sh` 即可：

```bash
cd src/main
bash test-mr.sh
```

## 2. 这个 MapReduce 怎样用？

> 如果不特殊说明，本文所说的 MapReduce 都是指的该 lab 所实现的 MapReduce 框架。

### 2.1 sequential 版本

原实验已经给出了 MapReduce 的顺序实现，位于 `src/main/mrsequential.go` 中，可以参考这个来实现我们的分布式版本。顺序版本的运行方式为：

```bash
cd src/main
rm mr-out-*
go build -buildmode=plugin ../mrapps/wc.go
go run mrsequential.go wc.so pg*.txt
```

运行上述命令后，程序结果被写入到 `mr-out-0` 文件中。以上便完成了一个 wordcount 的任务。

### 2.2 我们的任务——分布式版本

map 函数与 reduce 函数都是以 Golang 插件机制的形式来被 MapReduce 框架所调用的，具体的 map 函数与 reduce 函数都已写在 `src/mrapps/` 目录下面，比如 `wc.go` 中就是用来实现 WordCount 任务的 map 与 reduce 函数的实现。
 
该框架分为 coordinator 与 worker，其中 coordinator 就是原论文所指的 master，分别启动两个程序即可运行该框架：

```bash
cd src/main
rm mr-*  # 清除掉程序运行的中间文件
go build -buildmode=plugin ../mrapps/wc.go  # 构建 wordcount 的插件

go run mrcoordinator.go pg-*.txt  # 运行 coordinator
go run mrworker.go wc.so   # 运行 worker，并指定 map 与 reduce 使用 wordcount 的实现
```

运行这两个进程后，可以看到程序的运行结果便被写入到 `mr-out-X` 文件中，其中 `X` 代表写入这个文件的 reducer 的 ID。

## 3. 代码架构