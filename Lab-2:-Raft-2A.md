# Lab 2: Raft 2A 实验记录

> 官方说明：[https://pdos.csail.mit.edu/6.824/labs/lab-raft.html](https://pdos.csail.mit.edu/6.824/labs/lab-raft.html)

完成时间：2023/07/15

## 1. 怎样算完成任务

在 Linux 中，进入 `./src/raft` 目录下，运行如下命令并将得到类似的输出：

```bash
$ go test -run 2A
Test (2A): initial election ...
  ... Passed --   3.5  3   58   16840    0
Test (2A): election after network failure ...
  ... Passed --   5.4  3  118   25269    0
Test (2A): multiple elections ...
  ... Passed --   7.3  7  624  138014    0
PASS
ok  	6.5840/raft	16.265s
```

最好提前加一个 `-race` 的 flag 来检测 data race：`go test -run 2A -race`。

<font color="#dd0000"><strong>踩坑：</strong>当有多个 goroutine 可能对同一共享变量进行**读写**时，一定要通过 mutex 来保护对其的访问，无论是读还是写。</font>如果一个共享变量总是只读的，那就不需要 mutex 保护了。

## 2. 实现思路

