# 添加更多动图（开发者文档）

这是给插件作者看的：往这个皮肤里再塞几张动图。普通用户不需要看，也不需要在界面上做任何操作——安装插件后就只有内置的静态图和动图可选。

动图统一用**精灵条**：把 N 帧横向拼成一张图（例如 17 帧就是 17 张并排），存成 `.webp`。这样滑块才能通过 `steps()` 和 `animation-duration` 调速——直接放 GIF 或动画 WebP 的话，播放速度由图片自己决定，滑块控不了。

一条命令搞定（需要本机有 `ffmpeg`；没有 libwebp 时会自动改用 `cwebp` 或 ImageMagick）。源文件可以是 GIF、MP4、WebM 或动画 WebP：

```sh
node scripts/make-anim.mjs 你的动图.gif --id kunkun2 --zh 坤坤二号 --en Kunkun 2
```

它会：

1. 按源文件帧数切成逐帧，缩放到 180 宽、横向拼成精灵条，写到 `assets/anim/<id>.webp`
2. 往 `assets/anim/manifest.json` 里加一条（帧数、帧时长、宽高比、名字）
3. 重启 DSH 后，这张动图就出现在「设置 → 坤坤皮肤」的立绘样式里

可选参数：`--frames`（帧数，默认自动探测；源动图帧太多时会按等间隔抽帧，例如 27 秒的视频可以用 `--frames 60`）、`--frame-ms`（每帧毫秒，默认按时长均分）、`--width`（每帧宽度，默认 180）、`--out`（输出文件）。

注意精灵条是一张长图，总宽度（帧数 × 每帧宽度）不能超过 16384 px，脚本会提前拦住；一般 17–60 帧、180 px 宽足够用。

### 直接使用现成的 .webp

两条路随你选：

1. **文件本身就是精灵条**（一张长图里并排 N 帧）：放进 `assets/anim/`，在 `assets/anim/manifest.json` 里加一条，`frames` 填真实帧数（其余字段照下表），不用跑脚本。
2. **文件是普通动画 WebP / GIF，想原样播放**：命令加 `--native`，它只拷贝文件并写一条 `frames: 1` 的记录：

   ```sh
   node scripts/make-anim.mjs 你的动图.webp --id kunkun2 --native --zh 坤坤二号 --en Kunkun 2
   ```

   ```json
   {
     "id": "kunkun2",
     "file": "anim/kunkun2.webp",
     "frames": 1,
     "aspect": 0.857143,
     "rev": "1795443735984",
     "label": { "zh": "坤坤二号", "en": "Kunkun 2" }
   }
   ```

   `frames: 1` 表示由浏览器自己播放原图，**滑块的播放速度对它不生效**；想让它跟着滑块调速，就用不带 `--native` 的同一条命令重跑一次，会转成精灵条。

也可以手动放图 + 手写清单，字段如下：

| 字段 | 说明 |
| --- | --- |
| `id` | 唯一标识，字母/数字/`-`/`_` |
| `file` | 相对 `assets/` 的路径，如 `anim/kunkun2.webp` |
| `frames` | 帧数；≥ 2 按精灵条逐帧播放（可调速），填 `1` 或省略表示原图直接播放 |
| `frameMs` | 每帧时长（毫秒），决定精灵条在滑块 100% 时的速度 |
| `aspect` | 单帧宽高比（宽 ÷ 高） |
| `rev` | 改图后改一下这个值，浏览器缓存随之失效 |
| `label.zh` / `label.en` | 设置里显示的名字 |

