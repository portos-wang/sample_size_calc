# SampleSizeCalc 发版流程

> 每次向 CRAN 提交新版本（bug 修复 / 新功能 / 适配新版 R）照此清单走。
> 模板已就绪：`cran-comments.md` 是上次发版验证过的底稿，改数字即可。

## 0. 是否需要发版？

- 只有实质变更才提交：修 bug、新功能、或收到 CRAN 的 R 版本适配邮件
- CRAN 不要求定期更新；小修小补攒一批再发，别频繁刷版本
- 每次 R 出大版本前，CRAN 用 R-devel
  重查所有包；会挂的话会收到邮件并给修复窗口

## 1. 版本号（CRAN 只要求比上次大）

| 变更类型           | 版本          |
|--------------------|---------------|
| 只修 bug           | 3.1.3 → 3.1.4 |
| 新功能（向后兼容） | 3.1.3 → 3.2.0 |
| 破坏性 API 变更    | 3.1.3 → 4.0.0 |

## 2. 更新元数据

`DESCRIPTION`：`Version:` 改为新版本（如需用新 R 的 API，同时提高
`Depends: R (>= x.y)` 并验证）

`NEWS.md`：顶部加 `# SampleSizeCalc <新版本>` 段落（CRAN 会看这个，也进
`news(package=...)`）

## 3. 文档与构建

``` powershell
# 重新生成文档（改了函数签名/参数必做）
Rscript -e "roxygen2::roxygenize('D:/Coding/R_packages/Sample_Size_Calc')"

# 构建
R.exe CMD build D:/Coding/R_packages/Sample_Size_Calc
```

## 4. 本地完整检查

``` powershell
R.exe CMD check --as-cran SampleSizeCalc_<新版本>.tar.gz
```

- 目标状态：0 errors / 0 warnings / 0 notes
- “Insufficient package version” WARNING 属预期（本地版本 \> CRAN
  已发布版本时不出现）

## 5. 提交前 1-2 天补多平台检查

``` r

devtools::check_win_release()   # win-builder 正式版
devtools::check_win_devel()     # win-builder R-devel，提前发现 R 升级会挂的问题
urlchecker::url_check()         # CRAN 会查包里所有链接的有效性
# 可选多平台：rhub::rhub_check()
```

## 6. 更新 cran-comments.md

版本号、检查日期、环境矩阵

check 结果数字（0/0/0）

本版主要变更摘要（对照 NEWS.md）

反向依赖现状（查法见第 8 节）

## 7. git 收尾

``` powershell
git add -A
git commit -m "release: v<新版本>"
git push
git tag -a v<新版本> -m "SampleSizeCalc <新版本> - CRAN release"
git push origin v<新版本>
```

## 8. 提交 CRAN

- 表单：<https://cran.r-project.org/submit.html> 上传 tarball， 把
  cran-comments.md 内容粘进 comments 栏
- 或一键：`devtools::submit_cran()`
- 反向依赖（目前为 0；哪天有了再跑）：
  `Rscript -e "db <- available.packages(repos='https://cloud.r-project.org'); rev <- rownames(db[grepl('SampleSizeCalc', db[,'Imports']) | grepl('SampleSizeCalc', db[,'Depends']) | grepl('SampleSizeCalc', db[,'Suggests']),]); cat(length(rev), '\n')"`
  有依赖时用 `revdepcheck::revdep_check()` 并把结果写进 cran-comments.md

## 9. 等待与上线后

- 自动检查通过 → 编辑人工批准 → 上线确认（一般 1-5 天）
- 上线后确认：[`available.packages()`](https://rdrr.io/r/utils/available.packages.html)
  里版本已更新
- 建 GitHub
  Release：`gh release create v<新版本> --title "..." --notes-file <NEWS 摘录>`
- CRAN 挂了要紧急修复时走同样的流程，邮件里说明 urgency

## 本地双平台 check 的替代方案（2026-12 验证过）

本机可跑 Windows + WSL Ubuntu 双平台完整 check（均需 –no-manual，本机无
TeX）：

``` powershell
# Windows
Start-Process R.exe -ArgumentList "CMD","check","--as-cran","--no-manual","--output-dir=...","<tarball>" -RedirectStandardOutput ...
# WSL（先装齐 Suggests 依赖，如 pmsampsize；在 WSL 原生文件系统上跑更快）
wsl -e bash -lc 'cd ~/check && R CMD check --as-cran --no-manual <tarball> > check.log 2>&1'
```

正式提交仍建议加 win-builder（第 5 节），覆盖 PDF 手册渲染。
