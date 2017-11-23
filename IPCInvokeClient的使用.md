
IPCInvokeClient其内部是对IPCInvoker进行了一定的封装，针对指定的远端进程，支持IPCInvoker原本的同步和异步调用，实现了跨进程事件监听逻辑。

## IPCInvokeClient的相关接口

```
@AnyThread
public <T extends IPCAsyncInvokeTask> boolean invokeAsync(Bundle data, @NonNull Class<T> taskClass, IPCInvokeCallback callback)
```

```
@AnyThread
public <T extends IPCRemoteAsyncInvoke<InputType, ResultType>, InputType extends Parcelable, ResultType extends Parcelable>
            boolean invokeAsync(InputType data, @NonNull Class<T> taskClass, IPCRemoteInvokeCallback<ResultType> callback)
```

```
@WorkerThread
public <T extends IPCSyncInvokeTask> Bundle invokeSync(Bundle data, @NonNull Class<T> taskClass)
```

```
@WorkerThread
public <T extends IPCRemoteSyncInvoke<InputType, ResultType>, InputType extends Parcelable, ResultType extends Parcelable>
            ResultType invokeSync(InputType data, @NonNull Class<T> taskClass)
```

```
@AnyThread
public boolean registerIPCObserver(String event, @NonNull IPCObserver observer)
```

```
@AnyThread
public boolean unregisterIPCObserver(String event, @NonNull IPCObserver observer)
```

## IPCInvokeClient使用示例

#### 创建IPCInvokeClient
```
IPCInvokeClient client = new IPCInvokeClient("cc.suitalk.ipcinvoker.sample:push");

```
IPCInvokeClient在创建时已经指定远端进程（如示例中指定了远端进程为cc.suitalk.ipcinvoker.sample:push），所以其调 同步/异步 调用接口和[IPCInvoker中的同步/异步调用](https://github.com/AlbieLiang/IPCInvoker/wiki/IPCInvoker%E5%90%8C%E6%AD%A5%E4%B8%8E%E5%BC%82%E6%AD%A5%E8%B7%A8%E8%BF%9B%E7%A8%8B%E8%B0%83%E7%94%A8)是一致的，这里不再冗述，跨进程事件监听示例可以直接参考[跨进程事件IPCDispatcher与IPCObservable](https://github.com/AlbieLiang/IPCInvoker/wiki/%E8%B7%A8%E8%BF%9B%E7%A8%8B%E4%BA%8B%E4%BB%B6IPCDispatcher%E4%B8%8EIPCObservable)