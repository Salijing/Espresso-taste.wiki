***
# **本篇将专门用于介绍Espresso使用中的一些问题和注意事项。**
***
## 1. 关于[关于AndroidJunitRunner Espresso的简单使用《续一》](https://github.com/Salijing/Espresso-taste/wiki/%E5%85%B3%E4%BA%8EAndroidJunitRunner-Espresso%E7%9A%84%E7%AE%80%E5%8D%95%E4%BD%BF%E7%94%A8)中说到_annotations_的另一种配置

`androidTestCompile 'com.android.support:support-annotations:23.4.0'`的导入还可以使用这种方式↓
<pre><code>androidTestCompile('com.android.support.test.espresso:espresso-core:2.2') {exclude group: 'com.android.support', module: 'support-annotations'}
androidTestCompile('com.android.support.test:runner:0.3') {exclude group: 'com.android.support', module: 'support-annotations'}</code></pre>

## 2. 关于寻觅者寻找到多个UI元素后校验

这里要注意的是校验只能针对一个元素进行。也就是说如果你通过规则筛选的不够彻底，导致出现两个及以上的元素出现，这时使用规则校验时就会报错↓
![mutipleViews](https://github.com/Salijing/Espresso-taste/blob/master/images/mutipleViews.png)


## 3. 关于`@before`中调用`getActivity()`的重要性

如果在@Before中不调用`getActivity()`等类似作用的方法，就无法在测试中获取Activity实例，就会报错↓
![activityNotStart](https://github.com/Salijing/Espresso-taste/blob/master/images/activityNotStart.png)

##4. 关于IdleResource的注册位置问题

这点我之前尝试早@Test中进行使用，结果桑心，等待超时↓
![idleResourceinTest](https://github.com/Salijing/Espresso-taste/blob/master/images/idleResourceinTest.png)

后来看到了这个，释然了
<pre><code>Here’s what you need to do:

Implement the IdlingResource interface and expose it to your test.
Register one or more of your IdlingResource(s) with Espresso by calling Espresso.registerIdlingResource in test setup.
</code></pre>
看到没，只能在setup里(@Before).

<table><tr><td> 待续...2016/8/3 21:43 下班咯</td></tr></table>