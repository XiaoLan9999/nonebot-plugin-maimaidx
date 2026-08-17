# 更新日志

> 本文件记录上游 maimaidx 3.x 版本线；AstrBot 适配层版本见 `metadata.yaml`。

## v3.0.11 - 2026-06-30

1. 替换 `rating` 数字新素材，直接覆盖 `mai/pic` 目录，增量包：

   - [Cloudreve私人云盘](https://cloud.yuzuchan.moe/f/Jvhl/Resource%20CN1.56%20UPDATE.7z)
   - [onedrive](https://yuzuai-my.sharepoint.com/:u:/g/personal/yuzu_yuzuchan_moe/IQDS_RzM66klSqvHtUhfFPTfAfpJcbGlIbL-7Q6eSPxM4CA?e=xRPo7b)
   - [openlist](https://share.yuzuchan.moe/d/downloads/Resource%20CN1.56%20UPDATE.7z?sign=p6h2Q9f3u87vRO8yU6ZSvCoagq0BE-xnX4wlhM55s_U=:0)

2. 恢复查询TA人成绩的功能
3. 修复15完成表绘图偏移的问题
4. 修复进度表完成时文字重叠的问题
5. 优化部分绘图
6. 修复部分bug

## Version 3.0 - 2026-06-09

### 现仅支持 `Python 3.10+` ！！！

#### 最好在更新 `舞萌DX 2026` 后再使用该版本

1. 更新支持 `舞萌DX2026`，应该是最后一次大改了
2. 新支持了 `落雪查分器`
3. 新功能：
   - 新增 `舞`，`霸者` 牌子绘图
   - 新增进度绘图
   - 新增查询曲目过多时的绘图
   - 新增切换主题功能
   - 新增切换查分器功能
   - 新增 `ap50` 指令（仅限落雪查分器）
   - 新增 `lxbind`，`主题`，`数据源` 指令
   - 新增 `牌子条件` 指令
4. 修改了别名推送的发送方式，防止刷屏
5. 修复了非常多的 BUG
