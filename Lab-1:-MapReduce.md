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

原程序已经写好了 `src/main` 中的 `mrcoordinator.go` 与 `mrworker.go` 两个程序，这两个程序是我们运行的主入口，他们的核心功能是通过调用 `src/mr` 包下面的 `coordinator.go` 和 `worker.go` 来实现的，而 mr package 下面的文件就是我们所要写代码的地方，我们通过在这个包里写代码来实现 MapReduce 的功能，并被 main 包调用来完成测试与验收。

## 3. 代码架构

### 3.1 程序整体架构

本实验通过多进程来模拟分布式多节点的情况。首先启动 coordinator 进程，之后在启动多个 worker 进程，coordinator 中记录了所有需要完成的 task 和这些 task 的状态，worker 通过 RPC 来向 coordinator 请求 task，并在拿到 task 后来执行 task，执行完后再告诉 coordinator。不断循环上述过程，直到所有 task 完成，这个 MapReduce 就可以结束了。

task 一共分为四种：

- mapper task：需要 worker 来执行 map；
- reducer task：需要 worker 来执行 reduce；
- empty task：表示当前 coordinator 已经把所有需要做的 map 或 reduce 的 task 都分配出去了，但存在已分配但未完成的任务，因此需要让 worker 等一会；
- terminate task：表示所有任务都已经完成了，告诉 worker 可以退出了。

map function 与 reduce function 是通过 golang 的插件机制来被 MapReduce 调用的，在 `mrworker.go` 中，worker 通过 `loadPlugin` 函数将 map function 与 reduce function 加载了进来，并称为 `mapf` 与 `reducef`。

**coordinator 与 worker 的交互**：worker 每次通过 RPC 调用 coordinator 的 `AssignTask` 函数来获得其中一个任务，然后执行对应任务，如果执行的是 mapper 或 reducer 的任务，那么 worker 执行完之后需要通过 RPC 再次调用 coordinator 的 `MapperTaskCompletedCallback` 或 `ReducerTaskCompletedCallback` 来告诉 coordinator “我执行完了”，从而让 coordinator 更改这个 task 的状态。

**coordinator 如何判断 worker 崩溃**：coordinator 并不知道有哪些 worker，因此 task 分配出去之后，coordinator 无法直接通过问 worker 来得知 task 的运行情况以及 worker 是否崩溃，因此 coordinator 会给每个分配出去的任务一个 `assignBeginTime`，并通过监控这个 task 的运行时长来决定运行这个 task 的 worker 是否崩溃，如果 task 分配出去之后很长时间没有完成，那么 coordinator 会重置这个任务，并在之后分配给其他的 worker 来完成。这种周期性的检查实现在了 `checkTasks()` 函数中，并放在一个 goroutine 中不断运行。

**mapper 与 reducer 任务的划分**：MapReduce 中会将 task 分成 M 个 map tasks 和 R 个 reduce tasks，其中：

- reduce task 的数目 R 是在 MapReduce 程序运行时人为指定的，即 `MakeCoordinator()` 函数中的 `nReduce` 参数。 
- map task 的数目 M 取决于输入文件的数目，map 的输入一个 filename 为 key、file-content 为 value 的 KV pair，因此有多少个输入文件，就有多少对 KV pair，也就有多少个 map task。

### 3.2 mapper 与 reducer 做的事情

#### 3.2.1 mapper

当 worker 接收到 map task 后，这个 worker 其实就成了一个 mapper，它的输入是一个 filename 为 key、file-content 为 value 的 KV pair。其实 map task 只告诉了它 filename，因此 mapper 需要先读取这个文件并得到 file-content，然后对 file-content 调用 mapf 得到一堆 kv 作为中间结果，并将这些中间结果放入到 R 个 bucket 中，每个 bucket 的 kv 会被输给一个 reducer。因此这些中间结果被以 JSON 格式序列化到文件中，文件名为 `mr-X-X`，第一个 X 代表 mapper 的 ID，第二个 X 代表 reducer 的 ID，比如 `mr-1-2` 表示第 1 个 mapper 产生的要给第 2 个 reducer 的中间结果。

#### 3.2.2 reducer

当 worker 接收到 reduce task 后，这个 worker 也就成了一个 reducer，它读取所有要交给它的中间结果，然后调用 reducef 得到最终结果，并将最终结果写入到 `mr-out-X` 文件中，这里的 X 是 reducer 的 ID。

### 3.3 重要的 struct

#### 3.3.1 Task struct

Task 表示 coordinator 中要分配下去的 task 类：

```go
type Task struct {
	TaskType        string    // task 的类型：mapper、reducer、empty 和 terminate 之一
	TaskId          int       // 负责完成这个 task 的 mapper 或 reducer 的 ID
	filename        string    // task 输入的文件名
	assignBeginTime time.Time // task 分配下去的时间
}
```

#### 3.3.2 Coordinator struct

这个 struct 中存储了 coordinator 所需要维护的信息，主要包括：

- mutex：由于 worker 通过 RPC 调用 coordinator 时，会出现并发访问这个共享资源的问题，因此需要使用 mutex 来保护资源；
- mapper 与 reducer 的数量
- tasks：包括所有的 map tasks 和 reduce tasks，以及它们的状态：idle、in-progress 和 completed。