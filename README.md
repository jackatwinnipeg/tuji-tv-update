# 兔叽爱追剧 · 更新

电视盒子上的「兔叽爱追剧」每次打开都会读这个仓库：

- **update.json**：最新版本号和下载地址。有新版本时应用会弹框提示更新。由 `tools/publish-update.sh` 自动修改，不要手动改。
- **Releases**：每个版本的安装包。
- **sources.json**：自己的片源清单，盒子每 6 小时同步一次。在 GitHub 网页上编辑保存即可。
  - `sources` 放点播源（Apple CMS 接口，如 `https://example.com/api.php/provide/vod`）
  - `liveSources` 放直播源（M3U 地址）
  - 每条写 `{"name": "名字", "url": "地址"}`。在应用里删掉的源不会被加回来。

应用基于 [LibreTV-App](https://github.com/wangshaojie/LibreTV-App)（AGPL-3.0）改版。
