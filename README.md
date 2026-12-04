# Garment Design Studio

一个服务端支持多个终端的 AI 服装设计与仿真平台。从[文档中心](docs/README.md)进入开工前调研，或查看[当前 PRD](docs/product/prd/README.md)的产品范围和验收标准。

| 目录 | 职责 |
| --- | --- |
| [server/](server/) | 项目、设计版本、权限、分享与仿真任务的统一服务端 |
| [clients/web/](clients/web/) | 桌面和移动浏览器工作台 |
| [clients/ios/](clients/ios/) | iOS 客户端入口 |
| [clients/android/](clients/android/) | Android 客户端入口 |
| [shared/contracts/](shared/contracts/) | 各端与服务端共同遵循的数据和接口约定 |
| [shared/design-core/](shared/design-core/) | 裁片与拼缝校验、设计操作及可重复使用的测试用例 |
| [simulation/](simulation/) | 求解器适配与 M0 可行性验证 |
| [assets/](assets/) | 带版本与来源记录的基础裙版、人台和面料预设 |

新增终端时在 `clients/` 下增加同级目录，通过同一服务端读取项目和提交修改。终端负责编辑交互和结果展示，服务端校验基础版本、保存修订并管理访问权限。

开发从 M0 的四组裙版仿真开始，再接入 Web 手工编辑闭环。首版由响应式网页覆盖桌面和手机，两套原生客户端保留独立入口，按需启动。
