# 质量约束 — MyGo 插件（zongzi-music）

> 这份文件是**质量尺子**。任何 agent 改完代码，都要对着这些数字自检。
> 想降低任何一条，必须先说明理由并等用户批准，然后在本文件记录。
>
> 最后更新：2026-11-17

---

## 一、必须全绿的门禁（改完就跑）

| 检查 | 命令 | 底线 |
|---|---|---|
| 完整测试 | `node test_all.cjs` | **全部通过**，无 skip |
| 插件可加载 | `node -e "import('./index.js').then(m=>console.log(Object.keys(m.default||m).join(',')))"` | 不抛异常 |
| plugin.json 合法 | `node -e "JSON.parse(require('fs').readFileSync('plugin.json','utf8'))"` | 解析成功 |
| 部署一致性 | 见第三节 | 源码与 MyGo 加载目录一致 |

### ⚠️ 测试基线注意事项
- `test_all.cjs` 会自动把 `index.js` 转成 CJS 版（`_cjs.js`）再加载，别手改那个产物
- 历史上「4 个失败」是因为源码目录缺 `bin/win32-amd64/ffmpeg.exe`（`bin/` 在 .gitignore 里），不是代码问题
- **判「测试挂了」之前先确认是代码问题还是环境问题**

---

## 二、网络白名单（最容易破的一条）

**MyGo 沙箱按 `plugin.json` 的 `permissions.network` 严格放行域名，不在名单里的 fetch 直接被拒。**

| 项 | 现状 |
|---|---|
| 白名单条目数 | **66 条**（不许减少） |
| 新增内容源 | **必须同步加域名**，否则列表为空 |

**历史事故**：故事FM 播客点进去是空的。根因不是解析，是 `feeds.storyfm.cn` 和 `tk.wavpub.com` 都不在白名单里；而白名单原有的 `*.fm` 是给 zeno.fm 的，**不覆盖 storyfm.cn**。

**排查顺序**：列表空 → 先看白名单 → 再怀疑解析。
**判定方法**：本地 Node 直连能拉到数据，但插件里拉不到 = 白名单问题。

---

## 三、部署铁律（破了用户就看不到改动）

1. **改完必须部署**：改 `index.js` / `plugin.json` 后跑 `./deploy.sh` 同步到
   `C:/Users/renzh/AppData/Roaming/MyGo Music/plugins/zongzi-music/`
   - 踩过：改了 v3.14.0 电台分类，用户界面还是 v3.12.0 的旧结构
2. **MyGo 只在启动时读插件文件** → 部署完必须重启 MyGo 才生效
3. 部署后校验：对比源码目录与加载目录的 `index.js` md5

---

## 四、沙箱能力边界（不许假设）

| 能力 | 有吗 |
|---|---|
| `host.spawn` 起外部程序 | ✅ **三个客户端里只有 MyGo 有** |
| `host.storage` 持久化 | ✅ |
| `host.setting` / `host.dir` | ✅ |
| 直接 fs 读写 | ❌（但 spawn 起的系统程序不受限） |
| 拿真实音频时长 | ❌ 只能靠字节数估 |

**铁律**：
- 播客订阅**必须**用 `host.storage` 自己持久化 —— MyGo 只在内存里记，刷新会用 `shows()` 返回值**整表覆盖**
- `host.proc.wait()` **返回退出码**，`.then(() => ...)` 丢掉返回值就只能靠 stderr 文本判断
- 真机上 tailWriter 只留 8KB 尾部，**长 stderr 会漏**
- go-aac **不支持 HE-AAC(SBR+PS)** → 播客 m4a 必须 ffmpeg 转 mp3

---

## 五、音源逻辑约束（踩过的坑，不许回退）

1. **QQ VIP 歌会给 48 秒残片，不是 404。** 识别信号 `pay.payplay=1`。
   必须双管：搜索层过滤 + 取流层校验时长。残片判据不能靠固定码率估算。
2. **三类翻唱识别手段不同**，缺一不可：
   - 歌名带标记 → 歌名正则
   - 歌手不是本人 → 歌手比对
   - **本人演唱的翻唱企划**（iTunes Session / Tribute / Reimagined）→ **只能看专辑名**
3. **同一语义必须共用同一个过滤函数。** 「这位歌手的歌」有搜索路径和歌手页路径两条，修一条漏一条。
4. **`a || b` 兜底前先确认 `a` 真的被赋过值。** `t._rawTitle || t.name` 看着安全，
   实际 `_rawTitle` 只有 YouTube 路径设置 → 变体判据全部失效。修法：`add()` 入口回填。
5. **降权 ≠ 不出现。** 用户说「混进来了」要的是不出现。

---

## 六、YouTube InnerTube 约束（一个字都不能错）

1. **`browse` 必须带** `context.client.clientFormFactor: "SMALL_FORM_FACTOR"`，否则一律 400。
2. **`search` 千万不能带** formFactor —— 带上后返回体变成 7.3MB 但一个 `videoRenderer` 都没有，搜索结果直接 0 条。
3. 代码里 `ytCtx(opts)` 必须保持这个分工：
   - `ytSearch()` → `ytCtx({noFormFactor:true})`
   - `ytBrowse()` → `ytCtx()`

---

## 七、发布约束

1. **pack 不改包内 plugin.json** —— 发 beta 必须**先把版本号改成 beta 号**再打包。
2. **发版前先 `git fetch stable && git log stable/master --oneline -5`** 看远端有没有别人提交
   （踩过：non-fast-forward 被拒，stable 上有别人直接推的 README 改动）。
3. **别拿字节数判发布是否一致** —— Windows LF→CRLF 会让远端文件更大，要比版本号/内容特征。
4. 当前版本：`1.1.3-beta.4`

---

## 八、降标准的流程

想改上面任何一条，必须：

1. 明确说出：`我要把 X 从 A 降到 B，因为 Y`
2. 等用户批准
3. 在此文件记录改动 + 日期 + 理由

**不许悄悄降。** 不许新增 `@ts-ignore`（本项目无 TS，此条不适用）、跳过测试、删断言、改小阈值来「变绿」。
