## 六、其他的一些使用
苍天啊，大地啊，谁能想到我能写到续五啊（[1](https://github.com/Salijing/Espresso-taste/wiki/%E5%85%B3%E4%BA%8EAndroidJunitRunner-Espresso%E7%9A%84%E7%AE%80%E5%8D%95%E4%BD%BF%E7%94%A8)、[2](https://github.com/Salijing/Espresso-taste/wiki/%E5%85%B3%E4%BA%8EAndroidJunitRunner-Espresso%E7%9A%84%E7%AE%80%E5%8D%95%E4%BD%BF%E7%94%A8%E3%80%8A%E7%BB%AD%E4%B8%80%E3%80%8B)、[3](https://github.com/Salijing/Espresso-taste/wiki/%E5%85%B3%E4%BA%8EAndroidJunitRunner-Espresso%E7%9A%84%E7%AE%80%E5%8D%95%E4%BD%BF%E7%94%A8%E3%80%8A%E7%BB%AD%E4%BA%8C%E3%80%8B)、[4](https://github.com/Salijing/Espresso-taste/wiki/%E5%85%B3%E4%BA%8EAndroidJunitRunner-Espresso%E7%9A%84%E7%AE%80%E5%8D%95%E4%BD%BF%E7%94%A8%E3%80%8A%E7%BB%AD%E4%B8%89%E3%80%8B)、[5](https://github.com/Salijing/Espresso-taste/wiki/%E5%85%B3%E4%BA%8EAndroidJunitRunner-Espresso%E7%9A%84%E7%AE%80%E5%8D%95%E4%BD%BF%E7%94%A8%E3%80%8A%E7%BB%AD%E5%9B%9B%E3%80%8B)）。我们在讲些Espresso的一些其他使用吧，**高能预警**，下面我就要一本正经的胡说八道了。
###1. 错误子处理`FailureHandler`
_Handles failures that happen during test execution._处理测试过程发生的异常。

####a) 这是一个接口类

`public interface FailureHandler`

####b) 参数方法介绍
使用时需要对其自定义,要实现两个方法
* ` public CustomFailureHandler(Context targetContext) `

构造方法，传入上下文对象

* `public void handle(Throwable error, Matcher<View> viewMatcher) `

`Handle the given error in a manner that makes sense to the environment in which the test is executed (e.g. take a screenshot, output extra debug info, etc). Upon handling, most handlers will choose to propagate the error.`当发生异常的时候，会回调该方法，错误原因error，对其的匹配规则viewMatcher（data的match就不行吗？哎！），及是否让其向上蔓延抛出，一般都是处理抛出异常的，因时而异吧！

####c) 如何使用

* 自定义异常处理者

`private class CustomFailureHandler implements FailureHandler `

* 为测试用例分配异常处理者

`public static void setFailureHandler(FailureHandler failureHandler)`

####d) 来个栗子
<pre><code>
@Before
public void setUp() throws Exception {
        mMainActivity = getActivity();
        //分配异常处理者
        setFailureHandler(new CustomFailureHandler(mMainActivity));
}
      ...
private static class CustomFailureHandler implements FailureHandler {
        private final FailureHandler delegate;

       public CustomFailureHandler(Context targetContext) {
            Log.d("Sysout", "init CustomFailureHandler");
            //如果只是看看异常的问题，这里可以在生成一个默认的处理者，出问题让它后续处理
            delegate = new DefaultFailureHandler(targetContext);
        }

        @Override
        public void handle(Throwable error, Matcher<View> viewMatcher) {
            Log.d("Sysout", "CustomFailureHandler handle -> " + error.getMessage());
            try {
                delegate.handle(error, viewMatcher);
            } catch (NoMatchingViewException e) {
                throw e;
            }
        }
}</code></pre>
不再细说了，看下如果异常了，会发生啥↓↓

![failureHandler](https://github.com/Salijing/Espresso-taste/blob/master/images/failure_handler.png)

就酱！

###2. 延时处理
像这样一个场景如果你想延迟去处理一个动作该怎么办呢？
这里我第一反应就是sleep，的确很好死 O-U-O
####a) 睡睡更健康
`Thread.sleep(long time)`

这效果真是立竿见影的。巴特，Espresso是UI的测试框架，睡久了，腿脚就不好了（ANR）。**可用不可久矣**。

####b) IdlingResource
#####Ⅰ 介绍
<pre><code>/**
 * Represents a resource of an application under test which can cause asynchronous background work
 * to happen during test execution (e.g. an intent service that processes a button click). By
 * default, {@link Espresso} synchronizes all view operations with the UI thread as well as
 * AsyncTasks; however, it has no way of doing so with "hand-made" resources. In such cases, test
 * authors can register the custom resource and {@link Espresso} will wait for the resource to
 * become idle prior to executing a view operation.
 * <br><br>
 * <b>Important Note:</b> it is assumed that the resource stays idle most of the time.
 */
public interface IdlingResource {...}</code></pre>
测试过程中使用异步线程进行操作

#####Ⅱ 参数方法介绍
*  `public String getName();`
_Returns the name of the resources (used for logging and idempotency  of registration)._用来注册这个IdlingResource

* `public boolean isIdleNow();`
_if resource is currently idle. Espresso will <b>always</b> call this method from the main thread, therefore it should be non-blocking and return immediately._返回true，继续进行测试，反之，等待

* `public void registerIdleTransitionCallback(ResourceCallback callback);`
注册回调，注意回调需要早`isIdleNow()` return true之前调用哦

#####Ⅲ 简单使用
<pre><code> 
private TestIdlingResource testIdlingResource；
private Avtivity mMainActivity;

@Before
public void setUp() throws Exception {
    mMainActivity = getActivity();
    testIdlingResource = new TestIdlingResource(mMainActivity);
    registerIdlingResources(testIdlingResource);
}
...
@Test
public void testView() {
    //测试方法
}
...
private class TestIdlingResource implements IdlingResource {
        private ResourceCallback callback;
        private TextView contentTV;

        public TestIdlingResource(MainActivity mainActivity) {
            contentTV = (TextView) mainActivity.findViewById(R.id.content_textview);
        }

        @Override
        public String getName() {
            return TestIdlingResource.class.getName();
        }

        @Override
        public boolean isIdleNow() {
            if (contentTV.getText().length() != 0) {//条件
                callback.onTransitionToIdle();
                return true;
            } else {
                return false;
            }
        }

        @Override
        public void registerIdleTransitionCallback(IdlingResource.ResourceCallback callback) {
            this.callback = callback;
        }
    }

@After
public void testAfter() {
    unregisterIdlingResources(testIdlingResource);
}
</code></pre>
以上当开始测试_**testView**_时，只有`TestIdlingResource`中`isIdleNow()`返回true时才会触发方法中的测试。注意`@After`结束测试后要取消注册哦。

而返回true的条件可以是我们在运行测试用例（这时会打开app界面）后等待返回true（这是停留在界面，且界面可以操作）时，在界面上点击按钮引发返回true，也可以是应用的Application运行时发送广播处理相关操作后触发`isIdleNow()`的条件完成，返回true，从而进行下一步测试。**一切触发因地适宜去改变返回true的条件就行**。ps：`isIdleNow()`是定时轮询的，测试时不需要额外的操作。就到这吧！

###3. 延伸 
其实不用我说大家也知道Espresso还有其他的很多牛牛的方法Σ(●ﾟдﾟ●)，能力有限，精力有限，时间有限，如果以后用到再来续下去。