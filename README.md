TriTex · 原生网格上的逐面纹理 VAE 与纹理生成
=============================================

**在线页面：https://caesarrwang.github.io/tritexture/overview.html（总览） · https://caesarrwang.github.io/tritexture/（Round P 报告）** — 本地预览直接用浏览器打开各 `.html`（3D 查看器需要通过 http 访问，可 `python -m http.server`）。

快速导航
--------

| 页面 | 内容 | 实验时间 | 最近更新 |
|---|---|---|---|
| [项目总览（展示页）](https://caesarrwang.github.io/tritexture/overview.html) | 一页看完整个项目：方法、六个阶段的主结论、交互式 3D 对比、各报告页面的导航 | 2026-10-11 → 进行中 | 2026-11-12 |
| [Round P：Objaverse 全规模基线](https://caesarrwang.github.io/tritexture/index.html) | 从 2.3 万双鞋扩展到 Objaverse 12 万个物体；误差诊断；GT / 重建 / 均值 3D 对比 | 2026-10-11 → 10-14 | 2026-10-27 |
| [Round Q 续：表 latent](https://caesarrwang.github.io/tritexture/roundq.html) | latent 丢面内细节的机制定位；表 latent 设计与全规模结果 | 2026-10-14 → 10-17 | 2026-10-19 |
| [旧模型探索：采样密度](https://caesarrwang.github.io/tritexture/oldmodel.html) | 输入点 / 监督点 / 大面切分的 10k 步对照 | 2026-10-19 → 10-26 | 2026-10-27 |
| [纹理 VAE 汇报](https://caesarrwang.github.io/tritexture/vae.html) | 注意力 latent 与表 latent 的架构对照与汇总结果 | 2026-10-19 → 10-20 | 2026-10-20 |
| [微调对照与 PBR VAE](https://caesarrwang.github.io/tritexture/ftpbr.html) | 微调对照 A–E；5 通道 PBR VAE 100k → 300k；TRELLIS.2 对比；推理时加密锚点 / 细分；latent 作用范围；KL 权重对照 | 2026-10-23 → 进行中 | 2026-11-12 |
| [纹理 DiT](https://caesarrwang.github.io/tritexture/dit.html) | 表 latent 上的扩散 transformer：面间一致性、图像条件 | 2026-10-17 → 10-20 | 2026-10-20 |
| [渐进分辨率 VAE](https://caesarrwang.github.io/tritexture/prog.html) | 大面切分阈值五档从 1/1024 逐步细化到 1/65536，每档末尾的交互式 3D 对比 | 2026-11-22 → 12-08（已停止） | 2026-12-08 |
| [形状分支对照](https://caesarrwang.github.io/tritexture/shape.html) | 给纹理 VAE 加 shape token 的三种接法（NaTex / 解码端融合 / Lafite 共享编码器）与对照组；诊断与交互式 3D 对比 | 2026-11-13 → 11-15 | 2026-12-09 |

TriTex 把纹理表示为三角网格每个面上的格点颜色（不展 UV、不烘焙多视角图），用一组落在表面上的 latent token 读写。这个仓库是实验报告站：每个页面对应一个阶段的实验，含训练曲线、定量表、three.js 交互式 3D 对比和细节裁剪。页面之间按时间和依赖关系排列如下，建议按顺序读；只看结论可以直接看 `ftpbr.html` 的第 1 节。

内容
----

按阅读顺序（也是实验的时间顺序）。表中的实验时间取自各页正文记录的日期和首次提交日期，最近更新是该页文件的最后一次提交：

*   **[项目总览](https://caesarrwang.github.io/tritexture/overview.html)** — `overview.html` — 展示页：一句话概括与流程图、方法要点、六个阶段各一个主结论数字、5 通道 PBR VAE 的完整训练曲线与最终模型一览、同一 mesh 上四个模型的交互式 3D 对比、各报告页面的导航、局限与下一步。
*   **[Round P：Objaverse 全规模基线](https://caesarrwang.github.io/tritexture/index.html)** — `index.html` — 把纹理 VAE 从 2.3 万双鞋扩展到 Objaverse 12 万个物体（4 节点 × 4 × H100，10 万步）。数据筛选、训练曲线、按面类型的误差诊断、GT / 重建 / 逐面均值的同屏 3D 对比，以及 Round Q 对高频瓶颈的定位。
*   **[Round Q 续：表 latent](https://caesarrwang.github.io/tritexture/roundq.html)** — `roundq.html` — 把"latent 为什么丢面内细节"追到机制层面（排除 → 定位 → 构造），据此把 latent 从 8192 个注意力向量改成按锚点、槽位、角点组织的表。小规模验证与全规模结果（held-out 25.89 → 28.83 dB）。
*   **[旧模型探索：采样密度](https://caesarrwang.github.io/tritexture/oldmodel.html)** — `oldmodel.html` — 注意力 latent 的旧模型是否被每面 28 个采样点、每步 8 个监督点限制：加大输入点、监督点、递归切分大面，各训 10k 步对照；200k 模型在切分网格上的推理。
*   **[纹理 VAE 汇报](https://caesarrwang.github.io/tritexture/vae.html)** — `vae.html` — 注意力 latent 与表 latent 的架构对照与汇总结果（held-out 24.73 → 32.43 dB），按面数分档、3D 渲染 PSNR、推理时改锚点上限、KL 权重与 latent 信息量，交互式 3D / 多视角 / 细节裁剪三种定性对比。
*   **[微调对照与 PBR VAE](https://caesarrwang.github.io/tritexture/ftpbr.html)** — `ftpbr.html` — 目前最活跃的页面。单变量微调对照 A–E；5 通道（albedo + 金属度 + 粗糙度）PBR VAE 从头训 100k，续训到 200k（放开坍缩通道的 KL、加 EMA）再到 300k（去掉 KL 和后验采样）；与 TRELLIS.2 纹理 VAE 的同口径对比；推理时加密锚点、按纹理细分面；单个 latent token 的作用范围可视化；KL 权重对照。
*   **[纹理 DiT](https://caesarrwang.github.io/tritexture/dit.html)** — `dit.html` — 在表 latent 上训练扩散 transformer：无条件生成的面间一致性问题（"迪斯科球"）、图像条件接入、12 个版本的迭代与全规模训练状态。
*   **[渐进分辨率 VAE](https://caesarrwang.github.io/tritexture/prog.html)** — `prog.html` — 同一 PBR VAE 从零开始在五档切分阈值上逐步训练（看图升档），与全程 1/65536 的主运行按步数和训练小时对比；每个展示案例一个 3D 查看器，并排五档末尾的模型。
*   **[形状分支对照](https://caesarrwang.github.io/tritexture/shape.html)** — `shape.html` — 在 C5VAE 上加一路只看几何的形状 token（query / fuse / share 三种接法）与对照组同配方训练 1 万步：重建数字、形状 token 的诊断（是否分担几何、能否预测纹理）、每个展示案例一个 3D 查看器并排四组。

每页顶部有一条固定的导航栏：左侧“仓库主页 · 总索引”回到本 README，中间按阅读顺序列出六个页面并高亮当前页，右侧“上一篇 / 下一篇”。导航栏第二行是本页各节的跳转按钮，随滚动高亮当前节；每节的锚点固定为节号（`#s3`、`#s3-8`），可以直接链接到某一节，例如 [ftpbr.html#s3-3 定量结果](https://caesarrwang.github.io/tritexture/ftpbr.html#s3-3)、[#s3-8 续训到 300k](https://caesarrwang.github.io/tritexture/ftpbr.html#s3-8)、[#s3-12 KL 权重对照](https://caesarrwang.github.io/tritexture/ftpbr.html#s3-12)。页面里的数字都由生成脚本从训练产物（`metrics.jsonl`、评测 json）实时读出，不是手填的。

目录
----

    overview.html         项目总览（展示页）
    index.html            Round P 报告（入口）
    roundq.html           Round Q 续：表 latent
    oldmodel.html         旧模型采样密度探索
    vae.html              纹理 VAE 汇报
    ftpbr.html            微调对照与 PBR VAE
    dit.html              纹理 DiT
    prog.html             渐进分辨率 VAE
    shape.html            形状分支对照
    shape/                形状分支页的渲染对比图
    cases/<uid>/          交互式 3D 对比用的资产：几何 .glb、GT / 重建 / 基线贴图、锚点点云、切分网格、latent 影响图
    overview/             展示页的合成图
    ftpbr/ vae/ dit/ oldmodel/ roundq/   各页的静态图：训练曲线、多视角渲染、细节裁剪、架构图
    README.md             本文件

生成
----

页面由 TriTex 代码库 `outputs/report/` 下的脚本生成，每页一个：`build_overview_page.py`（overview）、`build_report.py`（index）、`build_roundq_page.py`、`build_oldmodel_page.py`、`build_vae_page.py`、`build_ft_pbr_page.py`、`build_dit_page.py`，公共样式、图表和 3D 查看器在 `report_common.py`。贴图和 3D 资产由 `scripts/cases_vis_pbr.py`、`scripts/bake_and_view.py`、`scripts/latent_influence_bake.py` 等烘焙到 `cases/`。重新生成某页只需在代码库根目录运行对应脚本，再提交本仓库。

引用
----

*   Deitke et al., *Objaverse: A Universe of Annotated 3D Objects*, CVPR 2023. https://objaverse.allenai.org/
*   Zhang et al., *3DShape2VecSet: A 3D Shape Representation for Neural Fields and Generative Diffusion Models*, SIGGRAPH 2023.
*   Microsoft, *TRELLIS.2*（其纹理 VAE 是 `ftpbr.html` 3.3b 节的对照基线）。https://github.com/microsoft/TRELLIS.2

3D 资产署名
-----------

交互式对比中的网格来自 Objaverse 1.0（Sketchfab 上传），以原始基色贴图、我们的重建和逐面均值基线展示；几何与贴图按原许可证再分发：

- `522f50cae5cc4a6c9a7fbd5b4e36bbbf` — SPIDERMAN PS4 DEMANDED BUNDLE — CC-BY-4.0 (http://creativecommons.org/licenses/by/4.0/)
- `6746867266f04bf5aed3b4f0a6df278c` — Soldier — CC-BY-4.0 (http://creativecommons.org/licenses/by/4.0/)
- `994aec4131c243dfa4cd2598e79eabaa` — WWII ambulance rétro futuriste — CC-BY-4.0 (http://creativecommons.org/licenses/by/4.0/)
- `ecbab41a56c24b7fa88203f415b56d5a` — Enternity Demon — CC-BY-4.0 (http://creativecommons.org/licenses/by/4.0/)
- `53bf4971eccb4d5dbe20db083919c44d` — Hello Neighbor: Hide and Seek - Tiger Aaron — CC-BY-4.0 (http://creativecommons.org/licenses/by/4.0/)
- `e610ab728a124989882c209d764f046d` — Miniature of a dancing mask — CC-BY-4.0 (http://creativecommons.org/licenses/by/4.0/)
- `1aac7b79651d4bad96e49c13d3a8975e` — Rippersnapper — CC-BY-4.0 (http://creativecommons.org/licenses/by/4.0/)
- `209865ec00284af5b34d3faa999e1baf` — Commander Shadowsun — CC-BY-4.0 (http://creativecommons.org/licenses/by/4.0/)
- `9a77cdf9dac043039d516fc3a764e8f5` — Dog — CC-BY-4.0 (http://creativecommons.org/licenses/by/4.0/)
- `60ef2e59ee2a492a9677c75b745cb9a1` — Bee — CC-BY-4.0 (http://creativecommons.org/licenses/by/4.0/)

许可证以 Objaverse 元数据记录为准，作者信息见 https://objaverse.allenai.org/。
