# 🎓 考研咨询数据集 (CN-Grad-Consult-Dataset)

一个面向 **中国研究生考试（考研）咨询场景** 的中文数据集，可用于 **大模型训练、教育问答系统、RAG 知识库构建**。

---

# 📌 项目介绍
中文考研咨询问答数据集 | Chinese Graduate Exam QA Dataset
本数据集整理了来自 **研招网、各高校研究生院官网、公开经验分享帖** 等公开信息，构建了教育领域垂直语料库。

数据内容包括：

* 招生目录
* 院校概况
* 分数线数据
* 招生政策
* 考试结构
* 备考经验

适用于：

* 大模型指令微调（SFT）
* 检索增强生成（RAG）
* 领域连续预训练（CPT）
* 教育问答机器人

---

# 📊 数据规模

| 类型     | 条数     | 内容          |
| ------ | ------ | ----------- |
| CPT文本  | 20万+   | 招生政策 / 招生目录 |
| SFT问答  | 30万+   | 考研咨询问答      |
| 总Token | 8000万+ | 中文教育领域语料    |

数据总大小：

```
约 398 MB
```

---

# 📂 数据结构

```
data/
├── cpt/
│   ├── policies_cpt.jsonl
│   ├── catalog_cpt.jsonl
│   ├── scores_cpt.jsonl
│   └── school_profile_cpt.jsonl
│
└── sft/
    ├── catalog_qa.jsonl
    ├── scores_qa.jsonl
    ├── school_profile_qa.jsonl
    ├── exam_structure_qa.jsonl
    └── experience_qa.jsonl
```

---

# 📄 数据格式

## CPT 文本格式

```json
{
  "text": "北京大学2024年硕士研究生招生简章...",
  "meta": {
    "source": "研招网",
    "url": "https://yz.chsi.com.cn",
    "title": "招生简章"
  }
}
```

---

## SFT 问答格式

```json
{
  "instruction": "北京大学计算机专硕复试分数线是多少？",
  "input": "",
  "output": "根据北京大学公布的数据，2024年计算机专硕复试线为...",
  "meta": {
    "school": "北京大学",
    "year": "2024"
  }
}
```

---

# 🚀 使用方式

克隆仓库：

```
git clone https://github.com/你的用户名/考研咨询数据集.git
cd 考研咨询数据集
```

Python读取示例：

```python
import pandas as pd

df = pd.read_json("data/cpt/policies_cpt.jsonl", lines=True)

print(df.head())
```

---

# ⚠️ 数据说明

1️⃣ **政策时效性**

考研政策每年更新，建议结合 `meta.year` 使用。

2️⃣ **经验贴内容**

经验数据来源于网络公开分享，可能存在主观性。

3️⃣ **仅供研究使用**

实际报考信息请以：

* 研招网
* 各高校研究生院官网

为准。

---

# 📬 获取完整版 SFT 数据

仓库仅提供部分示例数据。

如需获取 **完整版 SFT 指令微调数据集（30万+问答）**：

Email：

```
864034128@qq.com
```

微信：

```
13350556682
```

---

# ⭐ 支持项目

如果这个数据集对你有帮助，欢迎：

```
Star ⭐
Fork 🍴
```

你的支持是项目持续更新的动力。
