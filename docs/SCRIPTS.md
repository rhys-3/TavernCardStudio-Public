# 助手脚本与 EJS

卡里能放两种“脚本”，用途完全不同：

- **酒馆助手脚本**：在浏览器内的 iframe 里运行的 JavaScript，能监听事件、读写变量、挂界面。
- **EJS 模板**：由 Prompt Template 处理的模板，产出一段文本；它不只是请求组装阶段的事，渲染楼层时也可能运行。

要改运行时行为用助手脚本；要决定发什么内容用 EJS。

## 卡内位置

角色卡作用域的助手脚本保存在卡的 `data.extensions.tavern_helper` 下：

- `scripts`：脚本树数组，元素是脚本或文件夹，顺序就是加载顺序。
- `variables`：该卡脚本保存的变量。

下表是卡 JSON 里的字段名；写卡时改条目 YAML 的对应键即可，不需要直接改卡 JSON：

| 字段 | 含义 |
| --- | --- |
| `type` | `script` 或 `folder` |
| `id` | 唯一编号，跨版本保留 |
| `name` | 脚本名 |
| `enabled` | 是否启用 |
| `content` | 脚本正文，一段 JavaScript |
| `info` | 作者注释，展示在脚本信息里 |
| `button` | 按钮设置：`enabled` 与 `buttons[{ name, visible }]` |
| `data` | 脚本自带数据 |
| `export_with` | 导出时是否携带数据和按钮 |

文件夹额外有 `icon`、`color` 和嵌套的 `scripts`。

写卡时每个脚本条目是一个 `src/scripts/*.yaml`：`类型: 脚本` 表示一段脚本，`类型: 文件夹` 表示脚本库文件夹，文件夹的子项用 `脚本: [src/scripts/....yaml]` 列出；正文用 `文件: src/...` 引用，其余键为 `名称`、`启用`、`说明`、`按钮`、`数据`／`数据文件`、`导出设置`、`图标`、`颜色`。`关联` 由工具生成并保留，用来对上 `.card/state.json` 里的原始条目，不要手改或重新生成，见 [架构与操作](ARCHITECTURE.md)。

脚本自带数据默认内联在 `数据`；数据较大（超过 2000 字符）时工具会拆到同名 `src/scripts/<条目名>.data.yaml`，条目里改用 `数据文件` 引用，这样改脚本正文时不必连带读一大段数据。`数据` 与 `数据文件` 互斥，只能出现一个。

脚本保存的变量在 `src/index.yaml` 的 `助手变量` 下维护；导入卡里根层 `extensions.tavern_helper.variables` 对应 `兼容助手变量`，两者写法相同。导入卡有多个脚本组时，主组用 `脚本` 维护，其余每组在 `兼容脚本组` 里用 `脚本: [...]` 列出并保留各自的 `关联`。

需要先编译再用时，在条目 YAML 上写 `构建: { 类型: script, 入口: src/... }`；构建结果写回该条目的正文，重排条目不需要改指针。`pnpm card new my-card --modules "script"` 会生成一个只监听消息事件、不改聊天记录的示例脚本，并在该脚本条目上登记一项 `构建`：入口就是脚本源码文件，构建结果覆盖同一段正文。

完整的脚本条目键与卡 JSON 字段对照见 [架构与操作](ARCHITECTURE.md#中文键对照)。

运行前提：玩家需要安装酒馆助手，并启用卡内的酒馆助手脚本；只导入卡而没有酒馆助手时，脚本不会执行。

## 运行环境

助手脚本运行在无沙盒 iframe 中，只有浏览器能力，没有 Node.js：

- 需要访问宿主页面时，脚本里的 jQuery 指向酒馆页面本身，`$('body')` 选的是酒馆的 body。
- 需要在酒馆页面上挂 Vue 组件时，先用 jQuery 创建挂载点，再挂载，卸载时移除。
- iframe 内设置的样式只作用于 iframe；要影响酒馆页面，需要把样式复制到宿主文档。

第三方库、图片、音视频等资源都要能通过内嵌或公开 HTTPS 外链拿到，写法见 [前端资源](FRONTEND.md)。自己写的脚本与界面默认随卡内嵌；要把它们放到公开 Git 再用外链加载，见 [公开外链资源](REMOTE-ASSETS.md)。公开依赖要在 `project.json` 的 `dependencies` 里登记无凭据 HTTPS 地址与用途，否则检查会报错。

## 公开外链

自己写的脚本默认随卡内嵌：条目正文就是构建后的代码，不需要外部地址。引用公共运行时（如 MVU、`mvu_zod`）或把自写源码放到公开 Git 由卡里加载时，做法是先准备单文件产物、在 `dependencies` 登记、再写一致的引用地址：

- 自写源码先按上面的 `构建` 打成单文件并发布到公开仓库；公共运行时直接使用其公开 CDN 地址。
- 在 `project.json` 的 `dependencies` 里登记无凭据 HTTPS 地址与 `purpose`（可不锁版本号随上游自动更新；若自托管需要锁定版本，可在地址中带提交号并选填 `version`）。
- 脚本条目正文只写加载这一行，地址与登记处完全一致：

```js
import 'https://testingcf.jsdelivr.net/gh/MagicalAstrogy/MagVarUpdate/artifact/bundle.js';
```

ESM 外链要求对方返回 JavaScript MIME 并允许跨域；`$.getScript`、经典 `<script src>` 与 `$.ajax({ url })` 加载的是经典脚本，不能用 `import` 语法。主机响应头、模块与经典脚本的差别、缓存与升级步骤见 [公开外链资源](REMOTE-ASSETS.md)。

`check` 与 `build` 不上传、不发布：产物只写到 `dist/<名称>/`，外链能否真正加载要靠真实环境验证。

## 生命周期

- 用 `$(() => { ... })` 在加载时执行，不要用 `DOMContentLoaded`：脚本可能以动态加载的方式进入页面，该事件不会触发。
- 用 `pagehide` 处理卸载，不要用 `unload`。
- 清理动作要成对：挂上去的界面、注册的监听、复制的样式都要在卸载时撤销。
- 可恢复的错误用 `console.warn`、`console.error`；让脚本无法继续的错误直接抛出，并用统一的错误包装函数记录。

## 按钮

脚本可以在脚本库里提供按钮，玩家点击时触发事件：

```js
appendInexistentScriptButtons([{ name: '重新开始', visible: true }]);

eventOn(getButtonEvent('重新开始'), () => {
  console.info('按钮被点击了');
});
```

`appendInexistentScriptButtons` 只添加缺失的按钮，玩家删掉后下次运行会补回；`replaceScriptButtons` 整体替换，适合按状态切换按钮组。按钮的最终清单会随卡导出，注意不要在一次运行里无限追加。

## 脚本变量与设置

需要给玩家保存设置时，用脚本作用域的变量，并按作用域读写：

```js
const settings = getVariables({ type: 'script', script_id: getScriptId() });
replaceVariables(new_settings, { type: 'script', script_id: getScriptId() });
```

写卡时给每个字段准备默认值，读取后做一次校验再使用；不要假定变量一定存在。

## 事件

用 `eventOn` 监听酒馆事件，例如收到消息、切换聊天、世界书更新。监听前先确认对应的接口在当前酒馆助手版本里存在；不确定就查 `@types/`，不要凭记忆写。

## 接口选用

酒馆助手提供了分门别类的接口，写成卡代码时优先用它们，而不是直接操作宿主内部对象或拼接命令字符串：

- 楼层消息：读写、增删、移动聊天楼层。
- 变量：读写各种作用域的变量。
- 世界书：获取、替换、更新条目。
- 生成：带预设或不带预设地请求一次生成。
- 正则：按酒馆正则处理一段文本。
- 导入：导入与酒馆导出格式一致的数据。

完整清单见本地 `@types/` 目录，见 [来源索引](SOURCES.md)。

## EJS 模板

EJS 由 Prompt Template 扩展处理，可以写在提示词、角色卡字段、世界书条目和楼层消息里：

```text
<% if ( variables.好感度 > 60 ) { %>
她对{{user}}已经很信任。
<% } else { %>
她对{{user}}还保持着距离。
<% } %>
```

要点：

- 处理时机分两阶段：发送给模型前（生成）和渲染楼层时（渲染），由玩家在 Prompt Template 里的设置决定哪些阶段生效。模板里可以用 `runType` 区分，取值 `generate`、`preparation`、`render`、`render_permanent`，可用字段随阶段变化（渲染阶段才有 `message_id`、`swipe_id` 之类）。不要假定 `<% %>` 只在请求组装时跑一次；出处是 `references/upstream/prompt-template/docs/reference_cn.md` 与 `features_cn.md`。
- 代码块里的 `<% %>` 可能因为酒馆的代码高亮插入额外标记而失效，需要 Prompt Template 里与代码块处理相关的设置；是否生效按实际环境核对，出处同上。
- 能否使用某段 EJS，取决于玩家是否安装并启用了 Prompt Template；没有安装时，模板会原样留在提示词里。
- 可以在模板里读取变量、取角色卡内容和世界书条目。具体函数与可用范围以本地 Prompt Template 资料为准。
- 用 `<%- %>` 输出时注意转义，避免把用户可控文本直接拼进提示词结构。
- 本工作区的 `check` 只尝试编译 EJS：失败目前记为警告，因为跨条目的模板片段要放到实际注入顺序里才能核对；任何情况下都不会执行模板，也不要用执行结果来证明写卡正确。

### 与世界书条目、变量组合

在条目正文里同时用宿主宏、变量和 EJS 属于进阶用法。宏由 SillyTavern 在扫描时替换，`<% %>` 由 Prompt Template 按阶段执行，变量分多层作用域，缺失值与生成／渲染阶段可用的字段也各不相同。约定与独立小示例见 [世界书里的宏、EJS 与变量](WORLDBOOK-TEMPLATING.md)。

变量不会自动进入世界书关键词扫描。变量里的当前地点、界面状态和 MVU 的 `stat_data` 都只是数据，不会命中绿灯条目；要让状态驱动激活，需要脚本在扫描前把内容注入允许扫描的位置，见 [地点树与地点扫描](../.agents/skills/tavern-worldbook/references/location-scan.md)。

## 选择建议

| 需求 | 用哪个 |
| --- | --- |
| 按变量拼一段提示词 | EJS |
| 按变量决定条目正文或激活 | 宏与 EJS，见 [世界书里的宏、EJS 与变量](WORLDBOOK-TEMPLATING.md) |
| 在楼层里显示可交互界面 | 助手脚本或前端界面，见 [前端资源](FRONTEND.md) |
| 监听事件、改变量、调接口 | 助手脚本 |
| 只是替换显示文本 | 正则，见 [正则](REGEX.md) |
