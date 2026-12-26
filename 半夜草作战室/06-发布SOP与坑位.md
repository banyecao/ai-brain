# 06 · 发布 SOP 与坑位（三平台）

> 汇总 `<BRAIN>/头条运营/发文链路坑位.md`（30 条）、12-24~12-26 jh018 实操新坑。动手前先读 `01-铁律与发布纪律.md` §B/§C。

## 0. 后台真实路由

| 用途 | URL |
|---|---|
| 头条图文列表 | `https://mp.toutiao.com/profile_v4/graphic/articles` |
| 头条视频列表 | `https://mp.toutiao.com/profile_v4/xigua/content-manage-v2`（`graphic/content` 是空壳） |
| 头条图文编辑 | `/profile_v4/graphic/publish` |
| 头条视频上传 | `/profile_v4/xigua/upload-video` |
| 快手作品管理 | `https://cp.kuaishou.com/article/manage/video?status=2&from=publish`（待发布）、`?status=1`（已发布） |
| 快手发布页 | `https://cp.kuaishou.com/article/publish/video?tab=1` |

## 1. 通用准备

1. 起 CDP Chrome（`<PROFILE>` 登录态），`curl 127.0.0.1:9222/json/version` 确认在线。
2. 跑 `_jh018_precheck.py` 只读核查现有定时条目（**定时发布同时最多 5 篇**，排第 6 篇会静默挤掉最早创建的那篇；菜单里没有「取消定时」，只能「更多 → 删除作品」）。
3. 全后台**只留一张编辑页**：多张 publish 页残留会让 `pages[-1]` 抓错页；上传页刷新丢视频。
4. 所有文件路径用**绝对路径**；`set_input_files` / CDP `DOM.setFileInputFiles` 都只吃绝对路径。
5. **Playwright `connect_over_cdp` 后不要 `b.close()`**（会关掉整个 CDP Chrome，12-26 连踩两次），只关自己 new 出来的 page。

## 2. 头条图文定时（唯一可靠路径）

- **一律新建文章，不从草稿箱进编辑页**（此前 5 次假成功里已知 4 次是从草稿箱进；未做对照复现，属经验规则）。
- 两段式：`art_sched.py <proj>`（填稿+开弹窗+回读，**不提交**）→ `art_sched_submit.py <proj> HH:MM`（再核回读→预览并定时发布→最终「定时发布」→抓响应→列表核实）。
- jh018 用 `_jh018_art_sched.py wXX --submit`；定时弹窗日期不对应时补 `_jh018_art_finish.py wXX`。
- **落地标志＝列表出现「将于 … 发布 | 审核中」**，不是接口 200；列表文案里没有「定时」二字。
- 定时弹窗时/分下拉（byte-select）：选项必须 dispatch `mousedown → mouseup → click` 事件序列才选中（`el.click()` 无效）；选完读 `.timer-time` 核对再提交，否则会以默认时间提交成功。
- 从草稿箱进编辑页后、点发布前**必跑 `ensure_first.py`** 勾「头条首发」并回读。
- 声明勾「引用AI」；标题 ≤30 字（超限「定时发布」静默无反应）。
- **插图唯一可行法**：`ClipboardEvent('paste') + DataTransfer + File` 注入 ProseMirror（工具栏按钮无效 / 隐藏 input 无效 / filechooser 不触发）；点「单图」弹「正文图片」选择面板，须 DOM click 选图 + 点「确定」（面板横向溢出视口，mouse 坐标会落空）。
- `①②③` / `1.` 开头的行会自动转有序列表并卷进后续段落 → 写「判断一：」规避。
- 封面空 / 表单校验失败 → 底部「定时发布」静默无反应；提交成功标志＝`/mp/agw/article/publish` 200。

## 3. 头条视频定时

- 新开上传页 **6 秒内注入文件不生效**（上传处理器还没挂）→ 轮询等 `input[type=file]` +「点击上传」文案出现后再注入最后一个 file input；优先 `locator.set_input_files()`，CDP `DOM.setFileInputFiles` 可能整批失效。
- 封面必须走 `.fake-upload-trigger` 弹编辑器（**须真实 click**，`el.click()` 不触发；mask 拦截先 `display:none`）；编辑器内「本地上传」tab → `input[type=file][accept*=image]` 注入 → **「完成裁剪」→「确定」→ 红确定 `button.m-button.red`**（与外层 `btn-sure` 同名「确定」，别点混）→ 确认「完成后无法继续编辑」弹窗。
- 封面弹层新变体链路：本地上传→注入→下一步/`btn-sure`→编辑器确定→红确定→attached。收尾脚本 `_jh018_cover_fix.py`、`_jh018_ttvid_finish.py`。
- 封面「已挂上」判断别用「上传封面」文案（提示里本来就有）→ 用「重新上传/更换封面」或弹层是否关闭。
- **注入前必 `ls` 确认 cover 文件存在**（`&&` 链中断会让生成脚本静默没跑，注入空气不报错）。
- 「作品声明」→「AI生成」checkbox 必勾。
- 封面弹层关闭后残留 `byte-modal-mask` 遮罩会吞掉「发布」点击 → 把所有「不含可见按钮」的 mask/dialog `display:none`，再用 JS `el.click()` 点发布绕过 hit-test。
- **定时发布中的视频不能修改时间**（「修改」灰色禁用）→ 改时间只能「删除作品」重传（确认框也要真实 click 才弹）。
- 列表页 `inner_text` 纯文本会把相邻条目字段串行交错 → 核实必须按 DOM 块逐条读。

## 4. 发布收尾（★★ 12-26 14:48 起通用，头条＋快手一律）

**伟哥原话「以后你选好定时发布的时间 然后停下 我再去检查 我自己点发布」**：

1. **AI 自己选定时发布时间**（按流量峰 07:30／12:30／19:30，不再向伟哥要时间点），把定时弹窗的时/分选好并回读 `.timer-time`。
2. 头条图文／头条视频／快手发布页全部填好、声明勾好、封面挂好、逐项回读核实。
3. **停在「发布／定时发布」按钮前**，标签页 `bring_to_front`，由伟哥检查后**本人点**；AI 绝不代点（覆盖 12-05「头条直发」，见 `01` §B）。

## 4B. 快手发布（最后一步留给伟哥）

1. `_jh018_ks_prepare.py wXX`：清蒙层（`react-joyride` / `#main-tours` / `[class*=tour]`）、处理「放弃」草稿弹窗、传视频（等「重新上传」或上传完成）、填描述、选「定时发布」radio、改时间输入框（`2026-12-26 07:30` → Ctrl+A → type → Enter → 确定 → 回读）、展开「作者声明」→ 勾「内容为AI生成」→ 回读。
2. **新版发布页**：旧表单被 `display:none` 藏且 React 反复重渲染 → 描述用**原子 evaluate**（逐级解除隐藏 + focus + `execCommand('insertText')`），回读要求 len≥30 且含 `#AI`；封面＝JS click `_cover-full-editor` 大框→「上传封面」→CDP 注入→按钮「**确认**」（不是「确定」）。
3. 描述必须写本期知识点 + # 话题；封面必须传（**3:4 版封面**，不是 16:9 视频封面；见 01-D 双版规则）。
4. **停在「发布」按钮前**，把标签页 `bring_to_front`（可用 `/json/activate/<id>`），由伟哥本人点。
5. 若伟哥授权 AI 代点（本次没有），用 `_jh018_ks.py`：发布按钮 `div[class*=_button-primary_]` 需 dispatch `pointerdown→mousedown→pointerup→mouseup→click` 序列，再轮询处理弹窗、跳 `article/manage` 核实。

## 5. 坑位速查（编号沿用发文链路坑位.md）

| # | 坑 | 对策 |
|---|---|---|
| 1 | 标题 >30 字定时静默无反应 | 压到 25~30 字 |
| 2 | 草稿箱进编辑页丢「头条首发」 | `ensure_first.py` |
| 3/13 | 文章定时 200 假成功 | 新建原生定时两段式，看列表「将于…发布」 |
| 4 | 视频封面 `.fake-upload-trigger` | 真实 click，AI 声明必勾 |
| 5 | 定时中的视频不能改时间 | 删作品重传 |
| 6 | 下拉选项点不中 | mousedown→mouseup→click 序列 |
| 7 | 定时最多 5 篇 | 第 6 篇挤掉最早的 |
| 8 | 他人二创频道素材被限流（黄仁勋） | 不用，画面指纹过不了原创判定；该条伟哥拍板不撤留档 |
| 9 | 插图注入 | ClipboardEvent + DataTransfer |
| 10/16 | 微头条 | 降级不发，同日 ≤3 条防压推荐 |
| 14 | 上传页 6 秒内注入失效 | 等上传处理器挂上 |
| 15 | once 自动化迟到触发 / 休眠不跑 | 发完删用过的 once；优先原生定时 |
| 17/19 | 封面注入失效 | 先 ls 文件；优先 Playwright set_input_files |
| 20 | H3/AutoDL 余额不足 | 出片前查余额 |
| 22 | 残留遮罩吞点击 | 隐藏无按钮 mask/dialog + JS click |
| 23 | 列表文本串行 | 按 DOM 块逐条读 |
| 24/25/26 | 发布铁律 / 快手新版表单 / 描述话题 | 见 §4 与 01-B |
| 28 | 周报封面改版 | 单事件大标题 + 栏目名缩角标 |
| 29 | 图文封面规则 | 12-05 单版 → **12-26 改为双版**：16:9 给头条视频＋图文第一张图，3:4 给快手 |
| 36 | 对标片场景被擅自替换 | 起点AI 民国火车站被改成艺术馆电梯，返工两轮；点名场景＝一比一复刻，不许等价改写 |

## 6. 12-26 新增坑

- **`b.close()` 关掉 CDP Chrome**：表现为发布页消失、后台任务通知「chrome.exe completed exit 0」；已去掉该调用，重新拉起浏览器并填回页面。
- **GSAP 闪罩预设**：`tl.fromTo("#flash",{opacity:.42},…)` 未设 `immediateRender:false` → t=0 即白罩，新闻竖屏前 3 秒灰雾；最终方案直接去掉闪罩改硬切。
- **新闻圆形头像误用**：角标误用 `refs/avatar_face.jpg`（裁脸图），伟哥当场纠正 → 必须是 `avatar_new_bright2.png`，并用 H3 生成开口说话视频。
- **双声风险**：H3 数字人片段自带同步原声，接入成片必须撤掉对应外挂 OmniVoice 音轨。
- **H3 WAV 被拒**：`ref_audio_0` 传 WAV 报 `RequestParameterIsWrong`，统一先 ffmpeg 转 MP3。
- **HyperFrames `media_missing_id`**：带 `data-start` 的 audio/video 必须有 `id`；渲染锁用 `HYPERFRAMES_RENDER_LOCK=off`，不要批量搬锁文件。
- **★ 16:9 封面被压扁（伟哥 12-26 当场指出）**：NANO3 带竖版锁脸参考图时忽略 `size`、返回竖图，脚本 `resize((1920,1080))` 直接拉伸 → 人物与场景横向压扁。修复＝先合成 `ref_wide.png`（16:9 横版参考图）让模型直出 16:9；脚本加比例守卫，不符就重抽/报错，永不拉伸。叠字同步缩小（16:9 档 `chan_sz:78`、`pair_sz:42`）。探测脚本 `jh019_batch/probe_16x9.py` 四条并发验证：横版参考图 NANO3、裸文生图 NANO3、IMAGE2.6 均直出 1.778；`/v1/images/edits` 扩图那条 400 不可用。
- **★ 第7段视角主客颠倒（伟哥 12-26 指出「成片最后一个镜头是错的」）**：起点AI 原片「载具移动跟摇」是**摄影机在女主所在的车厢里（女主旁视角）**，前景为车厢木窗框与她浅米色大衣肩侧，窗外**男主站在站台上**随列车启动渐远、抬手作别。我们 v3 写反成「他站在木质车窗框里望向站台」，把男主放进车厢、女主放站台。根因＝第 6 段落点「她已坐在车厢里」到第 7 段被搬回给男主，剧情链断了。修复 `_fix_s7_v4.py`：改 `story`/`vo`/剧情线第七段/镜头定义/分阶段动作/落点/禁止项，明确「男主全程在站台、女子全程在车厢内摄影机旁」，只重提交 `s7_vehicle` 一段（旧片段归档 `clips/_v3_s7wrong/`），`ov_019.py --only=s7_vehicle` 只重生成第 7 句旁白再 `fit_all()`，最后 `build_019.py` 重合成。校对工具 `out/s7_compare_v4.jpg`（左参考片/右我们，每 0.75s 抽帧）。
- **★ 快手新版发布页封面入口（12-26 实测）**：页面显示「预览封面／预览作品／重新上传／编辑画布」，**没有「封面设置」字样**。真正控件 `._cover-full-editor_ps02t_40` 藏在 `#main-tours`（被 `display:none` 且反复重渲染）里，整套 `._high-cover-editor_*` 一起隐藏。流程＝解除 `#main-tours` 及 `[class*=high-cover-editor]` 的 display → JS click `_cover-full-editor` → 弹 `ant-modal`「封面截取／上传封面／裁剪比例 4:3 3:4 1:1 9:16／确认／去编辑」→ 点「上传封面」→ CDP 注入隐藏的 `input[type=file][accept*=image]`（绝对路径）→ 选「3:4」（`_ratio-item._active`）→ 点「确认」。回读标志＝预览区出现 `blob:` 的 960×1280 图。**「编辑画布」打开的是模板编辑（上部/下部标题、选择模板），不是封面编辑器**；在那里点「取消」会把发布页重置回上传页（URL 丢 `?tab=1`），但草稿仍在，出现「还有上次未发布的视频，是否继续编辑？」→ 点**「继续编辑」**可完整恢复视频、描述、作者声明（不要点「放弃」）。
- **★ 上传完成判定别用「发布」字样**：快手 128.7MB 4K HEVC 注入后 3s 页面就有「发布」但无「上传中」，脚本误判完成、封面区尚未渲染；真实完成标志＝「上传中」消失且出现「预览封面／预览作品／重新上传／编辑画布」。另：Playwright `set_input_files` 对 >50MB 报 `Cannot transfer files larger than 50Mb to a browser not co-located with the server`，**必须走 CDP `DOM.setFileInputFiles` 兜底**。
- **★ 头条视频新版封面回读**：不再显示「当前封面分辨率／重新上传」，成功标志是 `img.cover` 的 `blob:` 或 `http` src 且 `naturalWidth>500`；用旧判据会误报 EMPTY（12-26 实际已挂上 1672×941 封面却打印「封面没挂上，停」）。头条视频页提示封面「建议分辨率不低于 1920*1080」，低于该值只是建议不是拦截；**★ 12-26 14:48 伟哥要求分辨率重做**，头条封面已由 1672×941 等比放大到 1920×1080（`mk_cover_from_D_hires.py`），以后出 16:9 头条封面**直接按 ≥1920×1080 交付**，别再出低于门槛的图。
- **★ 场景音效「听不见」（伟哥 12-26 问「是生成时就没有还是合成时压下去了」）**：查证＝**生成时有、合成时压没了**。happywan 七段均带非静音 AAC 音轨（mean -26～-32dB、每 0.5s RMS 有起伏），提示词【声音项】也写了混响/蒸汽/脚步/发车铃；但 `build_019.py` 旧参数 `[0:a]volume=0.16`(-16dB) ＋ `amix` 默认 `normalize=1` 再 -6dB → 原声落到约 **-52dB**，旁白 -22.5dB，**差 30dB**，且旁白 5.6s/6s 几乎铺满没气口；成片整体 mean -25.8dB 比参考片 -13.1dB 低 12dB，更显干空。**修法（伟哥选 A）**：`volume=0.6`／旁白 `0.9`／`amix=normalize=0`／末尾两遍 loudnorm 到 -14 LUFS TP -1.5，只重跑合成不重生成素材。**通用铁律：ffmpeg `amix` 多输入默认归一化，做「旁白＋环境声」必须显式 `normalize=0`，并用 volumedetect 对比成片与参考片响度**。配套：成片被播放器占用时 ffmpeg 报 `Permission denied` → `build_019.py: dest()` 自动降级到 `out/jh019_16x9_v5.mp4`，不要反复强写。
- **★ 图文定时默认排到次日（12-26 伟哥要求「所有的完成，包括图文」时踩到）**：`定时发布` 弹窗默认日期是**次日**（本次 12-26 15:07 打开时默认「12月27日 03:07」，≈当前+12h），提示「请选择当前时间后 2小时 至 7天」。日期控件 = `.day-select` → `.byte-select-option`（今天起 7 天），时/分 = `.hour-select` / `.minute-select`；三者都必须 dispatch `mousedown→mouseup→click` 事件序列才生效，`el.click()` 无效。`art_sched.py` 老写法去点「今天」文本会返回 `nf`，随后直接提交就落到次日（本次先误排成 12-27 19:35）。**提交前必须回读弹窗里「本文将于北京时间 YYYY-MM-DD HH:MM 发布」的完整日期＋时间**，别只核 `HH:MM`。**定时中的图文「修改」同样是灰的**（`span.disable`），改时间只能「删除作品」→ 确认框（需真实 click 才弹，按钮「确定」）→ 重新新建文章填稿 → 重排定时，与视频一致。脚本链：`_jh019_art_delete_sched.py` → `_jh019_art_prepare.py` → `_jh019_art_submit.py 19:35 12月26日`（内含 `pick_day()` 与日期回读守卫，且**不关 CDP Chrome**）；落地判据＝列表出现「将于 12-26 19:35 发布 | 审核中 | 首发」。另：自建脚本不要同时 `import art_sched` 和自行 `io.TextIOWrapper` 包装 stdout，会二次包装导致 `ValueError: I/O operation on closed file`，用 `sys.stdout.reconfigure(encoding='utf-8')` 即可。
- **★ 车窗里「照片式假人像」（伟哥 12-26 指出 16:9 封面某处太假）**：封面 desc 写「浅米色大衣女子站在车窗边形成第二视觉锚」，NANO3 就把她画成车窗内一张像贴上去的半身人像；`wide_ref()` 用的竖版底图又带同一人像，参考图照抄。修复：desc 改为「女子是站台上远处小而虚的背影」＋明确禁止车窗内任何人物肖像/贴画人像；`probe_16x9_v2.py: clean_ref()` 用 cv2.inpaint 抹掉参考图该区域，再让 NANO3 直出干净 16:9（`E_clean16x9.png`）。**通用教训：第二视觉锚不能写成「车窗边的人」，要写清站在哪、是背影还是正脸、大小与虚实**。


## 7. 12-27 jh020 07:30 批次（伟哥授权 AI 代点，全链路一次成功）

链路脚本（`<WORK>/toutiao-01/`）：`_jh020_meta.py`（唯一参数源，伟哥剪映导出件 + 双版封面 + 07:30）→ `_jh020_precheck.py`（只读预检，**不 b.close()**）→ 图文 `_jh020_art_prepare.py` + `_jh020_art_submit.py 07:30 12月27日` → 头条视频 `_jh020_ttvid_pub.py --submit` → 快手 `_jh020_ks_prepare.py` + `_jh020_ks_submit.py` + `_jh020_ks_fire.py` → `_jh020_final_check.py`。

- **★ 快手 >50MB 视频必须 CDP 兜底**：372.6MB HEVC 用 `set_input_files` 报 `Cannot transfer files larger than 50Mb...` → `DOM.setFileInputFiles` 注入。**prepare 的「3s 上传完成」是假判据**（页面出现「发布」但仍在「上传中 74%」）；收尾脚本必须等 `上传中` 消失且出现「封面设置／智能推荐封面」或「预览封面／预览作品」，再用「服务端已从视频抽帧的 CDN 图（`https://v*-cp.ss*cdn.com/...` 1920×1080）」佐证视频真上传完。
- **★★ 快手 3:4 封面回读别用 offsetParent**：新版入口 `[class*=_cover-full-editor]`（藏在 `#main-tours` 里）→ 上传封面 → CDP 注入 3:4 图 → 选「3:4」→「确认」；成功标志是 `img[src^=blob:]` **960×1280** 在 `_default-cover_* _big_*` 隐藏容器里。用 `.filter(i=>i.offsetParent&&naturalWidth>200)` 会假阴性判「封面没挂上」，差点误停发布；判据应改为 `blob:` + `w/h≈0.75`。
- **★ 快手定时落地判据**：作品管理 `?status=2&from=publish` 该条目显示「**待发布 | 定时发布: 2026-12-27 07:30**」；发布页提交前守卫＝`定时发布` radio 选中 + 时间输入框 `2026-12-27 07:30` + 作者声明「内容为AI生成」+ 描述含 `#AI` + 3:4 blob 封面，五项全过才点。发布按钮 `div[class*=_button-primary_]` 需 pointerdown→mousedown→pointerup→mouseup→click 序列。
- **★ 头条视频新版封面**：`完成裁剪` 返回 NF 也别停，「确定1／确定2」后以 `img.cover` 的 `blob:` + `naturalWidth>500` 为准（本次 attached 1920×1080）。定时弹窗日期选项 `12月27日`、时/分下拉都要 mousedown→mouseup→click 序列，回读「本文将于北京时间 2026-12-27 07:30 发布」才提交。
- **★ 单作品改造既有脚本最省事**：复制 `_jh019_*` / `_jh018_ttvid_pub.py` 后只换 meta 引用、标题/日期硬编码、封面判据，并**删掉所有 `b.close()`**（会关掉 CDP Chrome）。图文提交脚本里有 3 处旧批次硬编码（标题前缀、`2026-12-26`、默认 `19:35`／`12月26日`），必须一并换。
