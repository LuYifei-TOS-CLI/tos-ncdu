# ncdu for TerraMaster TOS

ncdu 是在终端运行的磁盘占用分析工具。本仓库发布 TOS 7 原生 Deb，支持 x86_64（amd64）及 aarch64（arm64）。

从 [Releases](https://github.com/LuYifei-TOS-CLI/tos-ncdu/releases) 下载对应架构的 Deb 和 SHA256SUMS，核对摘要后，在 TOS 应用中心选择手动安装。安装后在终端运行以下命令，即可只读查看指定目录的空间占用。TOS 的 superuser 用户可直接打开「终端」应用。

```sh
ncdu -r /要分析的目录
```

应用中心提供卸载入口。程序版本由 `ncdu --version` 显示，TOS 包版本末位是包装修订号。

## 隐私与来源

目录扫描在 TNAS 本地运行。扫描结果可以留在终端，也可以通过 ncdu 的导出选项保存到用户指定的位置。导出文件可能包含文件名和大小。

二进制取自 [ncdu 上游](https://dev.yorhel.nl/ncdu)，按 [soarpkgs](https://github.com/pkgforge/soarpkgs/tree/main/packages/ncdu) 的架构、版本和摘要固定。每个发布包附带上游许可文件。
