
***
###  SupportActivity独有API

查看**栈视图**，在开发时，可以通过下面的方法查看不同阶级的栈视图，在处理复杂嵌套Fragment时，实时查看栈层级非常有用！
````java
// 弹出 栈视图 提示框
showFragmentStackHierarchyView();

// 打印 栈视图 Log
logFragmentStackHierarchy(TAG);
````

### API总览(除了特别标注的API，其他API，SupportActivity和SupportFragment都具有)
**1、装载根Fragment**
````java
// 装载根Fragment, 即Activity内的第一个Fragment 或 Fragment内的第一个子Fragment
loadRootFragment(int containerId, SupportFragment toFragment)

// 以replace方式装载根Fragment，使用场景见Demo的ShopFragment
replaceLoadRootFragment(int containerId, SupportFragment toFragment, boolean addToBack);

// 装载多个根Fragment，用于同级Fragment的场景，详情见新Demo的MainActivity
loadMultipleRootFragment(int containerId, int showPosition, SupportFragment... toFragments);
````
附：同级Fragment场景下的切换
````java
// show一个Fragment，hide一个Fragment； 主要用于类似微信主页那种 切换tab的情况
showHideFragment(SupportFragment showFragment, SupportFragment hideFragment);
````
**2、启动Fragment：**

如果在Activity使用，则本质是FragmentActivity.getSupportFragmentManager().getTopFragment().start(f)；

如果在Fragment中使用，则是Fragment.getFragmentManager().start(f)；
````java
// 启动新的Fragment
start(SupportFragment fragment)

// 以某种启动模式，启动新的Fragment
start(SupportFragment fragment, int launchMode)

// 启动新的Fragment，并能接收到新Fragment的数据返回
startForResult(SupportFragment fragment,int requestCode)

// 启动目标Fragment，并关闭当前Fragment
startWithPop(SupportFragment fragment)
````
下面的方法是SupportFragment才有的：
```java
// replace方式启动目标Fragment，配合replaceLoadRootFragment()使用
replaceFragment(SupportFragment toFragment, boolean addToBack)

// 以MD过渡动画方式启动目标Fragment，内置是start() + addSharedElement()
startWithSharedElement(SupportFragment toFragment, View sharedElement, String name)
startForResultWithSharedElement(SupportFragment toFragment, int requestCode, View sharedElement, String name)
```
**3、出栈：**
````java
// 出栈当前Fragment(在当前Fragment所在栈内pop)
pop();

// 出栈某一个Fragment栈内之上的Fragments
popTo(Class fragmentClass, boolean includeSelf);

// 如果想出栈后，紧接着.beginTransaction()开始一个新事务，请使用下面的方法：
// 防止多事务连续执行的异常
popTo(Class fragmentClass, boolean includeSelf, Runnable afterTransaction)
````
下面的方法是SupportFragment才有的，操作目标是子Fragment：
````java
popChild();
popToChild(Class fragmentClass, boolean includeSelf);
popToChild(Class fragmentClass, boolean includeSelf, Runnable afterTransaction)
````

**4、查找Fragment**
````
// 获取所在栈内的栈顶Fragment
getTopFragment();

// 获取当前Fragment所在栈内的前一个Fragment
getPreFragment();

// 获取所在栈内的某个Fragment
findFragment(Class fragmentClass);
````
下面的方法是SupportFragment才有的，从子栈内查找：
````java
getTopChildFragment();
findChildFragment(Class fragmentClass);
````

**5、在SupportFragment内，支持监听返回按钮事件：**
````java
@Override
public boolean onBackPressedSupport() {
   // 返回false,则继续传递返回事件； 返回true则不继续传递
    return false;
}
````

**6、 定义当前Fragment的动画，复写`onCreateFragmentAnimation`方法：**
````java
@Override
protected FragmentAnimator onCreateFragmentAnimation() {
    // 获取在SupportActivity里设置的全局动画对象 或者通过 _mActivity.getFragmentAnimator()获取
    FragmentAnimator fragmentAnimator = super.onCreateFragmentAnimation();
    fragmentAnimator.setEnter(0);
    fragmentAnimator.setExit(0);
    return fragmentAnimator;

    // 也可以直接通过
    // return new FragmentAnimator(enter,exit,popEnter,popExit)设置一个全新的动画
}
````