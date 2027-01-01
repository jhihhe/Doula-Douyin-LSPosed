# GIF 编码器来源与许可

第一方 GifWriter 与验证工具维护者：@Jhihhe。上游算法作者署名保持原样，不冒称第一方原创。

## 来源和许可

固定 Glide commit `0ce6a53ee0a5df4441f74f29ef6ebf4d1763d266`：

- `NeuQuant.java`：Anthony Dekker 的 NEUQUANT，Java port K Weiner；源码及 LICENSE 的授权与版权声明完整保留。
- `LZWEncoder.java`：Kevin Weiner 经 Jef Poskanzer / J. M. G. Elliott 等来源改编，文件内原作者说明完整保留。
- 原始 `third_party/gif_encoder/LICENSE` 已逐字复制；不能把这两个文件误写成整仓统一 Apache2。历史 LZW 说明也未删除。
- 两个算法只改 package 为 `io.github.jhihhe.doula.gif`，避免与宿主类冲突；没有改算法。原始 URL、上游及 staging SHA256 见 `SOURCE.json`。

上游：[目录](https://github.com/bumptech/glide/tree/0ce6a53ee0a5df4441f74f29ef6ebf4d1763d266/third_party/gif_encoder)、[LICENSE](https://github.com/bumptech/glide/blob/0ce6a53ee0a5df4441f74f29ef6ebf4d1763d266/third_party/gif_encoder/LICENSE)。

Doula 4.2.2 另含基于上述实现的 Rust 版本，由 @Jhihhe 维护。上游版权与授权条款保持不变。
