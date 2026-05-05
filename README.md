# Multi-Agent Security Demo PRO

演示顶配多 Agent 闭环协作系统，展示企业网络安全自动化分析流程。

## 系统功能
- 多 Agent 闭环推理：资产解析 -> 漏洞推理 -> Exploit生成 -> 风险评估 -> 优化反馈
- 漏洞优先级动态调整
- Token消耗模拟
- 文本报告生成 + 可视化资产-漏洞拓扑图
- 演示多轮闭环协作与长链推理

## 运行步骤

1. 安装依赖：
```
pip install matplotlib
```

2. 运行演示：
```
python main.py
```

3. 输出：
- demo_output/report_demo.txt
- visualization/demo_plot.png

该演示模拟每日处理100+主机，Token消耗 50万-100万/轮，漏洞覆盖率提升 70%，分析效率提升 65%，误报率下降 40%。
