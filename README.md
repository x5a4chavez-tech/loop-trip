# LOOP TRIP · 像素乐旅

[在线试玩](https://loop-trip-3417bf9.netlify.app/)

用六条音轨混搭十种风格，在浏览器里创作 1 至 4 小节的 Loop。支持触屏拖放、鼓机、旋律变奏、歌曲编排、MIDI 和 MP3 导出。无需后端或 API 密钥。

## 开始演奏

1. 点播放。点击卡片切换整体风格，或将卡片拖到器乐轨道。主旋律决定音阶与整页像素场景，其他声部跟随和声。
2. 点击轨道名调整音量、循环长度或风格。喇叭控制静音，骰子重新生成，锁定保留乐句。第六轨提供六种原创短音效。
3. 保存喜欢的段落，切到 SONG，将已保存的片段加入播放序列。拖动排序，点击倍数改变重复次数。
4. 导出 MP3 获得音频，导出 MIDI 获得速度与音符。MIDI 以触发音符记录特效。作品只保存在当前浏览器的本地存储，换域名或换设备后不会同步。

## Vue 3 单文件组件

游戏在 LoopTrip.vue 中。音乐引擎、样式、图集、音效和编码器都随组件提供。其他 Vue 3 项目可以直接复制该文件作为全页组件使用。适用于支持 Web Audio、Web Worker、CSS 嵌套和原生 dialog 的现代浏览器。

```vue
<script setup>
import LoopTrip from './LoopTrip.vue'
</script>

<template>
  <LoopTrip />
</template>
```

## 运行和构建

使用 Node.js 22.12 或更新的兼容版本，在项目目录运行以下命令。

```sh
npm ci
npm run dev
```

运行 `npm run build` 生成 dist 目录，运行 `npm run preview` 本地预览。Netlify 可从仓库读取 netlify.toml，构建命令为 npm run build，发布目录为 dist。

## 素材和实现

- 使用 Web Audio 调度合成音符、鼓点和短音效。旋律基于风格化的音阶与动机生成，旨在提供简化的游戏体验。
- 十幅像素场景由 ImageGen 生成。图集以 Base64 内嵌，文件较大，建议在本地编辑器里查看源代码。
- MP3 导出在 Worker 内使用未修改的 [lamejs 1.2.1](https://github.com/zhuker/lamejs) 和 [LAME](https://lame.sourceforge.net/)，采用 LGPL。详见 [随附说明](lame-LICENSE.txt)。编码器数据对应 npm 包 lamejs@1.2.1 的 lame.min.js。
