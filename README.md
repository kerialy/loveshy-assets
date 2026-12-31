# loveshy-assets

「阅读」App 的按需下载资源。App 安装包不包含这些文件；第一次查词或选择字体时从本仓库的 Raw 地址下载，之后保存在手机本地。

## 文件

| 文件 | 用途 | 大小 | SHA-256 |
| --- | --- | ---: | --- |
| `files/dictionary.lrd` | 离线汉语词典 | 10,982,430 B | `d17913e191b2d02e1932a104fef10050e2e33a389f0e8a5a329e5b81fddc0c18` |
| `files/SourceHanSans.otf` | 思源黑体 | 16,525,348 B | `f6d8f7c60bf9663f371c46311b4894434f45b03fe4ecae0905bf17b6240ea601` |
| `files/LXGWWenKai.ttf` | 霞鹜文楷 | 25,928,940 B | `2d73eea94ad808999d90c0000c239a84a33b09d4bc6ab6c5b8bbf1eda8a7fc8b` |

`assets-manifest.json` 内含固定下载地址、大小与校验值。App 在写盘前会完整校验 SHA-256。

## 许可

- 词典数据来自 [mapull/chinese-dictionary](https://github.com/mapull/chinese-dictionary)，MIT License，© 2021 码谱。
- 思源黑体来自 [Adobe Source Han Sans](https://github.com/adobe-fonts/source-han-sans)，SIL Open Font License 1.1。
- 霞鹜文楷来自 [LXGW WenKai](https://github.com/lxgw/LxgwWenKai)，SIL Open Font License 1.1。

许可原文见 `licenses/`。本仓库只托管 App 运行时资源，不包含 App 源代码。
