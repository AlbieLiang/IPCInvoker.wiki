## XIPCInvoker与IPCInvoker的差异

XIPCInvoker是IPCInvoker的一个扩展实现，主要对IPCInvoker对跨进程调用的数据类型进行了扩展，可以支持Parcelable以外的数据类型。

### XIPCInvoker调用接口

#### 异步调用接口
```java
@AnyThread
public static <T extends IPCRemoteAsyncInvoke<InputType, ResultType>, InputType, ResultType>
            void invokeAsync(String process, InputType data, @NonNull Class<T> taskClass, IPCRemoteInvokeCallback<ResultType> callback)
```

#### 同步调用接口
```java
@WorkerThread
public static <T extends IPCRemoteSyncInvoke<InputType, ResultType>, InputType, ResultType>
            ResultType invokeSync(String process, InputType data, @NonNull Class<T> taskClass)
```

上述两个接口和IPCInvoker中的 同步/异步 调用接口不同的地方在于`InputType`和`ResultType`不在限定是Parcelable，可以是任意数据类型。

当然需要支持Parcelable之外的数据类型，需要提供该数据类型的`BaseTypeTransfer`实现类，并在IPCInvoker初始化时将其添加ObjectTypeTransfer中。

### 支持自定义跨进程数据类型

需实现`BaseTypeTransfer`接口，并在IPCInvoker初始化时将其添加到IPCInvoker的ObjectTypeTransfer中。

#### 自定义数据结构TestType

```java
public class TestType {

    public String key;

    public String value;
}
```

#### 实现BaseTypeTransfer接口

```java
public class TestTypeTransfer implements BaseTypeTransfer {
    @Override
    public boolean canTransfer(Object o) {
        return o instanceof TestType;
    }

    @Override
    public void writeToParcel(@NonNull Object o, Parcel dest) {
        TestType testTypeObj = (TestType) o;
        dest.writeString(testTypeObj.key);
        dest.writeString(testTypeObj.value);
    }

    @Override
    public Object readFromParcel(Parcel in) {
        TestType testTypeObj = new TestType();
        testTypeObj.key = in.readString();
        testTypeObj.value = in.readString();
        return testTypeObj;
    }
}
```

#### 初始化时将TestTypeTransfer添加到ObjectTypeTransfer中

```java
public class IPCInvokerApplication extends Application {

    private static final String TAG = "IPCInvokerSample.IPCInvokerApplication";

    @Override
    public void onCreate() {
        super.onCreate();
        // Initialize IPCInvoker
        IPCInvokerBoot.setup(this, new DefaultInitDelegate() {
            @Override
            public void onAttachServiceInfo(IPCInvokerInitializer initializer) {
                initializer.addIPCService(MainProcessIPCService.PROCESS_NAME, MainProcessIPCService.class);
                initializer.addIPCService(PushProcessIPCService.PROCESS_NAME, PushProcessIPCService.class);
            }

            @Override
            public void onAddTypeTransfer(TypeTransferInitializer initializer) {
                super.onAddTypeTransfer(initializer);
                initializer.addTypeTransfer(new TestTypeTransfer());
            }
        });
    }
}
```

#### 在XIPCInvoker中使用TestType

```java
TestType data = new TestType();
data.key = "wx-developer";
data.value = "XIPCInvoker";
final IPCInteger result = XIPCInvoker.invokeSync("cc.suitalk.ipcinvoker.sample:push", data, IPCInvokeTask_getInt.class);

Log.i(TAG, "result : %s", result.value);
```

### 跨进程事件XIPCDispatcher与XIPCObserver

XIPCDispatcher与XIPCObserver是IPCDispatcher与IPCObserver的扩展，与XIPCInvoker对IPCInvoker相同，XIPCDispatcher与XIPCObserver同样是为了支持自定数据类型而设计的，接口使用与原接口一致，这里就不再冗述了.

