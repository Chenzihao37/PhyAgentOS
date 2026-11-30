# Data Collection-PCL 快速启动

Data Collection-PCL 通过 Agent 和 Forge 生成 Isaac Sim 场景，调用机器人技能并记录实测轨迹。本教程使用 `0.9.122` 的工厂取盘流程，量子一号通过仿真辅助挂持抬升托盘，随后按本次轨迹导出 MP4。

## 1. 准备环境

按 [PhyAgentOS Quickstart](../../README_zh.md#quick-start) 安装 Core 并配置 Agent 的模型服务。使用 Core 1.2.0、Forge 1、Dora 0.4.1 和 Linux x86_64。取盘和录制需要 NVIDIA GPU、Isaac Sim、机器人控制器及对应场景资产。Node 的 Python 3.12 环境和宿主配置见 [PCL 部署指南](https://github.com/Chenzihao37/data-collection-pcl/blob/71768c95a6617a9715bcd9ad66e05c1c4d29dfec/data_collection_pcl/skill_bundle/PUBLISHING_zh.md)。

## 2. 安装 Skill 和 Node

从 [0.9.122 版本条目](https://paos-resource-platform.dev.x-era.com/v1/skills/data-collection-pcl?version=0.9.122) 的 `download_url` 获取归档。Core 按包内锁定的制品 ID 和 SHA-256 取得三个 Node。

```bash
paos skill install ./data-collection-pcl-0.9.122.tar.gz --local --yes
paos skill inspect data-collection-pcl
paos forge-node verify data-collection-pcl a42_gateway
paos forge-node verify data-collection-pcl a42_provider
paos forge-node verify data-collection-pcl isaac_scene_provider
```

在 Core 数据目录的 `deployments/data-collection-pcl/runtime.env` 填入当前机器的路径。默认数据目录为 `~/.PhyAgentOS`。Robot Node 和 Scene Node 通过配置的目录交换校验后的场景和实测轨迹。

## 3. 构建场景、执行与录制

```bash
paos skill start data-collection-pcl --profile native-quanta-scene
paos skill status data-collection-pcl
paos agent -m '构造一个工厂场景，放入量子一号机器人，让它走过去抓取托盘，输出本次执行的 MP4。'
paos skill stop data-collection-pcl
```

核对场景的依赖与承托校验、量子一号持盘停稳结果，以及 MP4 中记录的源调用 ID 与轨迹 SHA-256。需要先单独验收场景生成时，可启动 `scene-review` profile 并要求 Agent 构建和校验一个工厂或家居场景。
