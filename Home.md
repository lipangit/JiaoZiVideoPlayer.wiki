饺子视频播放器是高度自定义的安卓视频播放器，让大家快速集成视频播放功能。

### 使用步骤
1. 通读ReadMe
2. 下载安装demo，各个页面都进入一次，各个按钮都点一次
3. 下载调试develop分支，有针对性的通过效果找到实现的源码
4. 看自定义相关的WIKI，实现自己的需求

### 自定义JZVD
工作中的需求多种多样，不可能demo中都包含，我们可以通过继承jzvdStd，来实现`任何`我们想要的Ui和功能。
首先要继承JzvdStd!首先要继承JzvdStd!首先要继承JzvdStd
`不要`给JzvdStd设置Listener(如myJzvdStd.setStartListener(Listener))

##### 1. 了解播放器的状态
继承JzvdStd之后，可以通过父类的mCurrentState，取得当前的播放状态。
* CURRENT_STATE_NORMAL 普通状态
* CURRENT_STATE_PREPARING 视频准备状态
* CURRENT_STATE_PREPARING_CHANGING_URL 播放中切换url的准备状态
* CURRENT_STATE_PLAYING 播放中状态
* CURRENT_STATE_PAUSE 暂停状态
* CURRENT_STATE_AUTO_COMPLETE 自动播放完成状态
* CURRENT_STATE_ERROR 错误状态

##### 2. 了解当前屏幕类型

##### 3. 事件

### 支持

![Reward](https://user-images.githubusercontent.com/2038071/29978804-45c321ba-8f75-11e7-9040-776d3b6dca1f.jpg)