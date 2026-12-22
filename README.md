# FIT 工坊

-刷keep记录的好帮手

FIT 工坊是一款可离线使用的网页工具，内置青岛科技大学四方校区东山操场和崂山校区南苑操场路线。支持编辑 FIT 运动记录、导入和分享自定义路线，并按日期每天生成一份 FIT，打包为 ZIP 下载。

![FIT 工坊界面，显示崂山校区南苑操场及批量导出设置](assets/preview.png)

下载 `index.html` 后用浏览器打开即可使用。

[查看更新日志](CHANGELOG.md)

- 导入已有 FIT，逐条编辑字段，或对同类记录应用固定值和随机范围。
- 可选择青岛科技大学四方东山操场、崂山南苑操场，或导入自己的路线。
- 自定义路线支持带 GPS 的 FIT、GPX、GeoJSON 和 FIT 工坊分享 JSON。导出的分享文件可以在另一台设备上导入。
- 按北京时间选择开始和结束日期，每天生成一份 FIT，批量下载 ZIP。每日开跑时间可以设定随机范围。

导入数据和导出文件在本地浏览器内处理。路线地图数据来自 [OpenStreetMap 贡献者](https://www.openstreetmap.org/copyright)。

## 导入 Keep

### 1. 打开运动数据同步

在 Keep 的「我的」页面进入「全部数据」，点「运动数据同步」。

<img src="assets/keep-import/01-sync.jpg" width="300" alt="Keep 我的页面里的运动数据同步入口">

### 2. 进入文件导入

找到「运动数据文件导入」，点右侧的「去上传」。

<img src="assets/keep-import/02-upload.jpg" width="300" alt="运动数据同步页面中的去上传按钮">

### 3. 选择文件

点「选择文件」，上传单个 FIT 或装有多个文件的 ZIP。Keep 完成导入后，可在「数据中心」查看记录。

<img src="assets/keep-import/03-select-file.jpg" width="300" alt="Keep 数据文件导入页面的选择文件按钮">
