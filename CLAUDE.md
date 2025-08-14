# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This is a **CodeGen-WorkFlow** repository that implements a systematic AI-assisted code development workflow. The repository is structured around a 4-stage development process with specialized directories for each stage.

## Key Directory Structure

### Stage1-需求分析方案设计/ (Requirements Analysis & Solution Design)
- **Purpose**: Initial requirements gathering and solution design
- **Key Files**:
  - `Stage1-需求分析方案设计.yml` - Dify workflow configuration for multi-model analysis
  - AI-generated prompt collections for DeepSeek, Doubao, KIMI2, Qwen models
  - Test case examples for Unity card games and multi-level roguelike stages

### Stage2-开发规划架构设计/ (Development Planning & Architecture Design)
- **Purpose**: Development planning and architectural framework design
- **Key Files**:
  - `AI一轮生成Prompt/BasePrompt.md` - Base prompts for development planning phase

### WorkFlowDesign AI生成文档/ (AI-Generated Workflow Documents)
- **Purpose**: Documentation of the AI-assisted workflow methodology
- **Contains**: Model-specific workflow documentation and base prompts

## Development Workflow

The repository follows a **4-stage AI-assisted development process**:

1. **需求分析与方案设计阶段** (Requirements Analysis & Solution Design)
   - Multi-model analysis using Dify platform
   - Function decomposition and scenario refinement
   - Solution proposal generation (3 variants: A/B/C)
   - Solution evaluation and scoring

2. **开发规划与架构设计阶段** (Development Planning & Architecture Design)
   - Development phase division
   - Progress management design
   - Architecture framework design
   - Testing strategy formulation

3. **迭代开发执行阶段** (Iterative Development Execution)
   - Code generation using Claude Code
   - Multi-model code optimization via Dify
   - IFLOW-based rapid incremental development
   - Bug fixing and refinement

4. **测试与交付阶段** (Testing & Delivery)
   - System integration testing
   - Performance testing
   - User acceptance testing
   - Documentation and delivery

## AI Model Integration

The workflow integrates multiple AI models through Dify platform:
- **DeepSeek** (deepseek-chat, deepseek-reasoner)
- **Doubao** (Doubao1.6-思考链升级250715)
- **KIMI** (kimi-k2-0711-preview)
- **Qwen3** (qwen3-235b-a22b-thinking-2507, qwen-max-latest)

## Common Commands

### For Workflow Development
```bash
# Check workflow configuration
ls Stage1-需求分析方案设计/

# Review AI-generated documentation
cat WorkFlowDesign.md

# Examine test case examples
ls "Stage1-需求分析方案设计/测试样例/"
```

### For Model-Specific Analysis
```bash
# Review model-specific prompts
cat "Stage1-需求分析方案设计/AI生成Prompt集合/"*.md

# Review AI-generated analysis
cat "WorkFlowDesign AI生成文档/"*.md
```

## Key Work Patterns

1. **Multi-model consensus**: Uses 4+ AI models to generate and validate solutions
2. **Three-tier solutions**: Always generates A/B/C solution variants
3. **Document-driven**: Heavy emphasis on markdown documentation at each stage
4. **Scenario-based refinement**: Focuses on user journey and edge cases
5. **Modular architecture**: Designed for incremental development and maintenance

## File Naming Conventions

- `Design.md` - Technical design documents
- `Prompt.md` - AI prompt templates and configurations
- `Design-think.md` - Thought process and decision rationale
- Chinese filenames indicate workflow stage and purpose

## Working with This Repository

When contributing to this workflow repository:
1. Follow the 4-stage process structure
2. Use the existing AI model integration patterns
3. Maintain Chinese/English bilingual documentation where appropriate
4. Update the workflow YAML configurations when adding new models
5. Preserve the test case structure for Unity game examples