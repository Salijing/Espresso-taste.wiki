## 四、使用Espresso
-------
接着上文继续哈[关于AndroidJunitRunner-Espresso的简单使用《续二》](https://github.com/Salijing/Espresso-taste/wiki/%E5%85%B3%E4%BA%8EAndroidJunitRunner-Espresso%E7%9A%84%E7%AE%80%E5%8D%95%E4%BD%BF%E7%94%A8%E3%80%8A%E7%BB%AD%E4%BA%8C%E3%80%8B)
========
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
动作typeText是指输入内容，注意的是输入文字哈，如果元素是TextView就不行了，不会报错，但是测试失败的；closeSoftKeyboard这个则是指关闭键盘
