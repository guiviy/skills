# Lottie (lottie-web) — AE 动效 JSON 网页渲染

来源：github.com/airbnb/lottie-web（MIT，2026-12-13 核实）。短链 t.co/iBsofwr3tg 实际跳转到被截断的 `github.com/airbnb/lottie-`，按 Airbnb 官方 Lottie 家族推定为 Web 版 lottie-web（同族还有 lottie-android / lottie-ios / lottie-react-native）；若原帖指的是移动端版，JSON 资产与概念通用、API 不同。

## 是什么

- 把 Adobe After Effects 动画经 Bodymovin 插件导出为 JSON，网页端用 lottie-web 解析渲染（svg / canvas / html 三种 renderer），设计师做的动效不用工程师逐帧重写。
- 资产就是一个 JSON（可带图片资源），体积远小于 GIF/视频，矢量缩放不糊；LottieFiles 的 dotLottie（.lottie）是另一套封装，播放器不同，别混用。
- 可编程控制：`play/pause/stop`、`goToAndStop(value, isFrame)`、`setSpeed`、`setDirection`、片段（segments）播放。

## 落到他的视频工作流

- 片头字卡 / 频道 Logo 动效 / 贴纸式小动画 / 转场遮罩：找现成 Lottie 资产或让 AE 导出，在网页里逐帧 seek 截图成 PNG 序列，再交给 ffmpeg 合成 1280×720 段，与 Muse 10 秒片段拼接。
- 透明底叠加：canvas renderer 逐帧导出带 alpha 的 PNG，ffmpeg `overlay` 叠到实拍/AI 片段上做角标、点赞爱心、箭头指示等。
- 不适合：复杂角色动画、带真实光影的画面——那是 Muse 直出或 Blender 的活；Lottie 强在扁平矢量 UI 动效。

## 用法要点

```bash
npm install lottie-web   # 只写不装；也可 CDN 引 lottie.min.js
```

```js
import lottie from "lottie-web";
const anim = lottie.loadAnimation({
  container: document.getElementById("stage"),
  renderer: "canvas",        // 要逐帧导出/透明底用 canvas；纯展示用 svg 更清晰
  loop: false, autoplay: false,
  path: "title-card.json",   // 或 animationData: {...}
});
// 确定性逐帧捕获：不要靠实时播放录屏，按帧 seek
anim.addEventListener("DOMLoaded", () => {
  const total = anim.totalFrames;
  for (let f = 0; f < total; f++) {
    anim.goToAndStop(f, true);
    // 截 canvas -> frame_0001.png ...
  }
});
```

- 同一 animationData 多次 loadAnimation 且含 repeaters 时要深拷贝对象（README 明示）。
- 帧率以 JSON 里的 `fr` 为准，导出段时统一重采样到成片 fps，避免拼接时音画漂移。

## 安装前提与成本

- 播放端免费 MIT；制作端要 After Effects + Bodymovin 插件（aescripts / Adobe 商店），AE 本身是付费订阅——没有 AE 就用现成资产或 LottieFiles 在线编辑器，下载资产前看清每个资产的授权（免费资产也可能要求署名）。

## 与已有技能的分工

- hyperframes：HTML/CSS/媒体合成确定性 MP4 的总装线；本技能只产出其中一段动效素材/页面，成片仍可交给它或直接出段。
- ffmpeg-skill / concat：负责把本段与 Muse 10 秒直出片段统一到 1280×720、统一 fps 后用 concat filter（`fps` + `setpts=PTS-STARTPTS`）重编码拼接，禁用 `-c copy`；转场、混音、字幕也在那一层做，不在本技能里硬凑。
- ui-ux-pro-max：定视觉风格/配色/字体系统；本技能只管动起来，风格参数先从那边拿。
- 本文件只记录用法，未安装、未注册、未花钱；真正要用时再按安装前提装，并先确认授权。
