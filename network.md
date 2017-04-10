## network
### 简介
network包主要负责网络相关操作，目前包含Retrofit二次封装、文件下载和Socket通讯三个部分。
### Retrofit二次封装使用
#### 第一步，初始化
首先让项目中的Application实现DefaultRetrofitConfig.ConfInfoProvider接口：
```
public final class SomeApplication extends Application implements DefaultRetrofitConfig.ConfInfoProvider {
    @Override
    public String getApplicationId() {
        return BuildConfig.APPLICATION_ID;
    }

    @Override
    public String getAppVersionName() {
        return BuildConfig.VERSION_NAME;
    }

    @Override
    public String getAppVersionCode() {
        return BuildConfig.VERSION_CODE + "";
    }

    @Override
    public String getBaseUrl() {
        return "后台的基础链接";
    }

    @Override
    public Application getApplication() {
        return this;
    }
}
```
#### 第二步，配置
* 直接使用库中提供的配置：
在Application的onCreate方法中
```
@Override
public void onCreate() {
    super.onCreate();
    RetrofitHelper.
            getInstance().
            init(DefaultRetrofitConfig.newInstance(this)::config);
}
```
默认配置将会帮你配置好缓存、Stetho、http请求头中的user-agent和请求超时。
* 使用自己的配置信息
```
@Override
public void onCreate() {
    super.onCreate();
    RetrofitHelper.getInstance().init(builder -> {
        //进行你的配置
    });
}
```
如果使用自己的配置则可以省去第一步的步骤。
#### 第三步，使用
和正常的Retrofit使用一样
```
Api yourApi = RetrofitHelper.getInstance().create(Api.class);
```
### 下载
文件下载将下载任务封装成一个个DownloadTask类。
#### 下载任务的创建
* 懒人创建法
```
DownloadTask task = new DownloadTask.DownloadBuilder(url).build();
```
这样创建的DownloadTask将会把文件保存到`/storage/emulated/0/Download/`目录，保存的文件名为url中的对应文件名。
* 详细创建
```
DowloadTask task = new DownloadTask.DownloadBuilder(url)
                .setFileName("filename.jpg") //设置文件名
                .setPath("save path") //设置保存的文件路径 
                .setInterceptors(new MockServer()) //设置拦截器,使用的是Okhttp中的拦截器
                .build();
```
#### 下载任务的执行
* 直接下载
```
task.start();
```
* 监听下载完成动作
```
task.onDownloadFinish(listener)
                .start();
```
* 任务暂停
```
task.pause();
```
* 暂停的任务重新开始
```
task.continueDownload();
```
*注意：重新开始任务用continueDownload而不是start*
* 任务取消
```
task.cancel();
```
任务取消之后将会删除已经下了一半的文件,并且不能调用start进行重新开始下载，要重新开始下载请看下面
* 任务克隆
```
DownloadTask newTask = task.selfClone();
```
克隆生成的任务将会可以重新调用start方法。
* 监听下载过程
```
task.toObservable()
                .subscribe(new Subscriber<DownloadInfo>() {
                    @Override
                    public void onCompleted() {
                        //下载完成回调
                    }

                    @Override
                    public void onError(Throwable e) {
                        //下载失败回调
                    }

                    @Override
                    public void onNext(DownloadInfo info) {
                        //每次下载进度更新的回调。
                    }
                });
```
### Socket通信
#### 介绍
socket包只暴露出ISocketClient接口和SocketFactory类,SocketFactory用于“生产”ISocketClient接口的实现。
#### 使用
* 同步获取ISocketClient
```
SocketFactory.getClient("your host", 8080, Charset.forName("UTF-8"));
```
该方法为同步获取ISocketClient，会阻塞当前线程，它还有几个重载的方法，详情请看SocketFactory源码中的注释文档。
* 异步获取ISocketClient
```
SocketFactory.getClientObservable("your host", 8080, Charset.forName("UTF-8")).
                subscribeOn(Schedulers.io()).
                observeOn(Schedulers.immediate()).
                subscribe(socketClient -> {
                    // socketClient即异步获取到的ISocketClient
                });
```
它还有一个重载方法，详情请看SocketFactory源码中的注释文档。
* ISocketClient的使用
向socket服务器发送一条消息
```
ISocketClient client = ...//获取ISocketClient
client.send("hello server");
```
监听接收来自服务器的消息
```
mClient.accept(msg -> {
    // msg 为服务器发送的消息
});
```
accept为轮询操作，会阻塞当前线程，如果不想让当前线程被阻塞，可以像下面这样：
```
ISocketClient newThreadAcceptClient = client.asyncLoopAccept();//这里名字取得好像不是很好
```
这样获取到的newThreadAcceptClient的accept方法将不会阻塞当前线程，但是这样接受消息的监听回调也会在新线程中，如果想让回调操作回到Ui线程，你可以这样做:
```
ISocketClient asyncAcceptClient = client.asyncLoopAccept().doAcceptActionOnMainThread();
```
现在就可以直接在监听回调中更新Ui了。
