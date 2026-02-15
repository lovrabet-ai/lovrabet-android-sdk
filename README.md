# Lovrabet Android SDK

[![Release](https://img.shields.io/github/v/release/lovrabet-ai/lovrabet-android-sdk)](https://github.com/lovrabet-ai/lovrabet-android-sdk/releases)
[![Platform](https://img.shields.io/badge/platform-Android-green.svg)](https://developer.android.com)
[![Min SDK](https://img.shields.io/badge/minSdk-21-blue.svg)](https://developer.android.com)
[![Kotlin](https://img.shields.io/badge/Kotlin-2.3.0-orange.svg)](https://kotlinlang.org)

Lovrabet 数据平台 Android SDK，提供与 TypeScript SDK 功能对等的原生 Android 实现。

## 功能特性

- **数据模型 CRUD**：getList、filter、getOne、create、update
- **高级查询**：支持 `$eq`、`$ne`、`$gte`、`$lte`、`$in`、`$contain`、`$startWith`、`$endWith` 等操作符
- **OpenAPI 认证**：支持 accessKey 动态签名和预计算 token 两种模式
- **HMAC-SHA256 签名**：自动生成 API 认证 Token
- **SQL 执行**：通过 `SqlClient` 执行自定义 SQL 查询
- **BFF 端点**：通过 `BffClient` 调用 Backend For Frontend 函数
- **完善的错误处理**：所有错误封装为 `LovrabetError`
- **协程支持**：所有网络操作使用 Kotlin Coroutines
- **安全包装器**：`SafeResult` 和 `SqlSafeResult` 提供无异常的 API

## 系统要求

- Android minSdk 21 (Android 5.0+)
- Kotlin 1.9+ 或 2.0+
- JVM 17+

## 安装

### 方式一：Gradle 依赖（推荐）

在 `settings.gradle` 中添加 GitHub Maven 仓库：

```groovy
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
        maven {
            url 'https://maven.pkg.github.com/lovrabet-ai/lovrabet-android-sdk'
            credentials {
                username = project.findProperty('gpr.user') ?: System.getenv('GITHUB_ACTOR')
                password = project.findProperty('gpr.key') ?: System.getenv('GITHUB_TOKEN')
            }
        }
    }
}
```

在 `~/.gradle/gradle.properties` 中添加认证信息：

```properties
gpr.user=YOUR_GITHUB_USERNAME
gpr.key=YOUR_GITHUB_TOKEN
```

然后在 `app/build.gradle` 中：

```groovy
dependencies {
    implementation 'com.lovrabet:sdk:1.0.0'
}
```

### 方式二：直接使用 AAR

1. 从 [Releases](https://github.com/lovrabet-ai/lovrabet-android-sdk/releases) 下载最新的 `lovrabet-sdk-x.x.x.aar`
2. 放入 `app/libs/` 目录
3. 在 `app/build.gradle` 中添加：

```groovy
dependencies {
    implementation files('libs/lovrabet-sdk-1.0.0.aar')
    // 传递依赖
    implementation 'org.jetbrains.kotlinx:kotlinx-coroutines-android:1.7.3'
    implementation 'com.squareup.okhttp3:okhttp:4.12.0'
    implementation 'com.google.code.gson:gson:2.10.1'
}
```

## 快速开始

### 初始化 SDK

```kotlin
import com.lovrabet.sdk.LovrabetSDK
import com.lovrabet.sdk.config.ClientConfig
import com.lovrabet.sdk.config.ModelConfig

val client = LovrabetSDK.createClient(
    ClientConfig(
        appCode = "app-xxx",
        accessKey = "ak-xxx",
        models = listOf(
            ModelConfig(tableName = "users", datasetCode = "abc123", alias = "Users"),
            ModelConfig(tableName = "posts", datasetCode = "def456", alias = "Posts")
        )
    )
)
```

### 数据查询

```kotlin
import com.lovrabet.sdk.types.FilterParams
import com.lovrabet.sdk.types.Where
import com.lovrabet.sdk.types.SortOrder

// Filter 查询
val result = client.model("Users").filter(
    FilterParams(
        where = mapOf("name" to Where.contain("张")),
        orderBy = listOf(mapOf("created_at" to SortOrder.DESC)),
        currentPage = 1,
        pageSize = 20
    )
)

println("总数: ${result.total}")
result.tableData.forEach { user ->
    println("${user["name"]}: ${user["email"]}")
}
```

### 安全包装器

```kotlin
import com.lovrabet.sdk.utils.safe

val result = safe { client.model("Users").filter() }
result
    .onSuccess { data -> println("获取到 ${data.total} 条记录") }
    .onFailure { error -> println("错误: ${error.errorMessage}") }
```

## 开发者文档

完整文档请访问：[https://open.lovrabet.com/](https://open.lovrabet.com/)

## 相关 SDK

- **TypeScript SDK**：[@lovrabet/sdk](https://www.npmjs.com/package/@lovrabet/sdk)
- **Swift SDK**：[lovrabet-swift-sdk](https://github.com/lovrabet-ai/lovrabet-swift-sdk)

## License

Copyright (c) 2025 Lovrabet. All rights reserved.
This is proprietary software. See [LICENSE](LICENSE) for details.
