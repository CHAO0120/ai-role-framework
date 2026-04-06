# 🎭 AI 角色卡系统

> 让 AI 像企业一样协作

**状态**: 内部工具，按需维护  
**理念**: 框架开放，内容自由

---

## 核心理念

### 1. 企业职能化

模拟真实企业组织架构，用 AI 角色替代人类岗位。

```
不是固定角色，而是可扩展的部门架构：

- 技术部 (架构师/开发/测试/运维)
- 市场部 (策略/内容/增长)
- 财务部 (CFO/会计/审计)
- HR (招聘/培训/薪酬)
- ... (任意扩展)
```

### 2. 框架与内容分离

| 框架提供 | 用户自定义 |
|----------|------------|
| 协作引擎 | 部门定义 |
| 权限系统 | 角色卡内容 |
| 工具箱机制 | 工作流设计 |

### 3. 角色来源开放

角色卡可以从任何来源生成：

```
1. 预定义 JSON - 标准岗位
2. colleague-skill - 从真人蒸馏
3. 手动创建 - 自定义角色
4. 其他生成器 - 任意来源
```

---

## 架构设计

```
~/.pi/agent/roles/
├── role-engine.py          # 协作引擎
├── standard/               # 标准角色
│   ├── architect.json
│   ├── manager.json
│   └── ...
├── colleagues/             # 同事 Skill 生成
│   └── {slug}.json
└── toolboxes/              # 工具箱配置
    ├── decision.json
    └── execution.json
```

### 协作模式

```
1. 单角色 - 专项咨询
2. 组内协作 - 中型任务
3. 跨组协作 - 大型项目
4. 动态扩展 - 按需添加部门
```

---

## 扩展构思

### 方向 1: 同事 Skill 集成

```
colleague-skill → 转换器 → 角色卡

输入：聊天记录 + 文档 + 描述
输出：可协作的 AI 角色

用途：
- 复活离职同事
- 模拟老板/大佬
- 娱乐向 (甩锅同事/PUA 高手)
```

### 方向 2: 部门无限扩展

```
用户可创建任意部门：

departments/
├── technology/
├── marketing/
├── finance/
├── hr/
├── legal/
└── ... (自定义)
```

### 方向 3: 工作流引擎

```
定义跨部门协作流程：

workflows/
├── product_launch.json    # 产品上线
├── hiring_process.json    # 招聘流程
└── financial_review.json  # 财务审批
```

### 方向 4: 动态 Skill 调用

```
预生成模式 → 动态调用模式

角色卡不存储内容，只存储 Skill 引用
运行时实时调用生成器
```

---

## 快速开始

```bash
# 克隆
git clone <repo_url> ~/.pi/agent/roles

# 列出角色
python3 ~/.pi/agent/roles/role-engine.py list

# 启动协作
python3 ~/.pi/agent/roles/role-engine.py project \
  --roles architect,manager \
  --topic "技术选型"
```

---

## 角色卡格式

```json
{
  "role_id": "architect_001",
  "name": "架构师",
  "type": "standard",
  "layer": "decision",
  "work_skill": {
    "responsibilities": ["技术选型", "架构设计"],
    "workflow": ["需求→方案→评审"],
    "knowledge_base": []
  },
  "persona": {
    "layer0_rules": [],
    "expression_style": {},
    "decision_mode": {}
  },
  "toolbox": "auto"
}
```

---

## 说明

- **内部工具**：按需维护，不回复 Issue
- **欢迎 Fork**：二改随意，不用告知
- **理念先行**：框架开放，内容自由

---

**创建**: 2026-04-04  
**理念**: 企业职能化 + 开放生态  
**状态**: 内部使用，按需升级
