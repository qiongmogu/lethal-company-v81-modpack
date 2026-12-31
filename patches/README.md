# 增量补丁投放目录 (patches/)

将任意增量更新文件直接上传到此目录，队友打开安装器「在线增量更新中心」即可自动发现并一键更新：

- **`.zip` 压缩包**：按压缩包内相对路径（如 `BepInEx/plugins/...`、`BepInEx/config/...`）自动解压覆盖到游戏根目录。
- **`.dll` 文件**：自动下载并放入 `BepInEx/plugins/`。
- **`.cfg` 文件**：自动下载并放入 `BepInEx/config/`。

如需要删除旧文件或自定义更新说明，也可在根目录 `update_manifest.json` 中填写 `notes` 或 `components`。
