# WebUI管理界面

<cite>
**本文档引用文件**   
- [index.html](file://module\webroot\index.html)
- [main.js](file://module\webroot\js\main.js)
- [configManager.js](file://module\webroot\js\configManager.js)
- [themeManager.js](file://module\webroot\js\themeManager.js)
- [logManager.js](file://module\webroot\js\logManager.js)
- [settingsManager.js](file://module\webroot\js\settingsManager.js)
- [constants.js](file://module\webroot\js\constants.js)
- [i18n.js](file://module\webroot\js\i18n.js)
- [status-page.html](file://module\webroot\components\status-page.html)
- [config-page.html](file://module\webroot\components\config-page.html)
- [log-page.html](file://module\webroot\components\log-page.html)
- [settings-page.html](file://module\webroot\components\settings-page.html)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构概览](#架构概览)
5. [详细组件分析](#详细组件分析)
6. [依赖分析](#依赖分析)
7. [性能考虑](#性能考虑)
8. [故障排除指南](#故障排除指南)
9. [结论](#结论)

## 简介
本文档全面介绍了“天玑GPU调速器”的WebUI管理界面使用指南。该界面基于HTML/CSS/JavaScript技术栈构建，为用户提供了一个直观、现代化的图形化操作环境，用于监控和管理GPU调速模块。用户可以通过浏览器实时查看GPU的运行状态、频率、负载和温度等关键指标，并能够在线修改调速策略、电压配置和日志等级等参数。WebUI支持中英文双语切换和深色/浅色主题模式，具备良好的用户体验和可访问性。

## 项目结构
WebUI的前端代码位于项目的`module/webroot`目录下，采用模块化设计，将不同功能的组件分离。整体结构清晰，便于维护和扩展。

```mermaid
graph TB
subgraph "WebUI前端 (module/webroot)"
index["index.html<br/>主页面入口"]
components["components/<br/>组件化HTML片段"]
css["css/<br/>样式表文件"]
js["js/<br/>JavaScript功能模块"]
end
index --> components
index --> css
index --> js
components --> status["status-page.html<br/>状态监控页"]
components --> config["config-page.html<br/>配置管理页"]
components --> log["log-page.html<br/>日志查看页"]
components --> settings["settings-page.html<br/>设置页"]
components --> navigation["navigation.html<br/>导航栏"]
components --> header["header.html<br/>页头"]
components --> modals["modals.html<br/>模态对话框"]
js --> main["main.js<br/>主应用控制器"]
js --> configManager["configManager.js<br/>配置管理"]
js --> themeManager["themeManager.js<br/>主题管理"]
js --> logManager["logManager.js<br/>日志管理"]
js --> settingsManager["settingsManager.js<br/>设置管理"]
js --> i18n["i18n.js<br/>国际化"]
js --> constants["constants.js<br/>常量定义"]
js --> utils["utils.js<br/>工具函数"]
```

**图示来源**
- [index.html](file://module\webroot\index.html)
- [main.js](file://module\webroot\js\main.js)

## 核心组件
WebUI的核心功能由`main.js`文件中的`MainApp`类驱动，它负责初始化整个应用、协调各个功能模块（Manager）并管理页面状态。`MainApp`通过依赖注入的方式，创建并初始化了`ConfigManager`、`ThemeManager`、`LogManager`和`SettingsManager`等管理器实例，实现了关注点分离。

**组件来源**
- [main.js](file://module\webroot\js\main.js#L1-L50)
- [configManager.js](file://module\webroot\js\configManager.js#L1-L20)
- [themeManager.js](file://module\webroot\js\themeManager.js#L1-L20)

## 架构概览
WebUI采用模块化、组件化的前端架构。`index.html`作为单页应用（SPA）的入口，通过JavaScript动态加载各个HTML组件（如状态页、配置页等）并插入到页面容器中。`MainApp`是应用的中枢，它初始化所有管理器，并设置全局事件监听器（如页面导航、语言切换）。每个管理器（Manager）负责特定功能域的逻辑，通过DOM操作与用户界面交互，并通过`exec`函数与后端服务进行通信。

```mermaid
sequenceDiagram
participant Browser as "浏览器"
participant Index as "index.html"
participant MainApp as "MainApp"
participant ConfigMgr as "ConfigManager"
participant ThemeMgr as "ThemeManager"
participant Backend as "后端服务"
Browser->>Index : 用户访问
Index->>Index : 动态加载组件
Index->>MainApp : 初始化应用
MainApp->>MainApp : 初始化各管理器
MainApp->>ConfigMgr : configManager.init()
MainApp->>ThemeMgr : themeManager.init()
MainApp->>MainApp : 加载数据并设置定时器
loop 每2秒
MainApp->>Backend : exec('检查模块状态')
Backend-->>MainApp : 返回状态
MainApp->>MainApp : 更新UI
end
ConfigMgr->>Backend : exec('读取/写入配置文件')
Backend-->>ConfigMgr : 返回配置数据
ConfigMgr->>ConfigMgr : 更新GPU配置表
```

**图示来源**
- [index.html](file://module\webroot\index.html#L1-L114)
- [main.js](file://module\webroot\js\main.js#L1-L200)
- [configManager.js](file://module\webroot\js\configManager.js#L1-L200)

## 详细组件分析
### 状态监控页分析
状态监控页（`status-page.html`）提供系统核心运行状态的概览。它包含一个应用图标卡片、一个模块状态卡片和一个版权信息卡片。模块状态卡片显示了调速模块的“运行状态”、“当前模式”和“模块版本”三个关键信息。

**组件来源**
- [status-page.html](file://module\webroot\components\status-page.html#L1-L103)

#### 状态监控数据流
该页面的数据由`MainApp`中的定时器（`setInterval`）每2秒更新一次。`MainApp`调用`loadCurrentMode`和`checkModuleStatus`方法，这些方法内部通过`exec`函数执行Shell命令与后端服务通信，获取最新的模式和运行状态，并更新对应的DOM元素（`currentMode`和`runningStatus`）。

```mermaid
flowchart TD
Start([页面加载完成]) --> Init["MainApp.init()"]
Init --> Timer["设置2秒定时器"]
Timer --> CheckStatus["MainApp.loadCurrentMode()<br/>MainApp.checkModuleStatus()"]
CheckStatus --> Exec["exec('获取当前模式')<br/>exec('检查模块状态')"]
Exec --> Backend["后端服务"]
Backend --> Return["返回状态数据"]
Return --> UpdateUI["更新 currentMode 和 runningStatus DOM"]
UpdateUI --> Wait["等待2秒"]
Wait --> CheckStatus
```

**图示来源**
- [main.js](file://module\webroot\js\main.js#L100-L150)

### 配置管理页分析
配置管理页（`config-page.html`）是功能最复杂的页面，允许用户编辑GPU频率-电压表和自定义调速策略。

**组件来源**
- [config-page.html](file://module\webroot\components\config-page.html#L1-L438)
- [configManager.js](file://module\webroot\js\configManager.js#L1-L200)

#### 配置管理交互流程
用户可以通过点击“添加配置”按钮打开一个模态框来新增一条频率-电压配置。在模态框中输入频率（MHz）、选择电压（uV）和内存档位后，点击“保存”按钮，该配置会被添加到内存中的`gpuConfigs`数组，并实时更新页面上的表格。用户必须点击“保存配置”按钮，`ConfigManager`才会将整个配置数组序列化并写入到后端的`/data/adb/gpu_governor/config/gpu_freq_table.toml`文件中。

```mermaid
flowchart TD
A["用户点击 '添加配置'"] --> B["ConfigManager.openEditModal()"]
B --> C["用户填写频率、电压、内存档位"]
C --> D["用户点击 '保存'"]
D --> E["ConfigManager.saveConfigItem()"]
E --> F["更新内存中的 gpuConfigs 数组"]
F --> G["重新渲染 GPU配置表"]
G --> H["显示提示: '配置已更新，请点击保存配置按钮'"]
H --> I["用户点击 '保存配置'"]
I --> J["ConfigManager.saveConfigToFile()"]
J --> K["exec('写入配置文件')"]
K --> L["后端服务保存配置"]
L --> M["显示提示: '配置已成功保存'"]
```

**图示来源**
- [configManager.js](file://module\webroot\js\configManager.js#L200-L400)

### 日志查看页分析
日志查看页（`log-page.html`）提供了一个查看系统运行日志的界面。页面顶部有标签页用于切换不同的日志文件（主日志`gpu_gov.log`和初始化日志`initsvc.log`），以及一个“刷新”按钮。

**组件来源**
- [log-page.html](file://module\webroot\components\log-page.html#L1-L50)
- [logManager.js](file://module\webroot\js\logManager.js#L1-L20)

#### 日志加载流程
当用户点击某个日志标签或“刷新”按钮时，`LogManager`会根据当前激活的标签页，构造一个`cat`命令来读取指定的日志文件。该命令通过`exec`函数发送给后端服务执行。后端返回日志内容后，`LogManager`会将其显示在`<pre>`标签内，并自动滚动到底部。

```mermaid
sequenceDiagram
participant User as "用户"
participant LogManager as "LogManager"
participant Backend as "后端服务"
User->>LogManager : 点击"主日志"标签
LogManager->>LogManager : 设置 active 状态
LogManager->>LogManager : 显示"加载中..."
LogManager->>Backend : exec('cat /data/.../gpu_gov.log')
Backend-->>LogManager : 返回日志文本
LogManager->>LogManager : 取最后100行
LogManager->>LogManager : 更新 logContent DOM
LogManager->>LogManager : 滚动到底部
```

**图示来源**
- [logManager.js](file://module\webroot\js\logManager.js#L50-L100)

### 设置页分析
设置页（`settings-page.html`）允许用户进行全局设置，包括主题模式、语言和日志等级。

**组件来源**
- [settings-page.html](file://module\webroot\components\settings-page.html#L1-L120)
- [settingsManager.js](file://module\webroot\js\settingsManager.js#L1-L20)
- [themeManager.js](file://module\webroot\js\themeManager.js#L1-L20)

#### 主题与语言设置流程
- **主题设置**：由`ThemeManager`管理。用户点击主题切换按钮时，`toggleTheme`方法被调用，它会修改`<html>`元素的`data-theme`属性（值为`light`或`dark`），并将其保存到`localStorage`。如果用户启用了“跟随系统”，`ThemeManager`会监听系统主题变化事件并自动同步。
- **语言设置**：由`SettingsManager`处理。用户选择语言后，选择会保存到`localStorage`。`SettingsManager`会触发一个自定义的`languageChange`事件，`MainApp`监听到该事件后，会通知所有管理器更新其界面文本。

```mermaid
flowchart TD
subgraph "主题切换"
A["用户点击主题按钮"] --> B["ThemeManager.toggleTheme()"]
B --> C["切换 data-theme 属性"]
C --> D["保存到 localStorage"]
D --> E["更新UI"]
end
subgraph "语言切换"
F["用户选择语言"] --> G["SettingsManager 保存设置"]
G --> H["触发 languageChange 事件"]
H --> I["MainApp 监听到事件"]
I --> J["通知所有Manager"]
J --> K["调用 applyTranslations()"]
K --> L["更新所有界面文本"]
end
```

**图示来源**
- [themeManager.js](file://module\webroot\js\themeManager.js#L100-L150)
- [settingsManager.js](file://module\webroot\js\settingsManager.js#L100-L150)
- [main.js](file://module\webroot\js\main.js#L200-L250)

## 依赖分析
WebUI的各个组件之间存在清晰的依赖关系。`MainApp`是顶层依赖，它直接依赖于所有`Manager`类。`Manager`类之间通过事件进行松耦合通信（如`languageChange`事件），而不是直接相互调用，这提高了代码的可维护性。所有与后端的通信都通过`utils.js`中的`exec`函数进行，该函数封装了与后端服务的交互逻辑。

```mermaid
classDiagram
class MainApp {
+init()
+setupNavigationEvents()
+loadData()
}
class ConfigManager {
+init()
+loadGpuConfig()
+saveConfigToFile()
}
class ThemeManager {
+init()
+toggleTheme()
}
class LogManager {
+init()
+loadLog()
}
class SettingsManager {
+init()
+saveLogLevel()
}
class Utils {
+exec(command)
+toast(message)
}
MainApp --> ConfigManager : "使用"
MainApp --> ThemeManager : "使用"
MainApp --> LogManager : "使用"
MainApp --> SettingsManager : "使用"
MainApp --> Utils : "使用 toast"
ConfigManager --> Utils : "使用 exec, toast"
ThemeManager --> Utils : "使用 toast"
LogManager --> Utils : "使用 exec"
SettingsManager --> Utils : "使用 exec, toast"
```

**图示来源**
- [main.js](file://module\webroot\js\main.js#L1-L50)
- [configManager.js](file://module\webroot\js\configManager.js#L1-L50)
- [themeManager.js](file://module\webroot\js\themeManager.js#L1-L50)
- [utils.js](file://module\webroot\js\utils.js#L1-L20)

## 性能考虑
WebUI的性能表现良好。通过动态加载组件，减少了初始页面的加载时间。状态监控使用2秒的定时器轮询，这个间隔在保证实时性和减少系统开销之间取得了平衡。日志查看功能默认只显示最后100行，避免了加载过大的日志文件导致浏览器卡顿。前端代码结构清晰，模块化程度高，有利于长期维护和性能优化。

## 故障排除指南
- **页面无法加载**：检查浏览器是否支持现代JavaScript特性，确认`index.html`及相关JS/CSS文件路径正确。
- **状态信息不更新**：检查后端服务是否正常运行，确认`exec`函数能够成功执行Shell命令。
- **配置无法保存**：检查后端配置文件路径的读写权限，确认`/data/adb/gpu_governor/config/`目录存在且可写。
- **日志为空或显示“未找到日志”**：确认后端服务已生成日志文件，检查`LOG_PATH`常量定义的路径是否正确。
- **语言或主题切换无效**：检查浏览器的`localStorage`是否被禁用。

**组件来源**
- [main.js](file://module\webroot\js\main.js#L150-L200)
- [logManager.js](file://module\webroot\js\logManager.js#L80-L100)
- [constants.js](file://module\webroot\js\constants.js#L1-L22)

## 结论
“天玑GPU调速器”的WebUI管理界面是一个功能完善、设计良好的前端应用。它通过清晰的模块划分和高效的通信机制，为用户提供了一个强大而易用的系统管理工具。用户可以轻松地监控GPU状态、修改调速配置、查看运行日志并进行个性化设置。该界面的代码结构合理，具备良好的可扩展性和可维护性，为后续功能的开发奠定了坚实的基础。