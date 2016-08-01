## 三、简单的测试
_**<table><tr><td>关键的，我们在使用Espresso对Android应用UI进行测试时，是测试的类要继承相关的父类，例如Activity一般需要继承ActivityInstrumentationTestCase2才可进行相关UI测试</td></tr></table>**_

### 1. 测试Activity的类先继承`ActivityInstrumentationTestCase2<T>`
>> public class MainActivityTest extends ActivityInstrumentationTestCase2<MainActivity> 

其中 **T**指`MainActivity`，应为其为我们需要测试的Activity