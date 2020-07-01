# 欢迎来到 ketchum2019.github.io wiki!

## 1.  <font size=10> ArrayList 和 Vector 的区别 </font>
> ### 1）<font size=10> 同步性：Vector 是线程安全的，也就是说是它的方法之间是线程同步的，而 ArrayList 是线程序不安全的，它的方法之间是线程不同步的。Vector 由于使用了 synchronized 方法（线程安全），通常性能上较 ArrayList 差 </font>
> ### 2）<font size=8> 数据增长：ArrayList 与 Vector 都有一个初始的容量大小，Vector 默认增长为原来两倍，而 ArrayList 的增长策略在文档中没有明确规定 （从源代码看到的是增长为原来的 `1.5` 倍）</font>

## 2. <font size=12> 什么是 什么是 java 序列化，如何实现 序列化，如何实现 java 序列化？或者请解释 序列化？或者请解释 Serializable 接口的作用接口的作用
> ### 将一个 java 对象变成字节流的形式传出去或者从一个字节流中恢复成一个 java对象。jre 本身就提供了这种支持，我们可以调用 OutputStream 的 writeObject 方法来做，如果要让 java 帮我们做，要被传输的对象必须实现 serializable 接口。其中没有需要实现的方法， implements Serializable只是为了标注该对象是可被序列化的。

## 3. <font size=12> 堆和栈的区别
> ### java 的内存分为两类，一类是栈内存，一类是堆内存。
> > ### 栈内存是指程序进入一个方法时，会为这个方法单独分配一块私属存储空间， 用于存储这个方法内部的局部变量， 当这个方法结束时，分配给这个方法的栈会释放，这个栈中的变量也将随之释放。
> > ### 堆是与栈作用不同的内存，一般用于存放不放在当前方法栈中的那些数据，例如，使用 new创建的对象都放在堆里，所以，它不会随方法的结束而消失。方法中的局部变量使用 final修饰后，放在堆中，而不是栈中

## 4. <font size=12> 解释一下什么是 解释一下什么是 servlet？
> ### Servlet 是一种独立于平台和协议的服务器端的 Java 技术，可以用来生成动态的 Web 页面。与传统的 CGI（计算机图形接口）和许多其他类似 CGI 技术相比，Servlet 具有更好的可移植性、更强大的功能，更少的投资，更高的效率，更好的安全性等特点。Servlet 是使用 Java Servlet 应用程序接口（API）及相关类和方法的 Java 程序。Java 语言能够实现的功能，Servlet 基本上都能实现（除了图形界面之外）。
> ### **Servlet 主要用于处理客户端传来的 Http 请求，并返回一个响应。**

## 5. <font size=12> 说一说 一说 Servlet 的生命周期 的生命周期?
> ### servlet 有良好的生存期的定义，包括加载和实例化、初始化、处理请求以及服务结束。这个生存期由 javax.servlet.Servlet 接口的 init,service 和 destroy 方法表达。Servlet 被服务器实例化后，容器运行其 init 方法，请求到达时运行其 service 方法，service方法自动派遣运行与请求对应的 doXXX 方法（doGet，doPost）等，当服务器决定将实例销毁的时候调用其 destroy 方法。web 容器加载 servlet，生命周期开始。通过调用 servlet 的 init()方法进行 servlet 的初始化。通过调用 service()方法实现，根据请求的不同调用不同的 do***()方法。结束服务，web 容器调用 servlet 的 destroy()方法。

## 6. 使用 使用 final 关键字修饰 关键字修饰一个变量时，是引用不能变，还是引用的对象不能变 一个变量时，是引用不能变，还是引用的对象不能变？
> ### 使用 final 关键字修饰一个变量时，是指引用变量不能变, 引用变量所指向的对象中的内容可以变

## 7. hashCode 方法的作用方法的作用
> ### 如果两个对象相同，那么它们的 hashCode 值一定要相同；
> ### 如果两个对象的 hashCode 相同，它们并不一定相同

## 8. abstract class 和 interface 有什么区别
> ### 1. 抽象类可以有构造方法，接口中不能有构造方法。
> ### 2.抽象类中可以有普通成员变量，接口中没有普通成员变量
> ### 3.抽象类中可以包含非抽象的普通方法，接口中的所有方法必须都是抽象的，不能有非抽象的普通方法。
> ### 4.抽象类中的抽象方法的访问类型可以是 public， protected 和 （默认类型,虽然 eclipse 下不报错，但应该也不行），但接口抽象方法只能是 public 类型的，并且默认即为 public abstract类型。
> ### 5.抽象类中可以包含静态方法，接口中不能包含静态方法
> ### 6.抽象类和接口中都可以包含静态成员变量，抽象类中的静态成员变量的访问类型可以任意， 但接口中定义的变量只能是 public static final 类型， 并且默认即为 public static final 类型。
> ### 7.一个类可以实现多个接口，但只能继承一个抽象类。

## 9. final, finally, finalize 的区别。
>### final: 用于声明属性，方法和类，分别表示属性不可变，方法不可覆盖，类不可继承。内部类要访问局部变量，局部变量必须定义成 final 类型，例如，一段代码……
>### finally：是异常处理语句结构的一部分，是异常的统一出口,表示总是执行。
>### finalize：是 Object 类的一个方法，在垃圾收集器执行的时候会调用被回收对象的此方法，可以覆盖此方法提供垃圾收集时的其他资源回收，例如关闭文件等。JVM 不保证此方法总被调用.

## 10. Hashset和TreeSet的区别
>### HashSet是由一个hash表来实现的，因此它的元素是无序的
>### TreeSer是由一个树形结构来实现的，它的元素是有序的，add() remove() contains()的复杂度是O(logn)

## 11. LinkedHashMap的实现原理
>### LinkedHashMap是基于HashMap实现的，它通过继承hashmap中的entry并添加两个属性Entry，before， after和header结合起来组成一个双向链表来实现插入顺序和访问顺序的排序。LinkedHashMap定义了排序模式AccessOder。 

## 12. Iterator和ListIterator的区别是什么？
>### Iterator可用来遍历Set和List集合，ListIterator只能用来遍历List
>### Iterator只能是前向遍历， ListIterator可前向后向
>### ListIterator实现了Iterator接口，并包含其他功能，如：增加元素，替换元素，获取前一个和后一个元素的索引

## 13. stop(), suspend()为何不推荐使用？
>### 反对使用stop()是因为它不安全。它会解除有现成获取的所有锁定，而且如果对象处于一种不连贯的状态，那么其他线程在那种状态检查和修改它们，很难监察处真正的问题
>### suspend()方法容易发生死锁。调用suspend（）的时候，目标线程会停下来，但却仍然持有之前获得的锁定。此时其他任何线程都不能访问锁定的资源。对于任何线程

## 14. 简述sychronized和java.util.concurrent.locks.Lock的异同
>### 主要相同点：Lock能完成sychronized所实现的所有功能
>### 主要不同点：Lock有比sychronized更精确的线程语义和更好的性能。sychronized会自动释放锁，而Lock一定要求程序员手动释放，并且必须在finally中释放，它的tryLock方法可以以非阻塞的方式去获取锁

## 15. volatile 变量是什么？volatile 变量和 atomic 变量有什么不同？ 
>### volatile 则是保证了所修饰的变量的可见。因为 volatile 只是在保证了同一个变量在多线程中的可见性，所以它更多是用于修饰作为开关状态的变量，即 Boolean 类型的
变量。 
>### volatile 多用于修饰类似开关类型的变量、Atomic 多用于类似计数器相关的变量、其它多线程并发操作用 synchronized 关键字修饰。
>>volatile 有两个功用： 
>>### • 这个变量不会在多个线程中存在复本，直接从内存读取。 
>>### • 这个关键字会禁止指令重排序优化。也就是说，在 volatile 变量的赋值操作后面会有一个内存屏障（生成的汇编代码上），读操作不会被重排序到内存屏障之前。 

## JVM面试题



## 待解决：
### 1. 为什么要重写hashcode和equal（）？

