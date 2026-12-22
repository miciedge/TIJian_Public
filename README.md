<p align="center">
  <img src="assets/icon.png" width="112" alt="题鉴 · 山水书卷图标">
</p>
<h1 align="center">题鉴 · TiJian</h1>
<p align="center">在鸿蒙手机和平板上刷考研数学真题，也能把自己的试卷带进题库。</p>
<p align="center">
  <strong><a href="https://github.com/miciedge/TIJian_Public/releases/download/v1.6.0/TiJian-1.6.0-unsigned.hap">下载 TiJian-1.6.0-unsigned.hap</a></strong>　 · 　<a href="https://github.com/miciedge/TIJian_Public/releases/latest">最新版本</a>　 · 　<a href="https://github.com/miciedge/TIJian_Public/issues">反馈问题</a>
</p>
<p align="center">HarmonyOS 6.1 及以上　 · 　ARM64　 · 　未签名，需自行签名安装</p>

![题鉴平板题库，按年份查看数学一真题与原卷配图](assets/bank.png)

## 从一套真题开始

打开 **题库 → 年份与下载**，选择年份。数学一题包覆盖 2011–2026 年，共 362 题。下载后可以离线练习，应用启动时会联网检查题包更新。橙色年份可单独更新，也可以点「全部更新」。

| 练习场景 | 在题鉴里怎么做 |
| --- | --- |
| 找题 | 按年份或关键词筛选，在列表与瀑布流之间切换。平板宽屏可直接从左侧栏切换试卷。 |
| 导入试卷 | 从「我的导入」选择文档，预览题目并按提示核对题号。支持导入答案与解析。 |
| 修正识别结果 | 遇到公式错位或图形缺失，在原 PDF 上框选对应区域，直接用原图替换题干或解析。 |
| 做题与复习 | 有答案的选择题可判分、改选。没有答案时只记录选择。回到首页继续最近练习，或进入错题页复测。 |

## 应用截图

点击图片可查看原图。

<table>
  <tr>
    <td width="50%"><img src="assets/2026.png" alt="2026 年数学一瀑布流题库"><br><strong>按年选题</strong> · 预览题干与选项</td>
    <td width="50%"><img src="assets/figure.png" alt="速度曲线与选择题按钮"><br><strong>看图作答</strong> · 原卷曲线与独立选项</td>
  </tr>
  <tr>
    <td><img src="assets/import.png" alt="导入示例卷时逐题校对"><br><strong>导入校对</strong> · 保存前检查题目和答案</td>
    <td><img src="assets/formula.png" alt="含分段函数的填空题"><br><strong>填写答案</strong> · 查看分段函数与级数</td>
  </tr>
</table>

## 安装与升级

1. 从 [Releases](https://github.com/miciedge/TIJian_Public/releases) 下载以 `.hap` 结尾的附件。GitHub 自动生成的 ZIP 和 tar.gz 仅包含本仓库的介绍、截图与许可文件。
2. 使用自己的 HarmonyOS 开发者证书和适用于目标设备的签名配置，为 HAP 签名后安装。未签名包不能直接安装。
3. 覆盖升级请沿用原签名。卸载可能清除本机练习记录和导入内容，请先保留原始文档。

<details>
<summary>核对 v1.6.0 安装包</summary>

文件名为 `TiJian-1.6.0-unsigned.hap`，大小为 8,375,643 字节。请在签名前核对 SHA-256。

```text
1f9303671a03b7f9eaf4adf2a73eb76510bad04c3b1d0432dc034d2a315f5374
```
</details>

## 导入与隐私

文字版 PDF 可以在本机提取文字。扫描件或复杂排版可选择 MinerU 云端识别，确认上传后，所选文件会发送给第三方服务。请勿上传敏感文档。识别结果可能有误，建议对照原卷检查公式、图形和题号。

如需[报告错题或显示异常](https://github.com/miciedge/TIJian_Public/issues/new)，请注明应用版本、系统版本、年份和题号。公开反馈前请遮挡个人信息、文件名和令牌。

## 使用许可

本仓库提供题鉴的安装包与使用说明，不提供应用源码。仅限个人非商业使用，允许自行签名安装。推荐给他人时，请分享[本仓库链接](https://github.com/miciedge/TIJian_Public)，不要另行上传安装包。

[使用许可](LICENSE) · [第三方声明](notices/) · [数学一题包](https://github.com/miciedge/TiJian-packs/releases/latest)
