# 项目说明书（给 Claude Code）

> 新会话先读这份。如果本地有 `CLAUDE.local.md`（不入 git，记录课程来源、凭证等私密信息），也一并读。
> 最后更新：2026-12-08

@CLAUDE.local.md

## 1. 这是什么

用户是中文母语的英语学习者，主要在 **iPhone Safari** 上学习。项目有两条线：

1. **网页跟读工具**（分支 `main`）：把用户自己买的口语课音频切成一句一句，在 PWA 里逐句练习：听原音 → 录自己 → 对比。已完成，已上线。
2. **美音跟读 App**（分支 `app-v2`）：面向公众的美式英语发音 App，最终目标是**上架 App Store**。
   - 模块：音标、句子（带连读、弱读等提示）、段落（还没设计），外加离线查词。
   - 卖点是用户自己积累的内容，以后会加自己的录音、嘴型视频和学习心得。现在先用开放资源做出雏形。

和用户交流、写界面文案都用中文，尽量少用术语。

## 2. 分支规则（用户明确要求，2026-11-23）

| 分支 | 内容 | 部署 |
|---|---|---|
| `main` | 原网页跟读工具 | 推送 `app/**` 后由 `.github/workflows/deploy.yml` 发布到 https://adasongsha.github.io/shadowing/ |
| `app-v2` | 只做新 App | 不部署。在本机用 `npm run dev:https` 开局域网测试，手机访问 `https://<电脑IP>:4443/` |

- **两个分支分开维护，`app-v2` 永远不合并进 `main`。**
- `main` 只修用户反馈的问题，不加新功能，界面不变。
- 两边共用代码的问题（比如 `app/src/audio.ts` 里的录音和播放）：先修在 `main`，再用 `git cherry-pick` 复制到 `app-v2`。
- App 以后要上线测试，就单独部署，不能覆盖现在的网页。
- 只在用户要求时提交和推送。提交用的邮箱是 `adasongsha@163.com`。

## 3. 隐私与版权（硬性约束）

- 仓库是**公开的**。课程音频、教材、用户录音**只能留在本机和手机上**，不上传任何服务器。`data/` 整个不入 git。
- 付费课程的内容（音频和文本）**绝不能进 App 内置内容或公开仓库**，只能做成私人课程包，由用户自己导入。
- 课程平台、下载方法、凭证都不写进公开文件。具体信息只放在 `.gitignore` 排除的本地文件里：
  - `CLAUDE.local.md`、`SPEC.md`、`LOCAL.md`
  - `tools/fetch_course.py`
  - `.env`
- App 内置素材必须**可以商用**：CC0、MIT、BSD、Apache、OFL，或 CC BY / CC BY-SA（要在来源页署名）。不用带 NC（禁止商用）条款的素材。

## 4. 目录与命令

```
app/                 PWA（Vite + 原生 TypeScript，依赖 idb、jszip）
  src/audio.ts       播放与录音，iOS 专项处理都在这里
  src/db.ts          IndexedDB（课程、进度、录音；app-v2 另有 words 生词本，DB v2）
  src/importer.ts    课程包导入与合并
  src/views/         页面
  public/sw.js       Service Worker（构建时注入预缓存列表）
  public/content/    [app-v2] 内置公开内容：dict/ ipa/ sentences/（由 tools/content 生成，进 git）
  public/fonts/      [app-v2] Source Serif 4 + Gentium Book Plus（OFL）
pipeline/            切句流水线（Python，虚拟环境在 pipeline/.venv）
tools/
  make_test_pack.py  用 macOS 的 say 生成测试课程包
  content/           [app-v2] 生成内置公开内容（有自己的 .venv）
data/                本地数据，不入 git：raw/ work/ models/ packs/
```

常用命令：

| 用途 | 命令 |
|---|---|
| App 局域网测试（iPhone 录音必须用 https） | `cd app && npm run dev:https` |
| App 构建（含 tsc 类型检查） | `npm run build` |
| 流水线：处理一天的课 | `cd pipeline && .venv/bin/python run_all.py --day 1` |
| 流水线：质检 | `.venv/bin/python qa_check.py --day 1-18` |
| 生成内置内容 | 运行 `tools/content/` 下的 `build_sentences.py`、`build_ipa.py`、`build_dict.py`、`tts.py` |

模型放在 `data/models/`：whisper-large-v3-mlx、wav2vec2-base-960h、Kokoro。下载方法见 README。

## 5. 课程包格式

课程包是一个 zip，里面有 `manifest.json` 和 `audio/*.m4a`：

```json
{"schema":1,"course_id":"...","title":"...","created_at":"YYYY-MM-DD",
 "days":[{"day":1,"title":"...","sentences":[{"id":"...","text":"...","zh":"...","audio":"audio/x.m4a","duration":1.3}]}]}
```

- 同一个 `course_id` 再次导入时，会和已有的课合并。
- app-v2 还支持几个可选字段：
  - `hints`：发音提示，分 stress / link / weak / flap / elide 五种，位置用字符偏移 [from, to) 表示；
  - `note`：每句的说明；
  - 组的 `intro`：每组的讲解；
  - `builtin`、`version`：内置课的标记和版本号。

## 6. 已完成

### main（网页工具）

- M1 PWA 骨架，M2 流水线跑通，M4 批量处理全部课程。
- 文本三档显示：全部显示 / 只显示英文 / 全部隐藏。课程包里有中文时显示中文翻译。
- 已修复：
  - 录完立即播放偶尔没声音；
  - 麦克风权限反复弹出；
  - 离开页面再回来录音失败。`audio.ts` 现在会检查旧的麦克风流是否失效，失败后重新申请一次；页面隐藏或从缓存恢复时释放麦克风。

### app-v2（新 App）

- **三个模块和查词：**
  - 41 个音标，配舌位图（CC0，来自 drammock/phonetics-teaching-assets）。
  - 样例句子课 5 组 × 6 句：句子是原创的，用 Kokoro-82M 合成（af_heart 声音）。
  - 离线词典：ECDICT（MIT），取常用的前 3 万词，带词形变化。音标用 CMUdict。
- **讲解：**
  - 每组分「是什么 / 为什么 / 怎么练」。
  - 每句先讲「这句话想说什么」，再讲「于是发音这样变」，并标出重读词。
- **界面按原型重做**，用的是融合方案：「发音书」的阅读排版，加上「声波」的波形对比。设计用到的颜色、字体等变量都在 `app/src/style.css` 开头。
- **其他功能：**
  - 底部导航：学习 / 查词 / 我的。
  - 首页显示「接着上次」和连续练习天数。
  - 练习页有 Aa 面板、波形和时长反馈、历史录音。
  - 句子讲解页、生词本。

### 私人课程包

在 `data/packs/`（不入 git），具体见 `CLAUDE.local.md`。

## 7. 待办

- **等用户在 iPhone 上实测** app-v2 的新界面，重点看录音后的波形在 iPhone Safari 上能不能正常显示。
- **等用户决定**要不要给网页工具加访问统计：推荐 GoatCounter，需要用户自己注册。GitHub 本身看不到 Pages 网站的访问量。
- **还没开始：**
  - 段落模块（怎么做还没定）；
  - 用户自己的录音和嘴型视频；
  - 学习心得编辑；
  - 用 Capacitor 打包上架 App Store；
  - App 单独部署测试。

## 8. 工作方式与坑

- **讲解内容从「表达」出发。** 先讲这句话用在什么场合、意思落在哪个重读词上，再讲其余部分为什么连读、弱读或省略。规则是对真实说话的总结，不是要背的东西。
- **iOS 音频：**
  - 每次点击都新建一个 HTMLAudioElement。
  - 按住录音时把 audioSession 设为 `play-and-record`。
  - 麦克风流可以复用，但要先检查是否失效。
  - 改 `audio.ts` 要特别小心，改完请用户在真机上测。
- **切分音频：**
  - 有教材时，用教材原文做匹配。
  - 如果录音按固定顺序朗读、停顿清楚，按停顿切再按顺序对应文本会更稳。
  - 切完必须跑 `qa_check.py`。Whisper 对短句常听错，可以指定 `language='en'` 单独再识别一遍复核。
- **YAML：**
  - 内容文件里的 yes / no / off 会被解析成布尔值，要加引号，或者用 BaseLoader 读。
  - 中文折行会多出空格，`build_sentences.py` 里的 `clean()` 已经处理。
- **端到端测试：** 以前用 playwright-core 写在会话的临时目录里，可能已经被清掉，需要时重写。用 390×844 的手机视口，Chrome 启动时加 `--use-fake-device-for-media-stream`。
- **macOS 环境：** 没有 `timeout` 命令，不要用。读 PDF 用 `pipeline/.venv` 里的 pypdf。
