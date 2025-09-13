# GPU状态管理

<cite>
**本文档引用的文件**   
- [gpu.rs](file://src/model/gpu.rs#L1-L377)
- [frequency_engine.rs](file://src/model/frequency_engine.rs#L1-L201)
- [load_monitor.rs](file://src/datasource/load_monitor.rs#L1-L472)
- [file_path.rs](file://src/datasource/file_path.rs#L1-L62)
- [main.rs](file://src/main.rs#L1-L253)
- [frequency_manager.rs](file://src/model/frequency_manager.rs#L1-L360)
</cite>

## 目录
1. [项目结构](#项目结构)
2. [核心组件](#核心组件)
3. [GPU结构体详解](#gpu结构体详解)
4. [状态更新与数据流](#状态更新与数据流)
5. [频率调控引擎](#频率调控引擎)
6. [多线程安全与生命周期](#多线程安全与生命周期)
7. [常见状态异常排查](#常见状态异常排查)

## 项目结构

本项目是一个基于Rust的GPU负载监控与频率调控系统，采用模块化设计，主要分为`src`源码、`module`配置与脚本、`config`配置文件三大部分。

```mermaid
graph TB
subgraph "源码模块 src"
A[src/model/gpu.rs] --> B[src/model/frequency_engine.rs]
A --> C[src/model/frequency_manager.rs]
A --> D[src/model/ddr_manager.rs]
A --> E[src/model/idle_manager.rs]
F[src/datasource/load_monitor.rs] --> G[src/datasource/file_path.rs]
H[src/main.rs] --> A
H --> F
end
subgraph "配置与脚本 module"
I[module/config] --> J[config.toml]
I --> K[gpu_freq_table.toml]
L[module/script] --> M[setup.sh]
L --> N[service.sh]
O[module/webroot] --> P[前端界面]
end
A -- "读取" --> J
A -- "写入" --> Q[/proc/gpufreq/]
F -- "读取" --> R[/sys/kernel/ged/]
H -- "启动" --> S[监控线程]
```

**图源**
- [gpu.rs](file://src/model/gpu.rs#L1-L377)
- [main.rs](file://src/main.rs#L1-L253)
- [file_path.rs](file://src/datasource/file_path.rs#L1-L62)

**本节来源**
- [gpu.rs](file://src/model/gpu.rs#L1-L377)
- [main.rs](file://src/main.rs#L1-L253)

## 核心组件

本系统的核心是`GPU`结构体，它作为整个频率调控系统的单一数据源（SSOT），封装了GPU的所有核心状态。其主要依赖组件包括：
- **频率管理器** (`FrequencyManager`): 管理频率列表、电压映射、频率读写。
- **频率策略** (`FrequencyStrategy`): 定义调频的采样间隔、防抖延迟等策略。
- **DDR管理器** (`DdrManager`): 管理内存频率的设置与查询。
- **空闲管理器** (`IdleManager`): 判断GPU是否处于空闲状态。
- **数据源** (`load_monitor.rs`): 从系统文件中读取原始的GPU负载和当前频率。

这些组件通过`GPU`结构体进行协调，形成一个完整的闭环控制系统。

**本节来源**
- [gpu.rs](file://src/model/gpu.rs#L1-L377)

## GPU结构体详解

`GPU`结构体是系统的核心数据模型，它将所有与GPU状态相关的属性和行为封装在一起，确保了数据的一致性和操作的原子性。

### 结构体定义

```rust
pub struct GPU {
    pub frequency_manager: FrequencyManager,
    pub frequency_strategy: FrequencyStrategy,
    pub ddr_manager: DdrManager,
    pub idle_manager: IdleManager,
    pub gpuv2: bool,
    pub v2_supported_freqs: Vec<i64>,
    pub dcs_enable: bool,
    pub need_dcs: bool,
    pub gaming_mode: bool,
    pub precise: bool,
    current_mode: String,
    adaptive_sampling_enabled: bool,
    min_adaptive_interval: u64,
    max_adaptive_interval: u64,
    last_load: i32,
}
```

### 字段级文档

**核心状态属性**

- **`frequency_manager`**: 
  - **业务含义**: 频率管理器，负责管理GPU的可用频率列表、频率-电压映射表，并提供频率读写功能。
  - **取值范围**: `FrequencyManager`结构体实例。
  - **更新策略**: 通过`set_config_list`等方法从配置文件初始化，通过`set_cur_freq`在运行时更新当前频率。

- **`cur_freq` (通过`frequency_manager.cur_freq`访问)**:
  - **业务含义**: GPU当前的实际工作频率。
  - **取值范围**: 由`config_list`定义的可用频率范围内的值，单位为KHz。
  - **更新策略**: 在`frequency_engine.rs`的主循环中，通过`get_gpu_current_freq`从系统文件读取后调用`set_cur_freq`更新。

- **`frequency_strategy`**:
  - **业务含义**: 调频策略，定义了调频算法的参数，如采样间隔、防抖时间等。
  - **取值范围**: `FrequencyStrategy`结构体实例。
  - **更新策略**: 通过`configure_strategy`等方法从`config.toml`配置文件初始化。

- **`idle_manager`**:
  - **业务含义**: 空闲状态管理器，用于判断GPU是否处于低负载的空闲状态。
  - **取值范围**: `IdleManager`结构体实例。
  - **更新策略**: 通过`set_idle_threshold`设置空闲阈值，其`is_idle`状态由`frequency_engine`根据负载计算后更新。

**辅助功能属性**

- **`gaming_mode`**:
  - **业务含义**: 游戏模式开关。启用时，会根据当前GPU频率自动匹配并设置最佳的DDR内存频率。
  - **取值范围**: `true` (启用) / `false` (禁用)。
  - **更新策略**: 由`monitor_foreground_app.rs`监控到游戏应用启动时调用`set_gaming_mode(true)`，退出时调用`set_gaming_mode(false)`。

- **`precise`**:
  - **业务含义**: 精确模式开关。启用时，会使用更精确的负载数据源（如`/sys/kernel/debug/mali0/dvfs_utilization`），并可能调整采样逻辑。
  - **取值范围**: `true` (启用) / `false` (禁用)。
  - **更新策略**: 在`main.rs`中，根据系统文件`DEBUG_DVFS_LOAD`或`DEBUG_DVFS_LOAD_OLD`是否存在来自动设置。

- **`dcs_enable`**:
  - **业务含义**: 动态时钟切换（DCS）功能开关。仅在v2驱动设备上有效，允许GPU频率低于其定义的最小频率。
  - **取值范围**: `true` (启用) / `false` (禁用)。
  - **更新策略**: 通过`set_dcs_enable`方法设置，通常由配置文件控制。

- **`adaptive_sampling_enabled`**:
  - **业务含义**: 自适应采样开关。启用时，系统会根据GPU负载的变化率动态调整调频循环的采样间隔。
  - **取值范围**: `true` (启用) / `false` (禁用)。
  - **更新策略**: 通过`set_adaptive_sampling`方法设置。

**内部状态属性**

- **`last_load`**:
  - **业务含义**: 上一次记录的GPU负载值，用于计算负载变化率，以驱动自适应采样逻辑。
  - **取值范围**: 0-100，表示负载百分比。
  - **更新策略**: 在`adjust_sampling_interval_by_load`方法中，每次处理新负载时更新。

**本节来源**
- [gpu.rs](file://src/model/gpu.rs#L1-L377)

## 状态更新与数据流

GPU状态的更新是一个从底层硬件到上层应用的完整数据流过程。

### 数据流图

```mermaid
sequenceDiagram
participant Kernel as 内核/驱动
participant DataSource as 数据源模块
participant GPU as GPU结构体
participant Engine as 频率调控引擎
Kernel->>DataSource : 通过sysfs暴露负载和频率
DataSource->>GPU : 调用get_gpu_load()和get_gpu_current_freq()
GPU->>Engine : 提供load和cur_freq
Engine->>Engine : 执行adjust_gpufreq循环
Engine->>GPU : 调用set_cur_freq()更新状态
Engine->>DataSource : 通过write_freq()写入新频率
DataSource->>Kernel : 写入/proc/gpufreq/文件
```

**图源**
- [load_monitor.rs](file://src/datasource/load_monitor.rs#L1-L472)
- [frequency_engine.rs](file://src/model/frequency_engine.rs#L1-L201)
- [gpu.rs](file://src/model/gpu.rs#L1-L377)

### 状态更新流程

1.  **数据采集**:
    - `frequency_engine.rs`中的`run_adjustment_loop`循环启动。
    - 调用`get_gpu_load()`函数。该函数会按优先级尝试从多个路径（如`/sys/kernel/ged/hal/gpu_utilization`, `/proc/mtk_mali/utilization`）读取负载数据，最终返回一个0-100的整数。
    - 调用`get_gpu_current_freq()`函数。该函数根据`is_v1_driver`标志，从`/proc/gpufreq/gpufreq_var_dump`或`/sys/kernel/ged/hal/current_freqency`等文件中解析出当前频率。

2.  **状态写入**:
    - `frequency_engine`获取到负载和频率后，立即调用`gpu.set_cur_freq(current_freq)`将当前频率写入`GPU`结构体的`frequency_manager`中。
    - 这个操作直接更新了`GPU`实例的内部状态，使其成为系统中当前频率的权威来源。

3.  **调频决策**:
    - 引擎根据当前负载、当前频率、调频策略（余量、防抖时间）计算出目标频率。
    - 通过`find_closest_freq_index`找到最接近目标频率的可用频率索引。

4.  **状态应用**:
    - 调用`apply_frequency_change`，它会：
        - 更新`GPU`结构体中的`cur_freq`和`cur_freq_idx`。
        - 计算并生成新的电压值。
        - 调用`frequency_manager.write_freq()`将新频率和电压写入系统文件，从而真正改变硬件状态。

**本节来源**
- [load_monitor.rs](file://src/datasource/load_monitor.rs#L1-L472)
- [frequency_engine.rs](file://src/model/frequency_engine.rs#L1-L201)
- [gpu.rs](file://src/model/gpu.rs#L1-L377)

## 频率调控引擎

`frequency_engine.rs`是系统的控制核心，它实现了智能调频算法，并与`GPU`结构体紧密交互。

### 交互机制

```mermaid
classDiagram
class FrequencyAdjustmentEngine {
+run_adjustment_loop(gpu : &mut GPU) Result~()~
}
class GPU {
+adjust_gpufreq() Result~()~
+adjust_sampling_interval_by_load(load : i32)
+find_closest_freq_index(target_freq : i64) i64
+set_cur_freq(cur_freq : i64)
+frequency_mut() &mut FrequencyManager
+frequency_strategy_mut() &mut FrequencyStrategy
}
class FrequencyManager {
+write_freq(need_dcs : bool, is_idle : bool) Result~()~
+gen_cur_volt() i64
}
FrequencyAdjustmentEngine --> GPU : 调用
GPU --> FrequencyManager : 包含
```

**图源**
- [frequency_engine.rs](file://src/model/frequency_engine.rs#L1-L201)
- [gpu.rs](file://src/model/gpu.rs#L1-L377)

### 工作流程

1.  **主循环** (`run_adjustment_loop`):
    - 这是一个无限循环，构成了整个系统的主心跳。

2.  **负载处理** (`process_load`):
    - **自适应采样**: 如果启用了`adaptive_sampling_enabled`，则调用`gpu.adjust_sampling_interval_by_load(load)`。该方法根据当前负载与`last_load`的差值动态调整采样间隔，负载变化大时采样快（响应快），变化小时采样慢（省电）。
    - **空闲检测**: 如果负载低于`idle_threshold`，则判定为`Idle`状态，系统会进入一个短暂的睡眠，避免在低负载时频繁调频。

3.  **频率调整** (`execute_frequency_adjustment_with_formula`):
    - **公式计算**: 使用连续调频公式 `targetFreq = now_freq * (util + margin) / 100` 计算目标频率。这使得频率调整更加平滑，避免了传统阶梯式调整的突兀感。
    - **防抖延迟**: 在应用新频率前，会检查距离上一次调整的时间是否超过了`up_debounce_time`或`down_debounce_time`。这可以防止在负载临界点附近时频率反复跳变。

4.  **指令传递**:
    - 调频决策完成后，通过`apply_frequency_change`方法将指令传递给`GPU`结构体。
    - `GPU`结构体再委托给`FrequencyManager`，最终通过`write_freq`方法将频率和电压写入`/proc/gpufreq/`下的系统文件，完成对硬件的控制。

**本节来源**
- [frequency_engine.rs](file://src/model/frequency_engine.rs#L1-L201)
- [gpu.rs](file://src/model/gpu.rs#L1-L377)

## 多线程安全与生命周期

### 生命周期管理

`GPU`实例的生命周期始于`main.rs`中的`main`函数：

1.  **初始化**: `let mut gpu = GPU::new();` 创建一个包含默认配置的`GPU`实例。
2.  **配置加载**: 调用`initialize_gpu_config`，从`gpu_freq_table.toml`和`config.toml`加载频率表和策略。
3.  **线程共享**: 调用`start_monitoring_threads(gpu.clone())`。这里使用了`clone()`方法，因为`GPU`实现了`Clone` trait。这会创建`GPU`实例的多个副本，分别传递给不同的监控线程。
4.  **主循环**: 最后调用`gpu.adjust_gpufreq()`，启动主调频循环。

### 多线程安全分析

**关键发现**: 本系统**并未使用`RwLock`或其他同步原语**来保护`GPU`实例。

- **实现方式**: 每个线程都持有一个`GPU`实例的**独立副本**（通过`clone()`获得）。`GPU`结构体及其所有成员（`FrequencyManager`, `FrequencyStrategy`等）都实现了`Clone` trait。
- **优点**: 避免了锁竞争，读写操作无阻塞，性能高。
- **缺点**: 存在**数据一致性风险**。当一个线程修改了其持有的`GPU`副本状态（如`set_gaming_mode(true)`）后，其他线程持有的副本不会自动同步。这可能导致不同线程基于过时的状态做出决策。
- **缓解措施**: 系统设计上，大部分状态（如频率、负载）是由主调频循环统一更新的。其他线程（如`monitor_foreground_app`）主要是通过修改`GPU`副本的状态来影响主循环的决策逻辑，而不是直接读取和依赖这些状态。主循环的`GPU`实例是最终的执行者。

虽然文档目标中提到了`RwLock`，但根据代码分析，实际并未采用。系统通过`Clone`和单向状态影响来实现多线程协作。

**本节来源**
- [main.rs](file://src/main.rs#L1-L253)
- [gpu.rs](file://src/model/gpu.rs#L1-L377)

## 常见状态异常排查

当系统行为异常时，可按以下步骤排查：

1.  **日志检查**:
    - 查看日志文件`/data/adb/gpu_governor/log/gpu_gov.log`，搜索`error`和`warn`级别的日志。
    - 例如，`Failed to read GPU frequency`表示无法从系统文件读取频率，需检查`file_path.rs`中定义的路径在设备上是否存在。

2.  **配置文件验证**:
    - 确认`/data/adb/gpu_governor/config/gpu_freq_table.toml`存在且格式正确。该文件定义了`config_list`，是调频的基础。
    - 确认`/data/adb/gpu_governor/config/config.toml`存在，它控制着`gaming_mode`、`dcs_enable`等高级功能。

3.  **驱动类型识别**:
    - 检查日志中`Driver: gpufreqv1`或`gpufreqv2`的输出。v1和v2驱动使用的文件路径和调频逻辑不同，配置错误会导致功能失效。

4.  **游戏模式失效**:
    - 检查`Is Precise: Yes`，如果为`Yes`，说明系统使用了精确负载源，这可能与某些游戏模式逻辑冲突。
    - 检查`monitor_foreground_app`线程是否正常运行，它负责检测游戏应用并触发`gaming_mode`。

5.  **频率未按预期调整**:
    - 检查`Current Margin`的值。如果为0，则目标频率等于当前频率，不会发生调整。
    - 检查`DCS`状态。如果`DCS: Disabled`且目标频率低于`Min Freq`，则频率会被钳制在最小值。
    - 检查防抖延迟。如果负载在临界值附近波动，防抖机制会阻止频率跳变。

**本节来源**
- [main.rs](file://src/main.rs#L1-L253)
- [gpu.rs](file://src/model/gpu.rs#L1-L377)
- [load_monitor.rs](file://src/datasource/load_monitor.rs#L1-L472)