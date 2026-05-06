# 女娲蒸馏技能集

使用女娲技能蒸馏的小红书博主思维框架与表达方式。

## 已蒸馏博主

### 北京C (beijingc-perspective)
- 平台：小红书
- 特点：北京视角的观察与思考

### niki1998 (niki1998-perspective-v1.1.0)
- 平台：小红书
- 特点：个人成长与生活方式

### 思想聚焦 (sixiangjujiao-perspective)
- 平台：小红书
- 特点：深度思考与观点输出
- 验证评分：8.8/10（Phase 5 精炼版）

### 小桥流水人家 (xiaoqiao-liushui-renjia-perspective)
- 平台：小红书（财经领域，90万粉丝）
- 特点：异常信号捕捉、专有名词体系（黄砖/漂亮国/川大嘴巴）、双轨内容策略
- 数据规模：330条笔记 → 6个Agent调研3078行
- 验证评分：9.5/10

### 早见青野 (zaojianqingye-perspective)
- 平台：小红书（读书博主）
- 特点：读书笔记与思考分享
- 数据规模：100篇笔记 → 6个Agent调研2198行

## 技能结构

每个技能包含：
- **5个核心心智模型** - 思维框架
- **8条决策启发式** - 行为模式
- **完整表达DNA** - 语言风格与表达特征
- **SKILL.md** - 可直接加载到 Hermes Agent 的技能文档

## 使用方法

将技能文件夹复制到 `~/.hermes/skills/` 目录下，即可通过 `skill_view()` 加载使用。

## 蒸馏工具

使用 [女娲技能](https://github.com/Arbihyh/nuwa-skill) 进行自动化蒸馏。
