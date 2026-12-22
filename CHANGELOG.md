# 更新日志

## 2026-12-22

### 终点外偏支持固定值和随机范围

- 「终点外偏距离」默认 3 米，可指定 0–6 米，0 米关闭外偏。
- 设置随机范围后，每份 FIT 独立抽取一个偏移量。预览使用区间中值。
- 对应提交 [`7c6f187`](https://github.com/R3DFLA/fit-workshop/commit/7c6f187184f223a1c7ddd426c65f042c13671b23)。

### 末段轻微弯出跑道

- 新建操场活动在最后一小段平滑地向外侧弯出。同一条轨迹用于预览和 FIT 导出。
- 对应提交 [`e580834`](https://github.com/R3DFLA/fit-workshop/commit/e580834f71c96dc31f6ade8995093a049fd56ef7)。

### 终点前减速并转红

- 跑步临近结束时逐步减速，轨迹线由橙色过渡到红色。导出的 FIT 写入相应的逐点速度。
- 对应提交 [`fd7e9b8`](https://github.com/R3DFLA/fit-workshop/commit/fd7e9b856f4168aa20cce58dbd5c123aa76a5e11)。

### 操场每圈自然错开，增加配速变化

- 四方东山操场和崂山南苑操场的轨迹沿跑程平滑横移，各圈略有偏移。
- 新建活动用逐点速度表示快慢变化，操场预览按速度给轨迹线着色。总距离和用时由表单中的跑步距离和平均配速决定。
- 对应提交 [`90e3245`](https://github.com/R3DFLA/fit-workshop/commit/90e32457aebe2b6bf1081b18ed9ee80d3a2ab5d7)。
