# Code Wiki: Acoustics项目文档

## 1. 项目概述

### 1.1 项目简介
本项目是关于**声学信号处理和水声通信**的MATLAB代码仓库。主要包含波形生成、信号分析和辅助工具等模块。

### 1.2 项目信息
- 项目名称：Acoustics
- 主题：声学信号处理与水声通信
- 编程语言：MATLAB
- 参考来源：MIT课程作业

---

## 2. 项目架构

### 2.1 目录结构
```
/workspace/
├── Uacomm/              # 水声通信模块
│   └── Readme.txt       # 模块说明
├── Waveform/            # 波形信号处理模块
│   ├── lfm_amb.m        # LFM信号模糊函数
│   ├── lfm_inst.m       # LFM信号瞬时频率
│   ├── hfm_amb.m        # HFM信号模糊函数
│   └── hfm_inst.m       # HFM信号瞬时频率
├── etc/                 # 辅助工具模块
│   ├── runbash.m        # Bash脚本运行器
│   └── runbashc.m       # Bash命令运行器
├── README.md            # 项目说明
├── .gitattributes       # Git属性配置
└── .gitignore           # Git忽略文件
```

---

## 3. 主要模块职责

### 3.1 Waveform 模块
该模块负责生成和分析不同类型的信号波形，主要包括线性调频（LFM）和双曲线调频（HFM）信号。

| 文件 | 功能描述 |
|------|----------|
| [lfm_amb.m](file:///workspace/Waveform/lfm_amb.m) | 绘制LFM信号的模糊函数 |
| [lfm_inst.m](file:///workspace/Waveform/lfm_inst.m) | 绘制LFM信号的瞬时频率 |
| [hfm_amb.m](file:///workspace/Waveform/hfm_amb.m) | 绘制HFM信号的模糊函数 |
| [hfm_inst.m](file:///workspace/Waveform/hfm_inst.m) | 绘制HFM信号的瞬时频率 |

### 3.2 Uacomm 模块
水声通信模块，目前包含简单的说明文档。

### 3.3 etc 模块
辅助工具模块，提供与系统交互的功能。

| 文件 | 功能描述 |
|------|----------|
| [runbash.m](file:///workspace/etc/runbash.m) | 运行Bash脚本 |
| [runbashc.m](file:///workspace/etc/runbashc.m) | 运行Bash命令 |

---

## 4. 关键类与函数说明

### 4.1 Waveform 模块函数

#### 4.1.1 lfm_amb.m
**功能**：绘制加窗LFM（线性调频）信号的模糊函数

**关键参数**：
- `fmax = 300 Hz`：最大频率
- `fmin = 200 Hz`：最小频率
- `T = 1 sec`：信号时长
- `Tw = 0.25*T`：窗函数过渡时间

**核心实现**：
```matlab
% 生成LFM信号的复包络
s_t = w_t .* exp(1i*pi*k*t.^2);
% 计算模糊函数
Theta(:, deltaT+1) = abs(T).';
```

#### 4.1.2 lfm_inst.m
**功能**：绘制LFM信号的瞬时频率曲线

**关键参数**：
- 使用符号计算 `syms t`
- 通过相位微分计算瞬时频率

**核心实现**：
```matlab
% 相位
Phi_t = pi*k*t.^2;
% 瞬时频率
finst(t) = 1/(2*pi)*diff(Phi_t, t)
```

#### 4.1.3 hfm_amb.m
**功能**：绘制加窗HFM（双曲线调频）信号的模糊函数

**关键参数**：
- 与LFM相同的频率范围和时长
- 不同的调制参数 `k = (fmax - fmin)/fmax/T`

**核心实现**：
```matlab
% HFM信号的复包络
s_t = w_t .* exp(1i*a*log(1-k*t));
```

#### 4.1.4 hfm_inst.m
**功能**：绘制HFM信号的瞬时频率曲线

**核心实现**：
```matlab
% HFM信号相位
Phi_t = a*log(1-k*t);
% 瞬时频率
finst(t) = 1/(2*pi)*diff(Phi_t, t)
```

### 4.2 etc 模块函数

#### 4.2.1 runbash.m
**函数签名**：`function runbash(script)`

**功能**：运行指定的Bash脚本

**参数**：
- `script`：脚本名称字符串

**注意**：
- 兼容Cygwin和MinGW环境
- 不兼容WSL（Windows Subsystem for Linux）

#### 4.2.2 runbashc.m
**函数签名**：`function runbashc(cmd)`

**功能**：执行指定的Bash命令

**参数**：
- `cmd`：命令字符串

---

## 5. 信号类型说明

### 5.1 LFM（线性调频信号）
- 频率随时间线性变化
- 相位是时间的二次函数
- 瞬时频率为常数变化率

### 5.2 HFM（双曲线调频信号）
- 频率随时间按双曲线规律变化
- 相位是对数函数形式
- 在水声通信中有特殊应用

---

## 6. 依赖关系

### 6.1 软件依赖
- MATLAB环境
- Symbolic Math Toolbox（符号计算）

### 6.2 内部依赖
- 无内部模块间的依赖关系
- 各脚本可独立运行

---

## 7. 项目运行方式

### 7.1 环境要求
- 安装MATLAB
- 如需使用符号计算功能，需安装Symbolic Math Toolbox

### 7.2 运行步骤
1. 打开MATLAB
2. 导航到项目根目录
3. 运行任意Waveform模块的脚本：
   ```matlab
   % 示例：运行LFM瞬时频率分析
   lfm_inst
   
   % 示例：运行HFM模糊函数分析
   hfm_amb
   ```

### 7.3 注意事项
- `runbash.m` 和 `runbashc.m` 中的路径是硬编码的Windows路径（`D:\cygwin64\bin\bash.exe`），在其他系统上需要修改
- 所有波形脚本会生成图形窗口显示结果

---

## 8. 开发者信息

- 创建时间：2015年4月
- 作者：FW
- 参考：MIT课程作业2，问题5

---

## 9. 未来扩展方向

1. 完善Uacomm模块的内容
2. 添加更多信号类型
3. 增加信号处理算法
4. 优化辅助工具的跨平台兼容性
5. 添加单元测试
