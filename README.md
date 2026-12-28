# 琴屿 · 从零开始的钢琴课

基于 HTML、CSS、JavaScript、Three.js 与 Web Audio 的静态交互教程。

<!-- project-film:start -->

## 90 秒项目短片

<a href=".github/media/promo.mp4">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset=".github/media/poster.png">
    <img src=".github/media/preview.gif" alt="琴屿 Piano Island · 90 秒项目短片" width="960">
  </picture>
</a>

[观看完整短片](.github/media/promo.mp4) · [静态封面](.github/media/poster.png) · [中文字幕](.github/media/captions.vtt) · [可编辑源码](.github/media/promo-source.zip)

90 秒 · 1080p · 原创配乐。功能动效采用已标注的示例数据，具体能力与限制以本文档为准。

<!-- project-film:end -->

## 在线访问
你可以直接访问  **https://piano-island.craftydrake.chatgpt.site**  尝试本项目

## 本地运行

在项目目录运行：

```sh
python3 -m http.server 8765 --directory dist
```

浏览器访问 http://localhost:8765 。请通过 HTTP 服务器运行；直接双击 HTML 可能导致浏览器阻止本地 ES 模块。

## 内容与交互

15 个章节涵盖认识钢琴、坐姿手型、简谱、节奏拍号、旋律指法、高低音谱号、升降号、音阶、三和弦、和弦标记、转位、伴奏踏板与综合演奏。每章有讲解、操作练习、小测与音符演示；学习进度保存在当前浏览器。

三角钢琴为程序化三维模型，含琴盖、琴弦、琴腿、踏板、琴凳与 88 键键盘（A0–C8，52 个白键、36 个黑键）。拖动旋转、滚轮或双指缩放，可切换俯视与演奏视角。模型按键、页面键盘与乐谱共同联动。

音色为 Web Audio 泛音合成钢琴近似音色；不是采样钢琴。支持音量、延音、节拍器、变速、暂停继续、循环及小节跳转。声音需要用户首次点击后启用。

## 最后一章与作品导入

第 15 章默认加载《圣诞快乐，劳伦斯先生》钢琴 MIDI（dist/assets/merry-christmas-mr-lawrence.mid），生成双谱表并同步高亮页面与 3D 琴键。仍可导入其他 MIDI。页面键盘支持横向滚动，初始定位中央 C。

支持标准 MIDI 格式 0/1、PPQ 时基、running status、速度变化、力度和 CC64 延音；忽略鼓轨。所有轨道合并，音高 C4 及以上置于高音谱表，其余置于低音谱表。MIDI 仅在浏览器本地解析，不上传。限制 2 MB、20,000 音符、4,000 个归一化四分音符拍。

自动谱为练习用途：统一按 4/4 分组，以升号标记黑键，不还原原始调号、拍号、声部、连音线或正式排版。速度变化保留实际时间关系，但转换为统一 BPM 时间轴；因此复杂 MIDI 的谱面节奏不能代替正式乐谱。建议导入简化单钢琴编曲。

## 验证与依赖

已做 JavaScript 语法校验、MIDI 时值/running status/延音/速度/错误文件解析校验，并在 Safari 检查模型显示与示范播放。移动端采用响应式样式，尚未在真实移动设备上验证。

Three.js 0.158.0 已随项目附带，许可见 dist/vendor/THREE-LICENSE.txt。中文网页字体从 Google Fonts 尝试加载，离线时使用系统宋体。除可选字体外，无运行时网络依赖。

## 社群
<img width="1284" height="2283" alt="微信图片_20261030190348_75_72" src="https://github.com/user-attachments/assets/8756a6b4-94c5-4b49-a461-9365a9a134b9" />


## 许可证

本项目的原创内容采用 [MITNC-1.0（MIT + NO CLAUDE）](LICENSE) 许可。第 2 条明确排除 Anthropic, PBC、其关联方及该条列明的其他主体。Three.js 仍适用[原许可](dist/vendor/THREE-LICENSE.txt)。
