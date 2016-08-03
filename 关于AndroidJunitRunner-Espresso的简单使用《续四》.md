## 五、使用Espresso对使用AdapterView控件元素的处理
在此之前我们已经反复的说过**Espresso寻觅者**的寻觅方法之一：`onView`。接下来我们就讲讲另一个也相当常用的方法`onData`的使用。
###1. 为什么要使用？
对于`onView`主要是根据UI元素的特殊属性通过规则工厂来匹配寻觅的。当面对一大堆拥有相同属性的UI元素，例如ListView等，这种方法就乏善可陈了。
发明者之伟大，惊雷霹雳，`onData`应运而生，_Creates an DataInteraction for a data object displayed by the application. Use this method to load (into the view hierarchy) items from AdapterView widgets (e.g. ListView)_.说白了就是通过匹配工厂生成对于元素中的数据匹配的规则去寻觅元素。

###2. 简单介绍
####a) 常用的寻觅者简单对比
<pre><code> /**
   * Creates an {@link DataInteraction} for a data object displayed by the application. Use this
   * method to load (into the view hierarchy) items from AdapterView widgets (e.g. ListView).
   *
   * @param dataMatcher a matcher used to find the data object.
   */
  public static DataInteraction onData(Matcher<? extends Object> dataMatcher) {
    return new DataInteraction(dataMatcher);
  }</code></pre>
类似onView,onData中的匹配规则也是支持多个的（anyOf，allOf-JUnit的那一套）.
好，现在我们对这两者两个简单的对比

<pre><code>/**
   * Creates a {@link ViewInteraction} for a given view. Note: the view has
   * to be part of the  view hierarchy. This may not be the case if it is rendered as part of
   * an AdapterView (e.g. ListView). If this is the case, use Espresso.onData to load the view
   * first.
   *
   * @param viewMatcher used to select the view.
   *
   * @see #onData(org.hamcrest.Matcher)
   */
  // TODO change parameter to type to Matcher<? extends View> which currently causes Dagger issues
  public static ViewInteraction onView(final Matcher<View> viewMatcher) {
    return BASE.plus(new ViewInteractionModule(viewMatcher)).viewInteraction();
  }</code></pre>
从上我们可以看到:

|| onView | onData  | 
|-----| ------------- |-------------| 
|返回值| **ViewInteraction** 文档上的介绍是：`Provides the primary interface for test authors to perform actions or asserts on views`。也就是说他是一个关注点在View属性上的一个接口或者说是对象     | **DataInteraction** 文档上介绍：`An interface to interact with data displayed in AdapterViews`，针对**AdapterView**上显示的数据（就是用于获取列表中的UI元素的哇o((>ω< ))o）|
|匹配规则| `used to select the view`  针对UI属性的规则    |    `a matcher used to find the data object`  针对数据的规则 |
|规则|`withText`、`withId`等等，[之前说过，略](https://github.com/Salijing/Espresso-taste/wiki/%E5%85%B3%E4%BA%8EAndroidJunitRunner-Espresso%E7%9A%84%E7%AE%80%E5%8D%95%E4%BD%BF%E7%94%A8%E3%80%8A%E7%BB%AD%E4%B8%89%E3%80%8B)|instanceOf、BoundedMatcher等等（接下来进行介绍）|

####b) onData的亲密战友
* `Matcher<T> instanceOf(Class<?> type)`

Creates a matcher that matches when the examined object is an instance of the specified  匹配Adapter的源数据是否是所指类的对象

* `BoundedMatcher<T, S extends T>`

一般的使用即
<pre><code>new BoundedMatcher<T, S extends T>(S.class)

            @Override
            public void describeTo(Description description) {

            }

            @Override
            protected boolean matchesSafely(S item) {
                return false;
            }
        }</code></pre>
文档说明：_Some matcher sugar that lets you create a matcher for a given type, but only process items of a specific subtype of that matcher._ 创建一个刷选数据源匹配T后还匹配S的规则。

使用`BoundedMatcher`作为规则时，筛选出的UI元素的源数据会传递到`matchesSafely`中作为入参，进行进一步处理。通过规则返回true；反之，返回false。

###3. 简单使用
说了半天，口水都干了，我们来看看实例吧。↓↓↓↓↓↓
<pre><code> @Test
    public void testList() {
        onData(allOf(instanceOf(AListBean.class), getAMatcher("1111111111111")));
    }

    private Matcher<Object> getAMatcher(final String phone) {

        return new BoundedMatcher<Object, AListBean>(AListBean.class) {
            @Override
            public void describeTo(Description description) {
//描述
            }

            @Override
            protected boolean matchesSafely(AListBean item) {
                return item != null && item.getPhone().equals(phone);
            }
        };
    }</code></pre> 

使用`onData`作为**寻觅者**，寻觅的**规则**为同时满足`instanceOf`和自定义Matcher：源数据为AListBean且符合“1111111111111”。这里`BoundedMatcher`第一筛选直接用Object（java中的主啊）就OK了，也可以细化，筛选完成后进行`matchesSafely`进行匹配。

就这样简单(●⌒◡⌒●)！但是还没有结束，还有些补充的，那些喜欢写博客的大神啊，你们是多蛋疼啊└(T_T;)┘。

###4. 两种常用的筛选
经过上面的叙述，有没考虑过，如果数据重复，咋整？接下来就是来解决这个问题（ps:onView也会有这个问题，怎么办？慢慢用规则去筛呗(⌒▽⌒)）
####a) DataInteraction inAdapterView(Matcher<View> adapterMatcher)
_Selects a particular adapter view to operate on, by default we operate on any adapter view on the screen._从界面上筛选出满足规则的`Adapter`返回`DataInteraction`.一般我是使用`withId（int id）`，id传入对应View的布局id，比如ListView的id等。这样就可以针对特定的控件（ListView，GridView，Spinner等）来个筛选。
####b) DataInteraction atPosition(Integer atPosition)
_Selects the view which matches the nth position on the adapter based on the data matcher._从一下筛选出的数据里选第atPosition的数据元素。

也简单的看个例子吧↓↓↓↓↓↓
<pre><code>
        onData(allOf(instanceOf(AListBean.class), getAMatcher("1826262626262"))).
                inAdapterView(ViewMatchers.withId(R.id.list_1)).atPosition(2);</code></pre>
自己理解下吧。