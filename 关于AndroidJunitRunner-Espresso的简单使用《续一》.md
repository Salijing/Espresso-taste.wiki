## 三、简单的测试
<table  align:center><tr><td>关键的，我们在使用Espresso对Android应用UI进行测试时，是测试的类要继承相关的父类，例如Activity一般需要继承ActivityInstrumentationTestCase2才可进行相关UI测试</td></tr></table>

### 1. 测试Activity的类先继承`ActivityInstrumentationTestCase2<T>`
> public class MainActivityTest extends ActivityInstrumentationTestCase2<MainActivity> 

其中 **T**指`MainActivity`，应为其为我们需要测试的Activity;其次，继承后要实现构造方法，以下两种方式皆可：
<pre><code>public MainActivityTest(Class<MainActivity> activityClass) {
        super(activityClass);
    }</code></pre>
或
<pre><code>public MainActivityTest() {
        super(MainActivity.class);
    }</code></pre>
其实就是指定初始化的构建界面，之后的测试中就可以使用`getActivity()`直接获取实例了，接下来还会说到。

### 2. 不使用Espresso的简单实现
不使用Espresso，我们可以使用JUnit去对UI界面进行简单的测试
* 首先获取测试实例
<pre><code>@Before
    public void setUp() throws Exception {
        mMainActivity = getActivity();
    }</code></pre>
* 获取实例里的值。并使用JUnit(其他的Runner也可以的)测试
<pre><code>TextView titleTextView = (TextView) mMainActivity.findViewById(R.id.content_textview);
//测试titleTextView的值是否为"Hello World!"
   assertThat("显示不与目标一致", titleTextView.getText().toString(), equalTo("Hello World!"));</code></pre>
`assertThat`属JUnit方法,参数：不匹配提示，测试值，测试规则。

ps：其实UI的测试，不一定是对源文件相关的方法进行测试，可能需要模拟一些界面动作，所以不必在创建测试文件时将所属的方法都勾选上。对于界面的模拟，就是接下来要讲的`Espresso`。

### 3. 我们来运行
* 在所要测试的用例上（方式还JUnit对Java源的测试使用类似，也可以单测试文件，多测试文件一同测试）右击选择`Run 'testOnCreate()'`即可
![准备运行用例](https://github.com/Salijing/Espresso-taste/blob/master/images/preTest.png)

* 选择运行用例的设备（测UI，肯定要有设备显示的嘛，不然就和java测试木多少区别了）
![选择运行用例设备](https://github.com/Salijing/Espresso-taste/blob/master/images/preTestDevice.png)

* 查看结果
因为titleTextView的值不等于"Hello World!"，测试失败
![用例运行结果](https://github.com/Salijing/Espresso-taste/blob/master/images/postTest.png)
标记1：提示 testOnCreate用例测试失败（红为失败，绿为通过）<br>
标记2：提示 通过和失败的个数<br>
标记3：提示 失败用例个数及用时<br>
标记4：提示 错误原因及我们定义的提示等信息


### 4. 看下示例
<pre><code>
public class MainActivityTest extends ActivityInstrumentationTestCase2<MainActivity> {

    private MainActivity mMainActivity;

    public MainActivityTest() {//继承构造
        super(MainActivity.class);
    }

    @Before
    public void setUp() throws Exception {
        mMainActivity = getActivity();//获取实例
    }

    @Test
    public void testOnCreate() throws Exception {
        TextView titleTextView = (TextView) mMainActivity.findViewById(R.id.content_textview);
        assertThat("显示不与目标一致", titleTextView.getText().toString(), equalTo("Hello World!"));
    }
}
</code></pre>

## 四、简单使用Espresso
[关于AndroidJunitRunner Espresso的简单使用《续二》](https://github.com/Salijing/Espresso-taste/wiki/%E5%85%B3%E4%BA%8EAndroidJunitRunner-Espresso%E7%9A%84%E7%AE%80%E5%8D%95%E4%BD%BF%E7%94%A8%E3%80%8A%E7%BB%AD%E4%BA%8C%E3%80%8B)