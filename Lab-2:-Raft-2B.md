# Lab 2: Raft - log replication 实验记录

> 官方说明：[https://pdos.csail.mit.edu/6.824/labs/lab-raft.html](https://pdos.csail.mit.edu/6.824/labs/lab-raft.html)

完成时间：2023/07/20

## 1. 怎样算完成任务

在 Linux 中，进入 `./src/raft` 目录下，运行如下命令并将得到类似的输出：

```shell
$ go test -run 2B
Test (2B): basic agreement ...
  ... Passed --   1.2  3   16    4254    3
Test (2B): RPC byte count ...
  ... Passed --   4.0  3   60  115274   11
Test (2B): test progressive failure of followers ...
  ... Passed --   5.2  3  128   27834    3
Test (2B): test failure of leaders ...
  ... Passed --   6.0  3  238   48868    3
Test (2B): agreement after follower reconnects ...
  ... Passed --   5.9  3  149   38969    8
Test (2B): no agreement if too many followers disconnect ...
  ... Passed --   4.0  5  211   46830    4
Test (2B): concurrent Start()s ...
  ... Passed --   1.5  3   26    7274    6
Test (2B): rejoin of partitioned leader ...
  ... Passed --   5.3  3  175   37799    4
Test (2B): leader backs up quickly over incorrect follower logs ...
  ... Passed --  13.6  5 2034 1591471  102
Test (2B): RPC counts aren't too high ...
  ... Passed --   2.6  3   70   21361   12
PASS
ok      6.5840/raft     49.277s
```

个人感觉这个是 lab 2 中最难的一个，也是 Raft 实现中的最核心的一部分代码。

## 2. 要做什么

2B 部分主要实现日志复制，2A 部分已经实现了 leader election，tester 会向选出的 leader 追加新的日志，leader 需要通过 AppendEntries RPC 将这些日志复制到 followers 中，并在 majority 收到日志后 commit 该日志。

所以这部分最重要的就是实现 `AppendEntriesHandler()` 来接收 leader 的 AppendEntries RPC 请求，并实现 `logReplication()` 来实现 leader 向 followers 完成日志复制。

## 3. 实现思路

