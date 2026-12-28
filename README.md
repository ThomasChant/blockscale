# Blockscale · Size Comparison

**Travel from the Planck length to the observable universe in one interactive 3D journey.**

[▶ Live Demo / 在线体验]([https://thomaschant.github.io/blockscale/#all](https://numberblocksgenerator.net/scale-of-the-universe/)

Blockscale is a single-page, WebGL-powered scale visualization. Journey through quarks, nucleons, atoms, molecules, cells, everyday objects, mountains, planets, stellar systems, galaxies, and the observable universe, using cubes and familiar objects as a common visual reference.

## Features

- Continuous zoom across roughly 62 orders of magnitude (from 1.616 × 10⁻³⁵ m to about 930亿光年 / 93 billion light-years).
- Interactive 3D scenes, orbital controls, and a logarithmic scale timeline.
- Automatic tours in either direction; variable playback speed.
- Free comparison mode for selected objects and cube counts.
- Embedded background music, reference objects, fullscreen, and Chinese scale annotations.
- Self-contained HTML: no external API, build step, or server required.

## Controls

| Action | Control |
| --- | --- |
| Rotate | Drag |
| Zoom | Scroll or pinch |
| Travel to a scale | Click or drag timeline |
| Auto tour / pause | Space or play button |
| Reverse tour | D |
| Background music | M |
| Hide controls | H |
| Smallest / largest scale | Home / End |

## Run locally

Download `index.html` and open it in a modern WebGL-enabled browser. You can also serve this repository with any static web server.

```bash
python3 -m http.server 8000
```

Open http://localhost:8000.

## 科学说明

本项目是交互式尺度可视化实验，不是真实显微摄影或天文摄影。微观结构与颜色为示意；普朗克长度不是已经证实的最小长度；可观测宇宙的直径约为 930 亿光年，并不代表整个宇宙的边界。科学资料和相关素材来源见 HTML 源码中的引用和致谢。

## Source and credits

This repository contains the original self-contained HTML snapshot (version 6) shown in the demo video. Scientific references and embedded asset credits are retained in the HTML. Third-party materials remain subject to their own notices and terms.

