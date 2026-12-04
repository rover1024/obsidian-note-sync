## Web 层注解（Spring MVC）

这组注解负责把 HTTP 请求接进来、交给方法处理、再把结果返回出去。写 REST 接口时，最常用的组合是 `@RestController` + `@GetMapping`/`@PostMapping` + 参数绑定注解。

### 类级别：声明“这是一个接口类”

|                   |                                    |                                  |
| ----------------- | ---------------------------------- | -------------------------------- |
| 注解                | 作用                                 | 备注                               |
| `@Controller`     | 声明 Controller 类，交给 Spring 管理       | 方法返回值默认当作**视图名**（页面模板）           |
| `@RestController` | 等于 `@Controller` + `@ResponseBody` | 所有方法返回值直接作为响应体（JSON），写 REST 接口用它 |

### 方法级别：路由与响应

|   |   |   |
|---|---|---|
|注解|作用|备注|
|`@RequestMapping`|把 HTTP 请求映射到 Controller 方法|可加在类上做统一前缀，如 `@RequestMapping("/api/users")`|
|`@GetMapping` / `@PostMapping` / `@PutMapping` / `@DeleteMapping` / `@PatchMapping`|`@RequestMapping` 指定了请求方法的简写|实际开发更常用|
|`@ResponseBody`|把返回值当作 HTTP 响应体，框架自动序列化成 JSON|用了 `@RestController` 就不用再写|
|`@ResponseStatus`|设置响应状态码|如 `@ResponseStatus(HttpStatus.CREATED)` 返回 201|

### 参数级别：从请求里取数据

|   |   |   |   |
|---|---|---|---|
|注解|取的是哪部分|示例 URL / 请求|写法|
|`@PathVariable`|URL 路径里的变量|`GET /users/42`|`@GetMapping("/users/{id}")` + `@PathVariable Long id`|
|`@RequestParam`|URL 查询参数（`?` 后面）或表单字段|`GET /users?page=2`|`@RequestParam(defaultValue = "1") int page`|
|`@RequestBody`|请求体，框架自动从 JSON 解析成对象|`POST /users` + JSON body|`@RequestBody UserDto dto`|

记忆方法：路径里的用 `@PathVariable`，问号后面的用 `@RequestParam`，body 里的用 `@RequestBody`。`@RequestParam` 默认必填，可选参数要写 `required = false` 或给 `defaultValue`。

## Lombok 注解

Lombok 在编译时自动生成样板代码（getter、setter、构造方法等），让实体类只剩字段声明。

|   |   |   |
|---|---|---|
|注解|生成什么|常用场景|
|`@Data`|所有字段的 getter，非 final 字段的 setter，以及 `toString`、`equals`、`hashCode` 和 `@RequiredArgsConstructor` 的构造方法|DTO、简单数据类|
|`@NoArgsConstructor`|无参构造方法|JPA 实体、JSON 反序列化都需要|
|`@RequiredArgsConstructor`|只包含 `final` 字段和 `@NonNull` 字段的构造方法|配合 `private final` 做构造器依赖注入|
|`@AllArgsConstructor`|包含全部字段的构造方法|快速 new 一个完整对象|

原笔记里两处更正：`@Data` 不只生成 getter/setter；`@RequiredArgsConstructor` 不是“全参构造”，只包含 `final` / `@NonNull` 字段，全参构造是 `@AllArgsConstructor`。

```java
@Data
@NoArgsConstructor
@AllArgsConstructor
public class UserDto {
    private Long id;
    private String name;
}

@Service
@RequiredArgsConstructor
public class UserService {
    private final UserRepository userRepository; // 自动通过构造器注入
}
```

JPA 实体上慎用 `@Data`：它生成的 `equals`/`hashCode`/`toString` 在双向关联时可能导致死循环或意外触发懒加载，实体类更常用 `@Getter` + `@Setter`。

## OpenAPI 文档注解

`@Tag` 并不是自定义注解，它来自 OpenAPI 3 / Swagger 的注解包 `io.swagger.v3.oas.annotations.tags.Tag`，引入 springdoc-openapi 后就能用。它给一组接口分组命名，在 Swagger UI 里显示成一个折叠分类。

|   |   |   |
|---|---|---|
|注解|加在哪|作用|
|`@Tag(name = "...", description = "...")`|Controller 类|给这个类的接口分组、加说明|
|`@Operation(summary = "...")`|方法|描述单个接口|
|`@Parameter(description = "...")`|方法参数|描述参数含义|
|`@Schema(description = "...")`|DTO 类或字段|描述数据模型|

```java
@Tag(name = "Resource Management API", description = "资源的增删改查")
@RestController
@RequestMapping("/api/resources")
public class ResourceController { ... }
```

启动后访问 `/swagger-ui.html` 就能看到按 Tag 分组的接口文档。

## 完整示例

下面这个 Controller 把上面的注解都用上了：

```java
@Tag(name = "Resource Management API")
@RestController
@RequestMapping("/api/resources")
@RequiredArgsConstructor
public class ResourceController {

    private final ResourceService resourceService;

    // GET /api/resources?page=1&size=20
    @GetMapping
    public List<ResourceDto> list(@RequestParam(defaultValue = "1") int page,
                                  @RequestParam(defaultValue = "20") int size) {
        return resourceService.list(page, size);
    }

    // GET /api/resources/42
    @GetMapping("/{id}")
    public ResourceDto get(@PathVariable Long id) {
        return resourceService.get(id);
    }

    // POST /api/resources  body: {"name": "foo"}
    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public ResourceDto create(@RequestBody ResourceDto dto) {
        return resourceService.create(dto);
    }

    // DELETE /api/resources/42
    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void delete(@PathVariable Long id) {
        resourceService.delete(id);
    }
}

@Data
@NoArgsConstructor
@AllArgsConstructor
public class ResourceDto {
    private Long id;
    private String name;
}
```

一个请求进来的过程：`@RequestMapping` 系列匹配到方法 → `@PathVariable` / `@RequestParam` / `@RequestBody` 把请求数据填进参数 → 方法执行 → `@RestController` 把返回值序列化成 JSON，`@ResponseStatus` 决定状态码。