# 甘肃高考志愿推荐系统 - Code Wiki

## 1. 项目概述

甘肃高考志愿推荐系统是一个面向甘肃省新高考志愿填报辅助工具，重点挖掘专项计划与政策红利，为考生提供个性化的志愿推荐服务。

### 核心功能：
- 考生画像录入（文理科、选科、分数、位次、地区、户籍等）
- 专项计划资格自动判定
- 志愿按"冲-稳-保-政策红利"分类推荐
- 历年录取数据可视化展示
- 推荐理由可解释性

---

## 2. 目录结构

```
/workspace/
├── backend/              # 后端核心代码
│   ├── api/             # FastAPI 接口层
│   ├── eval/            # 评估与验证脚本
│   ├── features/        # 特征工程
│   ├── models/          # 数据模型定义
│   ├── pipeline/    # 数据清洗管道
│   ├── predict/      # 预测模型
│   ├── recommend/     # 推荐引擎
│   └── rules/           # 规则引擎
├── configs/             # 配置文件
├── data/                # 数据目录
│   └── processed/       # 处理后的数据集
├── docs/                # 文档
├── frontend/            # Streamlit 前端
├── models/              # 训练好的模型
└── scripts/             # 工具脚本
```

---

## 3. 核心模块详解

### 3.1 后端 API 层

**文件位置**: [backend/api/app.py](file:///workspace/backend/api/app.py)

**主要接口**:
- `GET /health` - 健康检查
- `POST /recommend` - 志愿推荐主接口

**核心函数**:
```python
recommend_api(profile: UserProfile) -> dict
    # 调用推荐引擎，返回完整推荐结果
```

### 3.2 规则引擎

**文件位置**: [backend/rules/eligibility.py](file:///workspace/backend/rules/eligibility.py)

**核心类**: `PolicyEngine`

**主要方法**:
- `evaluate_all(profile: UserProfile) -> List[EligibilityResult]` - 评估所有专项计划资格
- `evaluate_plan(plan: Dict, profile: UserProfile) -> EligibilityResult` - 评估单个计划资格
- `evaluate_all_explainable(profile: UserProfile) -> List[ExplainableResult]` - 可解释性评估

**规则检查项**:
1. 户籍性质检查
2. 地区范围检查
3. 三年统一检查（户籍、学籍、监护人户籍）
4. 监护人户籍检查
5. 实际就读检查
6. 民族成分检查
7. 专项审核检查
8. 专项身份检查
9. 建档立卡检查
10. 民族语文检查
11. 诚信记录检查
12. 选科适配检查

### 3.3 推荐引擎

**文件位置**: [backend/recommend/engine.py](file:///workspace/backend/recommend/engine.py)

**核心函数**:
- `recommend()` - 完整推荐流程
- `recommend_for_frontend()` - 前端友好格式输出
- `build_candidate_features()` - 构建候选特征
- `build_recommend_reason()` - 生成推荐理由

**推荐流程**:
1. 加载候选数据和历史指标
2. 筛选符合选科要求的志愿
3. 计算目标位次
4. 分类到"冲/稳/保"
5. 计算政策红利加权
6. 排序并返回结果

**概率阈值配置**:
- 冲: 0.25
- 稳: 0.50
- 保: 0.70

### 3.4 特征工程

**文件位置**: [backend/features/](file:///workspace/backend/features/)

**主要模块**:
- `subject_parser.py - 选科表达式解析
- `policy_bonus.py - 政策红利打分
- `plan_metadata.py - 专项计划元数据

### 3.5 预测模型

**文件位置**: [backend/predict/](file:///workspace/backend/predict/)

**主要功能**:
- 位次预测 (`derive_target_rank`)
- 录取概率估计 (`estimate_admission_probability`)

### 3.6 前端

**文件位置**: [frontend/app.py](file:///workspace/frontend/app.py)

**核心功能**:
- 考生画像输入界面
- 政策资格判定可视化
- 推荐结果展示
- 历年位次趋势图
- CV波动图
- 志愿对比功能
- 报告导出

---

## 4. 数据模型

**文件位置**: [backend/models/schemas.py](file:///workspace/backend/models/schemas.py)

**核心模型**:
- `UserProfile` - 用户画像
- `EligibilityResult` - 资格判定结果
- `ExplainableResult` - 可解释性结果
- `RuleEvaluationDetail` - 规则评估详情

---

## 5. 配置文件

**文件位置**: [configs/](file:///workspace/configs/)

| 文件 | 说明 |
|------|------|
| `policy_rules.gansu.json` | 甘肃省专项计划规则库 |
| `region_dict.gansu.json` | 甘肃省区域映射字典 |
| `column_mapping.json` | 数据列名映射 |

---

## 6. 数据流程

```
原始数据 (data.xlsx)
    ↓
数据清洗 (clean_admissions.py)
    ↓
标准化数据 (admission_records.csv, admission_metrics_long.csv)
    ↓
用户输入画像
    ↓
规则引擎判定资格
    ↓
推荐引擎筛选与排序
    ↓
前端展示结果
```

---

## 7. 专项计划类型

系统覆盖的专项计划：
- 国家专项
- 地方专项
- 高校专项
- 建档立卡专项
- 革命老区专项
- 两州一县专项
- 少数民族专项
- 农村免费医学生（省属/国家）
- 公费师范生
- 市级定向培养
- 少数民族预科班
- 民族班
- 边防军人子女预科
- 强基计划
- 综合评价录取

---

## 8. 依赖关系

**文件位置**: [requirements.txt](file:///workspace/requirements.txt)

```
pandas>=2.2.0
openpyxl>=3.1.2
streamlit>=1.43.0
fastapi>=0.115.0
uvicorn>=0.34.0
pydantic>=2.10.0
numpy>=2.2.0
plotly>=6.0.0
scikit-learn>=1.6.0
```

---

## 9. 运行方式

### 9.1 本地运行 Streamlit 前端

```bash
cd /workspace
streamlit run frontend/app.py
```

### 9.2 运行 FastAPI 后端

```bash
uvicorn backend.api.app:app --reload
```

### 9.3 Docker 部署

```bash
docker-compose up
```

---

## 10. 开发文档

更多详细文档请参考 [docs/](file:///workspace/docs/) 目录：
- [architecture.md](file:///workspace/docs/architecture.md) - 系统架构设计
- [deployment_guide.md](file:///workspace/docs/deployment_guide.md) - 部署指南
- [policy_audit_checklist.md](file:///workspace/docs/policy_audit_checklist.md) - 政策审计清单

---

## 11. 关键配置

**推荐阈值**:
- 位次优先策略
- 冲: 预测位次略高于考生位次
- 稳: 预测位次与考生位次接近
- 保: 预测位次明显低于考生位次

**数据缓存**:
- 使用 LRU 缓存加载数据集
- 缓存 key 包含文件修改时间和大小

---

## 12. 测试与验证

**测试脚本位置: [backend/eval/](file:///workspace/backend/eval/)

| 脚本 | 说明 |
|------|------|
| `case_validation.py` | 典型案例验证 |
| `edge_validation.py` | 边界场景验证 |
| `test_edge_cases_v2.py` | 边界测试 |
| `test_explainability.py` | 可解释性测试 |

---

## 13. 快速开始

### 13.1 安装依赖

```bash
pip install -r requirements.txt
```

### 13.2 启动前端

```bash
streamlit run frontend/app.py
```

### 13.3 使用示例

```python
from backend.models.schemas import UserProfile
from backend.recommend.engine import recommend_for_frontend

profile = UserProfile(
    track="历史",
    selected_subjects=["政治", "地理"],
    rank=5000,
    region="会宁县",
    hukou_nature="rural_only",
    nation="汉族",
    school_years=3,
    hukou_years=3,
    parent_hukou_years=3,
)

result = recommend_for_frontend(
    "data/processed/admission_records.csv",
    "data/processed/admission_metrics_long.csv",
    "configs/policy_rules.gansu.json",
    "configs/region_dict.gansu.json",
    profile,
)
```

---

## 14. 常见问题

### Q: 如何添加新的专项计划规则？

A: 在 `configs/policy_rules.gansu.json` 中添加新的规则条目。

### Q: 如何调整推荐阈值？

A: 修改 `backend/recommend/engine.py` 中的 `PROBABILITY_THRESHOLDS` 配置。

### Q: 如何添加新的数据？

A: 修改 `backend/pipeline/clean_admissions.py` 数据清洗管道。

---

## 15. 联系方式

如有问题，请参考项目 README 或联系开发团队。
