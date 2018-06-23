# [Tangram](http://tangram.pingguohe.net)

天猫无线团队开源Native（ios & Android）的界面开发框架。<br>
Native SDK + GUI操作台 + 后端逻辑容器 + 组件库。<br>


## 从业务的角度审视技术方案
1. 临时性业务：H5
2. 常规性业务：**Tangram，粗力度组件化 + 灵活布局容器**
3. 基础业务：性能和稳定性要求极高

## 特性和重点
### 1. 面向业务：出发点 & 最基本原则
通过 VirtualView，支持自定义 XML 动态创建组件视图；<br>
流式布局、瀑布流布局、吸顶、浮标、轮播、内置布局可适应大多数场景；<br>
开放的API，易于拓展自己的布局和解析器；<br>
配套的后端微服务设施TAC(基于java的微服务容器)，灵活构建 Tangram 业务所需的数据。<br>

#### 粗粒度组件
Pros：使用成本低、性能高<br>
Cons: 通用性和灵活性下降，动态性影响<br>

#### 重点投入
端侧：提升组件复用度、布局容器和组件发丰富性<br>
控制台：支持业务方调整页面布局、切换页面数据<br>
服务网关：降低业务创建Tangram页面的压力和成本<br>

### 2. 多端一致性
一份数据，多端渲染一致。
原则1：任意新功能的提出都不区分平台，保证多端表现一致<br>
原则2：任意一端变更都必须把方案同步给其他端，保证多端同步发布<br>

### 3. 高性能
高效的回收复用算法，可定制化的复用粒，适应复杂布局的场景。
#### 页面渲染效率
在视图渲染之前，把大量的计算工作中VM中完成，并缓存中VM组成的树形结构里。<br>
#### 组件回收复用
基于VLayout(Android)和LazyScroll(ios)基础组件，通过一个双索引可见区域组件发现算法，实现了跨父节点组件的高效回收和利用。<br>

## References

[GitHub: Tangram-Android](https://github.com/alibaba/tangram-android)<br>
[GitHub: VirtualView-Android](https://github.com/alibaba/Virtualview-Android)<br>
[GitHub: TAC](https://github.com/alibaba/tac)<br>
[TAC——新的服务端开发模式尝试](http://pingguohe.net/2018/05/24/micro-service-tac.html)<br>