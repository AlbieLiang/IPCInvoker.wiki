IPCInvoker中的Task是支持单例模式的，也就是给Task class加一个`@Singleton`注解修饰即可。调用逻辑无需做任何改动.

如：
```
@Singleton
public class IPCInvokeTask_PublishEvent implements IPCRemoteAsyncInvoke<Bundle, Bundle> {
    private int count;
    @Override
    public void invoke(Bundle data, IPCRemoteInvokeCallback<Bundle> callback) {
        count++;
        // do something
    }
}
```