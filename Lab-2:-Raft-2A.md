# Lab 2: Raft 2A 实验记录

> 官方说明：[https://pdos.csail.mit.edu/6.824/labs/lab-raft.html](https://pdos.csail.mit.edu/6.824/labs/lab-raft.html)

完成时间：2023/07/15

## 1. 怎样算完成任务

在 Linux 中，进入 `./src/raft` 目录下，运行如下命令并将得到类似的输出：

```shell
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

❗**踩坑**：当有多个 goroutine 可能对同一共享变量进行**读写**时，一定要通过 mutex 来保护对其的访问，无论是读还是写。如果一个共享变量总是只读的，那就不需要 mutex 保护了。

## 2. 实现思路

### 2.1 要做什么？

所有代码的修改均在 `src/raft/raft.go` 中，2A 实验主要实现 leader election，且不需要考虑成员变更的情况。

每一个 `Raft` struct 的对象（`rf`）代表一个集群节点，其中 `peers` 字段记录了集群中的所有节点，且所有 Raft 对象的 `peers` 均相同，因此一个节点在 `peers` 中的索引就是这个节点的 ID。

service 或 tester 通过使用 Raft 对象 `rf` 来使用 Raft 算法，因此我们这里要实现的 `rf` 是最终要为一个 service 或 tester 来用。

每个 Raft 对象通过 `Make()` 函数创建并初始化，该对象的变量名为 `rf`，而我们的目的就是要支持下面四个函数：

```go
// create a new Raft server instance:
rf := Make(peers, me, persister, applyCh)

// start agreement on a new log entry:
rf.Start(command interface{}) (index, term, isleader)

// ask a Raft for its current term, and whether it thinks it is leader
rf.GetState() (term, isLeader)

// each time a new entry is committed to the log, each Raft peer
// should send an ApplyMsg to the service (or tester).
type ApplyMsg

```

- `Make()` 创建并初始化一个 Raft 对象
- `rf.Start()` 追加一个 log entry，并试图让集群达成共识
- `rf.GetState()` 获取这个 Raft 对象的状态，包括它的当前 term 和它是否认为自己是 leader
- `ApplyMsg`，当一个 log entry 被 committed 后，向使用该 Raft 的 service 或 tester 发送一个 ApplyMsg。

在实验 2A 中，我们主要是需要实现一下 `Make()` 和 `rf.GetState()`，tester 通过调用 `rf.GetState()` 来判断当前集群在一个 term 里是否只有一个 leader，并以此来检查我们的代码正确性。

在具体实现时，应该严格参照原论文的 figure 2。

### 2.2 涉及的两个 RPC

这里有两个发送 RPC 的函数：

- `sendRequestVote()`：发送 RequestVote 的 RPC 请求
- `sendAppendEntries()`：发送 AppendEntries 的 RPC 请求

有两个处理 RPC 请求的函数：

- `RequestVote()`：接收 RequestVote 的 RPC 请求并进行处理
- `AppendEntriesHandler()`：接收 AppendEntries 的 RPC 请求并进行处理

所有 server 之间仅通过这两个 RPC 进行交互。在实现这些 RPC 的处理逻辑时，一定要参考着原论文 figure 2 中讲解的逻辑来实现，并防止遗漏一些特殊情况和一些判断条件，

### 2.3 role 的转换

一个 rf 对象一共可能有三种 role：

- follower
- candidate
- leader

在 `Make()` 创建出 rf 对象后，会开启一个 `ticker()` 的 goroutine 放在后台一直运行着，它会周期性 `做一些事情 -> 睡眠一段时间 -> 做一些事情 -> 睡眠一段时间 -> ...`。所以我们可以在这里实现 election timeout，也可以在这里实现 leader 的发送心跳包：

- 如果 rf 是 follower 或 candidate，那么它周期性做的事情就是检查一下这段时间是否有接收到 AppendEntries 或 RequestVote 的请求，如果没有，那么就算是 election timeout，并转变为新 term 的 candidate 发起选主投票；
- 如果 rf 是 leader，那么这里周期性做的事情就是向所有 server 发送一个 heartbeat。

#### 2.3.1 follower -> candidate

其实就是刚刚介绍的，在 election timeout 后，就转变为新 term 的 candidate 了，然后接着发起选主投票。

#### 2.3.2 candidate -> leader

在 rf 向其他 server 征求投票后，每获得一个投票就检查一下总票数是否达到了 majority，如果达到了，那就转变为 leader 并向所有 server 发送一个 heartbeat 来宣示自己的 leader 地位。

#### 2.3.3 leader/candidate -> follower

原论文中说了，任何 server 在处理 RPC 的 request 或 response 时，都会比较对方的 term 与自己的当前 term，一旦对方的 term 大于自己的 term，那自己就要转变为 follower 并将 term 设置成跟对方一样大。

其实这里就包括了 leader/candidate -> follower 的转变，一个过期的 leader/candidate 在跟别人交互时发现别人的 term 更大的话，就会自觉转变为 follower，从而实现了 leader -> follower 的转变。


还有一种情况是最新 term 的 leader 通过 heartbeat 来向所有人宣示 leader 地位的时候，也就是 server 在处理 AppendEntries RPC 请求的时候，一旦接收到这个请求且对方的 term 合理，那么说明这个新 term 的 leader 已经选出来了，如果自己还是这个新 term 的 candidate 的话，也要自觉变成 follower。

#### 2.3.4 role 转变过程的注意点

❗**踩坑**：`votedFor` 和 `voteCnt` 分别需要与 term 相对应，也就是说，当 term 变大时，`votedFor` 和 `voteCnt` 要置为初始值，防止状态的混乱导致错误的行为。

### 2.4 锁的使用

这里每个 rf 对象有一个 `mu` 字段来存放了一个互斥锁，在后面的处理过程中，为了防止 data race，要注意：

- 对于 rf 中只读且不会再变化的字段，如 `rf.peers`、`rf.me` 等字段，在读取时不需要加锁就可以直接访问；
- 对于 rf 中会有多个线程对其修改的字段，如 `rf.currentTerm`、`rf.votedFor` 等字段，每次读写都需要加上锁才行。

### 2.5 goroutine 的使用

在这里主要有两个地方使用了 goroutine：

1. 启动 `ticker()` 来周期性的做一些事情
2. 发送 RPC 请求的时候需要开启一个新的 goroutine

### 2.6 时间的设置

这个实验的**时间设置非常重要**，这里主要需要设置两个时间：

1. election timeout 的时间
2. leader 周期性发送 heartbeat 的间隔时间

论文 5.6 节中已经说明，必须 `broadcastTime << electionTimeout`，leader 周期性发送 heartbeat 的间隔时间直接决定了 broadcastTime，因此两者的大小需要确定好。

但由于本 lab 的题目要求与论文中的应用情况不一致，因此论文中建议的时间取值范围不能直接使用。

实验 2A 中明确说明：

> **Hint**: The tester requires that the leader send heartbeat RPCs no more than ten times per second.

因此 heartbeat 的间隔时间设置为 100 milliseconds，从而保证每秒不会超过 10 次 heartbeat 请求，而为了保证 `broadcastTime << electionTimeout`，electionTimeout 在这里设置成了随机在 800 - 1800 milliseconds 范围内。

## 3. 总结

实现以上思路后，基本上这个 lab 2 的 2A 部分就差不多了，编写完成后使用如下命令测试是否成功：

```shell
go test -run 2A -race
```
