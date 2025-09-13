# GPU负载监控

<cite>
**本文档引用的文件**
- [load_monitor.rs](file://src\datasource\load_monitor.rs)
- [foreground_app.rs](file://src\datasource\foreground_app.rs)
- [frequency_engine.rs](file://src\model\frequency_engine.rs)
- [main.rs](file://src\main.rs)
- [inotify.rs](file://src\utils\inotify.rs)
- [file_path.rs](file://src\datasource\file_path.rs)
- [gpu.rs](file://src\model\gpu.rs)
- [frequency_strategy.rs](file://src\model\frequency_strategy.rs)
- [idle_manager.rs](file://src\model\idle_manager.rs)
- [constants.rs](file://src\utils\constants.rs)
</cite>

## 目录
1. [项目结构](#项目结构)
2. [核心组件](#核心组件)
3. [架构概述](#架构概述)
4. [详细组件分析](#详细组件分析)
5. [依赖分析](#依赖分析)
6. [性能考虑](#性能考虑)
7. [故障排除指南](#故障排除指南)
8. [结论](#结论)

## 项目结构

项目采用模块化分层架构，主要分为`src`源代码目录和`module`模块目录。`src`目录包含Rust核心实现，分为`datasource`（数据源）、`model`（模型）和`utils`（工具）三个子模块。`module`目录包含配置文件、脚本、Web界面等辅助组件。

```mermaid
graph TB
subgraph "src"
datasource[datasource]
model[model]
utils[utils]
main[main.rs]
end
subgraph "module"
config[config]
script[script]
webroot[webroot]
docs[docs]
end
main --> datasource
main --> model
main --> utils
datasource --> file_path
datasource --> load_monitor
datasource --> foreground_app
model --> frequency_engine
model --> gpu
model --> frequency_strategy
utils --> inotify
subgraph "数据流"
load_monitor --> frequency_engine
foreground_app --> gpu
inotify --> foreground_app
end
style datasource fill:#f9f,stroke:#333
style model fill:#bbf,stroke:#333
style utils fill:#f96,stroke:#333
```

**图源**
- [main.rs](file://src\main.rs)
- [project_structure](file://)

**本节来源**
- [main.rs](file://src\main.rs)
- [project_structure](file://)

## 核心组件

系统核心组件包括GPU负载监控器、前台应用识别器、频率调整引擎和配置管理器。`load_monitor.rs`负责采集GPU使用率、频率等关键性能指标，`foreground_app.rs`实现前台应用识别与游戏场景检测，`frequency_engine.rs`执行智能调频算法，`main.rs`协调各组件启动与运行。

**本节来源**
- [load_monitor.rs](file://src\datasource\load_monitor.rs)
- [foreground_app.rs](file://src\datasource\foreground_app.rs)
- [frequency_engine.rs](file://src\model\frequency_engine.rs)
- [main.rs](file://src\main.rs)

## 架构概述

系统采用事件驱动架构，通过多线程并行处理不同任务。主监控线程循环采集GPU负载数据，前台应用监控线程检测应用切换事件，配置监控线程响应文件变化。各组件通过共享的GPU状态对象进行数据交换，形成闭环控制。

```mermaid
sequenceDiagram
participant 主线程 as 主线程
participant 负载监控 as 负载监控
participant 频率引擎 as 频率引擎
participant 前台应用 as 前台应用
participant inotify as inotify
主线程->>主线程 : 初始化GPU配置
主线程->>负载监控 : utilization_init()
负载监控-->>主线程 : 初始化结果
主线程->>频率引擎 : 启动调整循环
频率引擎->>负载监控 : get_gpu_load()
负载监控-->>频率引擎 : GPU负载值
频率引擎->>频率引擎 : 执行调频逻辑
主线程->>前台应用 : 启动应用监控
前台应用->>inotify : 监控游戏配置文件
inotify-->>前台应用 : 文件变化事件
前台应用->>前台应用 : 重新加载游戏列表
前台应用->>频率引擎 : 应用游戏模式配置
Note over 频率引擎 : 闭环控制循环
```

**图源**
- [main.rs](file://src\main.rs)
- [load_monitor.rs](file://src\datasource\load_monitor.rs)
- [frequency_engine.rs](file://src\model\frequency_engine.rs)
- [foreground_app.rs](file://src\datasource\foreground_app.rs)

## 详细组件分析

### GPU负载监控分析

`load_monitor.rs`模块通过多路径策略采集GPU负载和频率数据，确保在不同设备和驱动环境下都能正常工作。

#### 负载数据采集流程

```mermaid
flowchart TD
Start([开始]) --> 检测路径
检测路径 --> debug_dvfs_load_func["检查debug_dvfs_load或<br/>debug_dvfs_load_old"]
debug_dvfs_load_func --> |存在| 解析精确负载["解析精确负载数据<br/>(diff_busy + diff_protm) * 100 / total"]
debug_dvfs_load_func --> |不存在| gpufreq_load["检查gpufreq_load路径"]
gpufreq_load --> |存在| 解析gpufreq["解析gpu_loading = XX格式"]
gpufreq_load --> |不存在| mtk_load["检查mtk_load路径"]
mtk_load --> |存在| 解析mtk["解析ACTIVE=XX格式"]
mtk_load --> |不存在| mali_load["检查mali_load路径"]
mali_load --> |存在| 解析mali["解析gpu/cljs0/cljs1=XX格式"]
mali_load --> |不存在| kernel_d_ged_load["检查kernel_d_ged_load路径"]
解析精确负载 --> |成功| 返回负载
解析gpufreq --> |成功| 返回负载
解析mtk --> |成功| 返回负载
解析mali --> |成功| 返回负载
kernel_d_ged_load --> |存在| 解析kernel_d["解析idle值，计算load = 100 - idle"]
kernel_d_ged_load --> |不存在| kernel_debug_ged_load["检查kernel_debug_ged_load路径"]
解析kernel_d --> |成功| 返回负载
kernel_debug_ged_load --> |存在| 解析kernel_debug["解析idle值，计算load = 100 - idle"]
kernel_debug_ged_load --> |不存在| kernel_ged_load["检查kernel_ged_load路径"]
解析kernel_debug --> |成功| 返回负载
kernel_ged_load --> |存在| 解析kernel["解析idle值，计算load = 100 - idle"]
kernel_ged_load --> |不存在| module_ged_idle["检查module_ged_idle路径"]
解析kernel --> |成功| 返回负载
module_ged_idle --> |存在| 解析module_idle["解析idle值，计算load = 100 - idle"]
module_ged_idle --> |不存在| module_ged_load["检查module_ged_load路径"]
解析module_idle --> |成功| 返回负载
module_ged_load --> |存在| 解析module_load["解析直接的load值"]
解析module_load --> |成功| 返回负载
返回负载 --> End([返回GPU负载值])
style Start fill:#f9f,stroke:#333
style End fill:#f9f,stroke:#333
```

**图源**
- [load_monitor.rs](file://src\datasource\load_monitor.rs)

#### 频率数据采集实现

```rust
pub fn get_gpu_current_freq(is_v1_driver: bool) -> Result<i64> {
    // 对于v1驱动设备，只使用gpufreq_var_dump方法读取频率
    if is_v1_driver {
        return read_v1_gpu_freq_from_var_dump();
    }

    // 对于v2驱动设备，使用原有的多路径读取策略
    // 首先尝试从GPU_CURRENT_FREQ_PATH读取频率
    if get_status(GPU_CURRENT_FREQ_PATH) {
        let buf = match read_file(GPU_CURRENT_FREQ_PATH, 64) {
            Ok(content) => content,
            Err(e) => {
                debug!("Failed to read GPU_CURRENT_FREQ_PATH: {e}");
                write_status(GPU_CURRENT_FREQ_PATH, false);
                String::new()
            }
        };

        if !buf.is_empty() {
            let parts: Vec<&str> = buf.split_whitespace().collect();
            if parts.len() >= 2 {
                if let Ok(freq) = parts[1].parse::<i64>() {
                    debug!("Current GPU frequency from {GPU_CURRENT_FREQ_PATH}: {freq}");
                    return Ok(freq);
                }
            }
        }
    }
    
    // 如果无法从GPU_CURRENT_FREQ_PATH读取，尝试从GPU_DEBUG_CURRENT_FREQ_PATH读取
    if get_status(GPU_DEBUG_CURRENT_FREQ_PATH) {
        let buf = match read_file(GPU_DEBUG_CURRENT_FREQ_PATH, 64) {
            Ok(content) => content,
            Err(e) => {
                debug!("Failed to read GPU_DEBUG_CURRENT_FREQ_PATH: {e}");
                write_status(GPU_DEBUG_CURRENT_FREQ_PATH, false);
                String::new()
            }
        };

        if !buf.is_empty() {
            let parts: Vec<&str> = buf.split_whitespace().collect();
            if parts.len() >= 2 {
                if let Ok(freq) = parts[1].parse::<i64>() {
                    debug!("Current GPU frequency from {GPU_DEBUG_CURRENT_FREQ_PATH}: {freq}");
                    return Ok(freq);
                }
            }
        }
    }
    
    // 如果无法从前两个路径读取，尝试从GPU_FREQ_LOAD_PATH读取（作为v2驱动的备用方案）
    read_v1_gpu_freq_from_var_dump()
}
```

**本节来源**
- [load_monitor.rs](file://src\datasource\load_monitor.rs)

### 前台应用识别与游戏场景检测分析

`foreground_app.rs`模块通过`dumpsys activity lru`命令获取前台应用包名，并结合游戏配置文件实现游戏场景检测。

#### 前台应用监控流程

```mermaid
flowchart TD
Start([开始]) --> 初始化
初始化 --> 设置线程名称["设置线程名称: {FOREGROUND_APP_THREAD}"]
设置线程名称 --> 初始化缓存["初始化应用缓存"]
初始化缓存 --> 读取游戏列表["读取游戏列表: {GAMES_CONF_PATH}"]
读取游戏列表 --> 设置文件监控["设置inotify文件监控"]
设置文件监控 --> 主循环["进入主循环"]
主循环 --> 检查事件["检查inotify事件"]
检查事件 --> |有事件| 重新加载游戏列表["重新加载游戏列表"]
检查事件 --> |无事件| 检查缓存["检查缓存是否过期"]
检查缓存 --> |过期| 获取前台应用["获取前台应用包名"]
检查缓存 --> |未过期| 等待["等待下一次循环"]
获取前台应用 --> |成功| 比较包名["比较包名是否变化"]
比较包名 --> |变化| 检查是否为游戏["检查是否为游戏应用"]
比较包名 --> |无变化| 等待
检查是否为游戏 --> |是游戏| 应用游戏模式["应用游戏模式配置"]
检查是否为游戏 --> |不是游戏| 恢复全局模式["恢复全局模式配置"]
应用游戏模式 --> 更新缓存["更新应用缓存"]
恢复全局模式 --> 更新缓存
更新缓存 --> 主循环
style Start fill:#f9f,stroke:#333
style End fill:#f9f,stroke:#333
```

**图源**
- [foreground_app.rs](file://src\datasource\foreground_app.rs)

#### inotify事件监听机制

```rust
pub fn check_events(&mut self) -> Result<Vec<inotify::Event<&'static [u8]>>> {
    let mut buffer = [0; 4096];
    let events = self
        .inotify
        .read_events(&mut buffer)
        .with_context(|| "Failed to read inotify events")?;

    // 收集事件到向量中
    let mut events_vec: Vec<inotify::Event<&'static [u8]>> = Vec::new();
    for event in events {
        // 转换事件类型
        let converted_event = inotify::Event {
            wd: event.wd,
            mask: event.mask,
            cookie: event.cookie,
            name: None, // 简化处理，忽略名称
        };
        events_vec.push(converted_event);
    }

    // 如果有事件，处理它们
    if !events_vec.is_empty() {
        self.handle_events(events_vec.iter().cloned())?;
    }

    Ok(events_vec)
}
```

**本节来源**
- [foreground_app.rs](file://src\datasource\foreground_app.rs)
- [inotify.rs](file://src\utils\inotify.rs)

### 监控线程启动流程分析

`main.rs`文件中的`start_monitoring_threads`函数负责启动所有监控线程，确保系统各组件协同工作。

#### 线程启动序列图

```mermaid
sequenceDiagram
participant main as main.rs
participant thread as 线程管理
participant freq_monitor as 频率表监控
participant app_monitor as 前台应用监控
participant log_monitor as 日志等级监控
participant config_monitor as 自定义配置监控
main->>main : initialize_gpu_config()
main->>main : configure_gpu_strategy()
main->>main : display_system_info()
main->>thread : start_monitoring_threads()
thread->>freq_monitor : spawn(monitor_freq_table_config)
thread->>app_monitor : spawn(monitor_foreground_app)
app_monitor->>app_monitor : sleep(60秒)
thread->>log_monitor : spawn(start_unified_log_level_monitor)
thread->>config_monitor : spawn(monitor_custom_config)
Note over thread : 所有线程并行启动
```

**图源**
- [main.rs](file://src\main.rs)

#### 采样频率配置与自适应采样

```rust
pub fn set_adaptive_sampling(
    &mut self,
    enabled: bool,
    min_interval: u64,
    max_interval: u64,
    fixed_interval: u64,
) {
    if enabled {
        // 启用自适应采样，初始设置为最小间隔
        self.frequency_strategy.set_sampling_interval(min_interval);
        self.adaptive_sampling_enabled = true;
        self.min_adaptive_interval = min_interval;
        self.max_adaptive_interval = max_interval;
    } else {
        // 禁用自适应采样，使用固定间隔
        self.frequency_strategy
            .set_sampling_interval(fixed_interval);
        self.adaptive_sampling_enabled = false;
    }
}

pub fn adjust_sampling_interval_by_load(&mut self, current_load: i32) {
    if !self.adaptive_sampling_enabled {
        return;
    }

    let load_diff = (current_load - self.last_load).abs();

    // 根据负载变化调整采样间隔
    let new_interval = if load_diff > 30 {
        // 负载变化大，使用最小间隔快速响应
        self.min_adaptive_interval
    } else if load_diff < 5 {
        // 负载变化小，使用最大间隔降低CPU占用
        self.max_adaptive_interval
    } else {
        // 线性插值计算间隔
        let ratio = load_diff as f64 / 30.0;
        let range = self.max_adaptive_interval - self.min_adaptive_interval;
        self.max_adaptive_interval - (ratio * range as f64) as u64
    };

    // 确保在有效范围内
    let new_interval =
        new_interval.clamp(self.min_adaptive_interval, self.max_adaptive_interval);

    self.frequency_strategy.set_sampling_interval(new_interval);
    self.last_load = current_load;
}
```

**本节来源**
- [main.rs](file://src\main.rs)
- [gpu.rs](file://src\model\gpu.rs)
- [frequency_strategy.rs](file://src\model\frequency_strategy.rs)

### 频率决策与闭环控制分析

`frequency_engine.rs`模块实现频率决策算法，将监控数据作为输入源，形成闭环控制。

#### 频率调整引擎工作流程

```mermaid
flowchart TD
Start([开始]) --> 获取时间["获取当前时间戳"]
获取时间 --> 更新频率["更新当前GPU频率"]
更新频率 --> 读取负载["读取当前GPU负载"]
读取负载 --> 调整采样["根据负载调整采样间隔"]
调整采样 --> 检查空闲["检查是否空闲状态"]
检查空闲 --> |是空闲| 处理空闲["处理空闲状态"]
检查空闲 --> |非空闲| 计算目标["计算目标频率"]
处理空闲 --> 等待["等待"]
计算目标 --> 检查延迟["检查防抖延迟"]
检查延迟 --> |未满足| 等待
检查延迟 --> |已满足| 应用变化["应用频率变化"]
应用变化 --> 等待["等待采样间隔"]
等待 --> 获取时间
style Start fill:#f9f,stroke:#333
style End fill:#f9f,stroke:#333
```

**图源**
- [frequency_engine.rs](file://src\model\frequency_engine.rs)

#### 连续调频公式实现

```rust
/// 执行频率调整逻辑（使用连续调频公式）
fn execute_frequency_adjustment_with_formula(
    gpu: &mut GPU,
    load: i32,
    current_time: u64,
) -> Result<()> {
    debug!("Executing frequency adjustment for load: {load}%");

    let current_freq = gpu.get_cur_freq();
    let margin = gpu.frequency_strategy.margin;

    // 使用新的连续调频公式：targetFreq = now_freq * (util + margin) / 100
    // 其中util是负载百分比，margin是调整余量
    let load_factor = (load as f64 + margin as f64) / 100.0;
    let raw_target_freq = (current_freq as f64 * load_factor) as i64;

    // 确保目标频率在有效范围内
    let min_freq = gpu.get_min_freq();
    let max_freq = gpu.get_max_freq();
    let target_freq = raw_target_freq.clamp(min_freq, max_freq);

    debug!(
        "Current freq: {current_freq}KHz, load: {load}%, margin: {margin}%, calculated target: {target_freq}KHz"
    );

    // 如果频率没有变化，直接返回
    if target_freq == current_freq {
        debug!("No frequency change needed");
        return Ok(());
    }

    // 确定频率变化方向用于防抖延迟
    let is_increasing = target_freq > current_freq;

    // 检查防抖延迟
    let last_adjust_time = gpu.frequency_strategy.last_adjustment_time;
    let delay = if is_increasing {
        gpu.frequency_strategy.up_debounce_time
    } else {
        gpu.frequency_strategy.down_debounce_time
    };

    if current_time - last_adjust_time < delay {
        debug!(
            "Rate delay not met: {}ms < {}ms, skipping frequency change",
            current_time - last_adjust_time,
            delay
        );
        return Ok(());
    }

    // 找到最接近目标频率的索引
    let target_idx = gpu.find_closest_freq_index(target_freq);
    Self::apply_frequency_change(gpu, target_freq, target_idx, current_time)?;

    Ok(())
}
```

**本节来源**
- [frequency_engine.rs](file://src\model\frequency_engine.rs)
- [gpu.rs](file://src\model\gpu.rs)

## 依赖分析

系统各组件之间存在明确的依赖关系，通过模块化设计降低耦合度。

```mermaid
graph TD
main[main.rs] --> load_monitor[load_monitor.rs]
main --> foreground_app[foreground_app.rs]
main --> frequency_engine[frequency_engine.rs]
main --> gpu[gpu.rs]
main --> inotify[inotify.rs]
load_monitor --> file_path[file_path.rs]
load_monitor --> file_operate[file_operate.rs]
load_monitor --> file_status[file_status.rs]
foreground_app --> file_path
foreground_app --> inotify
foreground_app --> file_operate
foreground_app --> file_status
frequency_engine --> load_monitor
frequency_engine --> gpu
gpu --> frequency_manager[frequency_manager.rs]
gpu --> frequency_strategy[frequency_strategy.rs]
gpu --> ddr_manager[ddr_manager.rs]
gpu --> idle_manager[idle_manager.rs]
style main fill:#f96,stroke:#333
style load_monitor fill:#f96,stroke:#333
style foreground_app fill:#f96,stroke:#333
style frequency_engine fill:#f96,stroke:#333
```

**图源**
- [main.rs](file://src\main.rs)
- [project_structure](file://)

## 性能考虑

系统在设计时充分考虑了性能影响，通过多种优化策略降低资源消耗。

1. **自适应采样**：根据GPU负载动态调整采样间隔，负载变化大时使用最小间隔（8ms）快速响应，负载稳定时使用最大间隔（20ms）降低CPU占用。
2. **缓存机制**：前台应用信息缓存有效期为1秒，避免频繁调用系统命令。
3. **精确模式**：当检测到精确负载源时启用精确模式，提供更准确的性能数据。
4. **错误限流**：对错误日志添加12小时限流器，避免日志爆炸。

## 故障排除指南

### 常见问题及解决方案

1. **无法监控GPU负载**
   - 检查`/sys/module/ged`、`/sys/kernel/ged`等路径是否存在
   - 确认内核模块`ged`已加载
   - 检查是否有权限读取相关文件

2. **无法读取GPU频率**
   - 确认`/proc/gpufreq/gpufreq_var_dump`文件存在
   - 检查是否为v1或v2驱动，路径可能不同
   - 验证文件权限

3. **前台应用识别失败**
   - 确认`dumpsys`命令可用
   - 检查`activity`服务是否正常运行
   - 验证正则表达式匹配规则

4. **游戏模式未生效**
   - 检查`games.toml`配置文件格式是否正确
   - 确认游戏包名与配置文件一致
   - 验证模式配置文件路径

**本节来源**
- [load_monitor.rs](file://src\datasource\load_monitor.rs)
- [foreground_app.rs](file://src\datasource\foreground_app.rs)

## 结论

GPU负载监控系统通过多路径数据采集、自适应采样、闭环控制等机制，实现了高性能的GPU调频管理。系统架构清晰，组件职责明确，通过inotify事件监听实现配置热更新，通过精确的调频算法优化性能与功耗平衡。开发者可根据具体需求调整采样频率、调频策略等参数，实现最佳的性能表现。