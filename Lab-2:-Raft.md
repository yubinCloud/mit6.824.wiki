# Lab 2: Raft 实验记录

> 官方说明：[https://pdos.csail.mit.edu/6.824/labs/lab-raft.html](https://pdos.csail.mit.edu/6.824/labs/lab-raft.html)

完成时间：2023/07/25

## 1. 总思路

每一个 struct `Raft` 的实例代表一个运行 Raft 算法的 server，而上层的 service（比如 KV server）或 tester 会使用这些实例来实现共识。

实验的过程一定要多看官方说明的 Hint 和 Raft 原论文，尤其是其中的 Figure 2。

在我的实现中，每个 raft 有两个特殊的 goroutine 一直在运行着：

1. `ticker()`：它会周期性的 sleep，然后醒来再做一些周期性需要做的事情。对于 leader，会通过 ticker 完成周期性地发送 heartbeat；而对于 follower，会通过 ticker 完成 election timeout 并进行 leader election。
2. `applier()`：它负责在后台完成日志的 commit，它周期性地检查 commitIndex 与 lastApplied，每当发现 `lastApplied < commitIndex` 时，就会将闭区间 [lastApplied + 1: commitIndex] 内的 log 进行 commit。

raft 之间的交互主要通过三个 RPC 进行：

- RequestVote：通过投票选举出本 term 的 leader
- AppendEntries：leader 将 log 封装成 AppendEntries 发送给 follower 完成日志复制
- InstallSnapshot：由于日志需要定期压缩清理，当 follower 需要 leader 一个已被清理的 log 时，leader 会直接通过该 RPC 向 follower 发送一个 snapshot

## 2. 