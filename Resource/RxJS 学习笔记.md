## Overview

RxJS 把异步事件当成“随时间到来的数组”来处理：用一套操作符（map、filter、reduce 等）组合点击、请求、定时器这类异步数据。它的核心类型是 Observable，配套类型是 Observer、Subscription、Subject 和 Scheduler。

打个比方：Observable 是一根水管，数据像水一样一滴一滴流出来；Operators 是装在水管上的滤网和加工器；Observer 是接水的人；Subscription 是水龙头开关；Subject 是能分出很多支管的分水器；Scheduler 决定水什么时候流。

|   |   |   |
|---|---|---|
|概念|一句话|对应角色|
|Observable|一个可被订阅的、随时间推送值的数据源|生产者|
|Observer|一组接收值的回调：next / error / complete|消费者|
|Operators|纯函数，把一个 Observable 变成另一个|加工|
|Subscription|一次执行的句柄，主要用来取消|开关|
|Subject|既是 Observable 又是 Observer，可多播|广播|
|Scheduler|控制何时、在哪个执行上下文推送值|时钟|

```ts
import { fromEvent, map, filter, throttleTime } from 'rxjs';

fromEvent<MouseEvent>(document, 'click')
  .pipe(
    throttleTime(1000),
    map((e) => e.clientX),
    filter((x) => x > 100),
  )
  .subscribe((x) => console.log(x));
```

上面这段代码：监听点击，1 秒内只取第一次，取出横坐标，只保留大于 100 的值，然后打印。

## Observables

Observable 是一个“懒”的推送集合：不订阅就什么都不做，订阅后才开始同步或异步地推送 0 到无限个值。

### Pull vs Push

|   |   |   |
|---|---|---|
||单个值|多个值|
|Pull（消费者决定何时取）|Function|Iterator|
|Push（生产者决定何时给）|Promise|Observable|

和 Promise 的区别：Promise 创建即执行、只给一个值、不能取消；Observable 订阅才执行、可给多个值、可以取消。

### 生命周期四步

1. **创建**：`new Observable(subscriber => {...})` 或用创建操作符（of、from、interval 等）。
2. **订阅**：`observable.subscribe(observer)`，每次订阅都会独立执行一次函数体。
3. **执行**：通过 `subscriber.next(v)` 推送值，`error(e)` 或 `complete()` 结束；结束后不再推送任何值。
4. **销毁**：调用 `subscription.unsubscribe()`，执行 teardown 清理资源。

```ts
import { Observable } from 'rxjs';

const timer$ = new Observable<number>((subscriber) => {
  let i = 0;
  const id = setInterval(() => subscriber.next(i++), 1000);
  return () => clearInterval(id); // teardown
});

const sub = timer$.subscribe((v) => console.log(v));
setTimeout(() => sub.unsubscribe(), 3500); // 输出 0 1 2 后停止
```

### 冷 vs 热

- **冷 Observable**：每个订阅者各自触发一次执行，像点播视频，各看各的。例：`of`、`interval`、`ajax`。
- **热 Observable**：数据源在外部，订阅者共享同一次执行，像直播，晚来的会错过之前的内容。例：`fromEvent`、Subject、`share()` 之后的流。

命名习惯：变量名以 `$` 结尾表示它是 Observable，如 `clicks$`。

## Observer

Observer 就是一个装着三个回调的对象，Observable 通过它把值交给你。三个回调都可选，只传一个函数时等于只传 `next`。

|   |   |   |
|---|---|---|
|回调|什么时候触发|次数|
|`next(value)`|每推送一个值|0 到无限次|
|`error(err)`|出错，流随即终止|最多 1 次|
|`complete()`|正常结束，流随即终止|最多 1 次|

`error` 和 `complete` 互斥，二者只会发生其一，之后不再有任何 `next`。

```ts
import { of } from 'rxjs';

of(1, 2, 3).subscribe({
  next: (v) => console.log('值:', v),
  error: (e) => console.error('出错:', e),
  complete: () => console.log('结束'),
});
// 值: 1  值: 2  值: 3  结束
```

没传 `error` 回调时，错误会被当作未捕获异常抛出，线上建议总是处理错误（或在管道里用 `catchError`）。

## Operators

操作符是纯函数：输入一个 Observable，返回一个新的 Observable，原来的不变。它分两类：

- **创建操作符**：独立调用，凭空造出一个 Observable，如 `of(1, 2, 3)`、`interval(1000)`。
- **管道操作符**：放进 `.pipe()` 里串起来用，如 `source$.pipe(filter(...), map(...))`。

```ts
import { interval, filter, map, take } from 'rxjs';

interval(500)
  .pipe(
    filter((n) => n % 2 === 0),
    map((n) => n * 10),
    take(3),
  )
  .subscribe(console.log); // 0 20 40
```

### 常用操作符速查

|   |   |   |
|---|---|---|
|分类|操作符|作用|
|创建|`of` / `from`|从固定值、数组、Promise、可迭代对象创建|
|创建|`fromEvent`|从 DOM 事件创建|
|创建|`interval` / `timer`|定时推送|
|创建|`ajax` / `defer`|发请求 / 订阅时才创建|
|转换|`map` / `scan`|映射每个值 / 累加（像 reduce 但每步都输出）|
|转换|`switchMap` / `mergeMap` / `concatMap` / `exhaustMap`|把每个值映射成内部 Observable 再拍平|
|过滤|`filter` / `take` / `first` / `takeUntil`|按条件或数量保留|
|过滤|`debounceTime` / `throttleTime` / `distinctUntilChanged`|防抖 / 节流 / 去重相邻值|
|组合|`merge` / `concat`|并行合并 / 按顺序拼接|
|组合|`combineLatest` / `forkJoin` / `withLatestFrom` / `zip`|多个流的值拼在一起|
|错误|`catchError` / `retry`|捕获替换 / 失败重试|
|工具|`tap` / `delay` / `finalize`|副作用调试 / 延迟 / 结束时清理|
|多播|`share` / `shareReplay`|让多个订阅者共享一次执行|

### 四个 xxxMap 怎么选

它们都是“来一个外部值就开一个内部 Observable”，区别在于新的来了旧的怎么办：

|   |   |   |
|---|---|---|
|操作符|新值来了，旧的内部流还在跑时|典型场景|
|`switchMap`|取消旧的，只要最新的|搜索框联想|
|`mergeMap`|并行跑，都要|并发上传|
|`concatMap`|排队，等旧的完成再跑|按顺序保存|
|`exhaustMap`|忽略新的，直到旧的完成|防重复提交|

```ts
import { fromEvent, debounceTime, map, distinctUntilChanged, switchMap } from 'rxjs';
import { ajax } from 'rxjs/ajax';

fromEvent<InputEvent>(input, 'input')
  .pipe(
    map((e) => (e.target as HTMLInputElement).value),
    debounceTime(300),
    distinctUntilChanged(),
    switchMap((q) => ajax.getJSON(`/api/search?q=${q}`)),
  )
  .subscribe(render);
```

### 弹珠图

文档里常用弹珠图描述操作符：`-` 是时间流逝，字母是值，`|` 是完成，`#` 是错误。

```text
source:  --1--2--3--4--|
filter(x => x % 2 === 0)
result:  -----2-----4--|
```

可以自定义操作符：本质就是 `(source$) => Observable`，常用 `pipe()` 把已有操作符组合成一个新函数复用。

## Subscription

Subscription 是 `subscribe()` 的返回值，代表一次正在进行的执行。它最重要的方法只有一个：`unsubscribe()`，用来停止接收并释放资源。

```ts
import { interval } from 'rxjs';

const sub = interval(1000).subscribe(console.log);
sub.unsubscribe(); // 定时器被清掉
```

### 组合多个订阅

可以用 `add()` 把子订阅挂到父订阅上，父订阅取消时一起取消：

```ts
const parent = a$.subscribe(fa);
parent.add(b$.subscribe(fb));
parent.unsubscribe(); // a$、b$ 都停止
```

### 什么时候必须取消

- 流会自己结束的（`of`、`ajax`、`take(1)` 之后）：完成后自动清理，一般不用管。
- 流不会结束的（`interval`、`fromEvent`、Subject、store 状态流）：组件销毁时必须取消，否则内存泄漏、回调还在跑。

### 推荐写法：takeUntil

与其手动保存一堆 Subscription，不如用一个“销毁信号”统一结束：

```ts
import { Subject, interval, takeUntil } from 'rxjs';

const destroy$ = new Subject<void>();

interval(1000).pipe(takeUntil(destroy$)).subscribe(console.log);

// 组件卸载时
destroy$.next();
destroy$.complete();
```

`takeUntil` 应放在 `pipe` 的最后一位，放在 `switchMap` 等操作符前面可能导致内部流泄漏。在 React 里，在 `useEffect` 的清理函数中调用 `unsubscribe()` 即可。

## Subjects

Subject 既是 Observable（能被订阅）又是 Observer（能调 `next` 推值），一次推送会广播给所有订阅者。普通 Observable 是单播（每个订阅者一份独立执行），Subject 是多播（大家共享一份）。

```ts
import { Subject } from 'rxjs';

const s = new Subject<number>();
s.subscribe((v) => console.log('A', v));
s.subscribe((v) => console.log('B', v));
s.next(1); // A 1  B 1
```

### 四种 Subject 对比

区别只在于：晚到的订阅者能拿到什么。

|   |   |   |   |
|---|---|---|---|
|类型|新订阅者能拿到|需要初始值|典型场景|
|`Subject`|只有订阅之后的新值|否|事件总线、销毁信号|
|`BehaviorSubject`|立即拿到当前最新值，之后跟着更新|是|状态管理（用户信息、主题），可用 `.getValue()` 同步读|
|`ReplaySubject(n)`|重放最近 n 个值（可加时间窗口）|否|缓存最近几条消息|
|`AsyncSubject`|只在 `complete` 时给出最后一个值|否|只关心最终结果，类似 Promise|

```ts
import { BehaviorSubject } from 'rxjs';

const theme$ = new BehaviorSubject<'light' | 'dark'>('light');
theme$.next('dark');
theme$.subscribe(console.log); // dark（立即拿到当前值）
```

### 把冷流变热：share / shareReplay

不必手写 Subject 做多播，用操作符更省事：

- `share()`：多个订阅者共享同一次执行，订阅者全部离开后自动断开。
- `shareReplay({ bufferSize: 1, refCount: true })`：共享并缓存最后一个值，常用于缓存接口请求结果。

对外暴露时用 `subject.asObservable()`，避免外部代码随意调 `next`。

## Scheduler

Scheduler 决定“值什么时候、在哪个任务队列里推送”。日常开发基本用不到，操作符已选好了合适的默认值；只在要精细控制时机或写测试时才需要关心。

|   |   |   |   |
|---|---|---|---|
|调度器|执行时机|对应浏览器机制|典型用途|
|不指定（同步）|立即、同步|—|`of`、`from` 的默认行为|
|`queueScheduler`|当前任务内排队执行|同步队列|避免递归调用爆栈|
|`asapScheduler`|当前同步代码之后|微任务（同 Promise.then）|尽快但异步|
|`asyncScheduler`|延时执行|宏任务（setTimeout / setInterval）|`interval`、`delay`、`debounceTime` 的默认|
|`animationFrameScheduler`|下一次重绘前|requestAnimationFrame|动画|

### 怎么指定

- `observeOn(scheduler)`：改变下游收到值的时机。
- `subscribeOn(scheduler)`：改变订阅动作本身的时机。
- 不少操作符接受 scheduler 参数，如 `interval(1000, animationFrameScheduler)`。

```ts
import { of, asyncScheduler, observeOn } from 'rxjs';

console.log('before');
of(1, 2).pipe(observeOn(asyncScheduler)).subscribe(console.log);
console.log('after');
// before  after  1  2
```

写测试时用 `TestScheduler` 配合弹珠图做“虚拟时间”，不必真的等待定时器。

## 实践要点与常见坑

1. **忘记取消订阅**：不会结束的流（interval、fromEvent、Subject）在组件销毁时必须取消，统一用 `takeUntil(destroy$)` 或 `useEffect` 清理。
2. **嵌套 subscribe**：在 subscribe 里再 subscribe 是反模式，改用 `switchMap` / `mergeMap` 等扁平化操作符。
3. **xxxMap 选错**：搜索用 `switchMap`，表单提交用 `exhaustMap`，有序写入用 `concatMap`，见上方 Operators 表。
4. **错误让流直接死掉**：流一旦 error 就终止。想让外层流继续活着，把 `catchError` 放在内部 Observable 上，而不是外层管道末尾。
5. **重复请求**：冷 Observable 每订阅一次就请求一次，多处使用同一接口结果时加 `shareReplay({ bufferSize: 1, refCount: true })`。
6. **在 tap 里写业务逻辑**：`tap` 只放日志、埋点这类副作用，数据变换交给 `map`。
7. **滥用 Subject**：能用创建操作符或操作符组合表达的，就不要手动 `next`；必须用时对外只暴露 `asObservable()`。

### 延伸阅读

- [RxJS 官方文档](https://rxjs.dev/guide/overview)
- [RxJS 操作符决策树](https://rxjs.dev/operator-decision-tree)
- [RxMarbles 交互式弹珠图](https://rxmarbles.com/)