# WORKLOG.md

## 2026-12-29（日更目录采集）

- 基线：main `af62979`（570 条）。新开 `cursor/daily-catalog-2026-12-29-010f`。不改、不关、不评论、不合外部 PR #22 / #24 / #26 / #28，也不收录其已提报资源（Horrd CC0 Chairs、JadeRealms / 3dmodelhub.io、Seamless Texture CC0 Pack、Réussite / 法式扑克牌）。对 PR #27（2026-12-25 待合）已列 GDQuest TPS／舰内战斗、KenneyNL City-Builder／Racing／Match-3、Kenney Coaster／Prototype／Pico-8／Mini Arcade／Building／Sketch Desert／Mini Arena／Pattern Pack Pixel、Foozle Void Pickups／Spire Tower／Lucifer Effects、LuizMelo Martial Hero 3／Medieval Warrior Pack 3 去重，未再添加。
- 既有行：Kenney Mini Characters 官方预览 media 哈希过期：`…1794046878/preview.png` 与总览行 `preview-400x.png` 均 404（preview.png 虽会跳转到新哈希，preview-400x.png 仍 404）。改为包页现行 `…1797791697/preview.png` 与 `preview-400x.png`（HTTP 206、PNG 魔数、3D Mini 角色实图）。与 PR #27 相同修复。
- 新增 19 条（核验日 2026-12-29）：Kenney Pixel Vehicle／Game Icons Expansion／Simplified Platformer／Racing Pack／RPG Urban／Block Pack／Hexagon Kit／Voxel Pack／Animal Pack／Generic Items／Platformer Art Deluxe／Sketch Town；LuizMelo Medieval Warrior／Ghost Warrior／Fantasy Creatures；GrafxKid Sprite Pack 2；KenneyNL Starter-Kit-Basic-Scene；GDQuest Make Pro 2D Games／godot-2d-builder。清单 **589** 条、仍 15 类。
- 许可证：Kenney 各包页可见 CC0 License。itch 各页 Asset license 为 Creative Commons Zero v1.0 Universal，且写明未使用生成式 AI。GitHub：Starter-Kit-Basic-Scene、godot-make-pro-2d-games、godot-2d-builder 的 API `license` 为 MIT；起步模板附带 Mini Arena 素材为 CC0，记 `CC0-1.0 (assets) / MIT (code)`。未把限制性许可证写成 CC0。
- 配图：Kenney 热链 kenney.nl/media sample/preview（HTTP 206、PNG 魔数）；itch 热链 itch.zone 官方 GIF/PNG；Starter-Kit 与 2d-builder 热链 GitHub raw 截图；Make Pro 2D Games 热链 README 官方 imgur 横幅。不复制进仓。展示不等于再分发授权。
- 未收：PR #22/#24/#26/#27/#28 已列条目；Kenney Input Prompts／Flag Pack（主机商标／国旗）；Pirate Kit／Pack／Monochrome Pirates（`pirat` 禁用词）；Abstract Platformer／Tappy Plane（与既有平台／飞机行重叠）；Casino Audio（封面仅为喇叭图标）；Ansimuz Gothicvania Swamp（无 Asset license 字段）；KenneyNL Godot-SplashScreens（API license 为空）；gdquest-demos 若干 NOASSERTION 仓库；控制台商标素材；生成式 AI 图形包。
- 五语描述写入 `data/locales/` 后按 `tools/check_locales.py` 审阅并刷新 `source_sha256`。生成 README/catalog/`llms.txt`，不手改。
- 验证：`python3 tools/verify.py` 绿（43 tests）；`python3 tools/check_locales.py` 通过；`python3 tools/check_links.py`（`GITHUB_TOKEN`）1203 URLs、**0 errors**、32 warnings（既有 pixabay/blender 403、旧 KayKit itch.zone 403、GitHub 未识别许可证条目）。本轮新增链接无 404。未推 main、未合并。外部 PR 未触碰。

## 2026-12-20（合入全部未合并 origin 分支）

- 基线：main `d47cb91`（412 条，已合 PR #11）。新开 `cursor/merge-all-branches-to-main-9773`，单 PR 对 main。不改、不关、不合外部 fork PR #22（jackyroben）与 #24（rebill）。
- 已在 main 的 squash 分支（`git log origin/main..branch` 仍有独立 SHA，条目已全部在 main）：`feat/initial-list`（PR #1）、`feat/round-2-expand`（PR #2）、`feat/discovery-metadata`（PR #7）、`cursor/expand-game-assets-3603`（PR #8）、`cursor/readme-sync-counts-3603`（PR #9）。用 `-s ours` 记入历史，不回退现行目录。
- 已合入、相对 main 0 个未合并提交：`cursor/catalog-daily-2026-12-07-d3a7`、`cursor/catalog-daily-collection-9bd9`、`cursor/catalog-expansion-9e11`、`docs/game-assets-discovery`、`docs/restore-tables-hero`、`feat/five-language-catalog`、`feat/source-previews`。
- 按时间顺序合入日更 PR #14–#21、#23：12-08 +6、12-09 +19、12-10 +19、12-11 +20、12-12 +20、12-13 +20、12-14 +16、12-15 +20、12-19 +18。按稳定 id、来源 URL 与同一资源包去重，**无 id/URL 重叠可删**。412 + 158 = **570**。分类：models 213、ui 39、textures 19、audio 30、fonts 18、vfx 32、abilities 24、animation 37、physics 22、ai 14、procgen 21、engines 31、tools 30、aigen 23、lists 17。
- 既有行：`surge` 预览取 2026-12-19 核验的 `surge-synth-team.org` Surge XT 深色界面 WebP（替换 github.io `hero_dark.png` 404）。其余主清单条目保留较新已核验版本。
- 五语：合并各日更分支译文后审阅并刷新 `source_sha256`。生成 README/catalog/`llms.txt`，不手改。
- 配图：仍为官方站点热链，不把第三方素材文件复制进仓。
- 验证：`python3 tools/verify.py` 绿（43 tests）；`python3 tools/check_locales.py` 通过；`python3 tools/check_links.py`（`GITHUB_TOKEN`）1165 URLs、**0 errors**、48 warnings（既有 pixabay/blender 403、itch/itch.zone 403/429 机器人拦截、GitHub 未识别许可证条目）。Surge 404 已消。未推 main、未合并。外部 PR #22/#24 未触碰。

## 2026-12-19（日更目录采集）

- 基线：main `d47cb91`（412 条，已合 PR #11）。新开 `cursor/daily-catalog-2026-12-19-05f1`。不改、不关、不合已开 PR #14–#22（含外部 PR #22 法式扑克牌组）。对本轮 18 条与 main 412 条及 #14–#22 已提 id/URL 去重，无重叠。
- 既有行：`surge` 官方预览 `surge-synthesizer.github.io/images/hero_dark.png` 返回 HTTP 404，改为热链 `surge-synth-team.org` 现行 Surge XT 深色界面图（`hero_dark.2Wkht2LJ_26qkeH.webp`），出处 `https://surge-synth-team.org/surge-xt/`。其余主清单 URL 本轮未改。
- 新增 18 条（核验日 2026-12-19）：Kenney Jumper Pack / Shooting Gallery / Animated Characters Retro；Foozle Void Fleet Pack 2（Nairan）/ Pack 3（Nautolan）/ Cave and Desert / Green Valley / Pixel Magic Effects；GrafxKid Mini Pixel Pack 1 / Pack 3 / Sprite Pack 1 / at01 字体；VEXED Retro Lines（仅免费 zip）/ Deep Night；KenneyNL Starter-Kit-3D-Platformer / Starter-Kit-FPS；GDQuest godot-steering-ai-framework；DarkRewar SurvivorsStarterKit。清单 **430** 条、仍 15 类。分类：models 117、fonts 16、vfx 24、abilities 16、animation 32、ai 14、engines 31，其余未变。
- 许可证：Kenney 各包页可见 CC0 License。itch 条目 Asset license 均为 Creative Commons Zero v1.0 Universal（页面另有 CC0 正文）；Retro Lines 只写免费 zip，Premium 付费档不在本条。GitHub：Steering AI 与 SurvivorsStarterKit 的 API `license` 为 MIT；两个 Kenney 起步模板 API 为 MIT，附带精灵／模型／音效为 CC0，记 `CC0-1.0 (assets) / MIT (code)`。未把限制性许可证写成 CC0。文案避开 `pirat*` 与 Vampire Survivors 商标。
- 配图：全部热链官方预览（kenney.nl/media、itch.zone、GitHub raw 截图／banner）。HTTP 200 且已看过像素内容；不复制进仓。展示不等于再分发授权。
- 未收：Kenney Input Prompts / Flag Pack / Tiny Swords；Ansimuz church/swamp（itch 无 Asset license 字段）；m3x6（仅要求署名、无标准许可证）；chiptune-title-card（封面仅为喇叭图标）；TMHS og-card（封面含第三方枪模缩略图）；生成式 AI 包；PR #14–#22 已列 Kenney/LuizMelo/KayKit/Cole Foster/Ansimuz/Foozle Void 1/GrafxKid seasonal-cave-mini2-fx/v3x3d paper-pixels+bountiful-bits/Dialogic/godot-jolt/Réussite 扑克等。
- 五语描述写入 `data/locales/` 后按 `tools/check_locales.py` 审阅并刷新 `source_sha256`。生成 README/catalog/`llms.txt`，不手改。
- 验证：`python3 tools/verify.py` 绿（43 tests）；`python3 tools/check_locales.py` 通过；`python3 tools/check_links.py`（`GITHUB_TOKEN`）883 URLs、**0 errors**、18 warnings（既有 pixabay/blender 403、若干 itch.zone/itch 页 403/429、GitHub 未识别许可证条目）。Surge 404 已消。未推 main、未合并。

## 2026-12-15（日更目录采集）

- 基线：main `d47cb91`（412 条）。不改、不评论、不关、不合 PR #14–#20；按其 entries.json 对 id / URL / 同一资源包去重（合集 120 条新 id，彼此无重叠）。
- 新增 20 条（核验日 2026-12-15）：Kenney Medals / Map Pack / Marble Kit / Minigolf Kit / Watercraft Kit / Fantasy UI Borders / 1-Bit Platformer Pack；GrafxKid Cave Tileset / Mini Pixel Pack 2 / Mini FX, Items & UI；Foozle Void Environment / Void Fleet Pack 1 / Pixel Trap Pack / RPG UI Set 1；Mini Meadow；Paper Pixels（仅免费 zip）；Versatile 255-Tile；GothicVania Cemetery（仅免费 zip）；Four Seasons Platformer Tileset；dialogic-godot。清单 **432** 条、仍 15 类。
- 既有修正：`surge` 预览 `surge-synthesizer.github.io/images/hero_dark.png` 为 HTTP 404，改为官方 `surge-synth-team.org` Surge XT 界面截图（WebP，HTTP 200）。许可证仍为 GPL-3.0。
- 许可证：Kenney 各包页可见 “CC0 License”；itch 以当时可见的 Asset license「Creative Commons Zero v1.0 Universal」或页面正文 CC0 引句为准（Mini Meadow 页写 CC0-1.0 public domain）；dialogic GitHub API SPDX MIT，LICENSE 为 MIT。付费档（Paper Pixels Premium、GothicVania Cemetery Addon）写明不在本条范围。
- 配图：Kenney 热链 kenney.nl/media；itch 热链 img.itch.zone；dialogic 用 README 官方图并标 `identity`。不复制进仓。展示不等于再分发授权。
- 未收：PR #14–#20 已列 120 条；Kenney Input Prompts / Flag Pack（主机商标）；Pirate Kit / Pirate Pack / Monochrome Pirates（`pirat` 禁用词）；Tiny Swords；生成式 AI 图形包（如 ArslanEren-Dev nature tileset）；Foozle Scallywag（海盗主题）；HydroGene 8-bit（无 Asset license）；其余 80+ 个尚未收录的 Kenney 包本轮未整批堆叠。
- 五语描述写入 `data/locales/` 后按 `tools/check_locales.py` 刷新 `source_sha256`。生成 README/catalog/`llms.txt`，不手改。
- 验证：`python3 tools/verify.py` 绿（43 tests）；`python3 tools/check_locales.py` 通过；`python3 tools/check_links.py`（`GITHUB_TOKEN`）887 URLs、**0 errors**、34 warnings（既有 pixabay/blender 403、旧 KayKit itch.zone 403、GitHub 未识别许可证，以及 itch.io 对机器人 429；本轮新条目先前已用浏览器抓取核到 200 与 CC0/MIT 原文）。未推 main、未合并。

## 2026-12-14（日更目录采集）

- 基线：main `d47cb91`（412 条）。不改、不评论、不关、不合 PR #14–#19；以其 `data/entries.json` 新增视为已收集，按 id／URL／资源包去重。
- 新增 16 条（核验日 2026-12-14）：Kytric Voxel Vehicles；VEXED Bountiful Bits（仅免费档）；Foozle Void Main Ship；Ansimuz Gothicvania Town／Warped City（仅免费档）；GrafxKid Seasonal Tilesets；Stealthix RPG Nature Tileset；Bakudas Generic RPG pack；Efilheim EverFace；Nieobie/game-icon-pack；Nikoichu 1-bit Pixel Icons；Dogobongocat UI assets pack 2；GGBotNet Public Pixel／Pixelzone；ace-dent/8x8.me；godot-jolt/godot-jolt。清单 **428** 条、仍 15 类。
- 既有行修正：`surge` 预览 `surge-synthesizer.github.io/images/hero_dark.png` HTTP 404，改为官方站 `surge-synth-team.org` 的 `hero_dark` WebP（HTTP 200，合成器界面实拍）。
- 许可证：itch 各页可见 Asset license「Creative Commons Zero v1.0 Universal」，Bakudas 另标 Code license MIT；GitHub 条目核 API `license`（Nieobie／8x8.me = CC0-1.0，godot-jolt = MIT）。付费档（Bountiful Premium、Gothicvania Plus、Warped City addon）写明不在本条范围。
- 配图：热链 itch.zone 官方图、GitHub raw PNG／SVG。不复制进仓。展示不等于再分发授权。
- 未收：Kenney／LuizMelo 继续堆叠；Input Prompts／Flag Pack／Pirate Kit；Tiny Swords；生成式 AI 图包；HydroGene 8-bit（页上无 Asset license 字段）；OpenToonz（API NOASSERTION 且第三方许可证混杂）；Aseprite 专有；控制台商标按键图；#14–#19 已列条目。
- 五语描述写入 `data/locales/` 后按 `tools/check_locales.py` 刷新 `source_sha256`。生成 README/catalog，不手改。
- 验证：见本轮 PR。未推 main、未合并。

## 2026-12-13（日更目录采集）

- 基线：main `d47cb91`（412 条）。不改、不关、不评论、不合 PR **#14–#18** 及任何外部贡献者 PR；其新增条目视为已收录，本轮未再添加。
- 新增 20 条（核验日 2026-12-13）：Kenney Brick Kit / Foliage Pack / Foliage Sprites / Playing Cards Pack / Isometric Blocks / Puzzle Pack 2 / Pixel Platformer Food Expansion / Pixel Platformer Industrial Expansion / Retro Urban Kit / Alien UFO Pack / Minimap Pack / Monochrome RPG / Planets；LuizMelo 16x16 Dungeon / Medieval Warrior Pack 2 / Fantasy Creatures 2 / Ghost Warrior 2 / Ghost Warrior 3 / Fantasy Zombie；Cole Foster Frostmark Pixel UI。清单 **432** 条、仍 15 类。分类：models 124、ui 27、vfx 24，其余未变。
- 既有行修正：`surge` 预览 `surge-synthesizer.github.io/images/hero_dark.png` 为 **404**。改为官方暗色界面截图 `https://surge-synth-team.org/_astro/hero_dark.2Wkht2LJ_26qkeH.webp`（来源 `https://surge-synth-team.org/surge-xt/`）。同一合成器界面，含奖章叠层。核验于 2026-12-13。
- 许可证：Kenney 各包页可见 CC0 License。LuizMelo 各页 itch Asset license 为 Creative Commons Zero v1.0 Universal，且写明未使用生成式 AI。Frostmark 页面正文写明 CC0 1.0，未使用生成式 AI（封面为标题卡，改热链官方库存界面截图）。
- 配图：Kenney 热链 kenney.nl/media sample/preview（HTTP 206、PNG 魔数）；itch 热链 itch.zone 官方 GIF/PNG。不复制进仓。展示不等于再分发授权。
- 未收：PR #14–#18 已列条目；Kenney Input Prompts（主机商标图形）；Kenney Flag Pack（国旗）；Tiny Swords（禁止再打包／转售）；Pirate Bomb / Kenney Pirate Kit（`pirat` 禁用词）；Abstract Platformer / Tappy Plane（与已有平台／飞机行重叠）；ShareTextures、CraftPix、Poly Pizza、Texture Ninja；SpriteCanvas Free CC0 Fantasy（生成式 AI）；Pixel Maynia 2026（第三方 IP）；TheDinoSet / Spellspark Free（AI Assisted, Graphics）；LuizMelo Knight Pack（页上另写不可作为素材再分发／转售）；LuizMelo Pet Dogs Pack（无 Asset license 字段）；Ansimuz Tiny Overworld（无 Asset license 字段）；KayKit Mystery Monthly / Bits Bundle 2；Quaternius 仅 QAL、无明确 CC0 徽章的套件；kenney.nl/assets/watercraft-pack, weapon-pack, puzzle-pack, ui-pack-round（404）；prototype-kit / medals / pixel-vehicle-pack / watercraft-kit / game-icons-expansion（包页无可用 sample 图）。
- 五语描述写入 `data/locales/` 后按 `tools/check_locales.py` 刷新 `source_sha256`。生成 README/catalog，不手改。
- 验证：`python3 tools/verify.py` 绿（43 tests）；`python3 tools/check_locales.py` 通过；`python3 tools/check_links.py`（`GITHUB_TOKEN`）887 URLs、**0 errors**、19 warnings（既有 pixabay/blender 403、旧 KayKit itch.zone 403、若干 itch 429 机器人拦截、GitHub 未识别许可证条目）。本轮新增链接无 404。未推 main、未合并。

## 2026-12-12（日更目录采集）

- 基线：main `d47cb91`（412 条）。不改、不关、不合、不评论 PR #14（12-08）、#15（12-09）、#16（12-10）、#17（12-11）；其新增条目按已收集处理，本轮未再加。
- 新增 20 条（核验日 2026-12-12）：Kenney Pixel UI / Rune / Roguelike Modern City / Roguelike RPG / Roguelike Caves & Dungeons / City Kit Commercial / Tiny Battle / Space Shooter Remastered / Animal Pack Remastered / Sci-fi Sounds / UI Audio / Letter Tiles / Medieval RTS / Mobile Controls；LuizMelo Monsters Creatures Fantasy 1–2；Ansimuz Spaceship Shooter / Explosion Animations；Cole Foster Hearthmark RPG UI；paddy-exe/GodotVisualShader-Extras。清单 **432** 条、仍 15 类。
- 许可证：Kenney 各包页可见 “CC0 License” 与 “Download this package … for free, CC0 licensed!”；itch 用 Asset license 或页面正文 CC0；GitHub API SPDX MIT 与 LICENSE.md “MIT License” 一致，**207** 星（2026-12-12）。
- 配图：Kenney 热链该 slug 下 sample/preview PNG；itch 热链 itch.zone 官方 GIF/PNG；Godot 热链 README blend-modes 展示图。不复制进仓。展示不等于再分发授权。
- 未收：#14–#17 已列条目；Kenney Input Prompts（主机商标）、Flag Pack、Pirate Kit（`pirat` 禁用词）；Abstract Platformer / Tappy Plane（与既有行重叠）；LuizMelo Knight Pack（禁止作为素材再分发）；生成式 AI 包（agentonair TRELLIS、Fantasy Forge 等）；Acidlemon 五件促销采样；hearthmark 旧址 404（改收 hearthmark-rpg-ui）。
- 五语描述写入 `data/locales/` 后按 `tools/check_locales.py` 刷新 `source_sha256`。生成 README/catalog，不手改。
- 既有行修正：`surge` 预览 `surge-synthesizer.github.io/images/hero_dark.png` 已 404；改为官网 `surge-synth-team.org` 当前暗色合成器界面图。
- 验证：`python3 tools/verify.py` 绿（43 tests）；`python3 tools/check_locales.py` 通过；`python3 tools/check_links.py`（`GITHUB_TOKEN`）887 URLs、**0 errors**、13 warnings（既有 pixabay/blender/itch.zone 403、GitHub 未识别许可证条目）。未推 main、未合并。

## 2026-12-11（日更目录采集）

- 基线：main `d47cb91`（412 条）。不改、不关、不合 PR #14 / #15 / #16 与其他已开 PR。对本轮 20 条与这三条 PR 的新增条目去重，无 id/URL 重叠。
- 新增 20 条（核验日 2026-12-11）：Kenney Space Station Kit / Train Kit / Toy Car Kit / Hexagon Pack / Sokoban / Shape Characters / Micro Roguelike / Monster Builder Pack / Emotes Pack / Voiceover Pack；LuizMelo Martial Hero 2 / Evil Wizard 2 / Hero Knight 2 / Huntress 2 / Fire Worm；Cole Foster Monster Anim Pack；Ansimuz Legend of Faune；Stealthix Horror Fantasy Assets；RGS_Dev Square Characters；ClarkWain/godot-arpg-kit。清单 **432** 条、仍 15 类。分类：models 122、ui 26、textures 17、audio 28、fonts 15、vfx 23、abilities 16、animation 32、physics 21、ai 13、procgen 21、engines 29、tools 29、aigen 23、lists 17。
- 许可证：Kenney 各包页可见 CC0 License，记 `CC0-1.0`，`license_source` 为各包页。itch 各页 Asset license 或正文为 Creative Commons Zero v1.0 Universal / CC0 1.0 Universal。godot-arpg-kit GitHub API SPDX MIT，LICENSE 文件 MIT，**23** 星（2026-12-11）。
- 配图：Kenney 热链 kenney.nl/media 的 sample/preview PNG（HTTP 206、PNG 魔数）；itch 热链 itch.zone 官方 GIF/PNG；godot-arpg-kit README 仅有架构图与徽章，目录展示官方 `icon.svg`（`kind: identity`）。不复制进仓。展示不等于再分发授权。
- 未收：PR #14/#15/#16 已列条目；Kenney Input Prompts、Flag Pack；Tiny Swords；Pirate Bomb / Kenney Pirate Kit（`pirat`）；ShareTextures / CraftPix / Poly Pizza / Texture Ninja；生成式 AI 包；第三方 IP；QAL-only Quaternius；KayKit Mystery Monthly 6 / Bits Bundle 2；Kenney ui-pack-round / watercraft-pack / weapon-pack / puzzle-pack 404；Ansimuz Tiny RPG / Overworld / Fantasy 404；Cole Foster Hearthmark 404；GAS_Combo（Epic 商标/同人声明）；delta-battle（Deltarune 再创作）；Godot Logo 商标素材。
- 五语描述写入 `data/locales/` 后按 `tools/check_locales.py` 刷新 `source_sha256`。生成 README/catalog，不手改。
- 既有行：全量 `check_links.py` **0 errors**。无 404 可修；未改仍有效的主清单 URL。新增警告为既有 `ansimuz.itch.io/sunnyland-forest` 429（机器人拦截），官方 URL 未改。
- 验证：`python3 tools/verify.py` 绿（43 tests）；`python3 tools/check_locales.py` 通过；`python3 tools/check_links.py`（`GITHUB_TOKEN`）887 URLs、**0 errors**、14 warnings（既有 pixabay/blender 403、三条旧 KayKit itch.zone 403、既有 itch 429、GitHub 未识别许可证条目）。本轮新增链接无错误。未推 main、未合并。

## 2026-12-10（日更目录采集）

- 基线：main `d47cb91`（412 条，15 类）。不改、不关、不合、不转向 PR #10（carrabre / Mint）、PR #14（2026-12-08）与 PR #15（2026-12-09）。对本轮 19 条与上述 PR 已列 id 去重，无重叠。
- 新增 19 条（核验日 2026-12-10）：Kenney Desert Shooter / Modular Dungeon Kit / Modular Space Kit / Fantasy Town Kit / Splat Pack / City Kit (Suburban) / UI Pack Sci-Fi / Tiny Ski；LuizMelo Wizard Pack / Knights Pack / Warrior Character / Ghost Warrior 4；Cole Foster Voxel Winter Ruins / Quiet Crypt Furnishings / Impact VFX；Ansimuz Tiny RPG Adventure（仅免费森林／山地档）；OctoD/godot-gameplay-systems、m969/EGamePlay、yulrun/godot-gas。清单 **431** 条、仍 15 类。分类：models 120、ui 26、vfx 25、abilities 18，其余未变。
- 许可证：Kenney 各包页可见 “CC0 License”。LuizMelo Wizard／Knights 的 itch Asset license 为 Creative Commons Zero v1.0 Universal；Warrior／Ghost 页正文写明 CC0。Cole Foster 三页写明 CC0 1.0。Ansimuz itch Asset license 为 CC0；付费地城 zip 不在本条范围。GitHub：godot-gameplay-systems 与 EGamePlay 的 API SPDX 为 MIT；yulrun/godot-gas 的 API license 为空，README 刊出 MIT License 全文（Copyright 2026 YulRun），`license_source` 指向该 README。
- 配图：Kenney 热链 kenney.nl/media 的 sample/preview PNG（HTTP 200）；itch 热链官方 GIF/PNG。EGamePlay 热链仓库 README 演示 GIF。godot-gameplay-systems 与 yulrun-godot-gas 官方页无玩法截图（仅节点图标／项目标识），标 `source_only`，不生成占位图。不复制进仓。展示不等于再分发授权。
- 未收：PR #14／#15 已列 25 条与 PR #10 Mint；Kenney Input Prompts、Flag Pack、Pirate Pack／Kit、Abstract Platformer／Tappy Plane、404 的 watercraft-pack／weapon-pack／puzzle-pack；LuizMelo Knight Pack（正文另有 “Cannot be shared or resold as an asset”）；KayKit Mystery Monthly Series 6／Bits Bundle 2；Tiny Swords、生成式 AI 图形包、第三方 IP、Gumroad $0+ 捆绑；yulrun 以外已知跳过的 Unity GAS 样例。
- 既有行：本轮未改仍有效的主清单 URL。
- 五语描述写入 `data/locales/` 后按 `tools/check_locales.py` 刷新 `source_sha256`。生成 README/catalog，不手改。

## 2026-12-09（日更目录采集）

- 基线：main `d47cb91`（412 条、15 类）。新开分支 `cursor/daily-catalog-2026-12-09-9eaa`，一对一 PR 对 main。不改、不关、不合、不转向 PR #14 与 PR #10。PR #14 的 6 条（kenney-road-block-kit、benchmoth-free-pixel-characters、cs5475-free-pixel-effects、cs5475-free-pixel-gun-effects、forge-godot、sajad-unity-gas）视为已采集，未再添加。`mint-free-3d` 已在 main。
- 新增 19 条（核验日 2026-12-09）：Kenney Holiday Kit / Fish Pack / Pattern Pack / Sci-Fi RTS / Blocky Characters / Pixel Platformer Farm Expansion；KayKit Mixed Bag 1（仅免费档）/ Board Game Bits / RPG Tools Bits / Holiday Bits / Block Bits / Halloween Bits；LuizMelo Tiny Platformer Forest / Hills / Huntress / Evil Wizard；Pulse Pixel Platformer Pack；LiGameAcademy/godot_ability_system；strayTrain/SimpleGameplayAbilitySystem。清单 **431** 条、仍 15 类。分类：models 123、textures 18、abilities 17，其余未变。
- Mixed Bag 1 封面为标题卡，改热链官方 FREE vs EXTRA 截图。godot_ability_system 官方文档仅有架构图、无玩法截图，标 `source_only`，不生成占位图。SimpleGAS 热链官方文档蓝图激活截图。
- 许可证：Kenney 各包页可见 CC0 License，记 `CC0-1.0`，`license_source` 为各包页。KayKit / LuizMelo 各 itch 页写明 Creative Commons Zero v1.0 Universal，且 “No generative AI”。Pulse 页正文写明 CC0 license、标签含 CC0，未使用生成式 AI（itch 无单独 Asset license 字段，以页面可见正文为准）。GitHub 两条 API SPDX MIT，LICENSE 文件 MIT。
- 配图：Kenney 热链 kenney.nl/media 的 sample/preview PNG（HTTP 200、918x515）；itch 热链 itch.zone 官方图；SimpleGAS 热链 docs 站 PNG。不复制进仓。展示不等于再分发授权。
- 未收：PR #14 已列 6 条及其跳过项（Kenney Input Prompts / Flag Pack、Tiny Swords、Pirate Bomb / Kenney Pirate Kit、ShareTextures / CraftPix / Poly Pizza / Texture Ninja、SpriteCanvas 生成式 AI、Pixel Maynia 第三方 IP、freezepops AI 图形、Afterlife Station、Gumroad $0+ 捆绑、Quaternius 仅 QAL 无 CC0 徽章）；KayKit Mystery Monthly Series 6 / Bits Bundle 2（与 12-07 相同跳过）；UnityStarter（完整工程框架，非技能演示、README 无玩法预览）；UnityGameplayAbilitySystemSample（体积大，未核验捆绑第三方美术）；h2v9696/UnityGAS（README 仅 UML、尚无 Samples）；TheDinoSet / freegamesprites Dungeon Pack（AI Assisted, Graphics）；Kyle Fuji Frogger 包（第三方 IP）；Kenney Abstract Platformer / Tappy Plane（与已收录平台/飞机包重叠且更旧）；watercraft-pack / weapon-pack / puzzle-pack（官方页 404）。
- 五语描述写入 `data/locales/` 后按 `tools/check_locales.py` 刷新 `source_sha256`。生成 README/catalog，不手改。
- 既有行：本轮未改仍有效的主清单 URL。全量 `check_links.py`：**0 errors**。14 条警告为既有机器人拦截（403/429）与 GitHub 未识别许可证文件，不是死链。新增的 Cole Foster Voxel Crypt 页面对检查器返回 429，记警告，不改仍可用的官方 URL。无 404 可替换。
- 验证：`python3 tools/verify.py` 绿（43 tests）；`python3 tools/check_locales.py` 通过；`python3 tools/check_links.py`（`GITHUB_TOKEN`）886 URLs、**0 errors**、14 warnings。本轮新增链接无错误。未推 main、未合并。

## 2026-12-08（日更目录采集）

- 基线：main `d47cb91`（412 条、15 类）。不改、不关、不合 PR #10（外部 carrabre / Mint Free 3D Models）。按稳定 id、来源 URL 与同一资源包去重，与 current main 无重叠。
- 新增 6 条（核验日 2026-12-08）：Kenney Road Block Kit（旧称 3D Road Tiles，`kenney.nl/assets/3d-road-tiles` 会跳转到本页，与已收 City Kit Roads 不是同一包）；Benchmoth Free Pixel Art Characters（animation：待机/行走图集）；cs5475 Free Pixel Effects 与 Free Pixel Gun Effects（vfx，各条只收免费包）；gamesmiths-guild/forge-godot（abilities，GitHub API SPDX MIT，98★ 于 2026-12-08）；sajad0131/Unity-Gameplay-Ability-System（abilities，SPDX MIT，39★ 于 2026-12-08，README 仅许可证徽章，标 source_only）。清单 **418** 条、仍 15 类。分类变化：models 108、animation 31、vfx 25、abilities 17，其余未变。
- 许可证：Kenney 包页可见 CC0 License；itch 三页原文 CC0 1.0 / CC0（可商用，署名非必须）；两个 GitHub 仓 LICENSE 文件与 API `license` 均为 MIT。不把 QAL 写成 CC0。Benchmoth 写明精灵图为 CC0 3D 模型渲染、未使用图像生成 AI（AI 披露为文本）。cs5475 两页 AI 披露为 Code/Text，非 Graphics。
- 配图：Kenney sample.png、itch.zone 官方图、Forge README `docs/images/quick-start/editor-overview.png` 均为 HTTP 200 且 PNG/GIF 魔数已核；不复制进仓。展示不等于再分发授权。Forge `statescript-demo.gif` 约 3.2MB，改用体积更小的官方编辑器预览。
- 未收：Kenney Input Prompts、Flag Pack；Tiny Swords；名称含 pirate 的条目；ShareTextures / CraftPix / Poly Pizza / Texture Ninja；SpriteCanvas 生成式 AI；Pixel Maynia 2026；freezepops（AI Assisted, Graphics）；Afterlife Station；Gumroad Free 2D Boss FX；仅 QAL 的 Quaternius 回目录；main 已有 mint-free-3d。
- 既有行：全量链接检查 **0 errors**；13 条警告均为既有 pixabay/blender 403、三条旧 KayKit itch.zone 预览 403、GitHub 未识别许可证条目。无确认死亡且有官方替换的链接，故未改既有 URL。403/429/454 为机器人拦截警告，不改仍可用的官方 URL。
- 五语描述写入 `data/locales/` 后按 `tools/check_locales.py` 审阅并刷新 `source_sha256`。生成 README/catalog/`llms.txt`，不手改。
- 验证：`python3 tools/render_readme.py` 已写五语 README/catalog；`python3 tools/verify.py` 绿（43 tests）；`python3 tools/check_locales.py` 通过；`python3 tools/check_links.py`（`GITHUB_TOKEN`）858 URLs、**0 errors**、13 warnings。本轮新增链接无错误。未推 main、未合并。PR #10 未触碰。

## 2026-12-07（合入 current main，使 PR #11 可合并）

- 基线：PR #11 头 `4841494`（相对旧 main `a103063` 的 320→379）与 current main `ff0e918`（353 条，已合 PR #12/#13）。按 maintainer 要求合并进既有分支 `cursor/catalog-expansion-9e11`，不新开 PR。不改、不关、不转向 PR #10。
- 去重：按稳定 id 与来源 URL 比较 PR #11 新增 59 条与 current main 353 条，**无 id/URL 重叠**。保留全部 59 条独有条目 + main 全部 353 条（含 #13 的 20 条）= **412**。分类：models 107、ui 25、textures 17、audio 27、fonts 15、vfx 23、abilities 15、animation 30、physics 21、ai 13、procgen 21、engines 29、tools 29、aigen 23、lists 17。
- 既有行：保留 PR #11 对 `quaternius` 总览的按套件 CC0/QAL 说明（比 main 上的笼统 CC0 更完整）；保留 main 对 `kenney-animated-characters` 官方 Protagonists URL 的修正。`additions_verified_on` 取较晚的 2026-12-07。
- 五语：main 的 ja/ko/zh-TW 译文 + PR #11 的 59 条译文与两条 QAL 许可摘要；审阅后刷新 `source_sha256`。生成 README/catalog/`llms.txt`，不手改。
- 工具：保留 PR #11 的 QAL 白话摘要（`render_readme.py`）与 main 的 HTTP 454 警告（`check_links.py`）。
- 配图：仍为官方站点热链，不把第三方素材文件复制进仓。

## 2026-12-07（日更目录采集）

- 基线：main `c6955d6`（333 条）。不改、不关、不合 PR #10（外部 carrabre）与 PR #11。对本轮 20 条与 PR #11 的 59 条、PR #10 Mint 去重，无重叠。
- 新增 20 条（核验日 2026-12-07）：Kenney Tiny Farm / Skyboxes / Skyboxes Space / Mini Forest / Mini Characters / Mini Shop / Mini Skate / Modular Cave Kit / City Kit (Roads) / City Kit (Industrial) / Factory Kit / Scribble Dungeons / Domino Pack / Light Masks；KayKit Mixed Bag 2（仅免费档）；Voxel Dungeon / Crypt / Forest Ruins；32 x 32 Sci-Fi Asset Pack；Pixel Space Pack。清单 **353** 条、仍 15 类。分类：models 59、textures 14、vfx 23，其余未变。
- KayKit Mixed Bag 2 封面为标题卡，改热链官方 FREE vs EXTRA 截图，文案只收录免费 16+ 模型。Pixel Space 官方页仅有约 5KB 单船精灵、无整包样张，标 `source_only`，不生成占位图。文案避开 `pirat*`。
- 许可证：Kenney 各包页可见 CC0 License，与 support FAQ 一致，记 `CC0-1.0`，`license_source` 为各包页。itch 用各自页面原文（KayKit Asset license CC0；Cole Foster「Free under CC0」；Taeden 页内 CC0 正文；Pixel Space Asset license CC0）。付费档（KayKit EXTRA/SOURCE、Supporter Duck）写明不在本条范围。
- 配图：Kenney 热链 kenney.nl/media 的 sample/preview PNG（HTTP 200、918x515）；itch 热链 itch.zone 官方图。不复制进仓。展示不等于再分发授权。
- 未收：Kenney Input Prompts、Flag Pack；Pixel Maynia 2026（含第三方 IP）；SpriteCanvas Free CC0 Fantasy（生成式 AI）；KayKit Mystery Monthly Series 6 / Bits Bundle 2；Cole Foster Voxel Tier Icons / Small Strangers（非 CC0）；PR #11 已列 59 条与 PR #10 Mint；Tiny Swords 等既有拒绝项。
- 五语描述写入 `data/locales/` 后按 `tools/check_locales.py` 刷新 `source_sha256`。生成 README/catalog，不手改。
- 既有行：本轮未改仍有效的主清单 URL。本地 `check_links.py` **0 errors**。GitHub Actions CI 对既有 `godotshaders.com/license/` 与 Shine 预览图返回 **454**（本环境 HTTP 200/206，非死链）；不改仍可用的官方 URL，将 454 与 403/429 一样记为机器人拦截警告。
- 验证：`python3 tools/verify.py` 绿（43 tests）；`python3 tools/check_locales.py` 通过；本地 `python3 tools/check_links.py`（`GITHUB_TOKEN`）727 URLs、**0 errors**、13 warnings（既有 pixabay/blender 403、三条旧 KayKit itch.zone 403、GitHub 未识别许可证条目）。本轮新增链接无错误。未推 main、未合并。

## 2026-12-06（日更目录采集）

- 基线：main `a103063`（320 条）。不改、不关、不合 PR #10（外部）与 PR #11（320→379）。对本轮 13 条与 PR #11 的 59 条去重，无重叠。
- 新增 13 条（核验日 2026-12-06）：Kenney Scribble Planes / Retro Textures Liminal / Retro Textures Fantasy / Animated Characters Survivors / Scribble Platformer / Scribble Platformer Expansion / Cube Pets / Pattern Pack Extra / Tiny Factory / Tiny City；PVFX Foundry；Medieval Megapack - Low Poly；Vuena Free Mega Starter。清单 **333** 条、仍 15 类。
- Cube Pets 归入 animation（与 Kenney 已绑定动画角色行一致，非纯静态精灵）。Vuena 只写免费 76 模型入门包，明确付费 All-in-1／完整包另有授权；文案避开 `pirat*`。
- 既有行修正：`kenney-animated-characters` 的 URL／license_source／预览改为官方 Animated Characters Protagonists 页（旧 `animated-characters-1` 会跳转），不另开第二条。
- 许可证：Kenney 各包页可见 CC0 License，与 support FAQ 一致，记 `CC0-1.0`；itch 三条用各自页面原文（PVFX 仅图集与元数据 CC0；RG Poly 为 Creative Commons Zero v1.0 Universal；Vuena 免费入门包 CC0，完整包另计）。
- 配图：全部热链官方预览（kenney.nl/media、itch.zone），HTTP 200 且 PNG/JPEG 魔数已核；不复制进仓。展示不等于再分发授权。
- 五语描述写入 `data/locales/` 后按 `tools/check_locales.py` 刷新 `source_sha256`。生成 README/catalog，不手改。
- 未收：PR #11 已列 59 条；Kenney Input Prompts；Tiny Swords 等 PR #11 已跳过项。未另搜 itch 镜像或付费包。
- 验证：`python3 tools/verify.py` 绿（43 tests）；`python3 tools/check_locales.py` 通过；`python3 tools/check_links.py`（`GITHUB_TOKEN`）687 URLs、**0 errors**、13 warnings（既有 pixabay/blender 403、三条旧 KayKit itch.zone 403、GitHub NOASSERTION 许可证条目）。本轮新增链接无错误。未推 main、未合并。

## 2026-12-05（素材扩充）

- 基线：main `a103063`（已合 PR #8、#9）。不改外部 PR #10（carrabre / Mint）；独立核验 Mint 后收录到本 PR。
- 实核：`data/entries.json` 379 条、15 类。分类条数：models 83、ui 25、textures 12、audio 27、fonts 15、vfx 21、abilities 15、animation 28、physics 21、ai 13、procgen 21、engines 29、tools 29、aigen 23、lists 17。新增 59 条（核验日 2026-12-05）。
- 新增来源：Mint Free 3D Models（官网页写明 CC0 1.0，GLB 无需账号）；KayKit Forest / Hexagon / Skeletons / Furniture / City / Platformer / Prototype / Weapons / Restaurant / Resource / Space Base；Pixel Frog Adventure 2、Kings and Pigs；Ninja Adventure；LuizMelo Martial Hero / Fantasy Warrior / Hero Knight；Ansimuz SunnyLand Woods / Forest、Super Grotto Escape；Kenney 塔防、食物、车辆、城堡、太空、家具、墓地、迷你地城、等距地城、新平台、像素射击、3D 平台套件、模块建筑、爆破枪、竞速、Game Icons、UI Adventure、RPG/Digital/Jingles/Voiceover；GameArt2D Freebies（license.html 写明免费区 CC0）；ghostpixxells Pixel Foods；Shackhal Multi Platformer；Tiny Texture Pack 1/2；Luke100000 低分辨率 PBR；ChipTone；Quaternius Fantasy Props / Stylized Nature / Medieval Village / Downtown / Sci-Fi / Cyberpunk / Ultimate Nature / Modular Dungeon / UAL 2（各包页仍写 CC0）及 Fantasy Races（QAL）。
- 既有修正：Quaternius 总览条目改为按套件 CC0 或 QAL（FAQ + license.html 2026-08-28）；旧包页仍显示 CC0，未删除。
- 未收：PR #10 分支本身不改；Tiny Swords（现行条款禁止再打包/转售，旧 CC0 zip 仅作历史）；Kenney Input Prompts（主机商标图形，且与 controller-prompts 重叠）；Pirate Bomb / Kenney Pirate Kit（`check_list` 禁用词 `pirat`）；QAL 后未在包页写明 CC0 的套件除 Fantasy Races 外不整批收录；ShareTextures、CraftPix、Tiny Swords Warfare、Anokolisa 404、freepbr 403、Poly Pizza / Texture Ninja 许可文字仍不足。
- 配图：全部热链官方预览（Mint webp、itch.zone、Kenney media、Quaternius fullres、GameArt2D 免费页样图）。核验 HTTP 与魔数；不复制进仓、不生成图。
- 五语描述写入 `data/locales/` 后按 `tools/check_locales.py` 刷新 `source_sha256`。生成 README/catalog，不手改。`render_readme.py` 增加 QAL 白话摘要。
- 验证：`python3 tools/verify.py` 绿（43 tests）；`GITHUB_TOKEN` 下 `python3 tools/check_links.py` 0 错误 / 13 警告。警告为既有 pixabay/blender 403、3 张旧 KayKit itch.zone 预览 403，以及 GitHub 未识别许可证条目。本轮新增链接无 404。

## 2026-11-21（PLAN-008 README 同步）

- 基线：main `2b08ede`（已合 PR #8），无开放 PR。不复用已合分支，新开 `cursor/readme-sync-counts-3603`。
- 实核：`data/entries.json` 320 条、15 类。分类条数：models 35、ui 23、textures 9、audio 22、fonts 15、vfx 21、abilities 15、animation 27、physics 21、ai 13、procgen 21、engines 29、tools 29、aigen 23、lists 17。GitHub 251 / 网站 69。2026-11-21 新增 23 条。
- 已正确未改：首页总述已是 320·15·5；15 类表格与 hero；精选 ID 仍为 kenney-pixel-platformer / quaternius-base-characters / kenney-ui-pack。
- 缺口：目录无分类计数；特色入口无条数；收录规则仍写许可证于 2026-11-12 核实；排序注记只提 2026-11-12 星标快照；CONTRIBUTING 仍写只做中英。
- 修正：渲染器从条目计算分类计数与最早/最晚核验日（2026-11-12–2026-11-21）；目录与六条特色入口加条数；标题不加数字以免锚点变化；五语 sort_note / 许可规则改占位符；CONTRIBUTING、discovery、llms.txt、GEO 入口同步。不搜集新素材。
- 验证：`python3 tools/verify.py` 绿（43 tests）；`GITHUB_TOKEN` 下 `python3 tools/check_links.py` 0 错误 / 10 警告，警告均为既有 pixabay/blender 403 与 GitHub 未识别许可证条目。无 token 时 GitHub API 会 403 限流，不代表新增链接失效。
- Codex P2：许可窗口不得用预览核验日或星标观察日顶替。已在 `entries.json` 增加明确的 `additions_verified_on`（2026-11-21）；收录规则改为清单快照 + 后续新增，并写明旧条目未在较晚日期重核。排序说明仍只用星标快照日期。

## 2026-11-21（PLAN-007 素材扩充）

- 基线：main `b99daf5`，无开放 PR。遵循仓内 AGENTS 与 CoderSkills `continuous-project-loop` / `git-project-harness`（不改造项目骨架）。
- 缺口：贴图仅 5 条且多为工具；音频多为库/生成器；2D/3D 偏 Kenney。本轮只收许可证在官方页写明、链接可达、可公开推荐的素材。
- 新增 23 条（核验日 2026-11-21）：贴图 4（cgbookcase、TextureCan、3DTextures.me、Kenney Prototype Textures）；2D/3D 8（Pixel Adventure、Treasure Hunters、Sunny Land、Medieval King Pack 2、16x16 Industrial Tileset、KayKit Dungeon、KayKit Adventurers、Kenney Nature Kit）；音频 4（Kenney Interface/Impact、5 Chiptunes、512 8-bit SFX）；字体 1（Silkscreen OFL）；UI 3（Kenney Board Game Icons、Golden UI、Ravenmore Fantasy UI）；特效 2（Kenney Smoke Particles、Sinestesia 2D explosions）；动画 1（KayKit Character Animations，区别于已收旧版）。
- 许可证：GitHub 条目核 API `license`（Silkscreen = OFL-1.1，27★，2026-11-21）；网站读官方条款页或素材页的 CC0 / CC-BY-3.0 原文。Kenney 条目以 kenney.nl/support 为许可证据，并在各素材页看到 Creative Commons CC0。
- 配图：全部热链官方预览（Kenney media、itch.zone、OGA files、cgbookcase CDN、TextureCan、3dtextures、GitHub documentation specimen）。核验 HTTP 与魔数；不复制进仓、不生成图。展示不等于再分发授权。
- 未收：ShareTextures（自定义 CC0 + 禁再分发/热链条款）、m6x11（页上写需署名但无标准许可证字段）、Zpix（商业收费）、NASA 3D Resources（GitHub `license` 为空且 NASA 媒体使用限制）、GameArt2D（许可页 404）、Patrick de Arteaga / soundimage（条款不够具体）、Mixamo（专有）、Tiny Swords（禁止再打包）、KayKit furniture-bits 404。
- 五语描述写入 `data/locales/` 后按 `tools/check_locales.py` 刷新 `source_sha256`。生成 README/catalog，不手改。
- 验证：`python3 tools/verify.py` 绿（41 tests）；`python3 tools/check_links.py` 0 错误 / 10 警告，警告均为既有 pixabay/blender 403 与 GitHub 未识别许可证条目，本轮新增链接无 404。

## 2026-11-12

- 按 CoderSkills `multi-project-program-management`（`bootstrap_project.py`）生成骨架，接 `continuous-project-loop` 循环。
- main 只有最小初始提交（占位 README + CC0 LICENSE）；清单内容在 `feat/initial-list` 分支走 PR。
- 首批 25 条：GitHub 仓用 API `license` 字段核实，网站用官方许可页核实；全部链接与图片可达性已检查。
- 配图：18 条用项目原图（引用原地址并注明出处），7 张分类封面 + 7 张无原图条目示意图由 Codex CLI 0.162.1 原创生成。
- 验证：`python3 tools/verify.py` 绿，`python3 tools/check_links.py` 0 错误（blender.org 对机器人 403 记警告；glTF-Sample-Assets 无仓库级许可证，按模型授权，记警告）。

## 2026-11-12（第二轮）

- 新增 14 条，共 39 条：Polyfork（许可页核实：免费模型文件 CC-BY-4.0 或 Polyfork 许可二选一，ES 模块与 HD 版仅 Polyfork 许可）、The Base Mesh、Game-icons.net、Controller & Keyboard Prompts、LPC 角色生成器、AwesomeBump、rFXGen、Bosca Ceoil Blue、JangaFX VDB、GASDocumentation、EX-GAS for Unity、Synfig、Piskel、Krita。
- 参考清单：Calinou/awesome-gamedev（CC-BY-SA-4.0）、madjin/awesome-cc0（CC0-1.0）；只借线索，每个来源重新核实、描述重写；README 加 Credits 节。
- 未收：Poly Pizza、Texture Ninja（页面上查不到许可证文字）、madjin/100Avatars（仓库无许可证）、Incompetech（许可页未能核实）、CMU mocap（官网 500）。
- 联网校验加重试，超时与 403 记警告保留；离线校验加 README 重复链接检查与 Credits 检查。

## 2026-11-12（第三轮：扩充 PR）

- 从最新 main（52e1ac3）开 `feat/round-2-expand`；共 297 条，15 个分类：3D 模型与 2D 素材 27、UI、图标与 HUD 20、贴图与材质 5、音效与音频 18、字体 14、特效、粒子与着色器 19、技能 / 施法 / 战斗演示 15、动画与动捕 26、物理 21、游戏 AI 与寻路 13、程序化生成 21、引擎与框架 29、工具与管线 29、AI 素材生成与 Agent Skill 23、其他清单与设计参考 17。
- 并行搜索：Mac mini 上 agy CLI 1.5.5，模型 `gemini-3.8-flash-medium`（Gemini 3.8 Flash，medium 档），17 条线路（2D/3D、像素、角色、UI、动画/动捕、特效/着色器、音频、字体、技能/战斗、物理、AI/寻路、程序化、引擎、工具链、设计参考、AI 工具/Skill、其他清单）；pixel / abilities / ai-pathfinding 首跑 15 分钟超时，放宽到 20 分钟重跑。再用 gh API 和 WebSearch 自己补搜。
- agy 结果只当线索：每条重新核实可达性（GitHub API / HTTP）、许可证（API `license` 字段；NOASSERTION/NONE 读 LICENSE 或 README 原文；网站读许可页），描述中英自写。agy 给的 found_via 大多对不上（在对应清单 README 里找不到该链接），只有核实到的 6 条写了「参考清单」，Credits 增 ellisonleao/magictools（MIT）、simoninithomas/awesome-ai-tools-for-game-dev（CC0-1.0）、Calinou/awesome-godot（CC-BY-4.0）。
- 配图：原图优先（README 首张非徽章图或官网 og:image，直接引用原地址）；无原图的由 Codex CLI 0.162.1 生成，本轮新生成 80 张（8 张分类封面 + 72 张条目图），统一风格、无真人脸、无商标/IP，单张 < 300KB，提示词见 `docs/image-prompts.md`。
- 警示清单：新建 `data/warnings.json` → `WARNING.md` / `WARNING.zh-CN.md`，23 条（破解 12、疑似恶意软件 9、付费素材二次分发 2、盗版 0、刷星 0）；只链仓库首页，配图只引用 GitHub 上的原图地址，不存进仓库。
- 未收（主清单）：FreePD（站点已关闭）、Smithsonian 3D（Cloudflare 403，许可无法核实）、Game UI Database（无开放许可）、Lospec 调色板（许可不清）、Texture Ninja / Poly Pizza（查不到许可文字）、M3-org/retro3d-assets、DruidMech/GameplayAbilitySystem_Aura、yulrun/godot-gas、StableDelight、blender-animation-retargeting、Expy-Kit、GDQuest/game-sprites、LPC spritesheet 仓、jfxr、vrm-specification、evenfurther/pathfinding、MicroPather、FEMFX、FidelityFX-SDK、3d-game-shaders-for-beginners、KinoGlitch、cocos2d-x（仓库无许可证文件，未能核实）、sjai013/unity-gameplay-ability-system、rhasspy/piper、MB-Lab、liquidfun、qu3e、resonance-audio、0ad、promptfont、godot-mcp、glitch 素材仓、sledge、crunch（已归档）、Aseprite（专有 EULA）、Kenney Input Prompts（与已收 controller-prompts 重复且含主机商标图形）、6 个单函数旧 glsl 小库（glsl-noise 等，与 webgl-noise/glslify 重复）、若干 404/500 链接（CMU mocap、Incompetech、jsfxr、FamiStudio、bosca-ceoil 旧址、raygui 旧址等）、低星模板仓（GDD 模板、CC0Tree 等）。
- 验证：`python3 tools/verify.py` 绿（21 个测试）；`python3 tools/check_links.py` 0 错误，⚠ 警告为 403（pixabay、blender.org）与「GitHub 未识别许可证、已人工核实」类。

## Homepage discovery revision

Baseline: main `5de6564`, clean isolated checkout, no open PRs observed. Reused the current CoderSkills Git Project Harness contract. Generated compact English/Chinese homepages and complete catalogs, preserved all 297 entry records, retained existing category order with explicit unknown recent-heat evidence, and gated third-party media on reuse-license records. Added GEO proposal (not applied) and llms.txt. Offline verification: 23 tests pass. Harness static checks cover both homepages and both catalogs. CLI exposure audit blocked by absent gh authentication; connector remains available. Network and actual GitHub render checks are tracked separately and must not be inferred from the static pass.

GitHub review of commit 083d810: English and Chinese README renders inspected at the available desktop viewport; all three featured images loaded. Both catalog links, 15 category headings per catalog, 297 entry rows plus 5 credit rows, and the contribution path were checked in actual GitHub DOM. Narrow 390px and dark-mode checks remain not checked; no supported viewport control was exposed. Remote offline CI passed; full network/license CI remains pending and is not represented as green. These checks do not establish recent popularity or blanket license clearance.

## Restore the requested table format

The prior responsive revision incorrectly replaced the owner's comparison tables with vertical lists. The owner explicitly requires tables for a large asset directory. Starting from main a44c1e8 with no open PRs observed, this revision restores every entry to both README languages and both catalogs as 15 genuine three-column tables. Preview and project share a cell; license evidence and use descriptions remain separate. Narrow screens may scroll inside tables, never silently receive cards. AGENTS.md and regression tests now preserve this requirement. Original data and permissions remain unchanged. A newly generated game-specific hero is being prepared; actual rendering and final CI evidence will be recorded in the PR.

## 2026-11-12: About, topics and five-language discovery

Inspected the owner's screenshot and live About/topics. Updated only repository description and six additional relevant topics through the owner's existing GitHub session, then read back the exact 18-topic set. No homepage/site, permissions or visibility were changed. Content work uses a separate branch: five-language reader routes and practical FAQ, a generated five-language llms.txt, metadata manifest, official-source rationale and regression tests. Source entries, licenses, previews and popularity values are unchanged. Independent review and public render/CI checks are recorded in the PR before delivery; no ranking or citation improvement is claimed.
