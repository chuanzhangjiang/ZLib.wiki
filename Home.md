#### 项目结构
me.zjc.zlib
    |--------base(封装Android项目中的BaseActivity、BaseFragment)
    |
    |--------common(封装项目中的一些常用工具和辅助)
    |           |
    |           |----functions(吸收一些函数式语言的特性创建的类)
    |           |
    |           |----io(java IO 操作辅助包)
    |           |
    |           |----rxbus(android各个组件和控件之间相互通信的事件总线)
    |           |
    |           |----schedulers(结合RxJava使用，线程调度辅助包)
    |           |
    |           |----util(android开发常用工具类)
    |
    |--------mvp(提供基础的mvp架构中的接口)
    |
    |--------network(对常用网络操作进行封装)
                |
                |----download
                |
                |----retrofit(对retrofit框架进行二次封装)
                |
                |----socket(提供socket通信的实现)