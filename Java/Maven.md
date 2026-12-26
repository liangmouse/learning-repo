# Maven · 两个 SDK 需要不同版本的 OkHttp

课堂日期 2026-12-25（上海时间） · [课堂记录](alma://thread/my2flspe640ggfnuq8p/message/user-1798191006560) · [知识地图](../知识地图.md)

`pom.xml` 类似 package.json，声明项目、依赖和构建配置。`groupId:artifactId:version` 称为 GAV，例如 `com.squareup.okhttp3:okhttp:4.12.0`。Maven 还会解析该库声明的传递依赖。

```xml
<dependency>
  <groupId>com.squareup.okhttp3</groupId>
  <artifactId>okhttp</artifactId>
  <version>4.12.0</version>
</dependency>
```

把这段放在 `dependencies` 内。`~/.m2/settings.xml` 类似用户级 .npmrc，可以配置镜像、本地仓库等。默认本地仓库 `~/.m2/repository` 跨项目复用，缺少的构件从配置的远程仓库获取。私服可以代理 Maven Central。

## 同一依赖的版本仲裁

本地可以同时存放多个版本。普通单模块的同一依赖默认选一个版本。没有额外版本管理时，路径短的优先，深度相同则先声明的优先。Maven 不会替项目验证二进制兼容性。

```text
服务
├─ 语音 SDK → OkHttp 4.10.0
└─ 模型 SDK → OkHttp 4.12.0
```

按图中声明顺序会选 4.10.0。可用 `mvn dependency:tree -Dincludes=com.squareup.okhttp3:okhttp -Dverbose` 查看选中与省略的路径。确认两个 SDK 的兼容范围后再决定统一版本，并执行集成测试。

## 课堂表现

能说出手工管理的版本和下载问题，也知道远程源及本地仓库。曾按 npm 经验猜测版本共存或自动选兼容的新版本。仲裁已讲，运行时后果尚未作答。

**换个场景**　模型 SDK 已编译，调用了只有新版才有的方法。运行时加载旧版，首次执行到该调用会怎样？
