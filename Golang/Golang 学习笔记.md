> [!info] Go 是 Google 搞出来的一门静态类型、编译型语言，主打 `简单` 和 `并发`
> 写惯了 `TypeScript` 再来看 Go，第一感觉就是：怎么这么少东西？没有 class，没有 try/catch，没有三元运算符，连循环都只有一个 `for`... 但写久了会发现，少就是多，团队里每个人写出来的代码长得都差不多，读别人代码不再痛苦了

- 编译成一个二进制文件, 丢到服务器上直接跑, 不用装 node / jdk 这些运行时
- 原生支持并发, 一个 `go` 关键字就能开一个协程
- 编译速度飞快, 改完代码基本秒编译
- 工具链官方全包了, 格式化、测试、依赖管理都在 `go` 命令里, 不用像前端一样纠结 eslint + prettier 怎么配 🤣
- `Docker`、`Kubernetes`、`etcd`、`Prometheus` 都是 Go 写的, 云原生基本是 Go 的天下

## 基础语法

### 声明变量

> 通过 `var` & `:=` 声明变量, `const` 声明常量

```go
// 完整写法
var name string = "go"

// 短声明, 自动推断类型 (和 TypeScript 一样), 只能在函数里用
age := 18

const Pi = 3.14
```

**没赋值的变量会有一个 `零值` , 不会出现 `undefined` 这种东西**

```go
var a int     // 0
var s string  // ""
var b bool    // false
var p *int    // nil
```

> [!tip] 首字母大写 = public, 小写 = private
> Go 没有 `public` / `private` 关键字, 直接看名字首字母, `User` 包外能用, `user` 只能包内用

### 条件判断

`if` 可以带一个初始化语句, 这个写法在 Go 里到处都是

```go
if v, ok := m["key"]; ok {
	fmt.Println(v)
}
```

`switch` 默认不会往下贯穿, 不用写 `break` (终于不会忘写 break 了)

```go
switch x {
case 1, 2:
	fmt.Println("small")
default:
	fmt.Println("big")
}
```

### 循环

Go 只有 `for` 一种循环, `while` 也是用 `for` 写的

```go
// 普通 for
for i := 0; i < 3; i++ {}

// 相当于 while
for cond {}

// 相当于 JS 的 for...of, 但同时拿到 index 和 value
for i, v := range []string{"a", "b"} {}
```

### 函数

**多返回值, Go 最有辨识度的特性之一**

```go
func div(a, b int) (int, error) {
	if b == 0 {
		return 0, errors.New("divide by zero")
	}
	return a / b, nil
}

result, err := div(6, 3)
```

**defer — 函数 return 之前执行, 一般用来关文件、释放锁**

```go
f, err := os.Open("a.txt")
if err != nil {
	return err
}
defer f.Close()

// 多个 defer 是后进先出, 和栈一样
```

### 切片 slice 和 map

> slice 可以理解成 JS 里的数组, 但它其实是底层数组的一个 `窗口`

```go
s := make([]int, 0, 10) // 长度 0, 容量 10
s = append(s, 1, 2)

sub := s[0:1] // sub 和 s 共用同一块底层数组, 改 sub 会影响 s !!!
```

```go
m := map[string]int{"a": 1}
m["b"] = 2

// 判断 key 存不存在
v, ok := m["c"] // ok 为 false 说明不存在

delete(m, "a")
```

- map 遍历顺序是随机的, 不要依赖顺序
- map 不是并发安全的, 多个 goroutine 同时写会直接 panic

### struct & 方法

<aside> 💡 Go 没有 class, 用 `struct` + 方法 来实现类似的效果

</aside>

```go
type User struct {
	Name string `json:"name"` // 反引号里的叫 tag, 给 json 这些库用的
	Age  int
}

// 值接收者, 拿到的是一份拷贝, 改了也没用
func (u User) Hello() string {
	return "hi " + u.Name
}

// 指针接收者, 可以改原来的值
func (u *User) Grow() {
	u.Age++
}

u := &User{Name: "tom"}
u.Grow()
```

**没有继承, 用 `嵌入` 来复用**

```go
type Admin struct {
	User  // 嵌入 User, Admin 直接拥有 User 的字段和方法
	Level int
}
```

## 核心特性

### interface

> [!info] Go 的接口是 `隐式实现` 的
> 不用写 `implements` , 只要你实现了接口里所有的方法, 你就是这个接口。也就是常说的鸭子类型: 走路像鸭子, 叫声像鸭子, 那它就是鸭子 🦆

```go
type Speaker interface {
	Speak() string
}

type Dog struct{}

func (Dog) Speak() string { return "woof" }

var s Speaker = Dog{} // Dog 自动满足 Speaker
```

**类型断言**

```go
// 断言 s 是不是 Dog
if d, ok := s.(Dog); ok {
	fmt.Println(d)
}

// type switch
switch v := s.(type) {
case Dog:
	fmt.Println("dog", v)
}
```

- 接口尽量小, 1~3 个方法就够了, 标准库的 `io.Reader` 就一个方法
- `any` 就是 `interface{}` , 和 TS 的 `any` 差不多意思

### 错误处理

> [!note] Go 没有 try/catch, error 就是一个普通的返回值
> 刚开始写会觉得满屏 `if err != nil` 很烦, 但好处是每个错误在哪里处理都一清二楚

```go
var ErrNotFound = errors.New("not found")

func find(id int) error {
	// %w 把原来的错误包一层, 加上上下文
	return fmt.Errorf("find user %d: %w", id, ErrNotFound)
}

err := find(1)

// 判断错误链里有没有 ErrNotFound
if errors.Is(err, ErrNotFound) {}

// 把错误转成具体类型
var pe *fs.PathError
if errors.As(err, &pe) {}
```

- `panic` / `recover` 只用在程序真的跑不下去的时候, 业务错误老老实实返回 `error`

### goroutine & channel

> 不要通过共享内存来通信, 而要通过通信来共享内存
> 这句话是 Go 并发的核心思想

- `goroutine` : 轻量级的线程, 初始栈只有几 KB, 开几十万个都没问题
- `channel` : goroutine 之间传数据的管道

```go
ch := make(chan int, 3) // 带缓冲的 channel

go func() {
	defer close(ch)
	for i := 0; i < 3; i++ {
		ch <- i // 往 channel 里写
	}
}()

// 一直读, 直到 channel 被关闭
for v := range ch {
	fmt.Println(v)
}
```

**sync 包里常用的几个**

- `sync.WaitGroup` — 等一组 goroutine 都跑完, 有点像 `Promise.all`
- `sync.Mutex` / `sync.RWMutex` — 加锁, 保护共享变量
- `sync.Once` — 只执行一次, 写单例用
- `errgroup.Group` — 并发跑任务, 有一个出错就取消其他的

### select

同时等多个 channel, 谁先来处理谁, 和 `Promise.race` 有点像

```go
select {
case v := <-ch:
	fmt.Println(v)
case <-time.After(time.Second):
	fmt.Println("timeout")
}
```

### context

> `context` 用来在调用链上传递 `取消信号`、`超时` 和一些请求级别的数据, 一般作为函数第一个参数

```go
ctx, cancel := context.WithTimeout(context.Background(), 2*time.Second)
defer cancel()

req, _ := http.NewRequestWithContext(ctx, "GET", url, nil)
// 2 秒没返回, 请求会被自动取消
```

### 泛型

Go 1.18 才加上的泛型, 等了十年 😭

```go
func Map[T, R any](s []T, f func(T) R) []R {
	out := make([]R, 0, len(s))
	for _, v := range s {
		out = append(out, f(v))
	}
	return out
}
```

- 标准库的 `slices`、`maps` 已经有一堆现成的泛型函数, 先去那里找, 别自己造轮子

## 工程化

### Go Modules

> 相当于前端的 `package.json` + `lock 文件`

- `go.mod` — 模块名 + 依赖版本
- `go.sum` — 依赖的校验和, 和 `go.mod` 一起提交

```bash
# 初始化项目
go mod init github.com/me/app

# 装依赖
go get github.com/gin-gonic/gin@latest

# 补齐缺的依赖, 删掉没用的
go mod tidy

# 国内网络慢的话设置代理
go env -w GOPROXY=https://goproxy.cn,direct
```

### 项目目录结构

官方没有强制规定, 小项目随便放, 项目大了一般长这样:

```text
app/
├── cmd/app/main.go      # 入口, 只负责组装和启动
├── internal/            # 私有代码, 别的模块 import 不了
│   ├── handler/         # 接口层, 类似 Controller
│   ├── service/         # 业务逻辑
│   ├── repository/      # 数据库操作
│   └── model/
├── pkg/                 # 可以给外部用的公共代码
├── api/                 # proto / openapi 定义
├── configs/
└── go.mod
```

### 测试

- 测试文件以 `_test.go` 结尾
- 测试函数以 `Test` 开头

Go 社区很喜欢写 `表驱动测试` , 把用例放进一个切片里循环跑:

```go
func TestDiv(t *testing.T) {
	cases := []struct {
		name    string
		a, b    int
		want    int
		wantErr bool
	}{
		{"normal", 6, 3, 2, false},
		{"zero", 1, 0, 0, true},
	}

	for _, c := range cases {
		t.Run(c.name, func(t *testing.T) {
			got, err := div(c.a, c.b)
			if (err != nil) != c.wantErr || got != c.want {
				t.Errorf("got %d, %v", got, err)
			}
		})
	}
}
```

```bash
go test ./...            # 跑所有测试
go test -race ./...      # 顺便检查有没有数据竞争, 写并发代码一定要跑
go test -cover           # 覆盖率
go test -bench=.         # 基准测试
```

## 常用工具

### go 命令

```bash
go run .                         # 编译 + 运行
go build -o bin/app ./cmd/app    # 编译成二进制

# 交叉编译, 在 Mac 上打 Linux 的包
GOOS=linux GOARCH=amd64 go build

go fmt ./...                     # 格式化, 全世界的 Go 代码就这一种风格
go vet ./...                     # 静态检查
go install xxx@latest            # 安装命令行工具, 类似 npm i -g
go tool pprof                    # 性能分析
```

### 社区工具

- **编辑器**: `GoLand` 或者 `VS Code` + `gopls` (官方的语言服务器)
- **lint**: `golangci-lint` , 一次跑几十种 linter, 基本每个项目都会配
- **调试**: `Delve` (`dlv`), IDE 的断点调试底层都是它
- **热重载**: `Air` , 改完代码自动重启, 相当于 `nodemon`
- **mock**: `gomock` / `mockery` , 根据接口生成 mock
- **断言**: `testify` , 提供 `assert` / `require`, 写测试舒服很多
- **代码生成**: `wire` (依赖注入)、`sqlc` (从 SQL 生成代码)、`protoc-gen-go` (proto 生成代码)
- **安全**: `govulncheck` , 扫依赖有没有已知漏洞
- **多版本管理**: `g` / `gvm` / `asdf` , 类似前端的 `nvm` / `fnm`

## 框架 & 库

> [!tip] Go 社区更喜欢 `小而美` 的库自己组合, 而不是一个大而全的框架
> 标准库已经很能打了, `net/http` 在 Go 1.22 之后路由也支持方法和路径参数, 简单的服务甚至不需要框架

**Web 框架**
- `Gin` — 最流行, 资料最多, 入门首选
- `Echo` / `Chi` / `Fiber` — Chi 很贴近标准库, Fiber 写法像 Express
- `Hertz` — 字节开源的

**微服务**
- `go-zero` — 自带代码生成和服务治理, 国内用得很多
- `Kratos` — B 站开源的
- `Kitex` — 字节开源的 RPC 框架

**RPC**
- `gRPC` + `Protobuf` , 基本是标配

**数据库**
- `GORM` — 最流行的 ORM
- `sqlx` — 在 `database/sql` 上加了点糖, 喜欢手写 SQL 的用它
- `ent` — Facebook 开源, 用代码定义 schema
- `sqlc` — 写 SQL, 自动生成类型安全的 Go 代码
- `go-redis` — Redis 客户端

**其他常用**
- 配置: `Viper`
- 日志: `slog` (标准库自带), `Zap` , `zerolog`
- 命令行: `Cobra` (`kubectl` 和 `docker` 的 CLI 都是用它写的)
- 参数校验: `validator` (Gin 内置的就是它)
- 依赖注入: `Wire` (编译期) , `Fx` (运行时)
- 消息队列: `sarama` / `kafka-go` , `amqp091-go` (RabbitMQ)
- 可观测: `OpenTelemetry` , `prometheus/client_golang`
- 任务队列: `Asynq` (基于 Redis)
- 工具函数: `samber/lo` , 泛型版的 lodash

## 技术栈

一个后端服务从外到里大概是这么分层的, 自己写的业务代码基本都在应用层, 其他都是拿成熟的组件拼起来

1. **接入层**: Nginx , API 网关 (APISIX / Kong)
2. **应用层**: Gin / Echo 写 HTTP 接口 , gRPC / Kitex 写内部服务 , 微服务用 go-zero / Kratos
3. **基础组件**: Viper 配置 , slog / Zap 日志 , validator 参数校验 , Wire 依赖注入
4. **数据层**: MySQL / PostgreSQL (GORM, sqlx) , Redis , MongoDB
5. **消息 & 异步**: Kafka , RabbitMQ , NATS , Asynq
6. **服务治理**: etcd / Consul / Nacos 做注册发现 , Sentinel 限流熔断
7. **可观测性**: Prometheus + Grafana 看指标 , OpenTelemetry + Jaeger 做链路追踪 , ELK / Loki 收日志
8. **部署**: Docker , Kubernetes , Helm , GitHub Actions / GitLab CI

> [!example] 两套常见组合
> - 小项目 / 单体: `Gin` + `GORM` + `MySQL` + `Redis` + `Viper` + `slog` , Docker 一把梭
> - 微服务: `go-zero` 或 `Kratos` + `gRPC` + `etcd` + `Kafka` + `OpenTelemetry` , 跑在 K8s 上

## Q&A

### 为什么 interface 里放了一个 nil 指针, 判断 `err != nil` 却是 true ?

> [!error] 经典的坑
> 接口值包含 `类型` 和 `值` 两部分, 只有两者都是 nil, 接口才等于 nil

```go
func do() error {
	var p *MyError = nil
	return p // 返回的接口: 类型是 *MyError, 值是 nil
}

err := do()
fmt.Println(err != nil) // true !!!
```

- 没有错误的时候, 直接 `return nil` , 不要返回一个类型化的 nil 指针

### for 循环里起 goroutine, 为什么打印出来都是最后一个值?

- Go 1.22 之前, `for` 循环变量在每次迭代里是 `同一个变量` , goroutine 跑起来的时候循环已经结束了, 拿到的都是最后一个值
- Go 1.22 修复了这个问题, 每次迭代都是一个新变量
- 老项目还是要注意, 可以 `v := v` 拷贝一份再用

### goroutine 泄漏是什么?

- goroutine 卡在一个没人读 / 没人写的 channel 上, 永远退出不了, 内存就一直涨
- 开 goroutine 之前先想清楚它怎么退出, 一般是 `context` 取消或者 `close(channel)`

### 在循环里用 defer 有什么问题?

- `defer` 要等 `函数` 结束才执行, 不是循环结束
- 循环里打开一堆文件再 defer close, 文件句柄会一直占着, 可以把循环体抽成一个函数

### slice 传进函数, 为什么有时候改了外面也变了, 有时候又没变?

- slice 底层共用一个数组, 修改元素会影响外面
- 但 `append` 超出容量的时候会换一块新数组, 之后再改就不会影响外面了
- 需要一份独立拷贝的话用 `slices.Clone`

## 学习资源

- [A Tour of Go](https://go.dev/tour/) — 官方交互式教程, 入门先刷一遍
- [Effective Go](https://go.dev/doc/effective_go) — 官方的写法指南
- [Go by Example](https://gobyexample.com/) — 例子驱动, 忘了语法就来查
- [Uber Go 风格指南](https://github.com/uber-go/guide)
- [Awesome Go](https://github.com/avelino/awesome-go) — 各种库的索引, 找库来这里
