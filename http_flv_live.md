
对于http flv直播的录制，推荐使用getProxyUrl(url, newCache)接口 
 
```java
void getProxyUrl(url, newCache)
```

播放器通过getProxyUrl(url, newCache)获得播放地址，其播放行为是：  
- newCache参数为true，无论是否有url对应的缓存内容，都是播放并缓存新的直播内容。  
- newCache为false，如果有url对应的缓存内容（命中缓存），播放时回看已缓存的直播内容；没有命中的缓存视频（未命中缓存），则播放并缓存新的直播内容。