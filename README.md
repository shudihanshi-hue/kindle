# kindle 译本投递仓库

本仓库是神经科学英文教材**中译最终格式**的统一投递点（替代已停服的亚马逊推送邮箱）。

## 投递规范

- **只推最终格式**：`azw3` / `mobi` / `epub` / `pdf`。
- **不推脚手架**：翻译源 `.md`、工具链脚本（`.py`/`.css`/`.html`）、抽图 `figs/`、`source_en.txt` 等均不入库。
- **每本书一个子文件夹**，文件夹用"书名_作者"英文安全名；文件用中文书名命名，便于在 Kindle / GitHub 上识别。

## 目录

| 子文件夹 | 书名 | 作者 | 格式 |
|---|---|---|---|
| `Rhythms_of_the_Brain/` | 大脑节律 | György Buzsáki | azw3 / mobi / epub / pdf(A4) |
| `Biophysics_of_Computation_Koch/` | 生物计算学 | Christof Koch | azw3 / mobi / epub / pdf(A4) |
| `Ion_Channels_of_Excitable_Membranes_Hille/` | 离子通道 | Bertil Hille | azw3 / mobi / epub / pdf(A4) |

## 格式说明

- **azw3**：Kindle Paperwhite 3 主用（可回流，选"出版社默认"整屏铺满可读）。
- **mobi**：较老 Kindle 设备兜底。
- **epub**：中转 / 校验用（PW3 不支持原生 EPUB，需转 azw3）。
- **pdf (A4)**：打印 / 平板阅读用，固定版面。

## 推送方式

本地工作副本位于译稿项目内的 `_kindle_repo/`，配置 `http.sslBackend=openssl` 以兼容国内代理：

```bash
cd _kindle_repo
git add <子文件夹>/
git commit -m "add: 大脑节律 (Buzsáki) 最终格式"
git push -u origin main
```
