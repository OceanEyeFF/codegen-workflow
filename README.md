# CodeGen-WorkFlow

#### 🚀 系统化AI辅助代码开发工作流程

基于多模型协同的完整AI代码生成工作流，结合DeepSeek、Doubao、KIMI、Qwen3等主流AI模型，实现从需求分析到最终交付的端到端自动化代码开发。

#### 📋 核心特性

- **4阶段开发流程**：需求分析 → 架构设计 → 迭代开发 → 测试交付
- **多模型协同**：集成DeepSeek、Doubao、KIMI2、Qwen3等AI模型
- **文档驱动**：每个阶段生成详细的Markdown文档
- **Unity游戏支持**：内置Unity卡牌游戏和肉鸽舞台测试样例
- **可扩展架构**：支持新模型和场景的增量添加

#### 🏗️ 仓库结构

```
CodeGen-WorkFlow/
├── Stage1-需求分析方案设计/          # 第一阶段：需求分析与方案设计
│   ├── AI生成Prompt集合/           # 多模型提示词模板
│   ├── AI生成文件/                 # 模型生成的分析文档
│   ├── 测试样例/                   # Unity游戏测试案例
│   └── Stage1-需求分析方案设计.yml   # Dify工作流配置
├── Stage2-开发规划架构设计/        # 第二阶段：开发规划与架构设计
├── WorkFlowDesign AI生成文档/      # AI生成的核心工作流文档
├── WorkFlowDesign.md               # 系统化工作流总结
├── CLAUDE.md                       # Claude Code工作指南
└── README.md                       # 项目说明文档
```

#### 🔄 工作流程

1. **需求分析与方案设计阶段**
   - 功能解析和细化
   - 多模型方案生成（A/B/C三方案）
   - 方案评估与评分

2. **开发规划与架构设计阶段**
   - 开发阶段划分
   - 架构框架设计
   - 测试策略制定

3. **迭代开发执行阶段**
   - 代码生成与优化
   - 多模型验证
   - 增量开发实现

4. **测试与交付阶段**
   - 系统集成测试
   - 性能验证
   - 最终交付

#### 🛠️ 快速开始

1. **环境准备**
   ```bash
   # 克隆仓库
   git clone [repository-url]
   cd CodeGen-WorkFlow
   
   # 查看工作流配置
   cat Stage1-需求分析方案设计/Stage1-需求分析方案设计.yml
   ```

2. **使用工作流**
   ```bash
   # 查看示例测试案例
   ls "Stage1-需求分析方案设计/测试样例/"
   
   # 查看AI生成的文档
   cat WorkFlowDesign.md
   
   # 查看模型特定分析
   cat "WorkFlowDesign AI生成文档/"*.md
   ```

3. **扩展模型**
   - 在`Stage1-需求分析方案设计/AI生成Prompt集合/`中添加新模型提示词
   - 更新`Stage1-需求分析方案设计.yml`中的模型配置
   - 在`WorkFlowDesign AI生成文档/`中添加对应模型文档

#### 🤝 参与贡献

1. Fork 本仓库
2. 创建功能分支：`git checkout -b feature/AmazingFeature`
3. 提交更改：`git commit -m 'Add some AmazingFeature'`
4. 推送到分支：`git push origin feature/AmazingFeature`
5. 创建 Pull Request

#### 📚 文档支持

- **中文文档**：README.md (当前文件)
- **English文档**：README.en.md
- **Claude Code指南**：CLAUDE.md
- **系统化工作流**：WorkFlowDesign.md

#### 🎯 适用场景

- Unity游戏开发
- 企业级应用开发
- 原型快速验证
- 多模型AI测试
- 代码生成工作流研究
