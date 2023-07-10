在 JavaScript 开发中，观察者（Observer）模式是经常被使用到的设计模式之一。在观察者模式中存在两个角色：**观察者（Observer）**和**被观察者（Subject）**，通常我们更喜欢称之为**发布者（Publisher）**和**订阅者（Subscriber）**。它是管理对象及其行为和状态之间关系的得力工具。具体说来，就是可以利用观察者（发布/订阅）模式对程序中某个对象的状态进行观察，并在其发生改变时能够得到通知。

观察者模式要求希望接收到主题通知的观察者（对象）必须订阅内容改变的事件。如下图所示：

![observer.png](https://yaohaixiao.github.io/subscribers.js/img/observer.png)

这种模式在 JavaScript 中有不同的实现方式，subscribers.js 的实现是基于 topic（主题） 的发布订阅（Publish/Subscribe）模式。它使用了一个主题/事件通道，这个通道介于（订阅者）的对象和激活事件（发布者）的对象之间。允许程序代码定义应用程序的特定（自定义）事件，这些事件可以传递自定义的参数，参数中包含订阅者所需要的值。


