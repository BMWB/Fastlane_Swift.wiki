### 我想要创建一个 Observable

#### 产生特定的一个元素：[just](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/just.html)

>创建 Observable 发出唯一的一个元素

<img width="313" alt="just" src="https://user-images.githubusercontent.com/17972497/193250120-16a57a24-973c-44dc-8209-f7f65cbd9170.png">


just 操作符将某一个元素转换为 Observable。

##### 演示

一个序列只有唯一的元素 0：

```
let id = Observable.just(0)
```

它相当于：

```
let id = Observable<Int>.create { observer in
    observer.onNext(0)
    observer.onCompleted()
    return Disposables.create()
}
```

#### 经过一段延时：[timer](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/timer.html)

>创建一个 Observable 在一段延时后，产生唯一的一个元素
<img width="640" alt="timer" src="https://user-images.githubusercontent.com/17972497/193251398-cd40b5f6-0cb5-4637-85d9-5ed960bf9acd.png">


timer 操作符将创建一个 Observable，它在经过设定的一段时间后，产生唯一的一个元素。

这里存在其他版本的 timer 操作符。

![timer1-2](https://user-images.githubusercontent.com/17972497/193251422-7a1ed5fa-d91c-4e05-bb3e-75c69ab0d05f.png)

创建一个 Observable 在一段延时后，每隔一段时间产生一个元素

```
public static func timer(
  _ dueTime: RxTimeInterval,  // 初始延时
  period: RxTimeInterval?,    // 时间间隔
  scheduler: SchedulerType
  ) -> Observable<E>
```

#### 从一个序列拉取元素：[from](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/from.html)

将其他类型或者数据结构转换为 Observable

<img width="313" alt="from" src="https://user-images.githubusercontent.com/17972497/196013402-6d2cbd25-a08e-4573-a02e-4a81d55bd12b.png">

当你在使用 Observable 时，如果能够直接将其他类型转换为 Observable，这将是非常省事的。from 操作符就提供了这种功能。

**演示：**

将一个数组转换为 Observable：

```
let numbers = Observable.from([0, 1, 2])
```

它相当于：

```
let numbers = Observable<Int>.create { observer in
    observer.onNext(0)
    observer.onNext(1)
    observer.onNext(2)
    observer.onCompleted()
    return Disposables.create()
}
```

将一个可选值转换为 Observable：

```
let optional: Int? = 1
let value = Observable.from(optional: optional)
```

它相当于：

```
let optional: Int? = 1
let value = Observable<Int>.create { observer in
    if let element = optional {
        observer.onNext(element)
    }
    observer.onCompleted()
    return Disposables.create()
}
```


#### 重复的产生某一个元素：[repeatElement](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/repeatElement.html)

创建重复发出某个元素的 Observable

<img width="640" alt="repeatElement" src="https://user-images.githubusercontent.com/17972497/196013678-8fa1ebe8-fe48-4d43-be78-d8ecbb7a0edb.png">

repeatElement 操作符将创建一个 Observable，这个 Observable 将无止尽地发出同一个元素。

演示:

创建重复发出 0 的 Observable

let id = Observable.repeatElement(0)

它相当于：

```
let id = Observable<Int>.create { observer in
    observer.onNext(0)
    observer.onNext(0)
    observer.onNext(0)
    observer.onNext(0)
    ... // 无数次
    return Disposables.create()
}
```

#### 存在自定义逻辑：[create](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/create.html)

通过一个构建函数完整的创建一个 Observable

<img width="313" alt="create" src="https://user-images.githubusercontent.com/17972497/196015086-1e020a32-7e07-40e7-a316-87f6e47e8d2e.png">


create 操作符将创建一个 Observable，你需要提供一个构建函数，在构建函数里面描述事件（next，error，completed）的产生过程。

通常情况下一个有限的序列，只会调用一次观察者的 onCompleted 或者 onError 方法。并且在调用它们后，不会再去调用观察者的其他方法。

演示：

创建一个 [0, 1, ... 8, 9] 的序列：

```
let id = Observable<Int>.create { observer in
    observer.onNext(0)
    observer.onNext(1)
    observer.onNext(2)
    observer.onNext(3)
    observer.onNext(4)
    observer.onNext(5)
    observer.onNext(6)
    observer.onNext(7)
    observer.onNext(8)
    observer.onNext(9)
    observer.onCompleted()
    return Disposables.create()
}
```


#### 每次订阅时产生：[deferred](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/deferred.html)

直到订阅发生，才创建 `Observable`，并且为每位订阅者创建全新的 `Observable`

<img width="313" alt="deferred" src="https://user-images.githubusercontent.com/17972497/196015077-4ef64fae-7f34-4d99-990a-cef7495d4c66.png">


`deferred` 操作符将等待观察者订阅它，才创建一个 Observable，它会通过一个构建函数为每一位订阅者创建新的 Observable。看上去每位订阅者都是对同一个 Observable 产生订阅，实际上它们都获得了独立的序列。

在一些情况下，直到订阅时才创建 Observable 是可以保证拿到的数据都是最新的。


#### 每隔一段时间，发出一个元素：[interval](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/interval.html)

创建一个 Observable 每隔一段时间，发出一个索引数

<img width="640" alt="interval" src="https://user-images.githubusercontent.com/17972497/196015026-a9fa3d54-864c-42db-abec-a950a1687517.png">


interval 操作符将创建一个 Observable，它每隔一段设定的时间，发出一个索引数的元素。它将发出无数个元素。

##### 在一段延时后：[timer](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/timer.html)

#### 一个空序列，只有一个完成事件：[empty](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/empty.html)

创建一个空 Observable

<img width="313" alt="empty" src="https://user-images.githubusercontent.com/17972497/196015162-eca18207-bc68-4ca0-932d-56760a05f1b1.png">

empty 操作符将创建一个 Observable，这个 Observable 只有一个完成事件。

演示:

创建一个空 Observable：

```
let id = Observable<Int>.empty()

```
它相当于：

```
let id = Observable<Int>.create { observer in
    observer.onCompleted()
    return Disposables.create()
}

```

#### 一个任何事件都没有产生的序列：[never](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/never.html)

创建一个永远不会发出元素的 Observable

<img width="313" alt="never" src="https://user-images.githubusercontent.com/17972497/196015210-2e4987b5-ee91-4b56-a4cc-afea6afd7c46.png">

never 操作符将创建一个 Observable，这个 Observable 不会产生任何事件。

演示:

创建一个不会产生任何事件的 Observable：

```
let id = Observable<Int>.never()
```

它相当于：

```
let id = Observable<Int>.create { observer in
    return Disposables.create()
}
```


### 我想要创建一个 Observable 通过组合其他的 Observables

#### 任意一个 Observable 产生了元素，就发出这个元素：[merge](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/merge.html)

将多个 Observables 合并成一个

![merge](https://user-images.githubusercontent.com/17972497/196015231-b9b29fbd-0204-4a85-98ce-fcd4b1d59f08.png)

通过使用 merge 操作符你可以将多个 Observables 合并成一个，当某一个 Observable 发出一个元素时，他就将这个元素发出。

如果，某一个 Observable 发出一个 onError 事件，那么被合并的 Observable 也会将它发出，并且立即终止序列。

演示:

```
let disposeBag = DisposeBag()

let subject1 = PublishSubject<String>()
let subject2 = PublishSubject<String>()

Observable.of(subject1, subject2)
    .merge()
    .subscribe(onNext: { print($0) })
    .disposed(by: disposeBag)

subject1.onNext("🅰️")

subject1.onNext("🅱️")

subject2.onNext("①")

subject2.onNext("②")

subject1.onNext("🆎")

subject2.onNext("③")

```

输出结果：

```
🅰️
🅱️
①
②
🆎
③
```


#### 让这些 Observables 一个接一个的发出元素，当上一个 Observable 元素发送完毕后，下一个 Observable 才能开始发出元素：[concat](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/concat.html)

让两个或多个 Observables 按顺序串连起来

![concat](https://user-images.githubusercontent.com/17972497/196015285-f812ca1b-b033-48e9-a7db-aa61f1d5b886.png)

concat 操作符将多个 Observables 按顺序串联起来，当前一个 Observable 元素发送完毕后，后一个 Observable 才可以开始发出元素。

concat 将等待前一个 Observable 产生完成事件后，才对后一个 Observable 进行订阅。如果后一个是“热” Observable ，在它前一个 Observable 产生完成事件前，所产生的元素将不会被发送出来。

[startWith](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/startWith.html) 和它十分相似。但是 [startWith](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/startWith.html) 不是在后面添加元素，而是在前面插入元素。

[merge](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/merge.html) 和它也是十分相似。[merge](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/merge.html) 并不是将多个 Observables 按顺序串联起来，而是将他们合并到一起，不需要 Observables 按先后顺序发出元素。

演示:

```
let disposeBag = DisposeBag()

let subject1 = BehaviorSubject(value: "🍎")
let subject2 = BehaviorSubject(value: "🐶")

let subject = BehaviorSubject(value: subject1)

subject
    .asObservable()
    .concat()
    .subscribe { print($0) }
    .disposed(by: disposeBag)

subject1.onNext("🍐")
subject1.onNext("🍊")

subject.onNext(subject2)

subject2.onNext("I would be ignored")
subject2.onNext("🐱")

subject1.onCompleted()

subject2.onNext("🐭")

```

输出结果：

```
next(🍎)
next(🍐)
next(🍊)
next(🐱)
next(🐭)
```

#### 组合多个 Observables 的元素
##### 当每一个 Observable 都发出一个新的元素：[zip](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/zip.html)

通过一个函数将多个 Observables 的元素组合起来，然后将每一个组合的结果发出来

![zip](https://user-images.githubusercontent.com/17972497/196015348-b338a5a0-0ad9-4707-beb6-dae7745804c1.png)

zip 操作符将多个(最多不超过8个) Observables 的元素通过一个函数组合起来，然后将这个组合的结果发出来。它会严格的按照序列的索引数进行组合。例如，返回的 Observable 的第一个元素，是由每一个源 Observables 的第一个元素组合出来的。它的第二个元素 ，是由每一个源 Observables 的第二个元素组合出来的。它的第三个元素 ，是由每一个源 Observables 的第三个元素组合出来的，以此类推。它的元素数量等于源 Observables 中元素数量最少的那个。

演示：

```
let disposeBag = DisposeBag()
let first = PublishSubject<String>()
let second = PublishSubject<String>()

Observable.zip(first, second) { $0 + $1 }
          .subscribe(onNext: { print($0) })
          .disposed(by: disposeBag)

first.onNext("1")
second.onNext("A")
first.onNext("2")
second.onNext("B")
second.onNext("C")
second.onNext("D")
first.onNext("3")
first.onNext("4")

```

输出结果：

```
1A
2B
3C
4D
```

##### 当任意一个 Observable 发出一个新的元素：[combineLatest](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/combineLatest.html)
 
当多个 Observables 中任何一个发出一个元素，就发出一个元素。这个元素是由这些 Observables 中最新的元素，通过一个函数组合起来的

![combineLatest](https://user-images.githubusercontent.com/17972497/196015545-8a1de2de-66e8-44d1-9a85-16035b639d49.png)

combineLatest 操作符将多个 Observables 中最新的元素通过一个函数组合起来，然后将这个组合的结果发出来。这些源 Observables 中任何一个发出一个元素，他都会发出一个元素（前提是，这些 Observables 曾经都发出过元素）。

演示：

tips: 可与 [zip](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/zip.html) 比较学习

```
let disposeBag = DisposeBag()

let first = PublishSubject<String>()
let second = PublishSubject<String>()

Observable.combineLatest(first, second) { $0 + $1 }
          .subscribe(onNext: { print($0) })
          .disposed(by: disposeBag)

first.onNext("1")
second.onNext("A")
first.onNext("2")
second.onNext("B")
second.onNext("C")
second.onNext("D")
first.onNext("3")
first.onNext("4")

```

输出结果：

```
1A
2A
2B
2C
2D
3D
4D
```

### 我想要转换 Observable 的元素后，再将它们发出来

#### 对每个元素直接转换：[map](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/map.html)
#### 转换到另一个 Observable：[flatMap](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/flatMap.html)
#### 只接收最新的元素转换的 Observable 所产生的元素：[flatMapLatest](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/flatMapLatest.html)
#### 每一个元素转换的 Observable 按顺序产生元素：[concatMap](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/concatMap.html)
#### 基于所有遍历过的元素： [scan](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/scan.html)
#### 我想要将产生的每一个元素，拖延一段时间后再发出：[delay](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/delay.html)

### 我想要将产生的事件封装成元素发送出来

#### 将他们封装成 Event<Element>：[materialize](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/materialize.html)
#### 然后解封出来：[dematerialize](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/dematerialize.html)


### 我想要忽略掉所有的 next 事件，只接收 completed 和 error 事件：[ignoreElements](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/ignoreElements.html)

### 我想创建一个新的 Observable 在原有的序列前面加入一些元素：[startWith](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/startWith.html)

### 我想从 Observable 中收集元素，缓存这些元素之后在发出：[buffer](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/buffer.html)

### 我想将 Observable 拆分成多个 Observables：[window](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/window.html)

#### 基于元素的共同特征：[groupBy](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/groupBy.html)
我想只接收 Observable 中特定的元素

发出唯一的元素：[single](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/single.html)
我想重新从 Observable 中发出某些元素

通过判定条件过滤出一些元素：[filter](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/filter.html)
仅仅发出头几个元素：[take](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/take.html)
仅仅发出尾部的几个元素：[takeLast](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/takeLast.html)
仅仅发出第 n 个元素：[elementAt](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/elementAt.html)
跳过头几个元素
跳过头 n 个元素：[skip](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/skip.html)
跳过头几个满足判定的元素：[skipWhile](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/skipWhile.html)，[skipWhileWithIndex](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/skipWhile.html)
跳过某段时间内产生的头几个元素：[skip](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/skip.html)
跳过头几个元素直到另一个 Observable 发出一个元素：[skipUntil](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/skipUntil.html)
只取头几个元素
只取头几个满足判定的元素：[takeWhile](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/takeWhile.html)，[takeWhileWithIndex](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/takeWhile.html)
只取某段时间内产生的头几个元素：[take](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/take.html)
只取头几个元素直到另一个 Observable 发出一个元素：[takeUntil](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/takeUntil.html)
周期性的对 Observable 抽样：[sample](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/sample.html)
发出那些元素，这些元素产生后的特定的时间内，没有新的元素产生：[debounce](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/debounce.html)
直到元素的值发生变化，才发出新的元素：[distinctUntilChanged](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/distinctUntilChanged.html)
并提供元素是否相等的判定函数：[distinctUntilChanged](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/distinctUntilChanged.html)
在开始发出元素时，延时后进行订阅：[delaySubscription](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/delaySubscription.html)
我想要从一些 Observables 中，只取第一个产生元素的 Observable：[amb](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/amb.html)

我想评估 Observable 的全部元素

并且对每个元素应用聚合方法，待所有元素都应用聚合方法后，发出结果：[reduce](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/reduce.html)
并且对每个元素应用聚合方法，每次应用聚合方法后，发出结果：[scan](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/scan.html)
我想把 Observable 转换为其他的数据结构：as...

我想在某个 [Scheduler](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/rxswift_core/schedulers.html) 应用操作符：[subscribeOn](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/subscribeOn.html)

在某个 [Scheduler](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/rxswift_core/schedulers.html) 监听：[observeOn](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/observeOn.html)
我想要 Observable 发生某个事件时, 采取某个行动：[do](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/do.html)

我想要 Observable 发出一个 error 事件：[error](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/error.html)

如果规定时间内没有产生元素：[timeout](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/timeout.html)
我想要 Observable 发生错误时，优雅的恢复

如果规定时间内没有产生元素，就切换到备选 Observable ：[timeout](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/timeout.html)
如果产生错误，将错误替换成某个元素 ：[catchErrorJustReturn](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/catchError.html)
如果产生错误，就切换到备选 Observable ：[catchError](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/catchError.html)
如果产生错误，就重试 ：[retry](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/retry.html)
我创建一个 Disposable 资源，使它与 Observable 具有相同的寿命：[using](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/using.html)

我创建一个 Observable，直到我通知它可以产生元素后，才能产生元素：[publish](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/publish.html)

并且，就算是在产生元素后订阅，也要发出全部元素：[replay](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/replay.html)
并且，一旦所有观察者取消观察，他就被释放掉：[refCount](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/refCount.html)
通知它可以产生元素了：[connect](https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree/connect.html)

### 参考:
https://beeth0ven.github.io/RxSwift-Chinese-Documentation/content/decision_tree.html