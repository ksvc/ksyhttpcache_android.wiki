## 预缓存
KSY Android HttpCache模块提供了预缓存功能, 该功能主要目标是在用户开始播放视频前就可以将视频预先缓存至本地。

预缓存能更快加速开播，推荐短视频列表播放中使用该功能。

### 1. 功能说明
* 版本要求
AndroidHttpCache版本: v1.2.0及以上版本

* 不支持的情况
不支持``HLS``的预缓存功能

* 特殊逻辑
由预缓存发起的下载任务，只能由预缓存接口关闭。
播放器关闭播放，并不会中断下载行为。

### 2. 基本接口
SDK提供两个API, 建议调用``startPreDownload``开始预缓存之后应调用``stopPreDownload``停止预缓存
```java
/**
 * 开启视频预加载, 需要在{@link #startServer()}之后调用
 * @param url 视频真实播放地址
 */
public void startPreDownload(String url)

/**
 * 停止视频预加载, 需要在{@link #startServer()}之后调用
 * @param url 视频真实播放地址
 */
public void stopPreDownload(String url)
```

### 3. 使用示例
```java
private KSYProxyService mProxyService;

private String url = "http://xxx.com/test.mp4";
// 设置错误监听器
mProxyService.registerErrorListener(mOnErrorListener);
// 设置最大缓存size为1GB
mProxyService.setMaxCacheSize(1024*1024*1024);

mProxyService.startServer();
// 设置缓存状态监听器
mProxyService.registerCacheStatusListener(mCacheStatusListener, url);
// 开始预缓存
mProxyService.startPreDownload(url);

// ...

// 停止预缓存
mProxyService.stopPreDownload();
```