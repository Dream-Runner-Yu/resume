| <!-- 这是一张图片，ocr 内容为： -->
![](https://cdn.nlark.com/yuque/0/2021/jpeg/21867715/1638022366686-a275e7a3-e1f5-4848-9a4a-5ec855577056.jpeg) | 余鹏程<br/>性别：男<br/>学历：北京工业大学硕士，2021年06月毕业<br/>特长：熟悉机器学习理论、Pytorch及ROS<br/>年龄：30岁<br/>入职时间：一个月内到岗 | | |
| --- | --- | --- | --- |
| 手机：18810619593 | 邮箱: 1214639475@qq.com | 微信:  ypc18810619593 | |
| 主要技能 | | | |
|  | 1、理论：机器学习，深度学习；<br/>2、框架：Pytorch、ROS；<br/>3、语言：Python；<br/>4、技能：<br/>+ **具身智能与多模态 (Embodied AI & Multimodal)**<br/>    - 精通 **VLA (Vision-Language-Action)** 与 **VLM** 微调，熟悉 LeRobot, ACT, OpenPI 等模型框架。<br/>    - 擅长具身场景下的 **High-level Agent** 任务规划与子任务拆解（Task Planning）。<br/>+ **大数据与分布式计算 (Big Data & Distributed Computing)**<br/>    - 精通 **Ray** 分布式框架，具备处理 PB 级金融 Tick 数据及大规模具身轨迹数据的并行计算经验。<br/>    - 熟练应用 **Pandas、NumPy** 进行高性能向量化运算与特征工程。<br/>+ **数据仓库与治理 (Data Warehouse)**<br/>    - 具备数仓构建经验，熟悉从原始异构数据到标准化特征库的 ETL 体系。<br/>+ **云原生与 MLOps (Cloud-Native & MLOps)**<br/>    - 精通 **Kubernetes (K8s)** 与 **Docker**，擅长大规模 GPU 集群调度与算力资源优化。<br/>    - 深度使用 **Airflow** 编排端到端 MLOps 流水线，实现数据、训练、评估的自动化闭环 | | |
| 教育背景 | | | |
| 2018.9-2021.7 | 北京工业大学（硕士） | 机器人与人工智能研究所 |     控制科学与工程 |
| 论文及专利 | **论文：**1. The loop closure detection algorithm based on bag of semantic word for robot navigation, 2020 IEEE International Conference on Information Technology, Big Data and Artificial Intelligence, ICIBA 2020:54-59. <br/>   2. 基于注意力和长短时记忆网络的视觉里程计[J]北工大学报, 2021. <br/>**专利：**基于深度学习与词袋模型的闭环检测方法.  | | |
| 获奖 | <font style="color:rgb(65,65,65);">北京工业大学研究生 </font> | <font style="color:rgb(65,65,65);">科技基金</font> | |
| 课程 | 机器学习 | 大数据 | 矩阵论 |
| 2014.9-2018.7 | 南阳理工学院（本科） | 自动化 |  |
| 获奖 | 南阳理工单项奖学金 | 国家励志奖学金 |  |
|  | 大学生电子设计竞赛 | 一等奖 | |
|  | 大学生智能车恩智浦杯 | 二等奖 | |
| 课程 | 线性代数 | 概率论 | 高等数学 |
| 工作经历 | | | |
| 2025-06-至今 | 具脑磐石 | 算法工程师 |  |
| 2022-06-2025-06 | 华为[云计算] | 算法工程师 |  |
|  具身智能 Agent：多工序复杂任务规划与调度平台   | + **项目描述**：针对长程（Long-horizon）具身任务，构建了一个集成语义感知、逻辑拆解与动作执行的闭环 Agent 系统。<br/>+ **核心工作**：<br/>+ **Agent 逻辑层**：基于微调后的 **VLM** 开发任务调度 Agent，利用 CoT (思维链) 将复杂指令拆解为可执行的子目标序列。<br/>+ **VLA 模型微调**：在 **LeRobot** 环境下微调 ACT 与 OpenPI 模型，解决双臂协作中的动作平滑与环境适应问题。<br/>+ **闭环自愈**：设计反馈机制，当底层动作执行失败时，由 Agent 根据视觉反馈自动调整后续规划。<br/>+ **技术栈**：PyTorch, LeRobot, VLA, VLM, gRPC. | | |
| <font style="color:rgb(29, 29, 31);">具身智能 VLA 模型微调与部署平台（MLOps 驱动）</font> | + **<font style="color:rgb(29, 29, 31);">背景</font>**<font style="color:rgb(29, 29, 31);">：为 Aloha 机械臂开发通用操作策略，需支持语言指令 → 动作序列生成。</font><br/>+ **<font style="color:rgb(29, 29, 31);">行动</font>**<font style="color:rgb(29, 29, 31);">：</font><br/>    - <font style="color:rgb(29, 29, 31);">基于 </font>**<font style="color:rgb(29, 29, 31);">Qwen2-VL-2B-Instruct</font>**<font style="color:rgb(29, 29, 31);">，新增 201 维分类头作为 Critic，用于 RL 价值估计；</font><br/>    - <font style="color:rgb(29, 29, 31);">使用 </font>**<font style="color:rgb(29, 29, 31);">LoRA（r=16）</font>**<font style="color:rgb(29, 29, 31);"> 微调视觉-语言-动作对齐层，target_modules 覆盖 attention 与 MLP；</font><br/>    - <font style="color:rgb(29, 29, 31);">构建 </font>**<font style="color:rgb(29, 29, 31);">LeRobot + DVC + OSS</font>**<font style="color:rgb(29, 29, 31);"> 数据管理 pipeline，支持轨迹版本控制；</font><br/>    - <font style="color:rgb(29, 29, 31);">通过 </font>**<font style="color:rgb(29, 29, 31);">Airflow + K8s</font>**<font style="color:rgb(29, 29, 31);"> 编排训练任务，模型经 </font>**<font style="color:rgb(29, 29, 31);">TensorRT-LLM</font>**<font style="color:rgb(29, 29, 31);"> 优化后部署至 </font>**<font style="color:rgb(29, 29, 31);">Triton</font>**<font style="color:rgb(29, 29, 31);">；</font><br/>    - <font style="color:rgb(29, 29, 31);">通过 </font>**<font style="color:rgb(29, 29, 31);">FastAPI 桥接 ROS Noetic</font>**<font style="color:rgb(29, 29, 31);">，实现低延迟策略执行（<50ms）。</font><br/>+ **<font style="color:rgb(29, 29, 31);">成果</font>**<font style="color:rgb(29, 29, 31);">：Sim 成功率提升 32%，支持 10+ 种 household 任务泛化。</font> | | |
| <font style="color:rgb(29, 29, 31);">云原生 MLOps 基础设施搭建</font> | + **<font style="color:rgb(29, 29, 31);">背景</font>**<font style="color:rgb(29, 29, 31);">：公司缺乏统一 AI 开发平台，模型迭代效率低。</font><br/>+ **<font style="color:rgb(29, 29, 31);">行动</font>**<font style="color:rgb(29, 29, 31);">：</font><br/>    - <font style="color:rgb(29, 29, 31);">基于 </font>**<font style="color:rgb(29, 29, 31);">Kubernetes</font>**<font style="color:rgb(29, 29, 31);"> 部署 </font>**<font style="color:rgb(29, 29, 31);">Airflow</font>**<font style="color:rgb(29, 29, 31);">，集成 </font>**<font style="color:rgb(29, 29, 31);">Docker Operator</font>**<font style="color:rgb(29, 29, 31);"> 与 </font>**<font style="color:rgb(29, 29, 31);">K8sPodOperator</font>**<font style="color:rgb(29, 29, 31);">；</font><br/>    - <font style="color:rgb(29, 29, 31);">实现 </font>**<font style="color:rgb(29, 29, 31);">自动化数据同步 DAG</font>**<font style="color:rgb(29, 29, 31);">：本地 Aloha 数据 → 阿里云 OSS（通过 rsync + SSH）；</font><br/>    - <font style="color:rgb(29, 29, 31);">构建 </font>**<font style="color:rgb(29, 29, 31);">模型训练模板</font>**<font style="color:rgb(29, 29, 31);">：支持 VLM/VLA/SFT/RLHF 多种任务；</font><br/>    - <font style="color:rgb(29, 29, 31);">配置 </font>**<font style="color:rgb(29, 29, 31);">Prometheus + Grafana</font>**<font style="color:rgb(29, 29, 31);"> 监控 GPU 利用率、推理延迟、任务失败率。</font><br/>+ **<font style="color:rgb(29, 29, 31);">成果</font>**<font style="color:rgb(29, 29, 31);">：训练任务上线周期从 3 天缩短至 2 小时，资源利用率提升 40%。</font> | | |
| 工作经历 | | | |
| 2021-06-2022-06 | 百威有限公司[BuTech] | 算法工程师 |  |
| 售点推荐 | **项目名称：**POC推荐<br/>**项目描述：**根据客户端的实时信息，推荐周边存在潜在商业价值的线下售点.<br/>**项目职责：**构建推荐系统的召回模块，并利用LightGBM对召回的数据进行排序.<br/>**项目业绩：**从0到1实现项目的上线与维护，提高线下销售的拜访效率. | | |
| | | | |
| 用户评论分析 | **项目名称：**舆情监控<br/>**项目描述：**第三方提供国内电商平台关于公司商品的用户评论信息，利用这些数据，完成舆情的监控.<br/>**项目职责：**清洗数据，并利用基于Bert模型的迁移学习，完成对评论的情感分析.<br/>**项目业绩：**将识别准确率提高2.7%，通过对用户评论的分析，改良公司的产品设计，并提高线上渠道的用户体验. | | |
| | | | |
| 2020.04-2020.10 | 中国船舶集团 | 算法工程师（实习） | |
| 图像识别 | **项目名称：**海上船舶识别<br/>**项目职责：**利用深度学习构建识别模型，并容器化部署到线上.<br/>**项目业绩：**利用基于ImageNet的预训练模型及图像的数据增强，将识别准确率提高3.2%. | | |
| 资格证书 | | | |
|  | 计算机三级 | 英语六级 | <font style="color:#8C8C8C;"></font> |
| 兴趣爱好 | | | |
| 羽毛球，跑步. | | | |
| 自我评价 | | | |
| 热爱技术，抗压能力强. | | | |




