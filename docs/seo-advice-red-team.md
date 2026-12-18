# 外部 SEO 建议的对抗式校验（2026-12-19，OCREF × 哥飞 SEO Agent 四轮）

**适用**：拿到一份看起来专业的 SEO/GEO 审计、关键词建议或竞品结论，准备照做之前。也可用于两个工具、两份报告互相打架时。
**来源**：2026-12-19 在 seo.web.cafe 新会话与「哥飞 SEO Agent」对撞 3 轮；落地经过在 `C:\Knowledge base\02-Project\ocref\docs\seo-gefei-collision-2026-12-19.md` 和 `docs\deployment-log-2026-12-18.md` 的「SEO/GEO 落地」。下面词量、KD、DR 都是该工具返回的**工具口径，我们没有独立跑第三方词库复核**；线上 HTML 与自己的验收数字是本机实测。

## 一句话

顾问给的是**待证假设**，不是施工图。先把事实基线钉死，再让他按「数据 + 意图 + 盘面 + 产品真实」四条逐条受审；他能撤回，才值得把结论写进模板。

## 为什么值得做：第一轮的原话有多不靠谱

第一轮（截图里那份审计）给出：首页 88 分、建议把 Title 改成带 `(2026)` 的版本、建议给指南补 Article、把 `oc character sheet generator` 当 KD 0 的头号机会、给 `/oc-generator/` 设计了「名字/外观/性格/背景、一键复制/导出设定卡」的模块、建议写「Best OC Makers … (2026)」并把自己的 OCRef 排第一。

前几轮对撞后的处理（第四轮它已全部撤回）：

| 它先说 | 我们拿什么打 | 它最后承认 |
|---|---|---|
| 改成带 OC 和 2026 的 Title | 现 Title 已含 OC Maker + Character Sheet Generator；加两个词不会改意图；DR0 先打 `oc maker` 不合理 | 「只加 OC 和年份不会实质改变意图判断，那条改法我撤回」→ 首页 Title/H1 先不动 |
| `oc character sheet generator` KD 0 极易 | 它自己也没拿到规划师量；KD 0 ≠ 机会 | 「规划师未收录，没用量别单独开页」，只挂 H2 |
| 首页主打 `oc maker` (KD 61.4) | top9 vidau.ai DR46 ≈ 373 引用域，DR0 新站先打它不现实 | 0–3 个月先做 `/oc-generator/`（`oc generator` 5,400 / KD 30.4），首页等 GSC 真出曝光再谈 |
| `/oc-generator/` 给名字/性格/背景设定卡，一键复制/导出 | 真实产品是一句话 → 2K 角色设定图：front/side/back + 4 表情 + 色板，Anime/Chibi/Ink，首张免费 | 「我按字面推的，不是你的产品，撤回旧模块清单」 |
| 指南页补 Article；Title/H1 对准 | curl 线上：Article JSON-LD 已有（2026-12-18），H1 已是 How to make an OC，Title 已含该词 | 「上一轮用的是旧快照，撤回」 |
| 全站补 BreadcrumbList | 首页没有上级、没有可见面包屑 | 只给有层级的页加；先有可见面包屑再写 JSON-LD；首页不加 |
| 写「Best OC Makers (2026)」把自己排第一 + 披露 | 哥飞大会 Playbook `geo_checklist`（大罗 Roger、Scarlett 嘉哥、Loki Yan、哥飞）原文：绝不在官网写自排第一的 Top 10 自卖自夸文，改按场景做客观长板对比（不设总排名） | 撤回自排第一；等有基础曝光后做 `/oc-character-sheet-tools/` 场景对比页；**引用时列全四位主讲，不能写成「哥飞原话」** |
| llms.txt 列入「现在就改」 | 它是可选低优先，没有可核的收录/排名收益；robots 保持 `User-agent: * / Allow: / + Sitemap` 即可 | 降为可选；不用显式列 GPTBot 等白名单；只查 Cloudflare 的 AI 拦截别误开 |
| 3 个月进前 20、6 个月进前 10 | 没依据 | 承认是「我拍的观察刻度，不是实测」→ 不写进承诺 |
| 照抄 ocidol.com 的 18 个工具（产品+覆盖密度） | 它自己是 18 个工具的套件，OCRef 只有一个工具；抄成 18 个薄页是毒药 | 只做 1 个新页；不照抄 |

## 关键数据（该工具 2026-12-19 口径，US 规划师，KD 哥飞版）

| 词 | 月均 / 最新月 | KD | 盘面与判读 | 定稿 |
|---|---|---|---|---|
| oc maker（含 oc makers） | 27,100 | 61.4 难 | 前 10 里 6 席 picrew.me 同站，最弱第 9 DR46 ≈ 373 引用域 | 首页名义主词，**0–3 个月不主攻、Title/H1 不动** |
| oc generator | 5,400 / 4,400 | 30.4 易 | 第 1 名 ocidol.com DR0（但它是 18 工具套件，不是单页运气） | `/oc-generator/` 的目标词，先做 |
| how to make an oc | 1,900 / 11 月 4,400 | 28.3 易 | 信息型教程，指南页已对准 | 现有 `/how-to-make-an-oc/` |
| oc template | 4,400 | 38.7 易 | 前 10 有 7 席大站（tumblr/deviantart/pinterest…），意图是「可复制文字模板」不是生图 | 暂不做独立页；最多用 how-to 一小节吃长尾 |
| oc character sheet generator | 规划师未收录 | 0 极易 | KD 0 只说明竞争弱；未收录＝月搜<10 或词太新分不开，只能写「需求未证实」 | 不单独开页、不当 Title 卖点；只在 `/oc-generator/` 正文 H2 覆盖 |

## 多轮怎么打（下次照这个顺序）

1. **先喂基线再提问**。不要只说「帮我看看这个站」。把 curl 抓到的 title、H1、canonical、JSON-LD 类型、可见面包屑有无、首页有没有链到指南、sitemap 条数、robots、正文词数、产品能做什么，全部贴进问题，要求「逐条拿数据回应或修正，不要顺着我」。
2. **第一轮打四件事**：词有没有量；KD 低是不是因为意图错/没量；top10 有没有大站和弱位、第 1 名靠什么排上来；它说的功能我们真的有没有。对不上就直接点出。
3. **第二轮拿它自己的教程对撞**：把大会 Playbook 原文连同主讲人贴出来，让它二选一。找不到原文 ≠ 原文不存在（它的语料不一定有大会逐字稿）；把出处写全。
4. **第三轮只要三样**：可执行的触发阈值（GSC 哪个指标、哪几个条件、多少天）、复用组件算不算 doorway、哪些目标只是猜的。最后要一份 **「现在做 / 之后做 / 不做」** 的 10 条以内定稿。
5. **对撞完就施工，不再继续问**。先写测试再发布；超过 1 个外部工具结论对不上，不回原处继续辩，拿线上结果结案。

## 从这次对撞抽出来的通用规矩

- **事实基线自己抓**：SEO 工具的「缺 Article」「Title 错」可能是旧快照；以 curl 线上 HTML 为准。把「已有」与「还缺」分两列写，避免把已做的再做一遍。
- **一页一主词，词要有量**：KD 0 但量没有/未收录，不立页。KD 低但前 10 被 7 席大站占、意图是别的东西，也不立页。
- **看盘面不只看 KD**：前 10 里同站占几席、最弱占位者 DR 多少、第 1 名是新品页还是大厂；再决定值不值得做。
- **产品真实高于字面联想**：功能清单只从现有产品/代码/页面 facts 里来，不能按工具名字猜。
- **冲突以更新、更正式的来源为准**：大会 Playbook 明确反对官网自排第一的 Top 10；旧手册里的 Best/Top 2026 清单写法作废。
- **给阈值不给「等」**：用 GSC 数据触发，不凭感觉改 Title。工具给的参考阈值（**未实测，只当初始值**）：上线第 14 天起每 2 周看 1 次，每次用最近 28 天窗口，page=https://ocref.com/、breakdown=query；含 `oc maker` 的查询展示 ≥100、平均排名 ≤30、连续两个 28 天窗口展示在涨且落地页是首页，四条同时满足才动首页 Title（保留 OC Maker 开头），H1 不同时改。2–4 周只有内页曝光不是坏事：首页 Title/H1 不动，补内链与内容；第 8 周仍无核心词曝光再评估。
- **新落地页要真能用**：复用现有组件 + 同一个 API，各自 self-canonical，正文/样例/FAQ 独立写，首屏就能生成。只写一段字 + 一个「去首页」按钮才是 doorway。上线 4–8 周看 GSC：两页同时拿同一个词的曝光时，保留曝光多的，另一页弱化。
- **schema 按真实页面给**：Homepage 的 WebApplication + FAQPage 不动，加 WebSite + Organization（固定 @id；sameAs 只在已有真实官方账号时填）；指南保留 Article，只加可见面包屑 + BreadcrumbList；新页加自己的 WebApplication + BreadcrumbList。首页不加面包屑；不造 aggregateRating/review；不换 SoftwareApplication。FAQPage 不是富结果银弹：只有页面有与可见问答完全一致的内容才加；OCRef 二次复查给 `/oc-generator/` 的 6 条真 FAQ 加了 FAQPage，但不承诺 AEO 引用。
- **别把未核的结论写死**：工具说的“FAQ 富结果已全网下线”“llms.txt 只占 1.1% 请求”这类，未读到一手出处就标「未核」，只作低优先参考，不进施工硬指令。
- **改完要复验，别只写「已完成」**：`npm run verify`、线上 200、JSON-LD parse、404、sitemap 全量、渲染截图、表单模拟请求、部署后真 API 请求、GSC 请求编入索引。真实 API 测试如果用了免费额度，写清楚；没说没验的就不是已验。
- **改导航就要重跑所有宽度**：OCREF 加两个 nav 链接后 768px 成了 `scrollWidth 816 > 768`；`@media(max-width:1120px)` 让 header/nav 可换行后，360/390/768/900/1024/1280/1440 全部 10 页无水平溢出。修改全局布局后，旧的全页宽检只能当基线，不能当结论。

## 2026-12-19 实际落地的结果（OCREF）

- 三次部署：Cloudflare Pages Production main `dca7ca78-6969-4214-a48e-3ac737015e15` → https://ocref.com/oc-generator/ 200；二次复查后 `5e429923`；三次复查后 `07fe17cc`（指南 Title 64→55 / Desc 168→142；生成器 Desc 153→150 并以「OC generator:」开头；首页正文 804→1222 词，新 H2「What does “OC maker” mean here?」）。
- 新页：Title「OC Generator — One Sentence to a 2K Character Sheet | OCRef」，H1「OC Generator — One Sentence In, a 2K OC Character Sheet Out」；`src/components/GeneratorStudio.astro` 被首页和新页共用，同一 `/api/generate`。第一次正文区 683 英文词，二次复查扩写到 main 文本 1298 词（指南 1447 词）。
- 验证：`npm run verify` 全过（11 pages、sitemap 10、4 routes × light/dark/noJS、2 tool forms、10 × 390px mobile checks）；线上 10 个 sitemap URL 全 200、无 CJK、canonical 自指；部署后真实 POST `/api/generate` 200 且有 url（`credited:false`，用了当天 1 张免费额度）；GSC 点「请求编入索引」返回「已将网址添加到优先抓取队列中」。
- 二次复查采纳：OG/Twitter 1200×630 卡片（Base 默认加到所有页）、`/oc-generator/` 6 条 FAQPage、`public/llms.txt`（3 个核心页 URL + 关键事实）、指南 FAQ+对比、生成器正文补强。复验全部通过。
- **二次复查驳回/延后**：它翻供又要求「现在就改首页 Title/H1/Description」（上线才 1 天、GSC 还显示正在处理数据）；仍守 28 天阈值 → 不动。它又建议「Best…把 OCRef 排第一」→ 仍驳回（与 geo_checklist 冲突）。「下个新词页」「站外发帖」→ 未做，站外发前要用户确认。
- 首页 Title/H1、meta description、原 FAQPage/WebApplication 至今没动；没有自动发外链。llms.txt 是在第二轮采纳后才加的。

## 二次复查的教训：同一顾问隔几小时也会翻供

2026-12-19 02:13 左右，同一工具在一天之内又把「现在就改首页 Title/H1/Description」「Best 榜把自己排第一」端上来；上一轮它已承认这两条该撤回/等数据。处理：

- **把定稿、撤回记录、阈值写回文档**，复查时先贴回原文；不凭印象重新投票。
- 判断标准还是「有没有新证据」：GSC 还没有曝光 → 上线第 1 天不做 TDH 大改；没有第三方实测 → 不自排第一榜。
- 可以采纳的新东西只有：不伤主词的低风险结构补强（OG 卡片、已验证的 FAQPage、llms.txt）、扩写有用内容、把已收录页重新请求收录。采纳后重新跑 `npm run verify` 与线上复验。
- **第三次复查（2026-12-19 02:27）**：工具拿「两个内页评分 94→97、89→94，首页 88 分、连续三轮没动」再次催改首页 Title/H1/Description，并重新要求「Best… 把 OCRef 排第一」+ 外链。这次采纳了具体可核的格式修复（指南 Title/Description 超长→55/142、生成器 Description 以 OC generator 开头、首页正文补到 1222 词），首页 TDH 仍不动：page-coach 分是页面体检，不是 GSC 的 query 证据；「说了三次」不是新数据；上线才 1 天多，没有 query 展示/排名，也没有对照可归因。自排第一的榜仍驳回。**规则：体检分/重复催办都不能代替 query 数据。** 到 24 小时后再读 GSC，等展示≥100、均位≤30、两窗涨、落地页是首页才动 Title，且一次只动一个变量。
- **第四次复查（2026-12-19 02:38，对撞收敛）**：工具复测三页 90 / 99 / 98 分（首页 / generator / 指南），承认 GSC 三处仍「正在处理数据」、没有任何 query 展示与平均排名；正式撤回首页 Title/H1/Description 改动和更早的「用 oc character sheet generator (KD 0) 当首页 Title 卖点」；再次承认官网写 Best 榜自排第一是它的错。定稿：今天 TDH 不动、不加新页。若将来达标后改了：改后 14 天对比改前 14 天，含目标词查询的展示环比跌 ≥50% 或平均排名跌 ≥3 位，且 Google Trends 确认需求没跌 → 回滚。若改前就是 0 曝光，4 周仍 0 曝光不能判对错、不回滚，去查收录/内链/外链。**术语：规划师未收录不等于没人搜，只能写「需求未证实」；不能把它当有量，也不能当 Title 卖点。**
- 明天/下次读 GSC 的清单：已编入索引数、未编入原因（已发现未编入/已抓取未编入）与示例 URL；28 天 query 展示/点击/平均排名；28 天首页/新页/指南展示；两个内页 URL Inspection（在 Google 上、上次抓取、规范网址）；sitemap 已发现数 vs 10；首页 TDH 四条门槛；回滚线。逐项见 OCREF `docs/gsc-read-checklist-2026-12-20.md`。

## 复用的对撞提问骨架

> 你是我的 SEO/GEO 顾问。我先把 2026-__-__ 的线上实测基线贴给你：〔title / h1 / canonical / JSON-LD 类型 / 内链 / sitemap / robots / 词数 / 产品实际功能〕。
> 请逐条拿数据回答，不要顺着我：① 每个候选词给月量、最新单月、KD、前 10 的意图与席位、最弱占位者的 DR，并标出数据日期和口径；② 哪些建议会导致新建页与现页自我竞争，给出页面分工表；③ 对已有页面的每个「缺 X」先说线上现状；④ 所有建议给置信度与验收指标；⑤ 最后用「现在做（可逆、可验收）/ 之后做（写清数字触发）/ 不做（写原因）」各列 10 条以内。数据拿不到就写未查到，不要编。
