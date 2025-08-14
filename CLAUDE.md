# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a **CodeGen-WorkFlow** repository that implements a systematic AI-assisted code development workflow. The repository is structured around a 4-stage development process with specialized directories for each stage.

## Key Directory Structure

### Stage1-需求分析方案设计/ (Requirements Analysis & Solution Design)
**核心阶段：需求分析与方案设计**
- **Purpose**: 系统化需求解析和多模型方案设计
- **Key Files**:
  - `Stage1-需求分析方案设计.yml` - Dify工作流配置（集成4个AI模型）
  - `AI生成Prompt集合/` - 多模型提示词模板库
    - DeepSeek.md - DeepSeek模型专用提示词
    - Doubao.md - 豆包模型专用提示词
    - KIMI2.md - KIMI模型专用提示词
    - Qwen.md - Qwen3模型专用提示词
    - Prompt集合-TRAE-QwenCoder.md - TRAE平台QwenCoder提示词
  - `AI生成文件/` - 各模型生成的分析文档
    - 包含DeepSeek、Doubao、GPT5、KIMI2、Qwen的分析结果
  - `测试样例/` - Unity游戏测试案例
    - Unity卡牌游戏/ - 完整卡牌游戏案例
    - Unity多关卡肉鸽舞台/ - 肉鸽游戏舞台案例
  - 阶段文档：
    - `功能解析阶段.md` - 功能拆解方法论
    - `功能细化阶段.md` - 场景化细化指南
    - `方案设计阶段.md` - 技术方案设计规范
    - `方案评估阶段.md` - 方案评分标准

### Stage2-开发规划架构设计/ (Development Planning & Architecture Design)
**核心阶段：开发规划与架构设计**
- **Purpose**: 基于选定方案制定开发计划和架构框架
- **Key Files**:
  - `AI一轮生成Prompt/BasePrompt.md` - 开发规划阶段的基础提示词模板
  - 包含开发阶段划分、进度管理、架构设计、测试策略制定

### WorkFlowDesign AI生成文档/ (AI-Generated Workflow Documents)
**AI生成的工作流核心文档**
- **Purpose**: 系统化AI工作流方法论文档
- **Key Files**:
  - `BasePrompt.md` - 基础工作流提示词
  - `KIMI.md` - KIMI模型工作流文档
  - `Qwen3-1.md` & `Qwen3-2.md` - Qwen3模型工作流文档
  - `deepseek1.md` & `deepseek2.md` - DeepSeek模型工作流文档
  - `doubao-1.md` & `doubao-2.md` - 豆包模型工作流文档

## Development Workflow

基于**WorkFlowDesign.md**的系统化4阶段AI辅助开发流程：

### 1. 需求分析与方案设计阶段 (Requirements Analysis & Solution Design)
- **功能解析**：使用Dify平台调用多模型对基础功能描述进行解析
- **功能细化**：基于具体场景进行场景化细化
- **方案设计**：生成3种技术实现方案（A/B/C）
- **方案评估**：从开发难度、性能、扩展性、维护成本等维度评分

### 2. 开发规划与架构设计阶段 (Development Planning & Architecture Design)
- **开发阶段划分**：使用Dify多模型综合分析划分开发阶段
- **进度管理设计**：制定阶梯式开发计划和里程碑
- **架构框架设计**：设计各阶段的代码架构和模块划分
- **测试策略制定**：设计单元测试和系统测试方案

### 3. 迭代开发执行阶段 (Iterative Development Execution)
循环执行以下步骤（每阶段）：
- **基础代码生成**：Claude Code生成基础代码文档
- **代码文档优化**：Dify多模型迭代优化
- **快速代码生成**：IFLOW增量代码生成
- **代码完善修复**：Claude Code完善和bug修复
- **开发人员修正**：人工修正和AI增量更新
- **阶段测试**：单元测试和系统测试
- **文档更新**：更新README.md和CodeAnalysis.md

### 4. 测试与交付阶段 (Testing & Delivery)
- **系统集成测试**：全面验证模块交互
- **性能测试**：负载测试、压力测试
- **用户验收测试**：收集用户反馈
- **文档完善**：整理技术文档和用户手册
- **最终交付**：版本标记和知识转移

## AI Model Integration

The workflow integrates multiple AI models through Dify platform:
- **DeepSeek** (deepseek-chat, deepseek-reasoner)
- **Doubao** (Doubao1.6-思考链升级250715)
- **KIMI** (kimi-k2-0711-preview)
- **Qwen3** (qwen3-235b-a22b-thinking-2507, qwen-max-latest)

## Common Commands

### 工作流导航与使用
```bash
# 查看完整仓库结构
find . -type d -name "*" | head -20

# 查看Stage1核心配置
cat "Stage1-需求分析方案设计/Stage1-需求分析方案设计.yml" | head -50

# 查看Unity游戏测试案例
ls -la "Stage1-需求分析方案设计/测试样例/Unity卡牌游戏/"
ls -la "Stage1-需求分析方案设计/测试样例/Unity多关卡肉鸽舞台/"

# 查看系统化工作流总结
cat WorkFlowDesign.md

# 查看所有AI生成文档
echo "=== AI生成工作流文档 ==="
ls "WorkFlowDesign AI生成文档/"
echo "=== Stage1 AI生成文件 ==="
ls "Stage1-需求分析方案设计/AI生成文件/"
```

### 模型特定分析
```bash
# 查看多模型提示词模板
echo "=== AI生成Prompt集合 ==="
find "Stage1-需求分析方案设计/AI生成Prompt集合/" -name "*.md" -exec basename {} \;

# 查看各模型特定分析
echo "=== WorkFlowDesign AI生成文档 ==="
for file in "WorkFlowDesign AI生成文档/"*.md; do
    echo "$(basename "$file"): $(head -3 "$file" | tr '\n' ' ')"
done

# 查看阶段文档
echo "=== Stage1阶段文档 ==="
find "Stage1-需求分析方案设计/" -name "*.md" -not -path "*/测试样例/*" -not -path "*/AI*/*" -exec basename {} \;
```

### 工作流执行检查
```bash
# 检查Dify工作流配置完整性
grep -n "provider\|model\|name" "Stage1-需求分析方案设计/Stage1-需求分析方案设计.yml"

# 查看Unity测试案例内容
echo "=== Unity卡牌游戏案例 ==="
head -10 "Stage1-需求分析方案设计/测试样例/Unity卡牌游戏/Design.md"

echo "=== Unity肉鸽舞台案例 ==="
head -10 "Stage1-需求分析方案设计/测试样例/Unity多关卡肉鸽舞台/Design.md"
```

## Key Work Patterns (基于WorkFlowDesign.md)

### 多模型协同工作模式
1. **Multi-model consensus**: 4+ AI模型(Dify平台)生成和验证解决方案
2. **Three-tier solutions**: 始终生成A/B/C三种技术方案变体
3. **Document-driven**: 每个阶段都生成详细的Markdown文档
4. **Scenario-based refinement**: 聚焦用户旅程和边界情况
5. **Modular architecture**: 支持增量开发和维护的模块化架构

### Unity游戏开发专用模式
- **测试样例驱动**: 提供完整的Unity卡牌游戏和肉鸽舞台案例
- **场景化细化**: 针对游戏开发场景进行功能细化
- **技术栈适配**: 支持游戏引擎/前端/后端/AI功能/数据库全栈方案

## File Naming Conventions

### 阶段文档命名
- `功能解析阶段.md` - 需求拆解方法论文档
- `功能细化阶段.md` - 场景化细化指南
- `方案设计阶段.md` - 技术方案设计规范
- `方案评估阶段.md` - 方案评分标准

### AI生成文档命名
- `AI生成文件/[模型名].md` - 各AI模型生成的分析文档
- `AI生成Prompt集合/[模型名].md` - 模型专用提示词模板
- `WorkFlowDesign AI生成文档/[模型名]-[序号].md` - 工作流核心文档

### Unity测试案例命名
- `测试样例/[游戏类型]/Design.md` - 技术设计文档
- `测试样例/[游戏类型]/Prompt.md` - 游戏特定提示词
- `测试样例/[游戏类型]/Design-think.md` - 设计思路文档

## Working with This Repository

### 贡献新模型
1. **添加模型提示词**: 在`AI生成Prompt集合/`中添加新模型提示词
2. **更新工作流配置**: 修改`Stage1-需求分析方案设计.yml`集成新模型
3. **生成模型文档**: 在`WorkFlowDesign AI生成文档/`中添加对应文档
4. **验证测试案例**: 使用Unity测试案例验证新模型效果

### 扩展游戏场景
1. **创建测试案例**: 在`测试样例/`中新建游戏类型目录
2. **提供设计文档**: 创建Design.md、Prompt.md、Design-think.md
3. **验证工作流**: 使用4阶段流程验证新场景适配性

### 文档维护规范
1. **双语支持**: 关键文档保持中英文双语
2. **版本标记**: 在文件名中体现版本和模型信息
3. **关联引用**: 文档间建立清晰的引用关系
4. **测试验证**: 每个新文档都需通过Unity测试案例验证