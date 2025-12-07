# ModernNotepad 现代化记事本

![Platform](https://img.shields.io/badge/platform-Android-green.svg)
![Language](https://img.shields.io/badge/language-Kotlin-blue.svg)
![License](https://img.shields.io/badge/license-MIT-blue.svg)

现代化记事本Android应用，采用Kotlin语言开发，遵循MVVM架构模式，使用Room数据库进行本地数据持久化。

## 目录

- [功能特性](#功能特性)
- [技术栈](#技术栈)
- [项目结构](#项目结构)
- [环境要求](#环境要求)
- [构建配置](#构建配置)
- [安装与运行](#安装与运行)
- [核心组件说明](#核心组件说明)
- [架构设计](#架构设计)
- [数据持久化](#数据持久化)
- [界面展示](#界面展示)
- [主题支持](#主题支持)
- [扩展功能](#扩展功能)
- [许可证](#许可证)

## 功能特性

### 基础功能
(此处添加基础功能界面截图)
- ✅ 创建、编辑、删除笔记
- ✅ 笔记列表展示（支持网格和列表两种视图）
- ✅ 笔记搜索功能（按标题和内容搜索）
- ✅ 笔记分类管理
- ✅ 笔记置顶功能
- ✅ 笔记颜色标记
- ✅ 自动保存功能
- ✅ 多种编辑界面背景选择

### 高级功能
(此处添加高级功能界面截图)
- 🌙 深色/浅色主题动态切换
- 📊 笔记统计信息展示
- 🎨 彩色笔记标记系统
- 📱 响应式UI设计
- 🗂️ 多种视图模式切换
- 🔍 高级搜索和过滤功能

## 技术栈

- **语言**: Kotlin
- **架构**: MVVM (Model-View-ViewModel)
- **数据库**: Room Persistence Library
- **依赖注入**: 无（直接使用AndroidX ViewModel）
- **UI框架**: AndroidX + Material Design 3
- **异步处理**: Kotlin Coroutines + Lifecycle
- **构建工具**: Gradle (KTS DSL)
- **插件**: 
  - com.android.application
  - org.jetbrains.kotlin.android
  - kotlin-kapt
  - Android View Binding
  - Jetpack Compose (部分组件)

### 核心依赖库
- `androidx.core:core-ktx` - Kotlin扩展核心库
- `androidx.appcompat:appcompat` - 兼容性支持库
- `com.google.android.material:material` - Material Design组件
- `androidx.lifecycle:lifecycle-viewmodel-ktx` - ViewModel和LiveData
- `androidx.room:room-runtime` - Room数据库运行时
- `androidx.room:room-ktx` - Room Kotlin扩展
- `org.jetbrains.kotlinx:kotlinx-coroutines-android` - Kotlin协程
- `com.google.code.gson:gson` - JSON序列化/反序列化
- `androidx.preference:preference-ktx` - 偏好设置管理
- `androidx.activity:activity-ktx` - Activity Kotlin扩展

## 项目结构

```
app/
├── src/
│   ├── main/
│   │   ├── java/com/example/modernnotepad/
│   │   │   ├── model/          # 数据模型
│   │   │   ├── database/       # Room数据库相关
│   │   │   ├── repository/     # 数据仓库
│   │   │   ├── viewmodel/      # ViewModel层
│   │   │   ├── adapter/        # RecyclerView适配器
│   │   │   ├── dialog/         # 对话框组件
│   │   │   └── utils/          # 工具类
│   │   └── res/                # 资源文件
│   └── test/                   # 单元测试
└── build.gradle.kts            # 模块级构建配置
```

## 环境要求

- Android Studio Flamingo 或更高版本
- JDK 17
- Android SDK 最低版本: API 24 (Android 7.0)
- Android SDK 目标版本: API 34 (Android 14)
- Kotlin 版本: 1.9.22
- Android Gradle Plugin: 8.3.2

## 构建配置

在 `gradle.properties` 中配置了以下重要参数：

```
android.useAndroidX=true
android.nonTransitiveRClass=true
kotlin.code.style=official
org.gradle.jvmargs=-Xmx2048m -Dfile.encoding=UTF-8
```

### 构建特性启用
- `viewBinding = true` - 启用View Binding
- `compose = true` - 启用Jetpack Compose支持

## 安装与运行

1. 克隆项目到本地
2. 使用Android Studio打开项目
3. 等待Gradle同步完成
4. 连接Android设备或启动模拟器
5. 点击Run按钮构建并安装应用

## 核心组件说明

### Model层
- `Note`: 笔记实体类，包含标题、内容、创建时间、颜色标记、置顶状态等字段
  - 支持20种预定义颜色标记
  - 包含分类、标签、提醒时间等扩展属性
  - 使用Room注解进行数据库映射

### Database层
- `NoteDao`: Room数据访问对象，定义增删改查操作
  - 支持LiveData观察者模式实时更新
  - 实现全文搜索、分类筛选、颜色过滤等功能
  - 提供置顶状态更新、批量删除等高级操作
- `NoteDatabase`: Room数据库抽象类
  - 单例模式实现
  - 使用Gson进行复杂类型转换
  - 版本升级策略配置

### Repository层
- `NoteRepository`: 数据仓库，封装数据源操作逻辑
  - 统一数据访问接口
  - 使用协程处理异步操作
  - 实现数据缓存和同步机制

### ViewModel层
- `NoteViewModel`: UI数据管理，处理业务逻辑
  - 使用LiveData进行数据绑定
  - 通过协程处理耗时操作
  - 提供完整的CRUD操作接口

### View层
- `MainActivity`: 主界面，显示笔记列表
- `NoteEditActivity`: 笔记编辑界面
- `SettingsActivity`: 设置界面，支持主题切换

### Adapter层
- `NoteAdapter`: RecyclerView适配器，负责笔记列表的展示和交互

### Dialog层
- `ColorPickerDialog`: 颜色选择对话框

### Utils层
- `ThemeHelper`: 主题管理工具类

## 架构设计

### MVVM架构模式
本项目严格遵循MVVM（Model-View-ViewModel）架构模式，各层职责分明：
- **Model层**: 负责数据实体定义和数据源操作
- **View层**: 负责UI展示和用户交互响应
- **ViewModel层**: 负责业务逻辑处理和UI数据准备

### 数据流向
```
View(UI) ←→ ViewModel ←→ Repository ←→ DataSource(Room Database)
```

### 单一数据源原则
Repository作为单一数据源，统一管理来自Room数据库的数据访问，确保数据一致性。

### 生命周期感知
使用Android Architecture Components的LiveData和ViewModel，确保组件具有生命周期感知能力，避免内存泄漏。

## 数据持久化

### Room数据库实现
- **实体类**: [Note](app/src/main/java/com/example/modernnotepad/model/Note.kt) 使用Room注解定义表结构
- **DAO接口**: [NoteDao](app/src/main/java/com/example/modernnotepad/database/NoteDao.kt) 定义所有数据库操作方法
- **数据库类**: [NoteDatabase](app/src/main/java/com/example/modernnotepad/database/NoteDatabase.kt) 实现数据库单例

### 数据类型转换
使用[Converters](app/src/main/java/com/example/modernnotepad/database/Converters.kt)处理复杂数据类型：
- List<String> 类型通过Gson序列化为JSON字符串存储
- 支持自定义类型转换器扩展

### 查询优化
- 使用LiveData实现数据观察，自动更新UI
- 支持索引查询提升性能
- 实现分页加载避免大量数据一次性加载

## 界面展示

### 主界面
- ![主界面](images/main1.png)
- 顶部工具栏包含搜索功能和设置入口
- 统计信息卡片显示笔记总数、置顶笔记数和最近创建笔记数
- ![分类筛选](images/main2.png)
- ![分类删除](images/main3.png)
- 分类筛选栏支持按类别快速过滤笔记，支持分类删除
- ![示例图片](images/main4.png)
- 笔记列表支持网格和列表两种视图模式
- ![笔记排序](images/main5.png)
- 笔记支持按多种方式排序
- ![新建笔记](images/new1.png)
- ![选择笔记颜色](images/new2.png)
- ![创建或选择分类](images/new3.png)
- 底部浮动操作按钮支持快速创建不同类型的笔记

### 编辑界面
- ![长按弹出工具栏](images/edit1.png)
- 顶部工具栏包含保存、删除、分享等功能
- ![笔记编辑](images/edit2.png)
- 标题输入框
- 内容编辑区域
- 颜色标记选择器
- ![置顶](images/edit3.png)
- 置顶开关
- ![创建或选择分类](images/new3.png)
- 分类标签输入

### 设置界面
- ![主题模式选择](images/setting2.png)
- 主题模式选择（跟随系统/浅色/深色）
- ![编辑界面背景选择](images/setting3.png)
- 编辑界面背景选择
- ![自动保存](images/setting1.png)
- 自动保存开关

## 主题支持
- ![主界面](images/main1.png)
- ![主界面](images/dark1.png)
- ![设置界面](images/setting1.png)
- ![设置界面](images/dark2.png)
- ![选择笔记颜色](images/new2.png)
- ![选择笔记颜色](images/dark3.png)
应用现在支持深色和浅色主题模式的动态切换。用户可以在设置界面选择以下主题选项：
- 跟随系统：根据系统设置自动切换深色/浅色主题
- 浅色主题：始终使用浅色主题
- 深色主题：始终使用深色主题

主题切换功能会立即生效，无需重启应用。

实现细节：
- 使用`AppCompatDelegate.setDefaultNightMode()`方法控制主题模式
- 通过SharedPreferences保存和读取用户主题偏好
- 使用SharedPreferenceChangeListener实时监听主题变化并重新创建Activity以应用新主题
- 在Activity生命周期中正确注册和注销监听器以避免内存泄漏
- 为深色主题定制了专门的颜色资源，确保界面在深色模式下也有良好的视觉效果

## 扩展功能

### 1. 多种编辑背景
用户可以选择不同的编辑界面背景颜色：
- 默认白色背景
- 护眼绿色背景
- 浅灰色背景
- 浅蓝色背景

### 2. 彩色笔记系统
支持为笔记添加颜色标记，便于分类和识别：
- 红色、粉色、紫色等多种颜色选择
- 颜色指示器在列表中直观显示

### 3. 笔记置顶
重要笔记可以置顶显示，方便快速访问。

### 4. 多视图模式
支持列表和网格两种视图模式切换，满足不同用户的使用习惯。

### 5. 统计信息
主界面显示笔记统计信息，包括总数、置顶数和最近创建数。

### 6. 快速笔记创建
支持多种方式快速创建笔记：
- 普通笔记
- 彩色笔记
- 快速笔记（直接进入编辑界面）

## 许可证

MIT License

Copyright (c) 2025 ModernNotepad

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.