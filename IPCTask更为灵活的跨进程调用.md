IPCTask提供了相对IPCInvoker更为丰富的接口，支持设置连接超时，连接回调，异常回调和缺省结果等。与此同时IPCTask支持基本数据类型，并提供了不同于IPCInvoker链式调用方式。

### 异步调用
```java
public class IPCTaskTestCase {
    
    private static final String TAG = "IPCTaskTestCase";
    
    public static void invokeAsync() {
        IPCTask.create("cc.suitalk.ipcinvoker.sample:push")
                .timeout(10)
                .async(AsyncInvokeTask.class)
                .data(new IPCString("test invokeAsync"))
                .defaultResult(false)
                .callback(new IPCInvokeCallback<Boolean>() {
                    @Override
                    public void onCallback(Boolean data) {
                        Log.i(TAG, "invokeAsync result : %s", data);
                    }
                }).invoke();
    }

    private static class AsyncInvokeTask implements IPCAsyncInvokeTask<IPCString, Boolean> {

        @Override
        public void invoke(IPCString data, IPCInvokeCallback<Boolean> callback) {
            callback.onCallback(true);
        }
    }
}
```

### 同步调用
```java
public class IPCTaskTestCase {

    private static final String TAG = "IPCTaskTestCase";

    public static void invokeSync() {
        Boolean result = IPCTask.create("cc.suitalk.ipcinvoker.sample:push")
                .timeout(20)
                .onExceptionObserver(new OnExceptionObserver() {
                    @Override
                    public void onExceptionOccur(Exception e) {
                        Log.e(TAG, "onExceptionOccur : %s", android.util.Log.getStackTraceString(e));
                    }
                })
                .serviceConnection(new ServiceConnection() {
                    @Override
                    public void onServiceConnected(ComponentName name, IBinder service) {
                        Log.i(TAG, "onServiceConnected(%s)", name);
                    }

                    @Override
                    public void onServiceDisconnected(ComponentName name) {
                        Log.i(TAG, "onServiceDisconnected(%s)", name);
                    }
                })
                .sync(SyncInvokeTask.class)
                .data("test invokeSync")
                .defaultResult(false)
                .invoke();
        Log.i(TAG, "invokeSync result : %s", result);
    }

    private static class SyncInvokeTask implements IPCSyncInvokeTask<String, Boolean> {

        @Override
        public Boolean invoke(String data) {
            return true;
        }
    }
}
```
上述示例中，通过IPCTask中的静态函数create创建一个IPCTask对象，通过IPCTask的timeout函数设置连接超时，通过serviceConnection接口设置Service连接回调，通过onExceptionObserver设置异常回调。
