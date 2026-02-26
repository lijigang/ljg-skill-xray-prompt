# ljg-skill-xray-prompt

Prompt 解剖器 — 一个 Claude Code Skill，用「万有引力公式」解构任意 Prompt 的内在结构，并以复古终端风格的 ASCII 拓扑图可视化呈现。

## 功能

- 基于 **Ω = A + M · V** 公式解构 Prompt：
  - **A (Anchor)**：人设/初始坐标
  - **V (Vector)**：意图/方向
  - **M (Matrix)**：逻辑拓扑/算子结构
- 自动感知 Prompt 意象，匹配四种配色主题（黑客绿、復古琥珀、赛博青、警告红）
- 从五种拓扑范式中选择最匹配的结构（线性增压、辩证菱形、双轨潜行、控制论闭环、递归分形）
- 输出 CRT 扫描线风格的 HTML 页面，自动在浏览器中打开

## 安装

```bash
/install lijigang/ljg-skill-xray-prompt
```

## 使用

```
/ljg-xray-prompt 请分析这个提示词："你是一位资深的代码审查员，请逐行审查以下代码，先找出bug，再给出优化建议，最后用表格总结。"
```

## 输出示例

生成一个复古终端风格的 HTML 页面，包含：

```
>> SYSTEM: PROMPT_GRAVITY_ANALYZER
>> STATUS: ONLINE
>> THEME: 经典黑客

[Ω FORMULA KERNEL]
Output = Project [ A + M * V ]

> ANCHOR (A) [Initial State]
  资深代码审查员 — 严格、专业、逐行扫描

> VECTOR (V) [Direction/Intent]
  发现缺陷 → 提供优化 → 结构化总结

> MATRIX (M) [Topological Logic]
  三阶线性增压：Bug扫描 → 优化建议 → 表格输出

>> TOPOLOGICAL_VISUALIZATION_RENDER

    ┌───────────────┐
    │   Code Input  │
    └───────┬───────┘
            ▼
    ┌───────┴───────┐
    │  Bug 扫描     │
    └───────┬───────┘
            ▼
    ┌───────┴───────┐
    │  优化建议     │
    └───────┬───────┘
            ▼
    ╔═══════╧═══════╗
    ║  表格总结     ║
    ╚═══════════════╝
```

## 设计原则

- **万有引力公式**：任何 Prompt 都可以分解为锚点(A)、矩阵(M)、向量(V) 三个力的投影
- **形式即内容**：用复古终端的视觉语言呼应"解构"的动作本身
- **高保真 ASCII**：使用 Unicode 制表符构建坚固的拓扑图，不是随意画的示意图

## License

MIT
