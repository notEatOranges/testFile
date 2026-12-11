# CHANGELOG

> 2026-10-14 建（规矩：本仓库每次修改，同一会话在此记一笔——改了什么/为什么/影响面/踩坑）。

## 2026-12-11

### 身份证规则加固、高中生快捷、按年龄生成与号码反填（用户令「加个高中生快捷 还有可以根据年龄来生成」「自己填姓名 身份证号 然后自动补全正确信息」「身份证号码生成也要符合格式」）

- **改了什么**：
  - `mock-data-pro/id-card.html`：新增「高中生（约15–18岁）」；快捷年龄从写死年份改为按当前日期倒推，新增指定年龄 0–120；新增身份证号输入反填。号码反填先做 18 位格式、区划库、真实出生日期、性别位、GB 11643 校验位五层校验，通过后反填出生/性别/地区，姓名保留用户输入；改动出生或性别会退出反填态，改姓名/民族/领证日期不会把号码改掉。
  - `mock-data-pro/js/app.js`：新增大陆身份证完整复核函数，生成后强制检查 18 位正则、实际地区码、真实出生日期、生日一致性、性别奇偶和 GB 11643 校验位；失败直接抛错，不输出坏号。自定义生日控件限制到今天，历史无效/未来值生成时忽略。外部 `app.js` 版本 bump 到 v1.4.7。
- **踩坑修复**：卡面页号码生成把带横线生日拼入号码；女性顺序码尾号 10 时误把 `10` 整个作为第 17 位，导致 19 位。已改为统一解析 YYYY-MM-DD、顺序码取第 17 位奇偶数字。
- **验证**：Node 批量规则测试，卡面页 1271 个样本且 0–120 岁全覆盖；主生成器 6180 个样本、518 个行政区划全覆盖；合法号码反填、坏校验位拒绝、2 月 30 日/未来出生兜底均通过。`app.js` Node syntax check 通过。
- **影响面**：仅 mock-data-pro 两个页面和生成逻辑；线下本地验证，发布后需浏览器复核。

## 2026-12-10 (3)

### 三页互跳链接补全（用户令「身份证生成 二维码处理 还有 身份信息生成几个页面要有互跳啊链接啊」）

- **现状盘点**：mock-data-pro/index.html 本就有「身份证生成 / 二维码工具」双链接，未动；缺的是 id-card.html 和 qr-toolbox/index.html 两个方向的入口。
- **改了什么**：
  - `mock-data-pro/id-card.html`：返回链接旁新增「二维码工具 →」（复用 .backlink 样式，新窗口打开）。
  - `qr-toolbox/index.html`：顶栏 topbar-right（模式切换与解码按钮之间）新增「测试数据」「身份证」两枚胶囊链接——样式随 decode-jump 按钮系（三主题自适应，用 var(--line)/var(--input-bg)/var(--ink-2)/var(--accent)），**内联 <style> 于 HTML，不碰外部 css/style.css，免 bump ?v=**；绝对 URL，Chrome 扩展形态下点开也落到线上页。
- **验证**：改后 curl 三页断言各自新链接标记在位（发布后复核）。
- **影响面**：三页顶栏/侧栏导航；页面核心功能零变化。

## 2026-12-10 (2)

### 身份证人像面版式对齐参考图：空格年月日出生（用户令「人像面布局按照这个样子来」）

- **最终形态**（仅 `mock-data-pro/id-card.html`，内联逻辑无需 bump 缓存参数）：
  - 人像面出生行改「2012 年 04 月 21 日」空格 + 补零格式（对齐参考图；原为紧凑「2012年4月21日」）。
  - 底部行保持 **本人完整公民身份号码**（无监护人行、不打星）。
- **踩坑（返工记录）**：第一版照搬了参考图（百度百科儿童证样证）里的「监护人身份证号码 4305************」行，被用户当场否掉——**真实居民身份证（含未成年人）人像面就是本人号码，无监护人行不打星，参考图系特殊样证不可照搬**；已完整回退监护人字段（ageAtIssue/guardianShow 全清）。中间还踩了一脚：监护人号码生成时把带横线的 `randDate` 结果直接喂 `makeId`，号码混入 `-` 两天横线显示——教训：喂给 `makeId` 的出生必须是纯 `YYYYMMDD`。
- **验证**：内联脚本 `node --check` 通过；断言 guardianShow/ageAtIssue/监护人 全部清零；线上 curl + 浏览器截图确认。
- **影响面**：仅此页人像面出生格式与号码行来源；号码行数据源回归持证人本人 `p.id`。

## 2026-12-10 (1)

### 身份证生成器加「幼儿园」快捷年龄段（用户令「给这个加个幼儿园快捷选项」）

- **改了什么**（仅 `mock-data-pro/id-card.html`，逻辑全内联无外部 js/css，无需 bump 缓存参数）：
  - 快捷年龄段按钮排新增「幼儿园」（排在 未成年人/小学生 之间）：3–6 岁，出生区间 2020-01-01 ~ 2023-12-31（以 2026 年为基准，与既有各段同口径）。
  - `AGE_RANGES` 加 `kindergarten` 条目（label/hint/from/to），按钮事件与 URL `?age=` 参数均为通用实现，加条目即全链生效（含输出标注「（幼儿园（约3–6岁））」）。
  - **踩坑修复**：`makePerson` 里领证日期 = 出生+6 岁，幼儿园段会算出**未来日期**（2021 年后出生 → 2027+ 办证），身份证出现未来签发日期不合理；给 issue 加「不超过今天」钳制（对既有各段无影响——它们出生+6 全在过去）。
- **验证**：抽出内联脚本 `node --check` 语法通过；`calcValid` 既有 age<16 → 5 年档自动覆盖 3–6 岁；有效期限 = 今天+5 年，合理。
- **影响面**：仅此页；既有四个年龄段行为不变。

## 2026-12-08 (3)

### 主题状态三页共享 + id-card 页补主题按钮与亮色皮肤（用户令「夜间模式状态不能做到3个页面共享一个状态吗？还要挨个改 麻烦」）

- **改了什么**：
  - 主题偏好统一到**单一 key `localStorage.testfile-theme`**（同源 1996818.xyz 全站共享）：mock-data-pro（弃 `mdp_theme`）、qr-toolbox（弃 state.theme 持久化）全部改读/写共享 key，首次加载自动迁移旧 key（读 `mdp_theme` → 读 `qrtb.state.v3` 里的 theme，命中即接管）。
  - 三页都挂 `window.addEventListener('storage')`：**已打开的其他页不刷新实时跟随**（storage 事件只在别的标签页触发，本页点击即时生效）。
  - `mock-data-pro/id-card.html`：原固定暗色设计升级为双主题——暗色（原值）为默认，新增亮色变量集（页面底/面板/输入/按钮/输出框全部变量化；身份证卡面画布是浅色卡 artwork，两主题共用不动）；面板标题行加与另两页同款的 🌓 主题按钮；同样的共享 key + storage 联动 + 旧 key 迁移；`color-scheme` 随档位（原生日期控件弹层跟随）。
  - 版本：mock app.js v1.4.4→**v1.4.5**（css 未动保持 1.3.0）；qr app.js v1.11.0→**v1.12.0**（css 未动保持 1.11.0）；id-card.html 无版本化本地资源。
- **为什么**：用户反馈三页各存各的、要挨个切，太麻烦。同源下 localStorage 天然共享，之前分 key 是设计失误。
- **影响面**：仅主题偏好存取与 id-card 页皮肤；生成/解码逻辑零改动。Chrome 扩展侧 app.js 同步改，但扩展是独立 origin，共享 key 只在扩展内部生效（网页与扩展互不影响）。mp.html 未做主题（不在本次三页范围）。
- **踩坑**：① qr 的旧 `state.theme` 若从 state 字面量移除，deepMerge 不会再把它载入 state，迁移会失效——故保留 `theme:'auto'` 字段仅作迁移读取，实际读写全走共享 key。② 迁移链最初没把共享 key 里的显式 `'auto'` 当权威值：用户切回「跟随系统」后 `testfile-theme='auto'`，读取时却继续回退 `mdp_theme` 旧值（可能还是 light/dark），按钮档位与实际渲染不符、跨页继承错档——已修：共享 key 非 null（含 auto）即采信，只有 key 不存在才走旧 key 迁移（双标签实测抓到）。

## 2026-12-08 (2)

### 两页加主题三档手动切换按钮 + CF 缓存毒化抢修（用户令「实在不行你就加手动调整的按钮出来」）

- **改了什么**：
  - `mock-data-pro` 与 `qr-toolbox` 顶栏各加一个主题按钮：**🌓跟随系统 → 🌙暗 → ☀️亮** 循环点击，hover/`title` 显示当前档位，偏好记忆（mock 存 localStorage `mdp_theme`；qr 存 state.theme 走原 `qrtb.state.v3` 持久化）。auto 档不写 `data-theme`，交给 `prefers-color-scheme`；手动档由 `:root[data-theme="dark"]`（复制同一套暗色变量）与 `:root:not([data-theme="light"])` 的媒体查询双轨生效，`color-scheme` 随档位切换。
  - mock-data-pro 顶栏右侧包了 `.topbar-right`（links + 主题钮），移动端 .links 隐藏时主题钮仍可见；qr-toolbox 主题钮复用 `.decode-jump` 样式（选择器并列）。
  - 版本号 bump 到**全新缓存 key**：mock css v1.2.0→**v1.3.0**、app v1.4.3→**v1.4.4**；qr css/app v1.10.0→**v1.11.0**。id-card.html 固定深色设计，不加切换。
- **为什么**：① 用户要手动档兜底（系统/浏览器主题不一致时也能切暗色）；② **CF 缓存毒化事故**：上一版发布后 Pages 构建窗口期内 `css?v=1.2.0`/`?v=1.10.0` 两个 key 被 curl 轮询和浏览器访问过，CF 把**旧 css** 缓存进这些 key（响应头 `Cache-Control: max-age=14400`，4 小时），实测 `?v=1.2.0` 返回 dark块=0 的旧文件而全新 query 直源 dark块=1——即使用户 Ctrl+F5 拿到新 html，html 引用的还是毒化 key 的旧 css，这就是「线上还是日间模式」的根因。**教训：发版后严禁在 Pages 构建完成前用新版本号参数探测线上（会把旧内容钉死在 CF 4 小时）；发版探测一律用随机 query 或等构建完再验证。**
- **影响面**：纯前端；两页 html 的 css/js 引用换全新 key，CF 必回源取新文件。无逻辑改动。id-card 入口本身已在上一版上线（线上 html 已含 `href="id-card.html"`，截图右上角「二维码工具」左侧）。
- **踩坑**：无新坑；本轮 curl 诊断时误用双 `-o` 在 E 盘根目录落下 `E:\tmp_body`，当场已删（规矩 20 自检）。

## 2026-12-08

### mock-data-pro + qr-toolbox 跟随系统黑暗模式；身份证生成器并入 mock-data-pro；二维码顶栏加「解码」直达（用户令）

- **改了什么**：
  - `mock-data-pro/css/style.css`：全部硬编码颜色收进 CSS 变量（新增 --ink-3/--topbar-bg/--input-bg/--hover-soft/--selected-soft/--pop-* 等 20 余个），加 `@media (prefers-color-scheme: dark)` 暗色块与 `color-scheme: light dark`；日期输入原来的 `color-scheme: light` 移除（跟随根节点）。亮色取值与原来逐条一致，亮色外观不变。
  - `mock-data-pro/js/app.js`：两处内联 `color:#4f46e5`（已选地址预览、全选标签）改 `var(--accent)`，暗色下不再发黑。bump v1.4.2→**v1.4.3**。
  - `mock-data-pro/index.html`：顶栏 links 新增 `身份证生成 →` 内部跳转；css bump v1.1.3→**v1.2.0**。
  - `mock-data-pro/id-card.html`：**新增**——把工作站 `NEC8_KEYs/test-data/id-cards/身份证生成器.html` 整页并入（卡通测试身份证：年龄段/单人微调/批量生成/ZIP 导出，自带暗色 UI 与 CDN 的 html2canvas+JSZip），面板顶部加 `← 返回测试数据生成器` 回跳链接。
  - `qr-toolbox/css/style.css`：同样变量化 + 暗色块（预览棋盘格/下拉弹层/logo 网格/日历/识别结果框全覆盖），`color-scheme: light dark`。bump v1.9.0→**v1.10.0**。
  - `qr-toolbox/index.html` + `js/app.js`：顶栏 mode-switch 右侧新增 **「📷 解码」胶囊按钮**（包一层 .topbar-right），点击 = 切回二维码模式 + 选中「识图转码」tab + 平滑滚动到上传框；识图转码 tab 激活时按钮同步高亮。app.js bump v1.9.0→**v1.10.0**（vendor/logos/calendar 未动保持 1.9.0）。
- **为什么**：用户令「mock-data-pro 要跟随系统黑暗模式；身份证生成器功能接进去加个跳转；二维码也要黑暗模式、还要有解码功能」。解码功能本身 2026-10-14 已有（识图转码 tab + jsQR），这次把它提为顶栏显眼入口。
- **影响面**：纯前端样式与入口，生成/识别逻辑零改动；Chrome 扩展 popup 用独立 popup.css 不受影响，扩展选项页若复用 style.css 则同样获得暗色跟随（属正向收益）。
- **发版记录**：2026-12-08 用户当次点头后 commit+push 上线；同批带上了 2026-11-17 起 mock-data-pro v1.4.2 等历史未提交改动（此前一直没推，线上一直是 v1.4.1）。AAAA项目坑点 那批删除仍留在工作区未提交。
- **踩坑**：解码直达按钮若放进 mode-switch 容器会被 `data-mode` 委托点击逻辑吃掉（state.mode=undefined），故独立成按钮并包 .topbar-right。

## 2026-11-29

### AAAA项目坑点 目录整体退役，坑点唯一去处改为 Obsidian vault

- **改了什么**：删除 `AAAA项目坑点/` 目录（本次实际落盘 22 篇，历史 git 中另有 41 篇早前已迁走），全部坑点按新命名原样迁入 Obsidian `sources/个人/项目坑点/`；本仓库不再保留坑点正本。
- **为什么**：用户 2026-11-29 要求「文档记录有且仅有 Obsidian 一个位置」。旧 Codex/Claude 全局规则把本目录当自动落盘点，与 vault 既有规范冲突，现已统一废止。
- **影响面**：仅删坑点文档并更新本 CHANGELOG；`qr-toolbox/` 等源码不动，项目代码与构建未受影响。历史版本仍在 git 对象库中，不再作为可引用正本。

### 新增仓库级 AGENTS.md 兜底规则

- **改了什么**：新建 `AGENTS.md`，声明本仓库不存放坑点、唯一去处为 Obsidian vault；同步修订 `skills/obsidian-vault/SKILL.md`。
- **为什么**：Codex/Claude 全局规则已改，但 ZCode / WorkBuddy / OpenCode 及 VM106 各工具的全局规则原先只写凭据规则、没写坑点位置，存在「换个工具就忘」的缺口；仓库级规则对任何进入本仓库的 AI 工具都生效。
- **影响面**：仅规则文件，不碰源码与构建；Windows 与 VM106 两套全局规则文件均已补齐同一条款。

### 新增 Windows 与 WSL SSH 别名解析分流坑点

- **改了什么**：新增 `AAAA项目坑点/Windows与WSL SSH别名解析分流坑点.md`，记录同一 SSH 别名在 Windows PowerShell 与 WSL/Bash 下解析到不同地址的排查方法。
- **为什么**：VPS 清理任务中，Bash/WSL 的 `vps-ts` 命中 `198.18.x.x` fake-ip 并连接失败，而 Windows PowerShell 的 `vps-ts` 可正常连接；按全局规则归档到跨项目坑点库。
- **影响面**：仅新增坑点文档并更新本 CHANGELOG，不改仓库代码、配置或其他文件。

### 补充独立 systemd 定时器与 DNS fake-IP 验证坑点

- **改了什么**：更新 `AAAA项目坑点/独立systemd定时器清监控清单后仍推送坑点.md`，补充三个旧 WorkHub 域名已从 Cloudflare 注销，以及本机 fake-IP 不能作为 DNS 记录仍存在的判断依据。
- **为什么**：本地 `Resolve-DnsName` 对已删除域名仍返回 `198.18.x.x`，容易把代理 DNS 接管误判成线上记录残留；最终应以 Cloudflare API 和远端公共 DNS 查询为准。
- **影响面**：仅更新坑点文档和本 CHANGELOG，不改代码、DNS 或服务器配置。

## 2026-11-28

### 新增 Typora 主题安装与系统明暗跟随坑点

- **改了什么**：新增 `AAAA项目坑点/Typora主题安装与系统明暗跟随坑点.md`，记录 Typora 主题必须放在 `themes` 根层、当前主题存放在十六进制编码的 `profile.data`、后台进程会覆盖外部配置，以及单文件主题需额外补齐侧栏/大纲明暗变量。
- **为什么**：安装 Sylvan 时实际踩到“主题目录套了一层导致不识别、改配置被残留进程写回、正文深色但大纲仍白底”三个隐蔽问题，按全局规则归档到跨项目坑点库。
- **影响面**：仅新增文档并更新本 CHANGELOG；不改仓库代码、配置或其他文件。

### 新增 ZCode 记忆文件重复膨胀坑点

- **改了什么**：新增 `AAAA项目坑点/ZCode记忆文件重复膨胀占满C盘坑点.md`，记录 ZCode 记忆 Markdown 被循环追加到 14.31 GiB 的异常特征、只读排查方法和安全处理顺序。
- **为什么**：本机 C 盘扫描发现 `life-restart-port.md` 中同一记忆头重复 `1,048,576` 次（正好 `2^20`），属于典型隐藏目录大文件坑，按全局规则自动归档到跨项目坑点库。
- **影响面**：仅新增文档，不改任何项目源码或配置。

### 新增 Codex 桌面版存储路径分散坑点

- **改了什么**：新增 `AAAA项目坑点/Codex桌面版存储路径分散坑点.md`，记录 MSIX 程序本体、`%USERPROFILE%\.codex` 用户数据、`AppData\Local\Packages` Junction 与 `E:\WpSystem` 真实缓存目录的关系及排查命令。
- **为什么**：实测 Codex 桌面版安装与数据分散在 C/E 两盘，若只看安装目录或只看 Junction 会误判占用，也容易把 `WindowsApps`、`WpSystem` 当垃圾目录误删。
- **影响面**：仅新增文档，不改任何项目源码或配置。

## 2026-11-17 (5)

### mock-data-pro 职业/用户名/密码改为默认不勾选（用户令「用户名密码这些默认不勾选」）

- **改了什么**：computeFields 中 occupation/username/password 三个新字段 default true→false（其余新字段本就默认关）；app.js bump v1.4.1→**v1.4.2**。
- **影响面**：仅默认勾选状态——字段仍在复选框列表里，需要时勾上即可；用户手动勾过的状态当次会话仍记忆（userFieldPrefs）。已验证 CN/US/JP 三国默认全关。

## 2026-11-17 (4)

### mock-data-pro 生成数量上限 200→2000，下拉改自由输入（用户令「上限」「上线」）

- **改了什么**：`index.html` 数量控件 select(1~200 档位)→number 输入框（1~2000，默认 30，标注上限）；`app.js` generate() 对取值钳制 `Math.min(2000, Math.max(1, parseInt||1))`；app.js bump v1.4.0→**v1.4.1**。`.batch-row input` 样式已有复用。
- **为什么**：用户嫌 200 条上限小；自由输入比固定档位灵活。
- **验证**：浏览器实测默认 30/输入 500 出 500 行、输入 99999 钳到 2000；语法过。本轮连同 (3) 的加厚改动一起提交上线。

## 2026-11-17 (3)

### mock-data-pro 信息全面加厚：扩展资料字段（国内外）+ 地区库大扩容 + 国外公司/性别/固话本地化（用户令「国外信息还有国内信息可以更全面更详细」）

- **改了什么**（`mock-data-pro/js/app.js` + `index.html` bump app.js v1.3.0→**v1.4.0**）：
  1. **新增扩展字段（国内外通用，默认勾选：职业/用户名/密码；其余勾选自取）**：职业（25 个中文池 + 各国当地语言池）、学历、婚姻状况、身高(cm)、体重(kg)、血型、用户名（CN=拼音+数字如 hulin1623；国外=名.姓/名姓+数字）、密码（12 位，大小写+数字+符号四类各至少 1，剔除易混淆 0O1lI）。
  2. **CN 特有新增**：QQ号（6~10 位加权位数）、车牌号（**省简称跟所选省份**，如选黑龙江出 黑A12345；字母位不含 I/O）。
  3. **国外新增**：固定电话（美/加走 NANP 虚构段 xxx-555-01xx、英走 Ofcom 影视段、日/韩/德/法/俄/泰/澳/马按各国常见格式，区号取地区数据）；**性别本地化**（US→Male/Female、日→男性/女性、韩→남성/여성、德→Männlich/Weiblich 等，内部校验逻辑仍用 男/女 不受影响）；**公司名本地化**（德 Rhein Software AG、日 アオキ食品株式会社、韩 한빛기계(주)、俄 ООО «Северный Техно»、泰 บริษัท สยามอิเล็กทรอนิกส์ จำกัด；日韩俄泰拉丁模式同步转写 Takara Machinery Co., Ltd.）。
  4. **地区库扩容**：US 7→19 州（+宾夕法尼亚/俄亥俄/佐治亚/北卡/密歇根/新泽西/弗吉尼亚/亚利桑那/科罗拉多/俄勒冈/内华达/明尼苏达）；英格兰 5→10 城（+布里斯托尔/纽卡斯尔/谢菲尔德/诺丁汉/考文垂）；JP 6→11 县（+福岡/宮城/広島/静岡/兵庫）；KR 5→12（+大田/光州/蔚山/忠清南北/全北/庆南）；DE 5→10（+巴登-符腾堡/下萨克森/萨克森/勃兰登堡/图林根）；FR 4→8（+奥克西塔尼/卢瓦尔河/上法兰西/大东部）；CA 4→6（+马尼托巴/萨斯喀彻温）；AU 5→8（+塔斯马尼亚/首都领地/北领地）；RU 5→8（+鞑靼斯坦/斯维尔德洛夫斯克/新西伯利亚）；MY 6→9（+霹雳/森美兰/马六甲）；TH 4→6（+呵叻/宋卡）。新地区全带 local（日韩俄泰带 latin），邮编前缀/区号配套。
  5. 顺手修数据：斯旺西区号 '1792'→'01792'（缺前导 0）。
- **为什么**：用户令信息更全面详细——注册类表单常要用户名/密码/职业，测试资料要身高体重血型学历婚姻，CN 车牌/QQ 补齐国内特色，国外固话/本地化公司性别让整套身份更真实。
- **影响面**：仅 `mock-data-pro/`；证件生成（依赖 ctx.gender 中文值）不受性别本地化影响（输出列才转换）；CSV 导出自动带新列。
- **验证**：Node 回归 v3——地区完整性（拉丁国 latin 齐全性+数量断言）、13 国 × 双模式 × 150 条（密码强度/用户名格式/扩展字段/身高体重血型范围/车牌正则/QQ/固话格式/公司后缀/性别本地化）+ 样例人工过目全过；浏览器实测 CN/US 生成与表头正常，新州（Arizona/Tucson）生效。临时服务/测试文件已清理。
- **踩坑**：① 车牌字母池 23 字符写成 randInt(0,23) 越界出 "undefined"（必须 randInt(0, len-1)）；② 国外固话 fallback 写成 CN 生成器——`C.gen.landline || genLandline` 对国外配置必落到 CN 版，改按 regionSystem 分派；③ 测试正则两处过窄漏判：车牌省简称类漏「蒙」、俄企只认 ООО 漏 ПАО（均为合法数据，测试改宽）。

## 2026-11-17 (2)

### mock-data-pro 新增「输出文字」切换：当地语言 ↔ 拉丁转写（日/韩/俄/泰，用户令「可以转换成多语言最好」）

- **改了什么**（`mock-data-pro/js/app.js` + `index.html` bump app.js v1.2.0→**v1.3.0**）：
  1. 生成选项卡新增「输出文字」下拉（**仅日/韩/俄/泰显示**，这些国家有非拉丁文字）：`当地语言`（默认）/ `拉丁转写（英文表单）`；选择记忆到 localStorage（key `mdp_script`）。
  2. 拉丁模式整套切换：姓名用拉丁转写池且**西式顺序**（`Haruto Sato`，名 姓）；街道用新增 `streetsLatin` 罗马字池（Sakura-dori/Teheran-ro/Sukhumvit Road/Tverskaya Street）；城市/州用地区库新增的 `latin` 字段（渋谷区→Shibuya、강남구→Gangnam、Балашиха→Balashikha、พัทยา→Pattaya）；日文地址拉丁格式 `5-17-8 Marunouchi`（番地前置）。
  3. areaInfo 三处构造（getAddressInfo/randomAddrInfo/currentAreaInfoFromSelection）统一加 `l1Latin/l2Latin`，回退链 latin→local→name（拉丁国家无 latin 字段自动等于当地语言，US 等不受影响）。
  4. JP 地区库补 `latin`（此前 JP 无 local 字段——日文即当地语言，现在 latin=Tokyo/Osaka/Shibuya…）。
- **为什么**：很多国外网站的表单是英文的，日文汉字/谚文/西里尔/泰文地址贴不进去——同一身份可切「当地语言」（填当地站）或「拉丁转写」（填英文站）。
- **影响面**：仅 `mock-data-pro/`；拉丁国家与 CN 行为完全不变（下拉直接隐藏）。
- **验证**：Node 双模式回归（当地模式 13 国 × 200 条原断言全过 + 拉丁模式 4 国 × 200 条全 ASCII 断言、西式姓名顺序、邮箱格式）+ 浏览器实测（显隐：中/美藏、日显；拉丁↔当地切换生成、localStorage 记忆均正常）。临时测试文件已删、临时服务已停。
- **样例**（JP 拉丁）：`Tsubasa Shimizu | 7-3-21 Ginza | Sakai | Osaka | 590-4331`；（JP 当地）：`清水 新 | 日本橋4-6-12 | 京都市 | 京都府 | 600-6964`。

## 2026-11-17

### mock-data-pro 国外地址重做：街道单列 + 城市/州/名/姓拆列 + 全部当地语言（用户两项反馈）

- **改了什么**（`mock-data-pro/js/app.js` + `index.html` bump app.js v1.1.2→**v1.2.0**）：
  1. **详细地址不再拼城市/州/邮编**：`genAddressEN/GB/JP/KR/DE/FR/SG/MY/TH/RU` 全部改为只输出街道行（Address Line 1），城市/州/邮编各自出列——旧版把 `, 布法罗, US-NY 14224` 整串塞进地址列，用户填国外表单时地址第一行带着一堆多余内容。
  2. **国外新增 4 列**（默认勾选）：`名(First)`、`姓(Last)`、`城市`、`州/省`，对应国外表单的标准字段（此前没有城市列，用户只能拿单位名称糊弄 City 字段）。地址列标签国外显示「地址(街道)」。
  3. **当地语言**：`FOREIGN_REGIONS` 13 国全部加 `local` 字段（布法罗→Buffalo、慕尼黑→München、首尔特别市→서울특별시、曼谷→กรุงเทพมหานคร…），生成的城市/州/地址全部用当地语言输出；街道词库 jp/kr/th/ru 换本地文字（桜通り/테헤란로/ถนนสุขุมวิท/Тверская улица），地址格式按各国习惯（美 `517 Lincoln Rd`、日 `青葉通り3-11-29`、韩 `테헤란로 152`、德 `Gartenstraße 42` 街道+门牌、俄 `Тверская улица, 15`、泰 `931/59 ถนนสีลม`）。
  4. **姓名同步当地语言**：jp/kr/ru/th 姓名池换本地文字（田中 太郎/신민준/Дмитрий Попов/สุดา พรหมมา），日=姓+空格+名、韩=姓+名相连；保留拉丁转写池 `LATIN_NAME_POOLS` 专供邮箱生成（非拉丁姓名提不出字母时兜底）。
  5. 地址下拉选项显示「中文 当地名」（如 `布法罗 Buffalo`），可直接按英文名搜索；地区选中预览同步显示两种文字。
  6. 顺手修历史乱码：CN 桃园市「中\uFFFD的区→中坜区」「大\uFFFD里区→大里区」（文件里 2 个 U+FFFD）。
- **为什么**：用户令（截图国外收货地址表单）：「1. 不要补充缺失内容 2. 国外地址要有那个对应的语言」——即地址行不许多塞内容、城市/州/姓名要跟国家语言走。CN 生成逻辑零改动。
- **影响面**：仅 `mock-data-pro/`（js/app.js、index.html 版本参数）；csv 导出列随字段清单自动带上新列；根目录旧版 `mock-data-generator.html` 未动。
- **验证**：Node 截取纯逻辑段回归——13 国 × 300 条断言（地址无逗号拼接/无邮编混入、拉丁系无中文、韩/泰/俄本地文字、邮箱格式、名姓拆分）+ 布法罗确定性断言（城市=Buffalo、邮编前缀 142、州=New York）全过；本地起临时 http.server 浏览器实测 US/JP/DE 三国页面生成正常（验证完已停服务）。测试脚本为一次性 `_selftest.js`，已删。
- **踩坑**：① 俄语地址规范本身是「街道, 门牌号」带逗号，断言别按"无逗号"一刀切；② 柏林 Berliner Straße/吉隆坡 Jalan Bukit Bintang 街道名天然含城市名子串，"地址不含城市"断言误报；③ `randomAddrInfo()` 跟模块态 `currentCountry` 走，脱离页面单测必须先切国家，否则 13 国全拿中国 areaInfo；④ IAB 打不开 file://，验证静态页要临时起本地 http.server（用完即关）。

## 2026-10-28 (2)

### gkd/ 全量盘点 + NEC8 每日自动补充任务（订阅升 v2）

- **改了什么**：① `gkd/gkd.json5` 升 v2——对照官方订阅(registry.gkd.li v185,覆盖610应用)全量盘点手机 94 个第三方应用后,人工补 9 个缺口应用（王者营地/和平营地/红果免费短剧/biubiu加速器/华住会/115生活/OKTV/GameHub/一嗨租车,开屏跳过+部分弹窗文本关闭）;② 新增 `gkd/apps.json` 装机清单档案（94 应用:aapt2 提取中文名/官方覆盖位/个人规则位/自动策略 never18+off39+stub37）;③ 新增 `gkd/cron/check.cjs`+`check.sh`——NEC8(VM103) 每日 9:00 定时任务,拉官方订阅对照清单,为新增缺口自动补文本兜底规则并 push;④ `gkd/README.md` 增补部署文档。
- **为什么**：用户令「所有 app 检查一遍该补的补上,nec8 搞每日定时任务每天 9 点检查更新补充」。官方订阅已覆盖 44 个;未覆盖 50 个中银行政务认证类 18 个标记 never 严禁自动规则,纯工具 39 个标记 off,剩余缺口人工补齐后 cron 兜底未来新装应用。
- **影响面**：仅 `gkd/` 目录+本文件;VM103 侧部署 `~/gkd-cron/`（json5 依赖）+ dev 用户 crontab,推送走既有 `~/NEC8-testFile` 克隆（github_main key）。
- **踩坑**：① `pm list packages -f` 的 APK 路径自带 `==`,`cut -d=` 会截断路径,须 `sed 's/=[^=]*$//'`; ② 提取应用名要在同一循环里同时喂 adb(POSIX 路径,禁转换)和 aapt2(Windows 路径,要转换)——export MSYS_NO_PATHCONV=1 后 aapt2 收不到转换,必须 cygpath -m 手工转; ③ 首轮批量 label 全空即此坑; ④ Git Bash 会话丢 MSYS_NO_PATHCONV 时单字符 `/` 参数会被转成 `D:/Program`,逐字符注入 URL 须每命令补前缀; ⑤ 发现手机 GKD 一直没装官方订阅(此前只算了覆盖没实际生效),装机补上。

## 2026-10-28

### 新增：gkd/ GKD 个人订阅（静态 JSON5,零构建）

- **改了什么**：新增 `gkd/gkd.json5`（个人订阅:全局兜底开屏跳过[默认关,已排除银行/政务/支付类] + 荣耀应用市场/天气/图库/百度输入法荣耀版/小黑盒 的开屏与弹窗文本兜底规则）与 `gkd/README.md`（维护指南:结构速查/加规则流程/导入深链）。
- **为什么**：用户令参照 gkd-kit/subscription-template 给定制版 GKD 安排个人订阅。模板走 TS+@gkd-kit/tools 构建,但 GKD 订阅原生支持 JSON5（官方订阅即直接供 gkd.json5）,故跳过构建链直接手写最终格式,托管到本仓库 Pages,零 CI 零依赖。
- **影响面**：纯新增 `gkd/` 目录,不改既有文件。订阅地址 https://1996818.xyz/testFile/gkd/gkd.json5 ,已导入手机定制版 GKD。
- **踩坑**：① 当晚公司网 DNS/GitHub 间歇抽风（clone 订阅模板多次被 reset,registry.gkd.li 解析失败）,模板结构改经 WebFetch 获取;② 守护订阅里 id 必须全局唯一（用了 20261028）,version 改规则必 +1 否则 GKD 不提示更新;③ 本仓库工作区有大量遗留未提交改动,只 add `gkd/`,严禁 -A。

## 2026-10-14

### 新增：qr-toolbox 二维码·条形码生成器（网页 + Chrome 扩展同源）

- **改了什么**：新增 `qr-toolbox/` 完整目录（17 文件，613KB）：主页面 index.html + css/js/vendor（本地打包
  qr-code-styling 1.5.0 / jsQR 1.4.0 / JsBarcode 3.11.6）、100 款中文标识预设 logo（js/logos.js，由
  build/gen-logos.py 从 bootstrap-icons 1.11.3 生成）、MV3 扩展三件套（manifest/popup/icons）与构建工具。
- **为什么**：用户令「二维码生成工具和测试数据生成器一样放进 git 仓库并托管在线访问」；本仓库即 1996818.xyz
  的 Pages 源，推上来即上线，在线地址 https://1996818.xyz/testFile/qr-toolbox/ 。
- **影响面**：纯新增目录，不改仓库任何既有文件；工作区 `NEC8_KEYs/chrome-plugins/qr-toolbox` 副本已删，
  **此目录为唯一源码归宿**（用户令：以后改二维码生成器就改这里）。
- **功能**：9 种内容类型、以图生图（识图重生成）、码点/定位角/渐变皮肤、马卡龙配色、100 logo（分类+搜索+
  自定义上传自动抠白底）、19 种条形码、PNG 导出/复制、设置持久化、紧凑应用壳布局；100% 本地离线。
- **踩坑**：① state.values 必须「类型→字段名→值」两层对象，首版把 text/url 写成字符串导致 strict 模式
  监听器抛错、永不出码（已修+坏结构回退）；② PowerShell System.Drawing 嵌套函数坐标表达式踩 op_Multiply
  on Object[]，白色底悄悄没画上，改硬编码坐标后通过；③ jsQR 对大logo+圆点+渐变花码识别有限（生成端正常，
  已自动 H 级纠错缓解）；④ bootstrap-icons 无 at-sign/smartphone/sailboat/navigation/utensils，候选清单
  已换 at/tablet-fill/signpost-split-fill/geo-fill/shop-window。
- **测试**：本地 http 服务实测——生成内容 jsQR 回读一致（含 WiFi 密码转义）、马卡龙联动、logo 应用+EC 自动
  升级、条形码合法渲染+非法拦截、识图→重生成全链路、紧凑布局与透明底视觉验收均通过。

### 2026-10-14（晚二）：识图入类型、Logo 卡右移、H5、共享 logo 库、白衬底圆角修复（用户 6 项反馈）

- **改了什么**：
  1. 「以图生图·识别已有二维码」从右栏独立卡片改为**内容类型第 10 个 tab「📷 识图转码」**；识别成功后预览区
     立即按识别内容自动出码，「用此内容重新生成」切回文本模式可继续编辑换肤。
  2. **中心 Logo 卡移到右栏**（预览下方），左栏只剩内容+样式。
  3. **H5 适配**（≤860px 单列、类型标签横滑、触控加大、顶栏精简）；桌面应用壳布局本身随窗口 resize 实时自适应。
  4. **共享 logo 库**：新增 Cloudflare Worker `qr-logos`（logos.1996818.xyz，KV 存储，代码=worker/ 目录，
     口令走 secret 不入公开仓库，凭据档案=NEC8_KEYs/keys/qr-logos-vault.md）。Logo 卡新增绿色「共享上传」
     按钮（首次弹窗输口令，存 localStorage）；页面加载时自动拉取共享库并入「用户共享」分类；manifest 加
     host_permissions 供扩展形态使用。别人打开页面就能看到你共享的 logo。
  5. **修白衬底圆角 bug**：根因=qr-code-styling 的 hideBackgroundDots 跳过区是方形、白底时盖住衬底圆角；
     修复=白色衬底开启时自动不传抠点（衬底本身即遮挡），实测 50% 大 logo 四角圆角完好且回读可解。
  6. 白衬底圆角半径 0.18→0.22。
- **为什么**：用户六项反馈（识图设为内容类型 / logo 放右边 / 高度随窗口实时算 / 适配 H5 / logo 可上传共享给
  所有访客 / 白衬底大尺寸圆角消失）。
- **影响面**：index.html/css/app.js/manifest.json；新增 worker/ 目录（部署物）；后端新增 logos.1996818.xyz
  子域（CF DNS 橙云 A 记录 fbffa8f9 + Worker 路由）。
- **踩坑**：无（本轮顺利）。回归覆盖：结构/识图tab/拖图自动出码/重生成按钮/白衬底四角像素检测/共享加载
  （100+1、用户共享分类）/H5 单列+横滑+触控，全部通过；API 写读删+401 鉴权 curl 实测通过。
- **部署**：Worker 已上线（版本 e93c8d4c）；本页随 git push 经 Pages 发布。

### 2026-10-14（晚三）：logo 库扩至 10000、染色联动、共享库改 git 存储、H5 顶栏固定（用户 4+4 项反馈）

- **改了什么**：
  1. **内置 logo 100 → 10000**：精选 100（中文标注，内嵌 base64）+ 集合图标 9900 文件化（Tabler 3.28.1 +
     Bootstrap 1.11.3 + Lucide 1.57.0 + Material 0.48.0，logos/*.svg 逐文件 + js/logos-index.js 索引 1.1MB）；
     网格分批渲染（初始 120）、**触底自动追加**、img loading=lazy 按需拉图、搜索全索引即时过滤；
     分类下拉新增 Tabler/Bootstrap/Lucide/Material 四集合。构建=qr-toolbox/build/gen-logos.py（素材 _iconsrc/
     已 .gitignore 排除）。
  2. **预设 SVG logo 颜色跟随码颜色**：应用/换色时把 svg 的 currentColor/#111/#000 替换为 fg（渐变取起始色），
     马卡龙/色板/hex/渐变开关变化**自动重染**已选 logo；rawSvg 缓存避免重复拉取。
  3. **共享库从 KV 改为 git 存储**（用户令「我其实是想放在 git 里面的」）：Worker qr-logos 重写为 GitHub
     Contents API 代理（POST 上传→commit shared-logos/<id>.<ext> + index.json；PUT 改名；DELETE 删除；
     GITHUB_TOKEN/SHARE_KEY 走 Worker secret）；前端读取改 fetch 同源 shared-logos/index.json（纯静态）；
     **上传必弹窗命名**；共享 logo **双击改名**。KV namespace 弃用。
  4. **H5**：顶栏 fixed 固定（随页面滚动始终可见）+ 二维码/条码按钮 icon 化单行 + 标题砍后缀；预览区压缩
     （min-height 168、码图 max-width 72%）给表单让位。
  5. 右栏改 flex 满高：Logo 卡吃满窗口剩余高度（「按窗口高度计算」），grid 弹性 + 栏内滚动。
  6. 资源引用版本参数 v=1.3.1（**内容变更必须 bump 版本号**，否则 CF/浏览器缓存旧 JS——本轮踩过：同版本号
     参数下浏览器拿了旧 app.js 症状诡异）。
- **为什么**：用户 8 项反馈（logo 扩容+懒加载 / 卡片高度随窗口 / 共享传 git+命名+改名 / H5 预览挡内容 /
  顶栏竖排 icon 化 / 顶栏要固定 / 触底自动加载+批量加大 / 选后不回顶）。
- **影响面**：qr-toolbox 全套（index/css/app/logos-index/9900 svg/worker/manifest host_permissions 加
  1996818.xyz）；仓库体积 +25MB（图标文件）。
- **踩坑**：① 同版本参数浏览器缓存旧 JS→回归假失败，bump 后复验通过；② sticky 顶栏在 body overflow:auto
  下不吸附（barTop=-600），改 fixed+padding-top 一击必中；③ npmmirror 未同步 @tabler/icons-svg（NoSuchKey），
  改走 GitHub release zip（v3.28.1，44MB）；④ 染色像素检测采样窗口太小会虚惊（±18px 落在线条稀疏区），
  用 logo PNG 本体统计（tinted=31432）+ 画布大窗口复核（tinted=2239+解码成功）才是硬证据。
- **测试**：初始 120/触底自动 240/无破图；wifi 搜索命中 16（精选中文+Tabler/Lucide）；集合 svg 应用→active
  态+rawSvg 缓存+**滚动位置保持不重建**；马卡龙点击→logo 重染海盐蓝（PNG 本体 31432 像素）+ 白衬底 + jsQR
  回读成功；H5 fixed 顶栏滚动 800 后 top=0；Worker git 写链路（POST→仓库文件+index 出现→中文 UTF-8 往返→
  DELETE 清理）端到端通过。

### 2026-10-14（晚四）：logo 在线搜图库接入（用户令「搜索logo直接接入iconfont，搜完直接选择用」）

- **改了什么**：Logo 卡新增「在线搜」按钮（搜索框回车同效）——经 Worker `GET /iconsearch?q=` 代理 **Iconify
  聚合 API**（200+ 图标集，无需登录），一次返回 40 个含完整 svg 的结果；点击即用（走既有 svg→染色→衬底→
  rasterize 链路，自动染码色、可换色重染）；顶部提示条可一键返回本地 10000 库。
- **为什么**：iconfont.cn 官方搜索接口实测 `LOGIN REQUIRED`（2026-10-14），网页端访客无法直连；改用等效的
  开放聚合库，体验一致（关键词搜索→点击直接用），Worker 代理同时解决 CORS 与国内可达性。
- **影响面**：worker/src/worker.js（+iconsearch 端点，公开只读）、index.html（按钮/提示条，v=1.4.0）、
  app.js（onlineSearch/onlineClear/在线模式渲染）、style.css。Worker 已部署（版本 71d64137）。
- **测试**：线上代理 curl（wifi→40 个带 svg）；本地回归：搜索 40 项 0 破图 → 点击应用（presetId=if:
  material-symbols:wifi + rawSvg 缓存 + active 态）→ 马卡龙换色重染 → jsQR 解码成功 → 清除返回本地库（16 项）。

### 2026-10-15：两页面补 favicon（用户反馈「都没有 icon 标志」）
- qr-toolbox：head 加 icon/apple-touch-icon 引用 icons/icon128.png（复用扩展图标）
- mock-data-generator.html：assets/mock-icon.png 入库（自 chrome-plugins 扩展图标复制）+ head 引用
- 纯增量，不改逻辑；扩展形态 tab 图标本就来自 manifest，不受影响

### 2026-10-15（二）：Logo 卡工具行重排（用户反馈「上传按钮没必要跟搜索挤一块，看不清」）
- 原单行 5 元素（搜索框/在线搜/分类/本地上传/共享上传）挤到「共享上传」被截断 → 拆两行：
  行1=搜索框+在线搜（搜索动作）；行2=分类下拉+本地上传+共享上传（浏览与添加动作）
- v1.4.1

### 2026-10-15（三）：下拉框统一美化（用户反馈「下拉框样式搞好看点」）
- 全站 select 去 Windows 原生外观（appearance:none）+ 自绘 SVG 细箭头（右侧内嵌、随主题灰），
  padding-right 26 防文字压箭头，hover/focus 与输入框同款描边阴影，option 底色统一白
- 踩坑：select{} 的 background-image 会被 .field select 的 background 简写（#fbfbfe）整组覆盖成 none
  （特异性+简写重置），箭头消失；background-image/position/size 加 !important 后稳定
- v1.4.3

### 2026-10-15（四）：下拉组件化（弹层卡片）+ 数据生成器 Pro 工程版（用户反馈两项）

- **qr-toolbox v1.5.0**：原生 select 弹层浏览器无法用 CSS 定制 → 自绘 Dropdown 组件全站替换
  （.dd 按钮承载闭合态，弹层=圆角卡片+阴影+悬停高亮+选中态+Esc/外点关闭；选中后同步隐藏 select 的值并
  dispatch change，**全部现有监听零改动**；renderForm 动态表单/restoreUI 回显均已接线；
  触屏 pointer:coarse 自动跳过保留原生滚轮）。
- **mock-data-pro/ 工程版上线**（原单文件 mock-data-generator.html 保留不动）：同一套 qr 设计语言重写样式
  （顶栏+卡片+渐变主按钮+新表格 hover/sticky 表头+省市区可搜下拉同款），body 取自本地化版（无内联事件），
  css/js 外链 defer 拆分（重复访问走缓存）；js 加同款 Dropdown 组件（3 个下拉）。在线
  https://1996818.xyz/testFile/mock-data-pro/
- 回归：qr 7 个下拉组件化+弹层交互+动态表单覆盖；mock-pro 30 条自动生成、下拉联动数量（5 条）、0 原生 select 可见。

### 2026-10-15（五）：滚动条穿圆角 + 上传按钮偏矮（用户反馈两项）
- 全部内圆角滚动容器（dd-list/logo-grid/左右栏/table-wrap/ss-dropdown/preview/decode-text）滚动条改
  「内缩悬浮」样式：透明轨道 + thumb 透明边距（border+background-clip 技巧）+ 圆角，不再方角穿出容器圆角
- 「本地上传/共享上传」按钮增高对齐下拉按钮（5.5px 上下 padding，28px 高）
- qr v1.5.1 / mock-data-pro v1.0.1，两工程同步

### 2026-10-15（六）：修身份证偶发为空（用户反馈「首次加载和刷新有概率生成不出来身份证等信息」）
- **根因**：随机地址在 34 省级里抽中台湾/香港/澳门（约 9%/行）→ 按规则这些地区不生成大陆身份证 → 该行
  身份证列空 + toast 提示，用户感知为"偶发生成失败"。属原页面逻辑与生俱来的行为，非工程版引入。
- **修复**：randomAddrInfo 默认随机地址排除港澳台三省（地址语义自洽、身份证必有）；自定义里显式选港澳台
  省份仍按原逻辑（身份证留空+提示）。原单文件与 pro 版同步修复（pro v1.0.2）。
- 回归：连跑 12 轮 ×30 行=360 行，身份证空值 0、港澳台地址 0、无警告 toast。

### 2026-10-15（七）：页面图标全面更新 + 日期控件美化（用户反馈三项）
- **数据生成器 favicon**：换成用户下载的身份证.svg（assets/id-card.svg 主用 + 浏览器光栅化 id-card-128/48/16.png
  兜底），Pro 版与原单文件同步替换
- **二维码工具 favicon/扩展图标**：用页面自己的引擎生成「页面网址二维码」当图标（icon512/128/48/16 四尺寸
  重写，扩展 manifest v1.2.0 同步引用并加 512）——图标即内容，扫 favicon 可直达页面
- **日期控件美化**（两工程）：date/datetime-local 输入统一高度字体 + color-scheme:light 防系统暗色涂黑 +
  日历指示器 hover 渐显；原生日历弹层为系统控件不可定制
- 踩坑：多支 QRCodeStyling append 到同一容器时 querySelector('canvas') 永远命中第一支——四尺寸曾生成同一张
  512 图（字节数相同暴露），改为每支独立 holder 后正确

### 2026-10-15（八）：去掉网址默认值 + favicon URL 版本化（用户反馈两项）
- **默认内容不再塞 https://1996818.xyz**：新访客文本默认空（显示占位提示）；老用户 localStorage 里存的
  旧默认值加载时自动清空（用户令「不要把这个网址作为默认值」）。v1.5.2
- **书签图标不更新说明**：线上 favicon 已是新图标（身份证/网址二维码），但 Chrome 书签的 favicon 在收藏时
  固化、页面换图标不自动刷新——需删除书签重新收藏一次；为此 favicon URL 加 ?v=2 确保重收藏必拿新图。

### 2026-10-15（九）：快捷粘贴解析 + 内容串解码（用户需求「各类型支持粘贴字符串生成 + 解码功能」）
- 内容卡新增「解析」框（按类型提示格式）：两种能力——
  ① 中文键值串快捷填充：如 WiFi 类型粘 `SSID=我家WiFi，密码=12345678，加密=WPA，隐藏=是`、名片粘
  `姓名=张三，公司=XX，手机=138...`，字段别名宽容（中英文键名、全半角分隔）；
  ② 标准内容串解码：粘贴 WIFI:/BEGIN:VCARD/BEGIN:VCALENDAR/mailto:/geo:/tel:/SMSTO:/网址 自动识别类型
  并反解析填字段（WIFI 转义还原、VCARD 行解析、DTSTART→本地时间、mailto 百分号解码），即"内容串→人类可读"
  的解码能力。v1.6.2
- 踩坑：① 解析框最初用 input[type=text]——浏览器规范会剥掉粘贴内容里的换行，多行名片/日程串必碎，
  改单行样式 textarea；② 本地测试端口被多个历史 http.server 进程同绑（Windows SO_REUSEADDR），请求随机
  路由到不同目录的旧文件，症状"改了不生效"极具迷惑性——换新端口即刻全绿；③ heredoc 传 python 修 JS 正则
  时反斜杠被吃（\ → \.），正则类修改必须走 Edit 工具。
- 回归：WIFI 标准串（pass\;123→pass;123）、vCard 多行、VCALENDAR（DTSTART→datetime-local）、
  mailto/geo/tel/SMSTO/url、名片/WiFi/日程中文 KV 全部通过。

### 2026-10-15（十）：修下拉弹层被裁切且滚不动（用户反馈「列表内容超出去了还不能滚动，必须修复」）
- **根因**：弹层 absolute 定位挂在 .dd 内，向上被带 overflow 的祖先（右栏 overflow:hidden / 左栏 overflow-y:auto）
  裁切——贴近视口底部的下拉（如条码格式 20 项）下半被截断，滚轮事件落不到弹层上=「超出去还滚不动」。
- **修复**：弹层打开时 JS 按按钮 getBoundingClientRect 动态 **fixed 定位**（彻底脱离任何 overflow 祖先），
  宽=按钮宽、maxHeight=视口剩余高度（最小 160）、页面滚动/缩放即自动收起。qr v1.6.3 / mock-pro v1.0.4 同步。
- **原单文件页**（mock-data-generator.html）：用系统原生 select 弹层（无自绘组件），不受此 bug 影响；
  省市区可搜下拉本就在可滚容器内展开正常，无需处理。
- 回归：条码格式 20 项弹层 fixed + 330px 自适应 + 底边视口内 + 可滚；mock 国家 13 项正常。

### 2026-10-15（十一）：顶栏左上角图标与 favicon 统一（用户令「用和页签 favicon 一样的图」）
- qr-toolbox：brand-mark 渐变方块 → 网址二维码图（icons/icon128.png?v=2，与 favicon 同一引用）；扩展
  弹窗 popup 左上角同步。v1.6.4
- mock-data-pro：顶栏 dot 渐变 → 身份证.svg（assets/id-card.svg?v=2，与 favicon 同一引用）。v1.0.5

### 2026-10-15（十二）：真修「列表滚动失效」（用户反馈「根本没改！」）
- 上一轮只修了下拉弹层（fixed 定位），**列表本身**是另一个 bug：mock-pro 的结果表格收在
  `#resultArea`（renderTable 注入 .table-wrap 的匿名容器）里，该层无任何 flex 约束 → 被内容撑到视口外
  （904px），body overflow:hidden 锁死页面滚动 → 表格底部裁掉且无处可滚。flex 约束在匿名层断裂。
- 修复：`#resultArea { flex:1 1 0; min-height:0; display:flex; flex-direction:column }` 传导约束，
  .table-wrap 恢复 flex 填充。pro v1.0.9。qr-toolbox 结构不同（logoGrid 是 card 直接子级）已验证无此问题；
  原单文件页 body 可滚不锁死，无此问题。
- **排查大坑（本轮三次"改了没生效"的真凶）**：Windows 下多个 `python -m http.server` 可同绑 8126 端口
  （SO_REUSEADDR），请求随机路由到不同目录的旧文件。已用 Get-CimInstance 按 CommandLine 匹配 http.server
  全部清杀（_kill-httpserver.ps1），后续本地测试固定用 8128 端口。
- 回归：30 行表格收在卡片内（678px）滚动正常、表头 sticky、底部圆角完整。

### 2026-10-15（十三）：列表内容全部展示（用户令「所有内容都展示出来尤其地址」+「不要换行」）
- 上一版尝试的「长内容换行」被否（用户令不要换行）→ 终版：**所有列单行完整展示**——去掉 nowrap+ellipsis+
  max-width 截断，列随内容自然撑宽（table min-width:max-content），表格超宽时 .table-wrap 横向滚动查看，
  地址/单位名/邮箱等长内容一字不落。v1.1.1
- 回归：30 行地址零截断（scrollWidth==clientWidth）、单行 nowrap、横向滚动可达地址列。

### 2026-10-15（十四）：新增「小程序」内容类型——扫码跳转小程序（用户问「扫码跳到指定小程序怎么做，能不能集成」）
- **结论**：圆形小程序码（葵花码）必须微信服务端 API（AppID+secret 换 access_token 调 wxacode.*），
  纯网页无法生成；**「扫普通链接二维码打开小程序」纯前端可行**，已集成为第 11 个内容类型「小程序」：
  填入在 mp.weixin.qq.com → 设置 → 扫普通链接二维码打开小程序 配置好的「URL 前缀」匹配链接即可出码
  （配置指引写进类型提示），并支持解析框快捷粘贴链接。URL Link/Scheme 串（需服务端 API 生成）粘「文本」
  类型同样能出码。v1.7.0
- 回归：类型切换、链接出码 jsQR 回读、提示文案。
- 可选后续：若提供小程序 AppID/secret，可加受口令保护的 CF Worker 接口生成真·小程序码图（涉及密钥，等用户拍板）。

### 2026-10-15（十五）：自绘日历/日期时间弹层替换原生控件（用户反馈「日历弹框太丑」）
- 新组件 js/calendar.js（qr 与 pro 各一份副本，单体页内联注入）：点日期输入框/日历图标弹出自绘月视图
  （周一为首、非当月置灰、今天描边、选中填充主色），上/下月翻页，日期时间类型附时/分下拉；
  底部「清除 / 此刻」；fixed 定位（空间不足自动翻向上方）不受容器裁切；Esc/外点/页面滚动自动收起；
  写值后派发 input+change（兼容既有「选生日清空年龄」逻辑）；触屏 pointer:coarse 保留原生日期选择器。
- 原生日历弹层是浏览器控件无法用 CSS 定制，故整组件替换；隐藏原生指示图标、加自绘日历小图标。
- 接入：qr-toolbox 日程的开始/结束时间（动态表单 renderForm 后重扫，v1.7.1）；mock-data-pro 出生日期
  （v1.1.2）；原单文件 mock-data-generator.html（CSS+JS 内联注入）。
- 回归：三处弹层打开/选日/写值/时间组合（14:30→2026-10-22T14:30）/清除此刻全通过。

### 2026-10-15（十六）：日期输入框套全站样式（用户反馈「这个框还是很丑」）
- 根因：qr-toolbox 输入框样式选择器只列了 text/number/search，**漏了 date/datetime-local**——日程的
  开始/结束时间一直渲染成原生白框、原生图标挤在框外。基础/focus/H5 三处选择器补齐，日期框与相邻输入框
  完全一致（自绘日历图标收进框内右缘）。v1.7.2
- 附带修正：style.css 的 ?v= 版本参数在前两轮（日历/小程序）都没跟着 bump（一直挂在 1.7.0），浏览器吃旧
  缓存 CSS——已统一到 1.7.2。**规矩重申：改任何 css/js，index.html 里对应 ?v= 必须同步 bump**。

### 2026-10-15（十七）：解析框默认加高（用户反馈「文本域需要默认加高点」）
- 快捷解析框 min-height 30→54px（约两行，提示文案不再截断），仍可拖拽续伸，上限 110px 不变。v1.7.3

### 2026-10-15（十八）：文本类型不再显示解析框（用户令「文本不需要解析」）
- 解析框仅在 WiFi/名片/日程/邮件/位置/电话/短信/小程序/网址 等结构化类型显示；文本与识图转码类型隐藏
  （文本直接填「文本内容」即可）。v1.7.4

### 2026-10-15（十九）：小程序码服务端生成上线（用户令「葵花码/URL Scheme/URL Link 加服务器功能，服务器用 NEC8，做成独立页面，美化要精细」）
- **服务端**（NEC8/VM103）：Node 零依赖服务 mpcode（docker 容器，127.0.0.1:8795，源码=qr-toolbox/mp-server/server.js，
  服务器侧 ~/mpcode/），access_token 内存缓存（提前 5 分钟刷新），口令鉴权（X-Key，密钥档案=keys/mpcode-vault.md）。
  接口：/api/wxacode（getwxacodeunlimit 葵花码）、/api/scheme、/api/urllink。经 cloudflared 新增 ingress 暴露
  **https://mp.1996818.xyz**（config.yml.bak-mpcode-20261015 可回滚；CNAME→隧道，proxied）。
- **前端独立页** mp.html（主页顶栏「小程序生成」入口路由跳转）：三模式——小程序码（scene/page/版本/尺寸/自动配色/
  线条色/透明底）；URL Scheme；URL Link（path/query/版本/有效期→生成链接→本地出码）。
- **美化**：葵花码=canvas 海报合成（背景色/双色渐变/背景图上传、码托盘圆形/圆角方/无+大小、阴影、码大小、
  主副标题+字号+颜色、海报尺寸三档）；链接码=qr-code-styling 全样式（5 种码点、定位角、纯色/渐变、背景色、
  微信图标 logo/上传、大小与留白）。
- **待用户**：在 NEC8 ~/mpcode/config.json 填入小程序 AppID/secret（600 权限）后 `docker restart mpcode` 即全通；
  已验证：health/鉴权 401/真口令正确报「未配置 AppID」。前端交互（模式切换/美化面板/错误通路）全通过。

### 2026-10-15（二十）：小程序入口并入模式切换 + 修点击方块高亮（用户反馈两项）
- 主页顶栏「小程序生成」独立胶囊按钮移除，改为模式切换组第三个按钮「小程序」（二维码/条形码/小程序并排），
  点击路由跳转 mp.html 独立工作台
- 修点击瞬间方块背景：全站 button 加 -webkit-tap-highlight-color:transparent（触控高亮是系统方块）；
  模式切换/类型标签/按钮焦点态 outline 置空，键盘 :focus-visible 才描边（圆角跟随）。qr/pro/mp 页同步。
- 版本参数统一 v1.8.1（发现 style.css 等仍挂 1.7.0 旧参数——历史几轮只 bump 了部分引用，本轮全部归一）

### 2026-10-15（廿一）：工作台布局重排 + 修预览画布过早显示（用户反馈「参数放左侧 预览右上」）
- mp.html 右栏重排：**预览卡在顶部、美化卡在下**（此前预览被挤到右下角）；布局加宽（1440px 上限，
  参数列左、预览/美化列右），宽屏不再两边大片留白。
- **修真 bug**：葵花码画布在未生成时就显示（960×1200 空白 canvas 把占位文字挤成竖排、卡片撑到 848px 高）
  ——setMode/renderPoster 显隐逻辑改为「有图才显示画布，无图显示占位」。
- 回归：空态占位水平居中（卡片 300px）；模拟注入码图后海报合成正确（背景+圆形托盘+阴影+码）。
- 坑：用正则挪卡片把 mp.html 挪坏（美化卡丢失+占位符泄漏），git checkout 恢复后改用 Edit 精确移动。
  mp.html v1.0.2 / mp.js v1.0.1

### 2026-10-15（廿二）：工作台美化面板挪到左栏（用户令「美化也放在左边」）
- 左栏=小程序码参数+美化（上下堆叠、栏内滚动），右栏=仅预览+下载。行切片移动 DOM（div 配平校验通过）。

### 2026-10-15（廿三）：多小程序管理——可在页面自助配置 AppID/secret（用户问「生成的是哪个小程序的？不能自己设置 ID 吗」）
- **原答**：生成的是服务端 config.json 里配的那个小程序（此前占位未填）。现升级为**多应用自助管理**：
- 服务端 mpcode v2：配置改为 `apps: {名称: {appid, secret}}`（v1 顶层字段自动迁移）；新增
  GET/POST /api/apps、POST /api/apps/delete（口令鉴权，写回 config.json 原子落盘）；access_token 按应用缓存；
  生成接口带 `app` 参数选应用，未传用第一个。
- 前端 mp.html 左栏顶部新增「小程序应用」卡：下拉切换（含 appid 与 未配置⚠ 标记）、「添加/更新」表单
  （名称/AppID/secret，编辑留空=保留原值）、「删除」「刷新」。secret 只存 NEC8 服务器 config.json（600），
  不进前端/仓库。mp.js v1.0.2 / mp.css v1.0.3
- 回归：curl CRUD+持久化全通；页面真口令加载列表 311ms；生成请求带应用选择。

### 2026-10-15（廿四）：工作台新增「解码」模式（用户令「小程序解码也要做」）
- mp.html 第 4 个模式「解码」：上传/拖拽/粘贴小程序码或二维码图片 → jsQR 本地识别 → 自动分类：
  葵花码 ticket（如实提示 scene/path 无法从码中还原，需原 scene 重新生成）/ URL Scheme / URL Link /
  微信分享口令 / 普通链接 / 文本；Scheme、Link、普通链接解码后**自动按内容出码**，可换全部样式美化后下载
  （解码 QR 图 → 换皮肤 → 回读内容一致全链路实测）。v1.9.0（mp.js 1.0.4 / mp.css 1.0.4）
- 修：解码模式下参数卡副标题仍显示「葵花码」——副标题改为按模式切换。
- 技术边界说明：葵花码内编码的是微信 ticket URL，由微信服务器解析，任何工具都无法从码图还原 scene。

### 2026-10-15（廿五）：设计系统 npm 包 nec-ui + 口令全面内联化（用户令「按钮输入框搞好看、封装成 npm、补 skills、别弹框要输入」）
- **新增 nec-ui 包**（`nec-ui/`，随 testFile 仓库 Pages 发布）：设计 tokens（--nui-*）、卡片、按钮
  （primary/ok/danger/ghost/sm）、**全类型输入框**（含 password/date/email 等，select 自绘箭头）、
  勾选/颜色/行布局、模式切换/标签页/提示条/toast/拖放区/滚动条；组件脚本 `NUI.toast` /
  `NUI.enhanceSelect`（自绘下拉，fixed 不裁切）/ `NUI.calendar.scan`（自绘日历），加载自动扫描。
  引用三方式：Pages CDN / 仓库相对路径 / npm file:（npm publish 需账号，结构已就绪）。
- **mp.html 接入**（nec-ui 在 mp.css 之后作为升级层）：小程序应用卡控件全部 nui 化（select→自绘下拉、
  按钮→nui-btn、password→统一字段样式），彻底告别老古董样式。
- **口令全面内联化（去 prompt）**：mp 工作台新增「服务口令」内联输入框（存 localStorage，输入即存、
  change 即刷新应用列表；401 时清空并高亮该框——不再有任何 prompt 弹框）；主页共享 logo 的口令与
  共享命名/改名 prompt 同步改为页面内联行（share-key-row / share-name-row）。
- **新 skill `nec-ui`**（本机 %USERPROFILE%\.zcode\skills\ + VM103 ~/.zcode/skills/ 双份）：以后任何会话
  写网页 UI 自动引用 nec-ui 规范（禁裸控件、禁 prompt、?v= bump、测试端口唯一等坑位全收录）。
- qr v1.9.0（全部资源 ?v= 统一）
