# 生存日语（基于 Paul Nation词表）| Survival Japanese (Chinese Edition)

本牌组旨在为日语初学者及赴日旅行者提供最核心、最基础的日常交流词汇。  
牌组内容基于新西兰惠灵顿维多利亚大学（Victoria University of Wellington）名誉教授 Paul Nation 整理的“生存日语（Survival Japanese）”词表制作，并将原始释义进行了中文本地化编译。  

为适应现代的实际需求，本牌组在 Paul Nation 原版词表的基础上会进行极小幅度的微调与优化。  
例如：删除了原表中的疑似过时的“一份英文报纸（an English newspaper）”，并补充了几个现代环境下的基础生存词汇（如“Wi-Fi”、“转换插头”等）。  
* 具体的版本更新与词汇增删记录，请参阅本仓库的 [Releases](https://github.com/ramen-curator/survival-japanese-anki-zh/releases) 页面。

## 获取与安装

* **直接下载**：您可以在本仓库的 Releases 中下载最新版的 `.apkg` 文件，或直接通过 [AnkiWeb 共享页面](https://ankiweb.net/shared/info/768197273) 下载。
* **安装方法**：下载 `.apkg` 文件后，双击或在 Anki 桌面端选择“导入文件”即可。

## 关于“生存词汇”

“生存词汇”这一概念源于 Paul Nation 的语言学研究，其核心理念是：在完全陌生的外语环境中，学习者可以通过掌握极少量的核心高频词组及表达方式，快速建立基础的沟通与生存能力。

* **关于该概念的理论基础**
  * 原始文献请参阅：[The concept of a survival vocabulary](https://www.wgtn.ac.nz/lals/resources/paul-nations-resources/paul-nations-publications/publications/documents/foreign-language_1125.pdf) 
  * 中译版则参阅：[学语言你需要知道什么](https://github.com/ramen-curator/nation-foreign-language-guide-zh)
* **原始日文生存词表来源**：[Survival Japanese (PDF)](https://www.wgtn.ac.nz/lals/resources/paul-nations-resources/vocabulary-lists/survival-vocabulary-lists/survival-japanese.pdf)

## 仓库文件说明

本仓库开放了牌组的底层数据，方便开发者或语言学习者进行二次编辑与纠错：

* `Survival_Japanese_Chinese_Edition.apkg`：Anki 牌组打包文件，供普通用户直接导入使用。
* `Survival_Japanese_Chinese_Edition.tsv`：制表符分隔的纯文本源数据。包含了卡片的正面内容与带有 HTML 代码的背面内容，可使用 Excel 或文本编辑器打开。

## 卡片格式说明

卡片背面包含日文汉字，并使用 HTML 代码（`<ruby>` 标签）进行了假名标注，以确保发音准确。
* *注：在 AnkiWeb 网页版的 Sample 预览处，格式遭到平台简化，无法正确显示注音效果。实际下载并导入 Anki 软件后，注音将正常显示。*

### 格式参考

* 卡片正面：中文语境提示 + 英文参考。例如：“我懂 / 我明白”（I understand）怎么说？
* 卡片背面：日文表达 + 假名注音。例如：分(わ)かります

## 勘误与反馈

如果在学习过程中发现任何错别字、假名标注错误或翻译不准确的地方，欢迎通过 GitHub 提交 [Issues](#) 或发起 Pull Request 进行修正。

## 版权与许可声明 (License & Attribution)

本牌组中的底层词汇数据及理论框架来源于 Paul Nation 教授提供的公开资源。根据原网站的授权说明，本牌组采用 **知识共享署名-相同方式共享 4.0 国际许可协议（CC BY-SA 4.0）** 进行分发。牌组内新增的参考图片均来源于 Wiki 平台，遵循 CC 兼容协议或属于公有领域。

* **Original Resources**: [Paul Nation's resources](https://www.wgtn.ac.nz/lals/resources/paul-nations-resources)
* **Disclaimer**: This Anki deck is a derived bilingual (Chinese-English) version based on Paul Nation's "Survival Japanese" list. It is freely shared for educational purposes under the Creative Commons Attribution-ShareAlike 4.0 license.
