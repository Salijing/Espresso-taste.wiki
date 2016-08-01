# 关于AndroidJunitRunner-Espresso的简单使用

## 一、环境配置

### 1.使用前需要现在build.gradle进行相关配置
<pre><code>defaultConfig {
         ...
         testInstrumentationRunner "android.support.test.runner.AndroidJUnitRunner"
         ...
     }</code></pre>
及
<pre><code>dependencies {
     ...
     androidTestCompile 'com.android.support.test:runner:0.3'
     androidTestCompile 'com.android.support.test:rules:0.3'
     androidTestCompile 'com.android.support:support-annotations:23.4.0'
     androidTestCompile 'com.android.support.test.espresso:espresso-core:2.2'
     ...
 }</code></pre>

### 二、创建测试文件
1. 打开需要测试的组件文件右击创建测试文件
![创建文件](https://github.com/Salijing/Espresso-taste/blob/master/images/createTestFile.png)

2. 可以选择指向已有的测试文件，也可以重新创建测试文件
![选择文件](https://github.com/Salijing/Espresso-taste/blob/master/images/createNewTestFile.png)

3. 接下来对需要初始化的方法（before、after等）进行选择，还可以勾选测试的方法，选择测试库，修改测试类名称等
![初始化测试文件](https://github.com/Salijing/Espresso-taste/blob/master/images/testFileLocal.png)

4. 测试文件最好是要与对于java的包的被测试文件的包等结构类似。另外由于默认的测试目录有两个：java源的测试目录和android源的测试目录（这两个目录是AndroidStudio默认生成的）。纯java的类测试一般放置在app\src\test目录下（一般使用[JUnit](http://junit.org/junit4/)进行构建测试），android的则放在app\src\androidTest目录下。
![选择目录](https://github.com/Salijing/Espresso-taste/blob/master/images/local2.png)

5. 至此生成了测试文件
<pre><code>package dev.chall.androidjunitrunnerdemo.component.activity;
import org.junit.After;
import org.junit.Before;
import org.junit.Test;
import static org.junit.Assert.*;
/**
** Created by Chall Song on 2016/8/1.
 */
public class MainActivityTest {
    @Before
    public void setUp() throws Exception {
    }
    @After
    public void tearDown() throws Exception {
    }
    @Test
    public void testSetContent() throws Exception {
    }
    @Test
    public void testInputText() throws Exception {
    }
}</code></pre>
其中的After、before Test、timeout等等属性的使用和[JUnit](http://junit.org/junit4/)一致，以后有机会补充一点相关内容。

### 三、简单的测试
[关于AndroidJunitRunner Espresso的简单使用《续一》](https://github.com/Salijing/Espresso-taste/wiki/%E5%85%B3%E4%BA%8EAndroidJunitRunner-Espresso%E7%9A%84%E7%AE%80%E5%8D%95%E4%BD%BF%E7%94%A8%E3%80%8A%E7%BB%AD%E4%B8%80%E3%80%8B)
