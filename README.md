# 全焦段高速录像配置

**Xperia 1 III · Android 13**　0.1.1　|　MroSung

为 Xperia 1 III 的 16、24、70、105 mm 提供 Full HD 高速录像配置。

适配机型：XQ-BC72 国行，固件 61.2.G.0.72A。组件：`xperia_iii_cinema120`。

**[下载本地组装包](https://github.com/Mrosunn/Xperia-Camera-120fps/releases/download/v0.1.1/Xperia-Camera-120fps-0.1.1-kit.zip)** · [所需文件及版本校验](https://github.com/Mrosunn/Xperia-Camera-120fps/blob/v0.1.1/tools/REQUIRED.json)

此附件不能直接安装。下载同一发行页的 `assemble.py`，将自己持有的匹配文件放入 `deps` 目录，使用 Python 3 执行：

```text
python assemble.py Xperia-Camera-120fps-0.1.1-kit.zip deps output
```

组装只在电脑上进行，所有依赖及成品都要通过 SHA-256 校验，成功后安装 `output/Xperia-III-Cinema120-0.1.1.zip`。

## 功能

- 为主摄提供 Full HD 高速 HLG 配置，并支持其他三个焦段的高速录像。
- 本模块负责镜头配置，电影大师里的 120 fps 菜单由独立扩展提供。

## 使用

1. 用兼容的模块管理器安装 ZIP，重启手机。安装电影大师扩展后进入 Full HD 项目，按可选镜头选择采集帧率。
2. 如需拍照和录像算法，再安装三摄算法 0.3.2。回退时按照相反顺序停用并重启。

配套项目：[电影大师高速录像入口](https://github.com/Mrosunn/Xperia-CinemaPro-HFR) · [三摄拍照与录像算法](https://github.com/Mrosunn/Xperia-Camera-Algorithms)

本模块包含依固件匹配的相机配置，完整包用于个人恢复。

## 实机画面

**配套电影大师扩展启用后的高速采集选项**

<a href="docs/images/cinema.png"><img src="docs/images/cinema.png" alt="配套电影大师扩展启用后的高速采集选项" width="800"></a>
