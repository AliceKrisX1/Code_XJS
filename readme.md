# AECCF-PLL 自适应增强型复系数滤波器锁相环

## 项目概述

本项目实现了自适应增强型复系数滤波器锁相环（AECCF-PLL），用于在变频和不平衡电网条件下准确估计电网电压的频率和相位。该算法特别适用于航空电网等频率变化范围大的应用场景。

主要特点：
- 自适应参数调整，适应频率变化范围 360-800 Hz
- 对电压不平衡和谐波畸变具有良好的鲁棒性
- 快速动态响应和高稳态精度
- 支持正负序分量分离

## 项目文件结构

```
AECCF-PLL/
├── src/
│   ├── aeccf_pll.c           # AECCF-PLL核心算法C语言实现
│   ├── aeccf_pll.h           # 头文件，定义结构体和函数接口
│   └── aeccf_pll_mex.c       # MATLAB MEX接口封装
├── matlab/
│   ├── compile_mex.m         # MEX编译脚本
│   ├── test_aeccf_pll.m      # 主测试脚本
│   ├── plot_results.m        # 结果绘图函数
│   └── generate_grid_signal.m # 电网信号生成函数
└── README.md                  # 项目说明文档
```

## 运行教程

### 环境要求
- MATLAB R2018a 或更高版本
- MATLAB支持的C编译器（如MinGW-w64、Microsoft Visual Studio等）

### 编译步骤

1. 启动MATLAB，进入项目的matlab目录：
```matlab
cd('path/to/AECCF-PLL/matlab')
```

2. 运行编译脚本：
```matlab
compile_mex
```

3. 如果编译成功，将在当前目录生成 `aeccf_pll_mex.mexw64`（Windows）或相应平台的MEX文件

### 运行测试

1. 执行主测试脚本：
```matlab
test_aeccf_pll
```

2. 脚本将自动运行以下测试场景：
   - 正常电网条件（450 Hz）
   - 电压幅值跌落测试（0.8 p.u. 和 0.5 p.u.）
   - 谐波畸变测试（5、7、11、13次谐波）
   - 频率跳变测试（450 Hz 到 750 Hz）

3. 测试结果将以图形方式显示：
   - 三相电压波形
   - 频率估计结果
   - 相位估计误差
   - 幅值估计结果

### 参数调整

如需调整AECCF-PLL参数，可修改 `test_aeccf_pll.m` 中的初始化参数：
```matlab
params.k1 = 0.707;    % 自适应系数1
params.k2 = 0.707;    % 自适应系数2  
params.k3 = 0.1215;   % 自适应系数3
params.fs = 10000;    % 采样频率 (Hz)
```

### 输出说明

程序运行后将生成多个图形窗口，分别显示：
- Figure 1: 三相电网电压波形
- Figure 2: 频率估计结果及误差
- Figure 3: 相位估计结果及误差
- Figure 4: 正负序分量幅值

所有数据也将保存在MATLAB工作空间中，可用于进一步分析。
