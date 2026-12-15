# 基于Flask+Vue的短视频联合推荐与评分预测

**项目编号** `A-021`  
**技术栈** Flask / Vue

需要源码、SQL 或配套资料，请通过[领取说明](https://github.com/shiyecoder/project-showcase/blob/main/GET-PROJECT.md)里的微信或抖音联系，发送「领取项目 A-021，基于Flask+Vue的短视频联合推荐与评分预测」。具体材料以回复为准。

## 项目简介

**项目名称**　基于多任务学习的短视频联合推荐与评分预测。

**所属院校**　河南农业大学 软件学院。

**核心目标**　构建一个多任务学习框架，将短视频推荐（交互预测）与评分预测两个任务进行联合建模，通过共享特征表示实现信息互补与协同优化，解决传统单任务模型在数据利用和用户意图建模上的局限性。

面对海量的短视频内容，如何精准地向用户推荐感兴趣的内容，同时准确预测用户对视频的评分偏好，是推荐系统领域的核心问题。

#### 适用角色

- **页面路径**　系统管理 → 角色管理。
- **权限分配**　弹出el-dialog，使用el-checkbox-group分配菜单权限。
- **算法分析师（analyst）**　9个菜单权限（含模型管理全部功能）。
- **普通用户（user）**　5个菜单权限（仅查看业务数据和推荐结果）。

#### 核心功能

- **需求描述**　选取公开短视频/推荐数据集，支持加载用户-物品交互数据（点击、完播）和评分数据。

**M1.3 多模态特征提取**

- **用户侧特征**　用户ID嵌入、人口属性标签（年龄、性别等注册信息）、历史行为序列特征。
- **视频侧特征**　视频ID嵌入、视频内容标签分类特征、通过预训练模型提取的视觉特征（图像/帧特征）和文本特征（标题/描述）。

- **需求描述**　构建深度嵌入网络，将用户特征和物品特征映射到统一的低维稠密向量空间，学习通用特征表示。

- **需求描述**　底层嵌入网络参数在推荐任务和评分预测任务之间共享，实现深度耦合。

- **需求描述**　基于共享特征表示，通过独立的MLP网络预测用户对物品的具体评分值。

- **需求描述**　将推荐任务的交叉熵损失与评分预测任务的MSE损失进行加权求和，形成总损失函数。

动态加权的更新频率可配置（如每个epoch、每N个batch）。

**M6.1 辅助任务设计**

- **辅助任务一**　用户注册属性预测 — 从交互行为反向预测用户属性标签，强制模型学习从属性到兴趣的映射。
- **辅助任务二**　视频内容标签分类 — 预测视频的内容类别标签，强制模型理解内容语义。

- **需求描述**　对新用户或新视频，在零历史交互数据的情况下，利用可得的属性信息和内容信息生成推荐与评分预估。

- **需求描述**　基于流计算框架（如Apache Flink），实时处理用户的点击、停留、评分等行为日志。

**M7.2 在线增量学习**

- **需求描述**　对线上服务模型进行分钟/秒级的参数微调，实现模型对用户兴趣漂移的动态适应。
- **实现"离线-在线"混合架构**　离线定期全量训练基准模型，在线实时增量更新。

**M9.1 基线模型实现**

- **协同过滤类**　实现经典的协同过滤模型（如User-CF、Item-CF、矩阵分解）。
- **单任务模型**　独立训练的推荐模型和评分预测模型（不共享参数）。

- **NDCG@K（归一化折损累计增益）**　考虑推荐结果排序位置的评价指标。

#### 业务流程与规则

**M5.3 模型训练流程**

- **需求描述**　实现完整的多任务模型训练流程。
- 训练过程中记录各任务的损失曲线。
- 支持模型的保存与加载（Checkpoint机制）。

#### 系统设计

- **多模态特征提取**　预训练视觉模型、预训练文本模型。

## 界面截图

[![演示视频 00:10](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-021/01.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-021/01.jpg)
[![演示视频 01:19](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-021/02.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-021/02.jpg)

[![演示视频 01:32](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-021/03.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-021/03.jpg)
[![演示视频 01:42](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-021/04.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-021/04.jpg)

[![演示视频 02:01](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-021/05.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-021/05.jpg)
[![演示视频 02:04](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-021/06.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-021/06.jpg)

[![演示视频 02:09](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-021/07.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-021/07.jpg)
[![演示视频 02:14](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-021/08.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-021/08.jpg)

[![演示视频 02:17](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-021/09.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-021/09.jpg)
[![演示视频 02:27](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-021/10.jpg)](https://raw.githubusercontent.com/shiyecoder/project-showcase/5ad9983a76d435fe94f93edc072fbd6611e673f4/assets/project-details/a-021/10.jpg)

图片来自演示视频截帧。

### 演示视频

原项目包含演示视频。联系时发送「领取项目 A-021」，可一并询问对应视频。

[返回项目总目录](https://github.com/shiyecoder/project-showcase)
