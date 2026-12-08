# dsh-images 社区玩法库（GPT Image 2 提示词）

给 [dsh-images](https://github.com/kadaliao/dsh-images) 插件用的社区提示词库，
收录两个上游开源库的 **666 条** GPT Image 2 提示词，并按 **21 个可点分类**重新编排。

| 来源 | 条数 | 许可 | 说明 |
| --- | --- | --- | --- |
| [freestylefly/awesome-gpt-image-2](https://github.com/freestylefly/awesome-gpt-image-2) | 546 | MIT | 按 13 个原始场景分类（海报排版、摄影写实、UI 界面、插画艺术、图表信息图、电商产品、人物角色、品牌标识、故事场景、历史古典、建筑空间、出版文档、其它） |
| [YouMind-OpenLab/awesome-gpt-image-2](https://github.com/YouMind-OpenLab/awesome-gpt-image-2) | 120 | CC BY 4.0 | 按 8 个用途分类（漫画分镜、电商主图、游戏素材、信息图教学、产品营销、头像写真、社交帖、视频封面） |

## 用法

插件「玩法」页可直接按分类筛选；155 条模板带**可填空位**（上游 `{argument}` 已转成插件原生 `{{slot}}`），
选定模板后填入自己的内容即可生成。

## 订阅地址

index 按 4 个分片发布，任意分片都能单独订阅（分片是为了在慢速网络下仍能在 20 秒内拉完）：

```
https://cdn.jsdelivr.net/gh/Glen1127/dsh-images-recipes@<commit>/index-1.json
https://cdn.jsdelivr.net/gh/Glen1127/dsh-images-recipes@<commit>/index-2.json
https://cdn.jsdelivr.net/gh/Glen1127/dsh-images-recipes@<commit>/index-3.json
https://cdn.jsdelivr.net/gh/Glen1127/dsh-images-recipes@<commit>/index-4.json
```

封面：`covers/ym-*.webp` 为镜像（上游 CDN 在部分网络下不可达），ff 系列封面直接引用上游 jsDelivr 地址。

## 更新

重新生成 `index-*.json` → 提交推送 → 用新 commit SHA 重新订阅以上四个地址。
