### Fragmentation在使用过程中有问题？
欢迎发邮件或者提issue。

# 新版本1.3有什么重要变化？
### 1、特性
* 新增`startWithPopTo()`方法，（替代`popTo(fg,boolean,runnable()-> start())`新方法动画更自然，`popTo()`依然保留）

* 增强出栈方法（`pop()`/`popTo()`）的健壮性

### 2、优化
* 对于`start()`，添加简单的防抖动机制


# 新版本1.2有什么重要变化？
### 1、特性
* 新增队列机制，彻底解决Fragment多点触控、极端事务问题，提高稳定性 （ 同时新增`post(Runnable)`方法，可以让你的自定义任务入队）

* 彻底解决`after onSaveInstanceState()`异常： 现在再也不会抛出该异常了

### 2、优化
* 优化`startForResult()`，现在不管任何情况都可以准确回调 调用方
* 现在默认显示 栈视图悬浮球

### 3、Fix
* #683: `startForResultDontHideSelf()` not working

# 新版本1.1有什么重要变化？
### 1、特性
* ExtraTransaction添加`setCustomAnimations()`，支持Animator(需要support-26.0.0+)，更自由控制转场动画！ 用法介绍[见这里](https://github.com/YoKeyword/Fragmentation/wiki/5.-%E4%BD%BF%E7%94%A8%E5%9C%BA%E6%99%AF%EF%BC%8D-%E8%BD%AC%E5%9C%BA%E5%8A%A8%E7%94%BB#3-%E4%B8%BA%E5%90%AF%E5%8A%A8%E6%96%B9fragment%E5%92%8C%E7%9B%AE%E6%A0%87%E6%96%B9fragment-%E5%8D%95%E7%8B%AC%E8%AE%BE%E7%BD%AE%E8%BD%AC%E5%9C%BA%E5%8A%A8%E7%94%BB)
* ExtraTransaction添加`startDontHideSelf()`，即`start()`时，不`hide`自身Fragment

* `onSupportVisible()`等生命周期调用顺序规范化：`onActivityCreated()` -> `onResume()` -> `onSupportVisible` -> `onLazyInitView()` => `onSupportInvisible()` -> `onPause()`

### 2、Fix
* Fix 在SupportFragment中同时`start`多个Fragments时，`onHiddenChanged()`不回调问题 [#473](https://github.com/YoKeyword/Fragmentation/issues/473)

* 兼容support-27.0.+

# 新版本1.0有什么重要变化？

### 1、特性
* 不需要强制继承`SupportActivity/SupportFragment`了，可以通过`implements ISupportActivity/Fragment` ＋ `Delegate`形式自己实现`自定义SupportActivity/Fragment` (可拷贝`SupportActivity/Fragment`到自己的Support里)

* 可以通过`setFragmentAnimator()`动态改变Fragment的动画了

* 支持`popTo()`下的动画

* 更好的支持处理自定义tag、添加SharedElements、不加入回退栈情况下的相关事务

* 进一步兼容多点触控、高频事务，优化过度绘制问题

### 2、移除

* 移除库中的`FragmentLifecycleCallbacks`（自support-25.1.0开始，官方新增了`FragmentLifecycleCallbacks`）

* 移除`replaceLoadRootFragment()`，统一使用`loadRootFragment()`

### 3、新增

* 新增`SupportHelper`类，该类可以帮助获取栈内Fragment的相关信息等等

* 增加`extraTransaction()`处理自定义tag、添加SharedElements、不加入回退栈的相关事务（替代原`transaction()`）

* 新增`setFragmentAnimator()`动态改变Fragment动画

* 新增`loadRootFragment(containerId, fragment, addToBack, allowEnterAnim)`,addToback指定是否加入回退栈(默认true)，allowEnterAnim指定是否允许入场动画(默认false)

* 新增`popTo(f, includeF, afterRunnable, popAnim)`, popAnim：指定出栈时的动画


### 4、Fix:

* 通过`replaceFragment()`加载的Fragment生命周期可以正确触发了

[历史版本介绍看这里](https://github.com/YoKeyword/Fragmentation/wiki/8%E3%80%81%E5%8E%86%E5%8F%B2%E7%89%88%E6%9C%AC%E4%BB%8B%E7%BB%8D)