# 每次都不同 · 《死亡回归》的程序化世界布局

[打开中文 H5 讲义](https://9nekocat.github.io/returnal-gdc-2022-zh/)

Ethan Watson 在 GDC 2022 编程专场分享了 Housemarque 的关卡制作与加载方案。这份非官方简体中文讲义按原 PDF 的 96 页编排，结合讲者备注与现场内容重新整理。图解均为重绘示意，展示相应机制，示例数据不代表游戏实测结果。

## 阅读与对照

用左右方向键或在手机上左右滑动翻页。按 `/` 可以搜索术语、正文或原页码。每页地址都可以单独分享。

| 主题 | 入口 |
| --- | --- |
| 开局五秒的加载顺序 | [第 10 页](https://9nekocat.github.io/returnal-gdc-2022-zh/#p10) |
| 重叠检测与回退 | [第 23 页](https://9nekocat.github.io/returnal-gdc-2022-zh/#p23) |
| 模板牌组 | [第 28 页](https://9nekocat.github.io/returnal-gdc-2022-zh/#p28) |
| 流送与引用计数 | [第 49 页](https://9nekocat.github.io/returnal-gdc-2022-zh/#p49) |
| C++ 空间查询 | [第 57 页](https://9nekocat.github.io/returnal-gdc-2022-zh/#p57) |
| 离线生成与布局池 | [第 85 页](https://9nekocat.github.io/returnal-gdc-2022-zh/#p85) |
| 七组现场问答 | [第 95 页](https://9nekocat.github.io/returnal-gdc-2022-zh/#p95) |

点击页面中的“对照录像”，选择自己电脑上的完整 MP4 和可选的简中 SRT 或 VTT，即可定位到相应讲解。播放器只在本地读取文件，不会上传。时间以 GDC 完整录像为基准，包含片头。

## 来源

原讲题为 *Never The Same Twice: Procedural World Handling in 'Returnal'*。可查阅 [GDC Vault 官方录像](https://www.gdcvault.com/play/1028093/Never-The-Same-Twice-Procedural) 和 [配套讲义](https://www.gdcvault.com/play/1027651/Never-The-Same-Twice-Procedural)。

原演讲、讲义和游戏相关权利归各自权利人所有。本仓库只包含独立网页和说明，未托管录像、字幕文件或原 PDF。
