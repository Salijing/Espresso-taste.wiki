## 四-2、简单的使用Espresso
-------
接着上文继续哈[关于AndroidJunitRunner-Espresso的简单使用《续二》](https://github.com/Salijing/Espresso-taste/wiki/%E5%85%B3%E4%BA%8EAndroidJunitRunner-Espresso%E7%9A%84%E7%AE%80%E5%8D%95%E4%BD%BF%E7%94%A8%E3%80%8A%E7%BB%AD%E4%BA%8C%E3%80%8B)

### 4. 开始使用-1
代码：
<pre><code>@Test
    public void testClick() {
        onView(ViewMatchers.withId(R.id.test_click)).perform(ViewActions.click());
        onView(ViewMatchers.withId(R.id.content_edittext)).
                check(ViewAssertions.matches(ViewMatchers.withText("ABCD")));
        onView(ViewMatchers.withId(R.id.content_edittext)).
                perform(ViewActions.typeText("12334")).check(ViewAssertions.matches(ViewMatchers.withText("ABCD12334")
        ));
        closeSoftKeyboard();
    }</code></pre>
动作`typeText`是指输入内容，注意的是输入文字哈，如果元素是TextView就不行了，不会报错，但是测试失败的；`closeSoftKeyboard`这个则是指关闭键盘。ps动作是通过preform进行触发的看出来了吧。

类似的动作还有：

`replaceText` 文本替换 

`clearText` 清空

`doubleClick` 双击

`longClick` 长按

`pressBack`  返回

`pressMenuKey` 菜单键

`scrollTo` 滚动

还有自己试着去用吧.

### 5. 流程其他操作的简单介绍

这部分就设计JUnit的使用了。另外一个小技巧：导入相关包时采用静态导入static
<pre><code>import static android.support.test.espresso.Espresso.onData;
import static android.support.test.espresso.Espresso.onView;
import static android.support.test.espresso.Espresso.setFailureHandler;
import static android.support.test.espresso.action.ViewActions.closeSoftKeyboard;
import static org.hamcrest.core.AllOf.allOf;</code></pre>
在代码中就可以直接使用onView等了，好了，我们继续:D

####a)寻觅者 Espresso 
* `onView(final Matcher<View> viewMatcher)` 通过界面元素属性寻找
* `onData(Matcher<? extends Object> dataMatcher)` 通过数据寻找

####b)匹配工厂 ViewMatchers 

规则可以嵌套，也可以多个（allOf），可以任选其一（anyOf）等等，

* `withText(-)` 匹配id或string
* `withClassName(final Matcher<String> classNameMatcher)` 匹配类名
* `withHint(-)` 匹配 默认hint值 或 匹配规则
* `withChild(final Matcher<View> childMatcher)` 匹配子View
* `hasFocus()` 是否获取焦点
* `isChecked()` 是否选中
* `isClickable()` 是否可点击
* `isDisplayed()` 是否展示

...

####c)打手 ViewActions 
上面说了，不在再说了

####d)检验员 ViewAssertions 
检验员其实最主要是依赖工具，工具是啥？规则工厂`ViewMatchers`嘛。不过他也是要简单介绍下，毕竟都是有身份证的。
* `doesNotExist()` 确认是否存在规则的
* `matches(final Matcher<? super View> viewMatcher)` 规则的匹配，**这个是重头哦**
* `selectedDescendantsMatch(final Matcher<View> selector, final Matcher<View> matcher)` 没用完后在使用规则matcher进行匹配则匹配，筛选完后在使用规则`matcher`进行匹配

基本上也就这么多了，明天有时间再继续
===============
[关于AndroidJunitRunner Espresso的简单使用《续四》](https://github.com/Salijing/Espresso-taste/wiki/%E5%85%B3%E4%BA%8EAndroidJunitRunner-Espresso%E7%9A%84%E7%AE%80%E5%8D%95%E4%BD%BF%E7%94%A8%E3%80%8A%E7%BB%AD%E5%9B%9B%E3%80%8B)