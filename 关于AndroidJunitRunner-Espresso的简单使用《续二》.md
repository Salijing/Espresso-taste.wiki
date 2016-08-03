## 四、简单的使用Espresso
<table><tr><td>使用前要声明相关的依赖包，之前在<a href="https://github.com/Salijing/Espresso-taste/wiki/%E5%85%B3%E4%BA%8EAndroidJunitRunner-Espresso%E7%9A%84%E7%AE%80%E5%8D%95%E4%BD%BF%E7%94%A8">关于AndroidJunitRunner Espresso的简单使用</a>已经说过，这里不再赘述了.</td></tr></table>
### 1. Espresso测试流程
Espresso的测试流程可以描述为：**元素、动作、结果**

* **元素** 查找UI上需要使用的元素
* **动作** 对相关元素触发动作
* **结果** 检验相关动作是否产生了预期的结果

### 2. 实现测试流程的组件
实现我们的测试目的需要通过接下来的四大组件

#### Espresso 寻觅者
通过`onView`、`onData`去查找（通过匹配规则`ViewMatchers`）需要**动作**的**元素**（组件）。

#### ViewMatchers 匹配工厂
生成匹配规则的工厂。结合`Espresso`查找界面**元素**，也可以结合`ViewAssertions`检验**动作**的**结果**。

#### ViewActions 打手
对相关**元素**触发**动作**，譬如：输入`click`、收起键盘`closeSoftKeyboard`等。

####ViewAssertions 检验员
用于检验对**元素**的**动作**是否产生了预期的**结果**（由`ViewMatchers`生成）

### 3. 开始使用
***通过上面的简单描述，我们可以知道在使用Espresso就是检查对元素操作后的结果是否符合预期。接下来（ps听着歌，码着字，加上南京的天气，雷雨弗过，愁云未展，确是不错），我们来看看简单的实现***

####a) 测试-@Before
<pre><code>@Before
    public void setUp() throws Exception {
        mMainActivity = getActivity();
}</code></pre>
其实mMainActivity在使用Espresso时几无用处，直接改为：
<pre><code>@Before
    public void setUp() throws Exception {
        //处理需要初始处理的事务
}</code></pre>
**更正**<2016/8/3 21:10>:这里必须要调，详见[关于AndroidJunitRunner-Espresso的简单使用之备注](https://github.com/Salijing/Espresso-taste/wiki/%E5%85%B3%E4%BA%8EAndroidJunitRunner-Espresso%E7%9A%84%E7%AE%80%E5%8D%95%E4%BD%BF%E7%94%A8%E4%B9%8B%E5%A4%87%E6%B3%A8)第三项
        
####b) 测试-@Test
还记得吧，**元素-动作-结果**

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
其实这不是不一定要同时出现的，可以通过对元素进行动作校验逾期结果，也可以直接校验结果。那么动作是被忽略了吗？不是，只是这个动作不是你做出的而已，可能是测试实例（app）初始化完成的，也可能是某个无意动作（真实或模拟的UI动作）造出的。
回到代码
`onView(ViewMatchers.withId(R.id.test_click)).perform(ViewActions.click());`
解释：**寻觅者**`Espresso.onView`通过**匹配工厂**`ViewMatchers.withId`生成id为R.id.test_click的规则进行寻找满足的元素，通过**打手**执行（`perform`）点击`click`动作。接下来寻找id为R.id.content_edittext的元素，检验（check）**检验员**的要求（matches）的规则（withText）：是否显示的文字为"ABCD"。

_手头上有点事，先去忙算了，之后闲下来再继续写~遁~_

============================================================
终于有时间了，另开一页吧，懒得接着写了
[关于AndroidJunitRunner-Espresso的简单使用《续三》](https://github.com/Salijing/Espresso-taste/wiki/%E5%85%B3%E4%BA%8EAndroidJunitRunner-Espresso%E7%9A%84%E7%AE%80%E5%8D%95%E4%BD%BF%E7%94%A8%E3%80%8A%E7%BB%AD%E4%B8%89%E3%80%8B)