[Home](Home) › [Function Finder](Function-Finder) › **Running things at once**

# Running things at once

The functions to start goroutines, pass values over channels, run async tasks, use threads and locks, grouped by what you want to do. The **From** column says what a program needs before it can call one:

- **built-in**: nothing; it is always available.
- `std/async`: `#import "std/async"`, then `using async` to call it by its bare name.
- `std/tasks`: `#import "std/tasks"`, then `using tasks` to call it by its bare name.
- `fbatomic.bi`: `#include "fbatomic.bi"`.
- `fbthread.bi`: `#include "fbthread.bi"`.

Jump to: [Start a goroutine](#start-a-goroutine) · [Make a channel](#make-a-channel) · [Send and receive values](#send-and-receive-values) · [Close and drain a channel](#close-and-drain-a-channel) · [Hand out one end of a channel](#hand-out-one-end-of-a-channel) · [Wait for a group of goroutines](#wait-for-a-group-of-goroutines) · [Ask goroutines to stop](#ask-goroutines-to-stop) · [Check on the scheduler](#check-on-the-scheduler) · [Run async procedures as tasks](#run-async-procedures-as-tasks) · [Wait inside an async procedure](#wait-inside-an-async-procedure) · [Wait for several tasks at once](#wait-for-several-tasks-at-once) · [Cancel a task, or see that it was](#cancel-a-task-or-see-that-it-was) · [Walk an async stream](#walk-an-async-stream) · [Run loops on several threads or under a UI](#run-loops-on-several-threads-or-under-a-ui) · [Write your own awaitable](#write-your-own-awaitable) · [Start and wait for threads](#start-and-wait-for-threads) · [Lock shared data with a mutex](#lock-shared-data-with-a-mutex) · [Wait for a signal with a condition variable](#wait-for-a-signal-with-a-condition-variable) · [Change a shared value without a lock](#change-a-shared-value-without-a-lock)

## Start a goroutine

| Function | What it does | From |
|---|---|---|
| [spawn](Modern-Chan-Spawn) | Runs a procedure alongside the program, copying its arguments at that moment. | `std/tasks` |

## Make a channel

| Function | What it does | From |
|---|---|---|
| [Channel](Modern-Chan-Channel-Channel) | Holds a typed queue between goroutines; copies share it, and a new one is nil. | `std/tasks` |
| [Channel.Capacity](Modern-Chan-Channel-Capacity) | Returns the buffer size the channel was made with; 0 means each value is handed over. | `std/tasks` |
| [Channel.IsNil](Modern-Chan-Channel-IsNil) | Returns true for a default-constructed channel, which blocks forever if used. | `std/tasks` |

## Send and receive values

| Function | What it does | From |
|---|---|---|
| [Channel.Send](Modern-Chan-Channel-Send) | Sends a value, waiting for room or a receiver; raises an error if the channel is closed. | `std/tasks` |
| [Channel.Receive](Modern-Chan-Channel-Receive) | Receives a value, waiting for one; returns false once closed and drained. | `std/tasks` |
| [Channel.TrySend](Modern-Chan-Channel-TrySend) | Sends a value only if it can go at once; returns false if it would have to wait. | `std/tasks` |
| [Channel.TryReceive](Modern-Chan-Channel-TryReceive) | Receives a value only if one is ready; returns false if empty or closed. | `std/tasks` |
| [Channel.SendFor](Modern-Chan-Channel-SendFor) | Sends a value, waiting at most ms milliseconds; returns false on a timeout. | `std/tasks` |
| [Channel.ReceiveFor](Modern-Chan-Channel-ReceiveFor) | Receives a value, waiting at most ms milliseconds; false on a timeout or end of stream. | `std/tasks` |
| [Channel.SendAsync](Modern-Chan-Channel-SendAsync) | Sends a value from an async procedure, the task waiting rather than the thread. | `std/tasks` |
| [Channel.ReceiveAsync](Modern-Chan-Channel-ReceiveAsync) | Receives a value in an async procedure, the task waiting; false once closed and drained. | `std/tasks` |

## Close and drain a channel

| Function | What it does | From |
|---|---|---|
| [Channel.Close](Modern-Chan-Channel-Close) | Marks that no more values will be sent; values already buffered are still delivered. | `std/tasks` |
| [Channel.IsClosed](Modern-Chan-Channel-IsClosed) | Returns true once the channel is closed, even while values are still buffered. | `std/tasks` |
| [Channel.Count](Modern-Chan-Channel-Count) | Returns how many values are buffered right now, as a snapshot. | `std/tasks` |
| [Channel.GetIterator](Modern-Chan-Channel-GetIterator) | Returns the iterator a for each loop uses to receive until the channel is drained. | `std/tasks` |
| [ChannelIterator](Modern-Chan-Channel-ChannelIterator) | Holds a for each loop's place while it receives from a channel. | `std/tasks` |

## Hand out one end of a channel

| Function | What it does | From |
|---|---|---|
| [SendChan](Modern-Chan-Channel-SendChan) | Holds a send-only view of a channel, for a procedure that only produces. | `std/tasks` |
| [RecvChan](Modern-Chan-Channel-RecvChan) | Holds a receive-only view of a channel, which cannot send to it or close it. | `std/tasks` |

## Wait for a group of goroutines

| Function | What it does | From |
|---|---|---|
| [WaitGroup.Add](Modern-Chan-Add) | Adds 1, or a given amount, to the work outstanding; call it before the spawn. | `std/tasks` |
| [WaitGroup.Done](Modern-Chan-Done) | Subtracts one from the work outstanding; raises an error if it would go below zero. | `std/tasks` |
| [WaitGroup.Wait](Modern-Chan-Wait) | Waits until the work outstanding reaches zero. | `std/tasks` |
| [WaitGroup.WaitFor](Modern-Chan-WaitFor) | Waits at most ms milliseconds for the work to reach zero; returns false on a timeout. | `std/tasks` |
| [WaitGroup.Count](Modern-Chan-Count) | Returns how much work is still outstanding, as a snapshot. | `std/tasks` |

## Ask goroutines to stop

| Function | What it does | From |
|---|---|---|
| [Context](Modern-Chan-Context) | Holds the background context, which is never cancelled and is the root of all others. | `std/tasks` |
| [WithCancel](Modern-Chan-WithCancel) | Returns a child context that you cancel yourself. | `std/tasks` |
| [WithTimeout](Modern-Chan-WithTimeout) | Returns a child context that cancels itself after the given milliseconds. | `std/tasks` |
| [CancelContext.Cancel](Modern-Chan-Cancel) | Cancels the context and every context made from it; a second call is harmless. | `std/tasks` |
| [Context.IsCancelled](Modern-Chan-IsCancelled) | Returns true once the context is cancelled or its deadline has passed. | `std/tasks` |
| [Context.Err](Modern-Chan-Err) | Returns why the context ended: "cancelled", "deadline exceeded", or "" while live. | `std/tasks` |

## Check on the scheduler

| Function | What it does | From |
|---|---|---|
| [GoroutineCount](Modern-Chan-GoroutineCount) | Returns how many goroutines exist right now, as a snapshot for diagnostics. | `std/tasks` |
| [WorkerCount](Modern-Chan-WorkerCount) | Returns how many OS threads the scheduler is running goroutines on. | `std/tasks` |

## Run async procedures as tasks

| Function | What it does | From |
|---|---|---|
| [Run](Modern-Async-Run) | Runs a loop on this thread until a task is done, then returns the task's value. | `std/async` |
| [RunSub](Modern-Async-RunSub) | Runs a loop on this thread until an async sub's task is done. | `std/async` |
| [Start](Modern-Async-Start) | Schedules a task on the current loop and returns it; it runs from the loop's next turn. | `std/async` |
| [StartSub](Modern-Async-StartSub) | Schedules an async sub's task on the current loop and returns it. | `std/async` |
| [Task](Modern-Async-Task) | Holds an async procedure's work, started or not; await it for its value or its end. | `std/async` |
| [Task.Result](Modern-Async-Task-Result) | Returns the value of a task that is done; runtime error 1 if it is not. | `std/async` |
| [Task.IsDone](Modern-Async-Task-IsDone) | Returns true once a task has finished with a value; false while pending or if cancelled. | `std/async` |

## Wait inside an async procedure

| Function | What it does | From |
|---|---|---|
| [Delay](Modern-Async-Delay) | Returns a timer to await: the task waits ms milliseconds while the loop runs others. | `std/async` |
| [Yield](Modern-Async-Yield) | Returns an awaitable that gives up one turn: every task already ready runs first. | `std/async` |
| [Offload](Modern-Async-Offload) | Runs a blocking function on the goroutine pool and gives its result to the awaiting task. | `std/async` |

## Wait for several tasks at once

| Function | What it does | From |
|---|---|---|
| [WhenAll](Modern-Async-WhenAll) | Starts two or three tasks together and gives all their values as a tuple. | `std/async` |
| [WhenAny](Modern-Async-WhenAny) | Starts two or three tasks and gives the index and value of the first to finish. | `std/async` |
| [WithTimeout](Modern-Async-WithTimeout) | Gives a task's value as an Optional, or None and the task cancelled if it takes too long. | `std/async` |
| [TaskGroup](Modern-Async-TaskGroup) | Holds child tasks started together and joined explicitly; dropped, it cancels the rest. | `std/async` |
| [TaskGroup.Start](Modern-Async-TaskGroup-Start) | Starts a task on the current loop and adds it to the group. | `std/async` |
| [TaskGroup.JoinAll](Modern-Async-TaskGroup-JoinAll) | Returns a task that waits for every child, in the order started. | `std/async` |
| [TaskGroup.Count](Modern-Async-TaskGroup-Count) | Returns how many children have been started into the group, done or not. | `std/async` |
| [TaskGroup.Item](Modern-Async-TaskGroup-Item) | Returns a handle to the child at an index, counting from 0 in the order started. | `std/async` |
| [TaskGroup.GetAsyncIterator](Modern-Async-TaskGroup-GetAsyncIterator) | Returns the walk that for each await uses to give each child as it settles. | `std/async` |

## Cancel a task, or see that it was

| Function | What it does | From |
|---|---|---|
| [WithTimeout](Modern-Async-WithTimeout) | Gives a task's value as an Optional, or None and the task cancelled if it takes too long. | `std/async` |
| [IsCancelled](Modern-Async-IsCancelled) | Returns true inside a running task that has been asked to stop. | `std/async` |
| [Outcome](Modern-Async-Outcome) | Returns an awaitable that gives a task's value as an Optional, None if it was cancelled. | `std/async` |
| [Task.Cancel](Modern-Async-Task-Cancel) | Cancels a task: it is destroyed where it waits, running its destructors and defers. | `std/async` |
| [Task.IsCancelled](Modern-Async-Task-IsCancelled) | Returns true once a task has been cancelled and destroyed. | `std/async` |

## Walk an async stream

| Function | What it does | From |
|---|---|---|
| [TaskGroup.GetAsyncIterator](Modern-Async-TaskGroup-GetAsyncIterator) | Returns the walk that for each await uses to give each child as it settles. | `std/async` |
| [AsyncStream](Modern-Async-AsyncStream) | Holds an async generator's elements, produced one at a time as for each await asks. | `std/async` |
| [AsyncStream.GetAsyncIterator](Modern-Async-AsyncStream-GetAsyncIterator) | Returns the walk over a stream: await MoveNextAsync for each element, then read Value. | `std/async` |

## Run loops on several threads or under a UI

| Function | What it does | From |
|---|---|---|
| [RunLoops](Modern-Async-RunLoops) | Runs n loops, one per thread, each with its own first task; returns when all have ended. | `std/async` |
| [Post](Modern-Async-Post) | Runs a sub on a given loop's thread at its next turn, from any thread. | `std/async` |
| [LoopCount](Modern-Async-LoopCount) | Returns how many loops RunLoops( 0, ... ) runs: one per hardware thread. | `std/async` |
| [CurrentLoop](Modern-Async-CurrentLoop) | Returns the loop running on this thread, or 0 when there is none. | `std/async` |
| [HostOpen](Modern-Async-HostOpen) | Makes a loop on this thread that a UI's own event pump drives, and returns it. | `std/async` |
| [HostDrain](Modern-Async-HostDrain) | Runs what a hosted loop has ready and returns the milliseconds to its next timer. | `std/async` |
| [HostClose](Modern-Async-HostClose) | Ends a hosted loop, cancelling every task still pending so that its cleanup runs. | `std/async` |

## Write your own awaitable

| Function | What it does | From |
|---|---|---|
| [Resumer](Modern-Async-Resumer) | Holds the handle an awaiter keeps to put its suspended task back on the loop. | `std/async` |
| [Resumer.Resume](Modern-Async-Resumer-Resume) | Puts the suspended task back on its loop's ready queue; called once per suspension. | `std/async` |
| [Resumer.Hold](Modern-Async-Resumer-Hold) | Marks the task as waiting for a Resume from another thread or from I/O. | `std/async` |
| [Resumer.Unhold](Modern-Async-Resumer-Unhold) | Ends a hold with no Resume, when the wake will not come; on the loop's thread. | `std/async` |

## Start and wait for threads

| Function | What it does | From |
|---|---|---|
| [ThreadCreate](Threadcreate) | Starts a procedure on a new thread, passing it one pointer; returns the thread handle. | built-in |
| [ThreadWait](Threadwait) | Waits for a thread to finish, then releases its handle. | built-in |
| [ThreadDetach](Threaddetach) | Releases a thread handle without waiting; the thread runs on to its end. | `fbthread.bi` |
| [ThreadSelf](Threadself) | Returns the handle of the thread that calls it. | `fbthread.bi` |

## Lock shared data with a mutex

| Function | What it does | From |
|---|---|---|
| [MutexCreate](Mutexcreate) | Creates a mutex and returns its handle, or 0 on failure. | built-in |
| [MutexLock](Mutexlock) | Locks a mutex, waiting while another thread holds it. | built-in |
| [MutexUnlock](Mutexunlock) | Unlocks a mutex so that a waiting thread can take it. | built-in |
| [MutexDestroy](Mutexdestroy) | Destroys a mutex once no thread is using it. | built-in |

## Wait for a signal with a condition variable

| Function | What it does | From |
|---|---|---|
| [CondCreate](Condcreate) | Creates a condition variable and returns its handle, or 0 on failure. | built-in |
| [CondWait](Condwait) | Unlocks the mutex and waits for a signal, then locks the mutex again. | built-in |
| [CondSignal](Condsignal) | Wakes one thread waiting on the condition; the signal is lost if none is waiting. | built-in |
| [CondBroadcast](Condbroadcast) | Wakes every thread waiting on the condition. | built-in |
| [CondDestroy](Conddestroy) | Destroys a condition variable once no thread is waiting on it. | built-in |

## Change a shared value without a lock

| Function | What it does | From |
|---|---|---|
| [FB.Atomic](Category-Atomics) | Holds one value that threads read and change in indivisible steps, with a memory order. | `fbatomic.bi` |

## See Also

- [Goroutines and channels guide](Category-Goroutines-and-Channels)
- [Goroutines tutorial](Modern-Goroutines-Tutorial)
- [Async and await guide](Category-Async-Await)
- [Async and await tutorial](Modern-Async-Await-Tutorial)
- [Threading support functions](Category-Threading-Support-Functions)

---

[Home](Home) · [Function Finder](Function-Finder) · [Keyword Index](Keyword-Index)

<!-- Generated by tools/wikifinder/finder.py. Edit the data, not this page. -->
