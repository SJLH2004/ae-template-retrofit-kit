---
name: ae-template-retrofit-kit
description: AE 模板改造与出片验收：按配置批量替换文案/图片、重排时间轴、加调色层，并对成片做规格校验、分段节奏与色彩诊断（也可从成片逆向分析）。触发词：改 AE 模板、批量替换文案、片头改造、换图、调色、成片验收、规格校验、色彩诊断、ffmpeg 转码、成片反推。边界：仅接已有 .aep 模板或成片；从零建 MG 走 ae-mg-animation-kit；底层 ae_bridge.py 权威副本在 aftereffects-automation。
---

# AE 模板改造与出片验收工具链

把「拿到现成 AE 模板 → 改成自己的内容 → 渲出来 → 验收交片」脚本化。所有脚本命令行 + 配置文件驱动，**原模板文件永不被修改**（一律另存新工程）。

## 适用 / 不适用

- ✅ 教学/工作室批量改模板片头（换文案、换图、改时长）、交片前规格自检、零渲染调色、成片反推
- ❌ 纯创意决策；❌ **不能反推 .aep**（AE 不把图层/关键帧写进视频，只能反推分镜时间点/色彩/联系表/OCR 等复刻线索）

## 依赖

Windows + After Effects（实测 2023 / 23.5）；Python 3.9+（`requirements.txt`：opencv-python/numpy/pillow）；`ffmpeg`/`ffprobe` 在 PATH；AE 首选项勾「允许脚本写入文件和访问网络」。

## 流水线（命令速查）

```bash
python scripts/ae/ae_bridge.py                                   # 0 环境自检
python scripts/ae/probe_project.py --project 模板.aep --out probe.json   # 1 探结构
# 2 照 config/example_content.json 填配置
python scripts/ae/retrofit_project.py --src 模板.aep --save 新工程.aep --config content.json  # 3 改造
python scripts/ae/verify_project.py --project 新工程.aep --out verify.json                     # 4 回读校验
python scripts/qc/spec_check.py --video 成片.mp4 --expect 1920x1080@25 --min-duration 15      # 5 成片验收
python scripts/qc/segcheck.py --video 成片.mp4 --out-dir ./seg
python scripts/qc/colstat.py --frames-dir ./seg
```

成片逆向：`python scripts/qc/reverse_report.py --video 成片.mp4 --out-dir ./reverse --emit-config`

## 读什么（按需）

| 文件 | 什么时候读 |
|---|---|
| `docs/PITFALLS.md` | **动手前必读**：十几个实测坑（ES3 无 JSON、addSolid 层级、precomp startTime、中文路径、bat 必须 GBK） |
| `docs/WORKFLOW.md` | 完整流程与参数详解、零渲染调色、常驻服务 |
| `docs/VERIFICATION.md` | ffmpeg 全链路 / AE 只读探针的验证状态 |
| `config/example_content.json` | 配置模板 |

## 关键注意

- OCR 用 Windows 内置 OCR（`ocr_win.ps1`，零安装，横排印刷体有效；书法/竖排/水墨基本无效）。
- 零渲染调色：纯灰画面提饱和无效，要 `colorbalance` 按明度分区 + eq，再把配色写回工程（`add_grade_layer.py --mode gamma`）。
- 常驻服务（可选）：`scripts/ae/persistent/ae_daemon.py`，依赖 `app.scheduleTask`，AE 重启需重注入。
