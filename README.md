# AI 穿衣（`ai-dressing`）

> 本地 Windows 目标路径：`D:\Projects\ai-dressing`  
> 远程 Linux 沙盒路径：`/home/antigravity/projects/ai-dressing`  
> 关联系统：通过只读契约与事件接口与「晓柚 ROS 2.0 / 自动化营销（`marketing-automation`）」解耦协作

## 项目定位

面向服装零售品牌的 **AI 穿衣与智能搭配平台**，围绕「**个人电子衣橱 + 每日智能穿搭 + 逛商城即时 AI 试穿**」构建高复访、高连带的会员体验与转化闭环。

## 子项目规划

| 子项目目录 (`apps/`) | 中文名称 | 核心定位 | 状态 |
| :--- | :--- | :--- | :--- |
| `member-ai-styling` | **会员端 AI 穿搭** | 面向 C 端会员的电子衣橱、每日智能穿搭、浏览商城即时 AI 试穿、人物形象双轨（自传/平台后台配置 AI 形象）与私域触达转化闭环 | 架构设计中 |
| *(预留)* `guide-ai-styling` | 导购端 AI 穿搭 | 赋能门店/企微导购为 VIP 客户一键生成搭配方案与试穿效果图 | 规划中 |
| *(预留)* `studio-ai-model` | 商品 AI 模特棚拍 | 面向商品企划/运营的商品平铺图转多体型 AI 模特上身图 | 规划中 |

## 目录结构

```text
ai-dressing/
├── apps/
│   └── member-ai-styling/     # 首期子项目：会员端 AI 穿搭
│       ├── docs/              # 架构设计、需求规范、接口契约
│       ├── src/               # 业务源码（架构确认后初始化）
│       ├── tests/             # 自动化测试
│       └── README.md
├── packages/                  # 后续跨子项目复用的 AI 试穿网关、穿搭引擎、ROS 集成 SDK
└── README.md
```
