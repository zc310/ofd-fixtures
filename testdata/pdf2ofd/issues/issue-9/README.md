# PDF 简单字体字形映射回归

`repro.pdf` 来自 [ofd issue #9](https://github.com/zc310/ofd/issues/9)，
原始附件为 [repro.pdf](https://github.com/user-attachments/files/36306470/repro.pdf)。
样本是合成文档，用于验证单字节字体的恒等 format-0 cmap 与 ToUnicode 产生歧义时，
PDF 转 OFD 能否保留正确的数字字形和文字。

报告者说明，内嵌字体基于 Go 官方 Go-Medium 字体，重新排列字形和 cmap；
Go 字体采用 [Go 项目的 BSD 许可](https://go.dev/LICENSE)。PDF 样本自身的许可
未在报告中明确指定。
