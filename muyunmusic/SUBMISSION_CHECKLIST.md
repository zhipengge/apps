# 牧云音乐 上架提交清单

> 版本 1.0（build 2）· 最后更新 2026-12-07
> 目标：archive → 上传构建 → 按本清单填 App Store Connect → 单独提审。
> 文案/截图/隐私页/权限说明已备好；真正的阻塞项见「二」。

## 〇、2026-12-07 本轮进度（上架流程实跑完成，只剩 App 隐私与提审）

- ✅ **App Record 已建**（用户网页手工建）：`com.gezhipeng0201.MuYunMusic`，名称牧云音乐，
  主要语言简体中文，SKU `muyunmusic-20261103`，类别音乐/工具，版权 `2026 Zhipeng Ge`。
- ✅ **价格已定：免费**。`_tools/asc/pricing.py --apps MuYunMusic --free-only --write`
  已写入单一免费价（中国区基准，不排期）。
- ✅ **首次上传被拒并已修复**：ASC 校验报
  `Missing Info.plist value. A value for the key 'NSExtensionActivationRule' in bundle
  MuYunMusic.app/PlugIns/MuYunMusicShare.appex is required`。
  - 修复：`MuYunMusicShare/Info.plist` 补 `NSExtensionActivationRule`（predicate：
    `public.audio` 任意子类型，或 `public.file-url`），与 `ShareViewController` 实际
    接受的 provider 类型一致；其它类型不进分享面板。
  - 构建号 `1 → 2`（避免复用 build 号）；重新 archive/导出后用
    `xcodebuild -exportArchive ... destination=upload` **上传成功**（`Upload succeeded`）。
- ✅ **Archive/IPA（build 2）**：`1.0(2)`，arm64，Apple Distribution，`get-task-allow=false`，
  `ITSAppUsesNonExemptEncryption=false`；IPA 内已核 `NSExtensionActivationRule` 存在。
- ✅ **版本与构建已挂上**：`fastlane create_versions app:MuYunMusic` 建出 `1.0`；
  build 2 处理为 `VALID` 后 `fastlane attach_builds app:MuYunMusic` 挂到 1.0（首发无 What's New 栏，已跳过）。
- ✅ **商店文案/类别/版权/年龄分级/内容版权（REST）**：
  `python3 _tools/asc/api.py fill --app MuYunMusic --write` 已写 subtitle、privacyPolicyUrl、
  promotionalText、description、keywords、supportUrl、copyright、主/次类别、
  年龄分级 **29/29**；内容版权 `DOES_NOT_USE_THIRD_PARTY_CONTENT` 已写。
- ✅ **商店截图已按当前 UI 重拍并上传**：2026-12-07 重拍 6.9" iPhone 4 张 + 13" iPad 4 张
  （曲库/播放页/歌词/本地歌曲段），`_tools/asc/shots.py --app MuYunMusic --write` 上传，
  线上 4+4 张 `UPLOAD_COMPLETE`；`_tools/check_store_shots.py` 标题撞边 0。
- ⏳ **只剩两步（需网页操作）**：
  1. **App 隐私问卷**：本机 Safari 自动化 `asc.py privacy` 当前超时（`do JavaScript` 120s
     无响应；单独检查 Safari 自身 15s 也不响应，是浏览器卡住，不是脚本问题），
     需在网页 App → App 隐私 手动完成：**不收集数据 / 不跟踪**，
     隐私政策 URL 填 `https://zhipengge.github.io/apps/muyunmusic/privacy.html`。
  2. **提交审核**：隐私填完后 `fastlane submit_all app:MuYunMusic`（单独提交，不与电台/电视同批）。
- ⚠️ **提审实测（2026-12-07 23:47）**：`submit_all` 报
  `appStoreVersions ... is not in valid state. - This resource cannot be reviewed,
  please check associated errors`——和「App 隐私未填」的已知阻塞一致；
  **先填隐私再提交**。该次失败时 deliver 自动选中了 build 3（用户侧 23:24 另传的包），
  已用 `attach_builds` 把**我们验证过的 build 2** 重新挂回 1.0。
- ⚠️ **商店截图旧版已替换**：`screenshots/iphone|ipad` 的 01–04 均为 2026-12-07 新版，
  旧版仍在 git 历史与 `screenshots/classic/`。
- ⚠️ **仍待真机手验**：后台/锁屏/耳机/来电/相机扫码/本地网络/分享（模拟器不能替代），
  清单见「四」。


## 一、已备好的材料

| 材料 | 位置 | 状态 |
|---|---|---|
| 商店文案（推广/描述/副标题/关键词） | `APP_STORE_LISTING.md` §1–§4 | ✅ 可直接复制 |
| 审核备注（英文/中文） | `APP_STORE_LISTING.md` §9、`review-notes.txt` | ✅ |
| 4 张 6.9" iPhone 截图 | `screenshots/iphone/` | ⚠️ 2026-11-18 版，待按当前 UI 重拍（曲库新增 本地歌曲/下载 段） |
| 4 张 13" iPad 截图 | `screenshots/ipad/` | ⚠️ 同上，待重拍 |
| 原创演示曲目/歌词 | `screenshots/showcase/` | ✅ 8 首假歌、3 份 LRC、8 张封面 |
| Archive / IPA | `.build/archive/`（源码仓库，未提交） | ✅ 2026-12-07 已产出：`MuYunMusic.xcarchive` + `MuYunMusic.ipa`（1.0/1，Apple Distribution，26 MB） |
| 随包曲目/权利 | App 资源 `Resources/BuiltIn/` | ✅ 《冬日之光》（词：Deepseek；曲/演唱：Minimax；WAV + LRC + 封面）；上架前确认词曲/录音发行权 |
| 隐私政策 | `privacy.html` / `PRIVACY.md` | ✅ 已含相机/本地网络/自填服务器 |
| 技术支持 | `support.html` | ✅ 已更新 |
| 页面部署 | GitHub Pages | ✅ 2026-11-18 两 URL 均 200 |
| 出口合规 | `EXPORT_COMPLIANCE.md` | ✅ ITSAppUsesNonExemptEncryption = NO |
| App 隐私答案 | `APP_STORE_LISTING.md` §11 | ✅ 不收集数据 |
| 年龄分级答案 | `APP_STORE_LISTING.md` §12 | ✅ 4+ |
| 内容版权 | `APP_STORE_LISTING.md` §13 | ✅ 随包《冬日之光》词：Deepseek、曲/演唱：Minimax；其余不使用第三方内容 |
| What's New | `WHATS_NEW.txt` | ✅ |
| 隐私清单 | `MuYunMusic/PrivacyInfo.xcprivacy` | ✅ 零收集；UserDefaults CA92.1 + FileTimestamp C617.1 + SystemBootTime 35F9.1 |
| 图标 | `Assets.xcassets/AppIcon.appiconset` | ✅ 1024×1024；浅/深无 alpha，tinted 透明 |
| CarPlay | `Info.plist` / `MuYunMusic.entitlements` | ⏸ 1.0 未启用；CarPlay scene 与 entitlement 已移除，不再阻塞 archive |
| 权限 | `Info.plist` | ✅ 相机 + 本地网络，均有用途说明 |

## 二、真正的阻塞项（按优先级）

1. **App 隐私问卷（唯一剩下的硬阻塞）**：ASC 网页 → App → App 隐私：
   - 「是否收集数据」选 **No**；不勾任何 Data Collected、不做 Tracking。
   - 隐私政策 URL：`https://zhipengge.github.io/apps/muyunmusic/privacy.html`。
   - 相机/本地网络是系统权限，不是数据收集，不要额外勾。
   - 本机 `asc.py privacy` 的 Safari 自动化当次超时，改网页手填（答案见「三 5」）。
2. **提交审核**：隐私完成后 `fastlane submit_all app:MuYunMusic`。
   **单独提交**，不要和牧云电台/牧云电视同批（4.3 暴露面最小化）。
3. **真机验收（提审不阻塞，但发布前应做）**：后台/锁屏/拔耳机/电话打断/相机扫码/
   本地网络/自填服务器分享。2026-12-07 已把 Release 装到 iPhone 16 Pro
   （devicectl Wi-Fi 隧道），手验清单见「四」。
4. **CarPlay**：1.0 已移除 scene 与 entitlement（`com.apple.developer.carplay-music` 未获批），
   不是归档/审核阻塞项；后续版本获批再加回。
5. **营销 URL**：按计划留空（没有目录页，不提交死链）；`batch.py status` 的
   「待人定：marketingUrl」只是文档没写死决定，不是缺失。

## 三、Archive 之后按顺序填

### 1. 建/确认 App Record
✅ 2026-12-07 已建（名称牧云音乐 / 简体中文 / `com.gezhipeng0201.MuYunMusic` /
SKU `muyunmusic-20261103` / 音乐+工具 / 版权 `2026 Zhipeng Ge`）。

### 2. 上传构建
✅ 2026-12-07 已上传 **build 2**（`1.0(2)`），ASC 处理为 `VALID`，已挂到 1.0。
上传命令（复跑时）：
`xcodebuild -exportArchive -archivePath .build/archive/MuYunMusic.xcarchive -exportOptionsPlist <upload.plist> -exportPath .build/archive/upload`
或 `python3 _tools/archive_for_store.py MuYunMusic --upload`。
TestFlight 装机后可先做一轮真机冒烟。

### 3. 版本信息
| 字段 | 值 |
|---|---|
| 推广文本 | `APP_STORE_LISTING.md` §1 |
| 描述 | §2 |
| 副标题 | §3 |
| 关键词 | §4 |
| 技术支持 URL | https://zhipengge.github.io/apps/muyunmusic/support.html |
| 隐私政策 URL | https://zhipengge.github.io/apps/muyunmusic/privacy.html |
| 营销 URL | 留空 |
| 版权 | `2026 Zhipeng Ge` |

### 4. 截图
✅ 2026-12-07 已上传（线上 4+4 张）：
- 6.9" iPhone：`screenshots/iphone/01.png`（曲库）、`02.png`（播放页）、`03.png`（歌词）、`04.png`（本地歌曲段）。
- 13" iPad：`screenshots/ipad/01.png`–`04.png`（同四屏）。
- 尺寸 1320×2868 / 2064×2752；重传可跑 `python3 _tools/asc/shots.py --app MuYunMusic --write`。

### 5. App 隐私
路径：App → App 隐私（本机 Safari 自动化超时，**网页手填**）。
- Do you or your third-party partners collect data? **No**。
- 不勾 Tracking、不勾任何 Data Collected。
- 隐私政策 URL 填 `https://zhipengge.github.io/apps/muyunmusic/privacy.html`。
- 相机/本地网络是系统权限，不是数据收集；不要额外勾「Data Collected」。

### 6. 年龄分级
✅ 2026-12-07 已由 REST 写入 **29/29**（全 None/No，含新增的 `datingAndRelationships`、
`sharedLocation` 两项 False），结果 4+，线上无需再答。

### 7. 内容版权
✅ 已写 **DOES_NOT_USE_THIRD_PARTY_CONTENT**。App 不含第三方内容；一切来自用户导入/
自填地址/自建服务器。

### 8. 价格与销售范围
按第二节拍板。销售范围默认所有国家/地区；如果进入 EU，按账号实际情况填 DSA 交易者状态。
若选 ¥6：先确认 Paid Apps 协议、税务与银行信息完整，否则价格不可用；免费则不需要。

### 9. 审核信息
- 联系：账号已有联系人（姓名/电话/邮箱）。
- 演示账号：留空；备注写明无需账号。
- 备注：粘贴 `review-notes.txt`（英文）。
- 不需要登录、不需要演示视频。

### 10. 构建与出口合规
- 选择刚上传的 build。
- 出口合规选「否/NO」（`ITSAppUsesNonExemptEncryption = NO` 已在 plist；若 ASC 仍询问，按 EXPORT_COMPLIANCE.md 答）。
- What's New 粘贴 `WHATS_NEW.txt`。

### 11. 提交
**单独提交**，不要和牧云电台/牧云电视同批；4.3 暴露面最小化。

### 12. 被审核问到时的口径
- ATS 两条：`NSAllowsArbitraryLoads` + `NSAllowsArbitraryLoadsForMedia` 都只为用户自填的 http 服务器/地址；无内置 host。
- 网络三类：用户自填家庭影音服务器、Wi-Fi 传歌（默认关）、直连 URL。
- 相机：可选扫码，画面本机识别，不保存/上传。
- 本地网络：可选连用户自己的局域网服务器，不扫描/发现设备。
- 内容：除随包一首词：Deepseek、曲/演唱：Minimax 的《冬日之光》外，不内置、不抓取、不推荐任何第三方曲库；没有公开 UGC 信息流。
完整英文答案见 `APP_STORE_LISTING.md` §9。

## 四、提交前真机验收清单

- [ ] 用「文件」App 导入 mp3/m4a/flac；用分享扩展导入；用 Finder/iTunes 文件共享导入。
- [ ] 后台播放、锁屏控制、控制中心、耳机线控 ±15s/上下曲。
- [ ] 拔耳机/蓝牙断开→暂停且不自动续播；来电打断→手动恢复。
- [ ] 播放队列：点行切歌、拖动排序、添加到队列、清空（当前曲继续播）。
- [ ] 收藏/最近播放进出；歌曲信息编辑保存后排序更新。
- [ ] 歌词 .lrc 与内嵌歌词；偏移在「详情 → 歌词同步」按曲保存。
- [ ] 设置 → 家庭影音配置：扫码相机权限；填局域网地址触发本地网络权限；测试/搜索/播放/下载/分享。
- [ ] Wi-Fi 传歌：开关打开、同网段电脑上传、关闭后停止。
- [ ] 深色/浅色、iPhone/iPad、横竖屏基本可用。
- [ ] 卸载重装：曲库/收藏/设置清空，不回填任何示例。

## 五、提交后

- 关注 App Store Connect 的审核状态与邮件；被拒时先对照 §9 口径回复，不要临时改产品叙事。
- 通过后确认商店页截图/文案/隐私链接实际打开；再考虑是否推送仓库。

## 六、不要做

- 不要在没有 App Record 时先上传 archive（会失败）。
- 不要和电台/电视同批提交。
- 不要在 ATS/权限描述里写「只有 media-only」或「不申请任何权限」——与当前 Info.plist 不符。
- 不要把演示账号/测试服务器地址填进审核备注。
