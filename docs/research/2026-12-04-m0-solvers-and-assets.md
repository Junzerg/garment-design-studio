# M0 A 字裙：选哪条求解路径，哪些资产可以随网页交付？

核查于 2026-12-04，对应 [PRD v0.1 的 M0](../product/prd/v0.1.md) 与[打样选择调研](2026-12-04-design-revisions.md)。本轮核对官方手册、源码许可和发布者元数据；下述性能与轮廓检查均为拟议实验。

**先验证 Blender 4.5 LTS 后台求解，网页加载稳定后的网格。** 固定人台与姿势，自己绘制两片式裙版，用两组自定低弹参数跑通四组对照。理由是可以独立检查缝合弹簧、腰部固定和布身碰撞，首轮也无需向浏览器交付求解器。若等待时间影响操作，再用同一组输入测试 Jolt 的浏览器路径。GarmentCode 的纸样表示值得参考，但其论文所用 Warp 分支有明确的非商业限制。

## 三条求解路径

| 方案 | 裁片与腰部支撑 | 人台碰撞 | 面料参数 | 如何接入网页，以及主要未知量 |
| --- | --- | --- | --- | --- |
| Blender Cloth | 将两片裁片置于身前、身后，按侧缝弧长配对离散顶点，在同一布料对象内添加不属于面的边作为缝合弹簧；腰线顶点组提供固定支撑。需自行实现采样、方向检查和二维边 ID 映射 | 固定人台设为碰撞对象，裙片启用对象碰撞；可另开自碰撞。碰撞距离、网格密度与缝合力会影响夹布、漂浮和开缝 | 顶点质量、拉伸、压缩、剪切、弯曲及阻尼；用面密度换算质量时须考虑每个顶点承担的面积，网格改变后复验 | 服务端后台进程逐帧求解并导出静态 GLB，前端旋转和切版；测进程启动、求解、导出和首次加载。头部界面不进入部署链。[缝合与固定](https://docs.blender.org/manual/en/4.5/physics/cloth/settings/shape.html) · [碰撞](https://docs.blender.org/manual/en/4.5/physics/cloth/settings/collisions.html) · [物性](https://docs.blender.org/manual/en/4.5/physics/cloth/settings/physical_properties.html) |
| GarmentCode + 专用 Warp 分支 | PyGarment 提供裁片、边和接口，管线由纸样和拼缝构造仿真网格，支持部位标签与附着约束。与原生平面纸样的对应关系最直接 | XPBD 管线加入服装与身体部位的碰撞处理；自换人台时须验证分区标签和初始位置 | 论文通过改变弯曲属性区分材料；配置支持布料和人台物性。论文中的布料类别不能直接映射到采购布样 | 按作者 Python 管线离线或服务端生成结果供网页读取；在线配置器不能据此推定浏览器本地可求解。专用分支限研究或评估，商业服务需换实现或取得授权。[运行说明](https://github.com/maria-korosteleva/GarmentCode/blob/main/docs/Running_data_generation.md) · [分支说明](https://github.com/maria-korosteleva/NvidiaWarp-GarmentCode/blob/main/README.md) · [论文](https://igl.ethz.ch/projects/GarmentCodeData/) |
| Jolt Physics + JoltPhysics.js | 软体支持边与弯曲约束。拟由应用层将侧缝对应点焊接或生成约束，固定腰线顶点；需验证缝线两侧弯折和边序，不具备已核实的制版级缝合工作流 | 软体与刚体形状交互。先把固定人台近似为静态碰撞体，比较简化前后臀侧轮廓；自碰撞与薄层精度列为待测 | 顶点逆质量、边柔顺度与弯曲约束可表达软硬差异；经纬方向、剪切和真实布料标定需另做映射 | 用官方 JS/WASM 绑定，在 Worker 内推进，网页接收顶点位置。实测 iOS Safari、Android Chrome 的加载、峰值内存和稳定时间；绑定是否暴露所需约束也要核对。[软体架构](https://github.com/jrouwe/JoltPhysics/blob/master/Docs/Architecture.md) · [浏览器绑定](https://github.com/jrouwe/JoltPhysics.js) |

## 软件许可按交付方式核对

| 软件 | 商用及再分发判断 | M0 处理 |
| --- | --- | --- |
| Blender | GPL 允许商业使用。只在自己的服务器运行并交付自行制作的网格，其程序许可不会自动覆盖输出作品。向客户交付含 Blender 二进制的容器或安装包，则需随分发满足 GPL 许可告知、对应源码提供等义务；输入资产仍各按其许可 | 优先用独立后台进程，网页只收结果；若以后交付私有化镜像，按实际打包版本核对整套二进制与依赖。[源码许可](https://github.com/blender/blender/blob/main/COPYING) · [Blender 许可说明](https://www.blender.org/about/license/) |
| GarmentCode / PyGarment 与其 Warp 分支 | 前者主库 MIT，允许商用、修改及再分发，复制实质部分要保留版权与许可。后者 NVSCL §3.3 对普通使用者仅授权非商业研究或评估；§3.1–3.2 对再分发、声明与衍生作品另设条件。服务端运行仍受用途限制。当前 NVIDIA Warp 主库的 Apache-2.0 不能覆盖这个分支的专有改动 | 可分别评估纸样代码与研究管线；若改用当前 Warp，须验证缝合、碰撞补充实现及依赖来源，不能假定直接替换可运行。[MIT 原文](https://github.com/maria-korosteleva/GarmentCode/blob/main/LICENSE) · [分支许可原文](https://github.com/maria-korosteleva/NvidiaWarp-GarmentCode/blob/main/LICENSE.md) · [当前上游](https://github.com/NVIDIA/warp) |
| Jolt 与 JS 绑定 | 核心和绑定均为 MIT，可商业使用、修改和再分发。发给浏览器的 JS/WASM 属于交付副本，分发包随附版权及许可声明 | 固定两者版本和实际构建产物，核对打包的第三方组件并保留对应声明。[核心许可](https://github.com/jrouwe/JoltPhysics/blob/master/LICENSE) · [绑定许可](https://github.com/jrouwe/JoltPhysics.js/blob/main/LICENSE) |

## 人台、裙版与面料分别选什么

浏览器可以取得 GLB 内的人台、裙片和纹理。即使分享页只有旋转按钮，也应按交付这些资产来选材。

| 资产与来源 | 商用、网页交付与仓库再分发 | 依据与待确认项 |
| --- | --- | --- |
| 人台首选：MakeHuman 核心基础人体，导出无纹理、固定姿势的网格 | 官方将核心资产发布为 CC0，允许商用、修改及再分发，包括把简化网格放进 GLB 或公开示例。生成工具有独立代码许可 | 只用能追溯到核心包的网格与形态；记录版本、资产名、导出比例和成品校验值。社区附件、服装、贴图另查。确认简化后腰围臀围仍匹配。[官方资产与代码许可](https://static.makehumancommunity.org/about/license.html) |
| 裙版首选：项目独立绘制的前后片 | 用自定基准尺寸和几何关系生成两片、两条侧缝、腰线及下摆。自行创作并持权时可商用和向浏览器交付；向第三方开放复用需明确授予何种许可 | 保留生成参数与原创来源记录；不描摹商业纸样。拟公开示例时由权利人明确资产授权，避免使用者把仓库可见性误解为再利用许可。[GitHub 对无许可证仓库的说明](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/licensing-a-repository) |
| 面料首选：自定两组无贴图低弹梭织示意参数 | 项目自行设定和编写的预设可随服务使用和向客户端交付，公开给他人复用时明确预设文件许可。只调整弯曲参数，其余因素固定，使用同色表面 | 分开记录物理量、单位、求解器系数及网格分辨率，命名为“较挺／较软示意”。若换用实测值，登记布样、测量方法及换算；第三方材质库需对参数文件和纹理分别核对分发权。[Blender 参数定义](https://docs.blender.org/manual/en/4.5/physics/cloth/settings/physical_properties.html) |
| 替代参考：GarmentCodeData v2 的现成裙样、人台和材料样例 | ETH 存档条目的权利字段明确为 CC BY 4.0，允许商业使用和再分发，包括修改；须适当署名、链接许可并标注修改。该结论针对存档许可范围，与主库 MIT、求解分支 NVSCL 各自独立 | 采用前定位确切归档文件及附带说明，确认人台和布料参数是否包含、是否另附第三方条款。人台模型的研究来源涉及 CAESAR，不能据此转发原始扫描或把数据集许可延伸到单独取得的模型。未逐文件确认前，先用上面三项组合。[ETH v2 条目](https://doi.org/10.3929/ethz-b-000690432) · [ETH 原始权利元数据](https://www.research-collection.ethz.ch/server/api/core/items/9d16a4da-0d30-4963-8842-af20fcf82899) · [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |

## 第一轮实验及切换条件

1. 固定同一个人台、姿势、腰部支撑、裙长、网格目标边长、时间步和相机。生成常规摆与宽摆，分别赋予较挺、较软两种预设。记录裁片和预设哈希，验证换布时纸样相同，改摆时腰线与材料相同。
2. 每组从初始裁片重新求解至少三次。分别记录侧缝最大间隙、人体穿透、稳定阶段腰部滑移和侧视轮廓，保存同机位图及设备、耗时。比较同组重跑波动和跨组差异；如果波动淹没差异，先调整求解稳定性。用对应布样复核以前只报告示意差异。
3. 记录启动、排队、求解、导出、传输和首帧时间；手机测旋转与切版流畅度。若几何质量通过而等待时间影响选版，再验证 Jolt 的端侧路径。若缝合或碰撞失败，先用相同分辨率和腰部约束定位原因，再考虑换求解器。
4. 对最终进入样例仓库、GLB 和部署镜像的文件逐项登记来源、版本、许可范围、署名与修改说明。尚待实际确认的是具体人台文件、原创示例的对外许可、两块实物布的标定、求解精度和真机成本。本次未引入第三方资产或运行求解实验。
