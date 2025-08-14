# 系统化游戏功能代码生成工作流

## 0 前提说明
- 所有大模型调用均通过 Dify 平台的多模型编排（Claude-3.5-Sonnet、GPT-4o、Gemini-1.5-Pro）。
- Git 分支策略：main / dev / 功能分支。每一阶段结束时必须打 tag。
- 目录结构（单仓库单游戏）
  ```
  game-root/
  ├── docs/                        # 全流程文档
  │   ├── 01-功能需求概括.md
  │   ├── 02-阶梯式开发计划.md
  │   ├── 03-阶段N-代码框架.md
  │   └── 04-阶段N-测试报告.md
  ├── src/
  │   ├── core/
  │   ├── systems/
  │   └── tests/
  └── tools/                       # Dify Flow JSON、Claude Code 脚本、iFlow 模板
  ```

## 阶段 1 需求→功能分点→多方案评估（Dify 多模型并行）
输入：一句话基础功能描述（例：“做一个可扩展的背包系统，支持拖拽排序、堆叠、快捷栏”）。  
输出：
1. 功能分点概括描述（bullet list）。
2. 每个分点在游戏场景下的细化（含交互、美术、性能、网络同步）。
3. ≥3 种可行设计思路（ECS、传统 OOP、ScriptableObject 数据驱动）。
4. 针对每种思路的量化评分（可维护性、实现复杂度、性能、可扩展性、联机友好度）。

Dify Flow 设计
- 节点 A：Prompt 模板 1 → Claude-3.5 → 功能分点。
- 节点 B：Prompt 模板 2 → GPT-4o → 场景细化。
- 节点 C：Prompt 模板 3 → Gemini-1.5 → 设计思路。
- 节点 D：Prompt 模板 4 → Claude-3.5 → 评分表 → 输出 JSON。
- 人工 Review Gate：在 Dify 上人工勾选“采用方案 X”，自动把该方案文本注入下一阶段。

## 阶段 2 阶梯式开发进度管理 & 阶段代码框架（Dify 多模型迭代）
输入：阶段 1 中选中的“方案 X + 人工优化注解”。  
输出：
- 02-阶梯式开发计划.md（含甘特图、里程碑、人力排期）。
- 03-阶段N-代码框架.md（阶段目标、目录、接口、单元测试点、系统测试点）。

迭代机制
1. 首轮：Claude-3.5 → 粗排期。
2. 次轮：GPT-4o → 补充风险与缓冲。
3. 人工微调后，Dify 把最终版写回仓库 docs/。

## 阶段 3 单阶段迭代开发循环（见下图）
每一开发阶段（Sprint-N）严格按 8 步闭环执行：

```
┌──────────────┐
│ a. Claude Code│←──┐
│   代码框架    │   │
└────┬─────────┘   │
     │(Markdown)   │
┌────▼─────────┐   │
│ b. Dify 多模型│   │
│   增量设计    │   │
└────┬─────────┘   │
     │(CodeDoc.md) │
┌────▼─────────┐   │
│ c. iFlow 生成 │   │
│   代码骨架    │   │
└────┬─────────┘   │
┌────▼─────────┐   │
│ d. Claude Code│   │
│   补全+修复   │   │
└────┬─────────┘   │
┌────▼─────────┐   │
│ e. 人工微调   │───┘
└────┬─────────┘
┌────▼─────────┐
│ f. 测试       │
└────┬─────────┘
┌────▼─────────┐
│ g. 文档更新   │
└────┬─────────┘
┌────▼─────────┐
│ h. 进入下一阶 │
└──────────────┘
```

## 详细步骤脚本化

### a. Claude Code 阶段框架
```bash
claude-code generate --context src/ --goal "阶段N目标" --output docs/03-阶段N-代码框架.md
```

### b. Dify 多模型增量设计
```bash
curl -X POST https://api.dify.ai/v1/workflows/run \
  -H "Authorization: Bearer $DIFY_TOKEN" \
  -d '{
        "workflow_id":"incremental_design",
        "inputs":{
          "code_context":"docs/03-阶段N-代码框架.md",
          "existing_src":"src/",
          "stage_goal":"阶段N目标"
        }
      }' > docs/03-阶段N-CodeDoc.md
```

### c. iFlow 增量生成
```bash
iflow apply --template templates/stageN.jsonnet --vars docs/03-阶段N-CodeDoc.md --out src/
```

### d. Claude Code 补全修复
```bash
claude-code fix --project src/ --report docs/03-阶段N-CodeDoc.md
```

### e. 人工修正
```bash
git add .  
git commit -m "stageN: human polish after Claude fix"
```

### f. 测试
```bash
pytest src/tests/stageN/  
# 若阶段定义含系统测试  
pytest src/tests/integration/stageN/
```

### g. 文档更新
```bash
python tools/update_readme.py --stage N --tests_ok
```

### h. 下一阶段
```bash
git tag stageN-done  
git checkout -b stageN+1  
echo "stageN+1 kickoff" | tee docs/04-stageN+1-plan.md
```

## 工具与配置清单
1. Dify 应用配置
   - Workflow 1：需求拆解（4 节点并行）。
   - Workflow 2：增量设计（3 轮模型投票）。
   - Workflow 3：测试用例生成（Claude-3.5 → GPT-4o 交叉）。

2. Claude Code 脚本
   - tools/claude_workflow.sh：一键完成 a、d 两步。

3. iFlow 模板
   - templates/stageN.jsonnet：按阶段参数化生成 C# / TS / Python 骨架。

4. 质量门禁
   - 覆盖率阈值：单元测试 ≥80%，集成测试 ≥60%。
   - 静态扫描：SonarQube 0 blocker。

## 示例：背包系统 Sprint-1
### 阶段 1 输出节选
- 功能分点：
  - F1 物品数据结构
  - F2 拖拽排序
  - F3 堆叠逻辑
  - F4 快捷栏映射
- 设计思路：
  A. ECS + EventBus（评分 95/100）
  B. OOP + Observer（评分 78/100）
  C. ScriptableObject + Singleton（评分 82/100）
→ 人工选择 A。

### 阶段 2 输出节选
- Sprint-1：实现 F1+F2（2 天）。
- Sprint-2：实现 F3（1.5 天）。
- Sprint-3：实现 F4 + 系统测试（2 天）。

### 阶段 3 Sprint-1 闭环
a. Claude Code 生成：docs/03-Sprint1-代码框架.md  
b. Dify 输出：docs/03-Sprint1-CodeDoc.md（含接口、事件定义）。  
c. iFlow 生成：src/systems/inventory/（空类 + 接口）。  
d. Claude 补全：实现 ItemComponent, DragSystem, 单元测试。  
e. 人工微调：调整命名、加日志。  
f. 测试：pytest → 100% 覆盖 ItemComponent。  
g. 更新 README/CodeAnalysis。  
h. 打 tag sprint1-done，切 sprint2 分支。

## 落地检查表

- [ ] Dify 工作流已导入且测试通过。  
- [ ] Claude Code 本地已登录并配置模型版本。  
- [ ] iFlow 模板已版本化，支持一键回滚。  
- [ ] 每阶段结束自动生成 GitHub Release Note（脚本已写好）。  
- [ ] Slack Bot 通知：阶段完成/测试失败。