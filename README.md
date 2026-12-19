# Celeste 存档修改器

浏览器里直接改 Celeste（蔚蓝）存档：读取 `.celeste` / `SaveData` 文件、修改章节进度与金草莓、导出新存档。纯前端单页，文件不上传服务器。

在线：https://loopzlx.github.io/celeste-save-editor/

## 界面

- 单色 hairline 设计：深灰底 + 1px 细边框，只保留语义色（成功绿 / 失败红 / 提醒琥珀）
- 无渐变、无光晕、无投影；圆角统一 6–8px
- 提示条堆叠展示，带计时条，悬停暂停，左右甩动或 `Esc` 关闭
- 手机端 < 560px 自动单列，表格横向可滑
