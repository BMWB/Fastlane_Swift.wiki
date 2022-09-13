
# 概念
### 什么是Carthage
Carthage使用Swift语言编写，只支持动态框架，只支持 iOS8+的Cocoa依赖管理工具。
与现在流行的 CocoaPods 不同，Carthage编译你的依赖，并提供框架的二进制.framework文件，但你仍然保留对项目的结构和设置的完整控制，Carthage不会自动的修改你的项目文件或编译设置。是一个去中心化的Cocoa依赖管理工具。

#### 优点

* Carthage 是去中心化的依赖管理工具，安装依赖时不需要去中心仓库获取 CocoaPods 所有依赖的索引，节省时间
* 对项目无侵入性，Carthage 设计上也比较简单，利用的都是 Xcode 自身的功能，开发者在创建依赖时，相比 CocoaPods 也简单许多
* Carthage 管理的依赖只需编译一次，项目干净编译时，不会再去重新编译依赖，节省时间，大大增加了Achive和Build的时间
* 是由Swift语言编写的，自动将第三方框架编程为 Dynamic framework( 动态库 )
* 与 CocoaPods 无缝集成，一个项目能同时拥有 CocoaPods 和 Carthage

#### 缺点：

* 仅支持 iOS8 +
* 它只支持Framework，所以不能用来针对 iOS 8 以前的系统版本进行开发
* 支持的 Carthage 安装的第三方框架和依赖不如 CocoaPods 丰富
* 无法在 Xcode 里定位到源码，只可以看到一个库的头文件
* 安装包的大小比用CocoaPods安装的包大
* 每次update时，需要从git仓库中重新拉取下载，比较耗时
* CocoaPods是现在主流的 iOS/Mac 的包管理工具
* 使用方便，除编写 Podfile 以外其他几乎都是自动完成
* 软件包数量多，主流支持；

### Carthage vs CocoaPods

#### Cathage 和 CocoaPods 到底有何不同，为什么不用 CocoaPods 这个 iOS 最时髦的依赖管理器而要用 Cathage?

1、Carthage 的开发者觉得 CocoaPods 易用但不简单。而 Carthage 的宗旨是工具就应当超级简单。
CocoaPods 为 app 的开发和库的发布过程增加了复杂性：

* 库必须创建、更新和存储在 Podspec 文件中（或者说，如果某个库不存在的话 app 开发者必须自己来编写这个库）
* 当向项目中添加 pods 时，CocoaPods 会为每个 pod 新建一个 Xcode 项目和 target，以及一个用于包容这些 pod 的 workspace。你必须使用这个 workspace 并确信该 CocoaPods 项目能够正常运行。想象一下，这会增加多少需要维护的 build settings。
* CocoaPods 的 Podspec 是集中式存储的，如果因为某种原因它丢失了或者无法访问就会导致问题出现。

2、Carthage 项目的目标是提供一种比 CocoaPods 更简单的工具，更加容易理解、维护和更加的灵活。
它通过许多方式来实现这点：

* Carthage 不会修改你的 Xcode 项目或者强制你使用 workspace。
* 它不使用 Podspecs 或者不需要第三方库作者将他们的 pod 提交到集中式存储库。如果你的项目能够以 framework 形式构建，它就可以用在 Carthage 上。它能够直接使用 Git 和 Xcode 中现成的信息。
* Carthage 其实没有做太多的改变，全都是靠你自己来控制。你手动添加依赖到项目中，Carthage 会下载和编译它们。

>注意：Carthage 为了简单起见使用的是动态框架。这意味着你的项目必须支持 iOS 8 以上。


# 配置项目

### 1、创建Framework

在已有的工程上，新建一个Target。项目-> File -> New -> Target , 选择Framework ，命名为 CarthageTest
<img width="569" alt="292326-20190130172049383-364323339" src="https://user-images.githubusercontent.com/17972497/189856693-b5ea543f-5387-46e0-a8e7-9f31cb439631.png">

<img width="730" alt="292326-20190130172105401-291114555" src="https://user-images.githubusercontent.com/17972497/189857074-50708c1a-ca02-46c1-a062-246cdb09157c.png">

>他会自带一个CarthageTestSDK.h的文件,这个文件的作用是告诉其他人我们引用了哪些头文件,我们不要它自动生成的文件,删除CarthageTestSDK.h


### 2、配置你的framework

1. 选择你的工程
2. 选择framework所在的Target
3. 选择Build Phases
4. 点击Header左下角的+号把你要暴露的头文件添加到Public里面（默认添加到Project里面，用鼠标把它拽过去）
5. 在Compile source里面添加实现的.m文件

<img width="1041" alt="292326-20190130173835837-940249986" src="https://user-images.githubusercontent.com/17972497/189857377-d5e7022e-e370-4c10-a7ff-17f012d4764d.png">
