# MiniApi 快速入门

`MiniApi` 面向轻量接口和微服务，使用 Minimal API、PostgreSQL、Request Delegate Generator 和 NativeAOT。它不包含内置 EF Core 迁移资源、AdminService 或默认 Angular 前端。

已发布的 `Perigon.templates` 模板包版本为 1.3.18。其 MiniApi 项目目标框架为 .NET 11，使用 Perigon.PostgreSQL 0.3.8。模板随附 Aspire 13.6.5 AppHost。运行前请安装 Aspire CLI。

模板仓库为当前 MiniApi 源码固定 SDK 11.0.100，构建生成项目需要安装 .NET 11 SDK。

## 创建项目

```powershell
dotnet new install Perigon.templates --version 1.3.18
dotnet new perigon-miniapi -n MyMiniApi --frontType None
cd MyMiniApi
```

使用 `--frontType Angular` 生成前端。AppHost 检测到前端的 `package.json` 后会把它加入资源图。

## 配置和运行

在 `src/AppHost/appsettings.Development.json` 或用户机密中设置 `ConnectionStrings:Default`，指向运行中的 PostgreSQL。同一处也可以选择缓存模式：

```json
{
  "Components": {
    "Cache": "Memory"
  }
}
```

AppHost 通过 `Components__Cache` 将缓存模式传给 ApiService。选择 `Redis` 或 `Hybrid` 时，将 `ConnectionStrings:Cache` 指向运行中的 Redis。生成的 AppHost 默认使用外部连接。

```powershell
aspire start --non-interactive
```

MiniApi 不需要执行 EF migration 脚本。新增实体时，在 `src/Definition/EntityFramework/AppDbContext/DefaultDbContext.cs` 中声明形如 `public DbSet<User> Users { get; set; }` 的属性。Perigon.PostgreSQL 0.3.8 会通过源生成器初始化这些属性并生成 Native AOT 所需的模型元数据。泛型数据访问可直接调用 `context.Set<TEntity>()`。模板启用 snake_case 命名以兼容已有数据库。

ApiService 启动时调用 `EnsureCreatedAsync` 初始化数据库结构。Perigon.PostgreSQL 0.3.8 会先使用同一主机和凭据连接 PostgreSQL 的 `postgres` 维护库（目标库名为 `postgres` 时使用 `template1`）；如果目标数据库不存在，则创建目标数据库，再创建 schema 和表。连接串必须显式设置 `Database`；数据库不存在时，连接角色需要能连接维护库并拥有 `CREATEDB` 权限。目标库已存在时不需要维护库权限。生产环境通常应由部署流程预建数据库，并避免给应用账号授予 `CREATEDB`。

当前模板源码中的 `DefaultDbContext` 通过 Perigon.PostgreSQL 的 `DbContextOptions<DefaultDbContext>` 由 ASP.NET Core DI 注册；`FrameworkExtensions.AddDbContext` 直接从 `builder.Configuration` 读取连接字符串，并使用 `AddDbContextPool` 配置 `UseNpgsql`、`EnableConnectionPooling()`、15 秒连接超时和 30 秒命令超时，同时将 `registration.EnableOpenTelemetry` 设为 `true`。Perigon.PostgreSQL 已负责相应的 Npgsql telemetry 注册，不要再手动重复注册 Npgsql telemetry，也不要在上下文构造函数中接收连接字符串。实体模型的索引、唯一性等元数据优先使用 Perigon.PostgreSQL 特性定义。表名遵循约定，只有确实需要覆盖约定时才标记表名，也不要在 `OnModelCreating` 中重复配置实体特性。

池化 DbContext 仍按作用域租用，不要跨 scope 保存或使用实例；如果上下文包含可变的请求、租户等状态，应在归还池前清理这些状态。

业务模块的接口契约放在模块的 `Models/{Entity}Dtos` 目录中，每个公开 DTO 单独一个文件。Endpoint 只负责绑定、验证、调用 Manager 和塑造响应，不在 Endpoint 文件中定义请求或响应类型。CommonMod 的用户接口模型例如位于 `src/Modules/CommonMod/Models/UserDtos`，ApiService 的 `UserEndpoints` 直接引用这些 DTO。

用户登录接口为 `POST /api/users/login`，OpenAPI 使用 `User` tag 和 `WithSummary("用户登录")` 提供的摘要；Endpoint 不再显式声明 `UserLogin` operationId 或描述。`UserEndpoints.Login` 不需要注入 `Localizer`，公开签名为 `Task<ApiResult<UserInfoDto>>`，成功时直接返回 `UserInfoDto`。登录用户不存在时返回 404，密码错误时返回 403；两种状态都在 OpenAPI 中声明为 `application/problem+json` 的 `ErrorResult`。`RestEndpointBase` 的 `BadRequest`、`NotFound`、`Forbid`、`Conflict` 和 `Problem` helper 接收 `Localizer.xxx` 字符串常量，并将其直接写入 `ProblemDetails.Detail`，不在 handler 中解析本地化内容。`ErrorResultProblemDetailsWriter` 通过构造函数注入 `Localizer`，在请求上下文中翻译任何非空的 `Detail`；如果找不到对应资源，则保留原始文本。helper 不再使用传递格式参数的临时扩展。统一的 Problem Details 配置会将异常、业务错误、验证错误和空错误状态包装为 `ErrorResult`，包含标准字段、`traceId` 和 `errors`；普通错误的 `errors` 为空，模型验证失败时按字段填充验证错误。响应使用 `application/problem+json`；即使请求的 `Accept` 未列出 JSON，Problem Details 结果仍使用该媒体类型。生产环境不要把原始异常详情返回给客户端，应记录服务端日志后返回通用详情。

当前源码的 MiniApi 启用了 .NET 11 Minimal API 自动验证。`ApiService` 和声明验证 DTO 的 `CommonMod` 分别注册 `AddValidation`，以便跨程序集生成验证元数据并保持 Native AOT 兼容。`UserLoginDto` 使用原生的 `[ValidatableType]`、`[Required]` 和 `[StringLength]` 标识验证规则；当前模板不额外替换 .NET 11 的内置验证消息，因此验证错误暂不随请求语言本地化，验证消息本地化仍是后续任务。验证失败时 handler 不会执行，框架返回 400 `ValidationProblemDetails` 兼容的 `ErrorResult`。`ApiResult<T>` 的 OpenAPI 默认描述为 200 的 `T` 和 400 的 `ErrorResult`；通过 `FromResult(...)` 包装其他结果时，必须显式声明相应的 OpenAPI 元数据。`UserLoginDto` 参数会自动推断为 JSON 请求体，因此不必为每个接口重复调用 `Accepts<T>` 和 `Produces<T>`。

## OpenAPI、AOT 和测试

OpenAPI JSON 默认位于：

```text
/openapi/v1.json
```

非生产环境还提供 Swagger UI，地址为 `/swagger`（也可访问 `/swagger/index.html`），由 `Swashbuckle.AspNetCore.SwaggerUI` 10.3.0 加载上述 OpenAPI JSON。生产环境不会映射 OpenAPI JSON 或 Swagger UI。

ApiService 默认启用 NativeAOT，可直接发布：

```powershell
dotnet publish src/Services/ApiService/ApiService.csproj -c Release
```

NativeAOT 要求每个独立的请求或响应 JSON 根类型都能在编译期由已注册的 context 解析。运行命令前先在项目根目录执行 `dotnet restore`。当前开发流程使用 Perigon CLI 11.0.0-beta1 显式生成或更新 context：运行 `perigon aot jsonContext`，或使用 `perigon aot jsonContext --path <项目根目录>`；命令会查找 `src/Services` 下的服务并生成对应的 `ApiJsonSerializerContext`，只处理 context 文件，不修改服务启动注册。新服务或新 context 仍需在服务启动代码中将 context 加入 JSON resolver，例如通过 `ConfigureHttpJsonOptions` 将 `ApiJsonSerializerContext.Default` 插入 `TypeInfoResolverChain`。修改接口、模块模型或服务结构后，应重新运行该命令并检查生成文件。`object`、非泛型 `IResult`、运行时多态、反射或动态注册，以及 CLI 无法确定的请求或响应类型，仍需在 context 中手动补充 `[JsonSerializable(typeof(...))]`。可由已注册根类型静态发现的嵌套 DTO、集合元素和属性类型不必逐个标记。

`aot jsonContext` 在已安装的 .NET 11 CLI 进程中执行，使用 MSBuildWorkspace/Roslyn 分析目标项目；它只更新 JSON context 文件，不代表 CLI 本身需要或可以作为 Native AOT 原生程序分发。

单元测试不启动 Aspire：

```powershell
dotnet test --project tests/UnitTest/UnitTest.csproj
```

需要验证 AppHost、PostgreSQL 或服务间契约时再运行集成测试：

```powershell
dotnet test --project tests/ApiTest/ApiTest.csproj --treenode-filter '/*/*/*/*[Category=Integration]'
```

发布和容器健康检查请参考[生产运维 Runbook](../教程/生产运维Runbook.md)。

关于层次边界、源生成 AOT 流程和 Perigon CLI 命令，请参阅[MiniApi 架构与工具](./MiniApi架构与工具.md)。

### 带注释的枚举 schema

MiniApi 使用 OpenAPI 3.1 annotated enumerations 描述非 Flags 整数枚举：每个成员包含数字 `const`、`title` 和来自 `DescriptionAttribute` 的描述（缺省时使用成员名）。共享源生成器只在使用 `Microsoft.NET.Sdk.Web` 的项目中启用，在构建时收集 Web 项目及其项目引用中的枚举，因此新增枚举不需要再向 transformer 添加注册项。

新版生成器包会在构建时生成 `enum-meta.generated.xml`。该构建产物记录枚举类型、成员名、数值和描述，供其他工具使用。Web 项目会将元数据嵌入程序集供运行时 OpenAPI transformer 使用，同时将 XML 复制到构建及发布输出目录根部供外部工具使用。同一次 Web 编译中由其他源生成器产生的枚举不在扫描范围内。transformer 使用编译期生成的类型元数据，不在运行时通过反射发现枚举成员，因此 Native AOT 路径保持静态。当前模板源码使用 `Perigon.AspNetCore.SourceGeneration` 1.1.3 自动生成元数据。Flags 和字符串枚举保留框架默认 schema。带注释的 schema 将值限制为声明的成员；各文档工具和客户端生成器对此格式的支持程度不同。旧的 `x-enumData` 扩展不再输出。
