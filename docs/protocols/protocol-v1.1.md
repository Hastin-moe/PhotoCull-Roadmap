# 公开插件协议与跨进程接口规范（Protocol v1 / v1.1+）

[返回总览](../../README.md) · [Part III 跨端互通与工程铁律](../zh-CN/03-interop-and-principles.md)

> 本规范承接自原公开协议文档，定义选片主程序（`PhotoCullRE` / `PhotoCullGeRE Studio`）与独立进程插件（如 GPLv3 开源物理光谱胶片暗房 `GeRE-Film 2.0`）之间的**零源码耦合松耦合通信接口**。主程序绝不 `import` 或捆绑插件代码，插件可使用任意语言、运行环境与开源/专有许可证，独立安装与升级。

---

## 1. 进程隔离交互时序

```mermaid
sequenceDiagram
    participant P as 独立插件进程 (如 GeRE-Film 2.0)
    participant F as ~/.photo-cull/plugins/
    participant S as 选片主程序
    participant W as 主程序窗口
    P->>F: 写入声明文件 <id>.json（可选注册）
    S->>F: 启动时扫描声明文件
    S->>W: 挂载插件入口 / 送片操作
    W->>S: 用户触发单张或整批精选送片
    S->>P: 拉起或连接独立插件进程
    P->>F: 写入运行态文件 {port, token, pid} (0600)
    S->>P: GET http://127.0.0.1:<port>/ping 健康与身份核验
    W-->>P: postMessage / 唯一批次清单交接与回执确认
```

---

## 2. 插件声明文件（Protocol v1 & v1.1+）

位置：`~/.photo-cull/plugins/<id>.json`。未识别字段一律忽略，**`v1.1+` 完全向下兼容 `v1`**。

```json
{
  "protocol": 1,
  "protocol_minor": 1,
  "id": "film",
  "name": {"zh-CN": "胶片冲印", "zh-TW": "膠片沖印", "en": "Film Lab", "ja": "フィルム現像", "ko": "필름 현상"},
  "version": "2.0.0-beta",
  "license": "GPL-3.0-or-later",
  "capabilities": ["open_photo", "open_batch", "theme_sync", "lang_sync", "card_safe"],
  "start": {"python": "<executable>", "args": ["-m", "gere_film", "--no-browser"], "cwd": "<app_dir>"},
  "runtime": "~/.gere-film/runtime.json",
  "open_photo": {"label": {"zh-CN": "胶片冲印"}, "tip": {"zh-CN": "将当前照片送入胶片暗房"}},
  "open_batch": {"label": {"zh-CN": "精选送胶片暗房"}, "tip": {"zh-CN": "将本批精选作为专属卷轴送入胶片暗房"}},
  "order": 10
}
```

| 字段 | 必需 | 说明 |
| :--- | :---: | :--- |
| `protocol` / `protocol_minor` | 是 / 否 | 主版本固定为 `1`；`v1.1` 为 `1`（缺省按 `0` 处理） |
| `id` | 是 | 小写字母开头，仅含小写字母、数字、连字符（最长 32 字符；禁止 `cull`、`edit`、`shell`） |
| `name` | 是 | 五语显示名称字典（`zh-CN / zh-TW / en / ja / ko`） |
| `capabilities` | 否 | 能力声明列表，如 `open_photo`、`open_batch`、`theme_sync`、`lang_sync`、`card_safe` |
| `start` | 是 | 独立启动可执行文件、参数与工作目录 |
| `runtime` | 否 | 插件运行态文件路径（权限 `0600`，记录 `{port, token, pid}`） |
| `open_photo` / `open_batch` | 否 | 声明支持单张送片或整批精选卷轴交接 |
| `order` | 否 | 页签排序权重（编辑页签固定为 `50`） |

---

## 3. 健康探针、批次交接与高负载避让

- **仅限回环监听**：插件仅监听 `127.0.0.1:<port>`，所有业务请求须核验运行态文件中的随机 `token`；`GET /ping` 返回 `{"app": "<id>", "version": "...", "protocol_minor": 1, "busy": false}`。
- **按批隔离交接与回执确认（`v1.1+`）**：
  - 每次整批送片生成唯一 `batch_id` 独立交接清单（避免连续投递互相覆盖，同时镜像兼容旧路径）；
  - 插件实际接收并校验后，返回 `{pc: "batch-ack", batch_id, accepted, requested_count, accepted_count, skipped}` 并在自身隔离目录写入 `0600` 回执文件，严格区分「已写盘」「已投递」与「已实际接收」。
- **跨进程高负载避让**：主程序在大批量筛选/导出期间暴露免令牌 `GET /busy` 与本机忙碌租约，插件检测到对端高负载时在低内存机型上主动收敛并发，避免双进程争抢显存或内存。

---

## 4. `window.postMessage` 通信消息

所有消息均包含 `pc` 字段，插件仅接受来自 `window.parent` 的消息：

- **插件 → 主窗口**：`{pc: "switch", to}` · `{pc: "open-edit", path}` · `{pc: "open-plugin", id, path}` · `{pc: "batch-ack", batch_id, accepted, requested_count, accepted_count, skipped}` · `{pc: "open-window", url, title, width, height}`（仅限插件自身本机地址）· `{pc: "apps?"}` · `{pc: "lang", lang}` · `{pc: "film-exported", src_path, out_path, recipe_label}` · `{pc: "busy", app, busy, kind}`。
- **主窗口 → 插件**：`{pc: "apps", apps, current}` · `{pc: "open", path}` · `{pc: "open_batch", batch_id?, file?, paths?, items?, title?}` · `{pc: "theme", theme}` · `{pc: "lang", lang}` · `{pc: "reload"}`。

---

## 5. 相机存储卡（`DCIM`）100% 零写入保护契约

凡照片路径位于相机存储卡（路径包含 `DCIM` 层级或卷根目录存在 `DCIM/`），主程序与全部声明 `card_safe` 的插件均严守 **100% 零写入红线**：

- **选片主程序**：绝不向卡内写入 `.xmp`、内嵌元数据、缓存或报告目录，全部重定向至本机隔离目录；仅在整理复制到本机硬盘副本时对副本写 XMP。
- **独立胶片暗房（`GeRE-Film 2.0`）**：绝不向卡内写入参数或成片，冲印记录与导出成品自动重定向至本机用户目录（`~/.gere-film/card-edits/` 与本机图片导出目录）。

---

## 6. 标准非破坏 XMP 星级与色标映射（普通本机硬盘目录）

| 10 分制内部精确分 | XMP 星级 | 色标 | 说明 |
| :---: | :---: | :---: | :--- |
| `10.0` | `5★` | 绿 | 顶级精选 |
| `8.0 – 9.9` | `4★` | 绿 | 优质精选 |
| `6.0 – 7.9` | `3★` | 黄 | 可用 / 候选 |
| `4.0 – 5.9` | `2★` | 无 | 备选 |
| `2.0 – 3.9` | `1★` | 红 | 偏弱 |
| `0.0 – 1.9` | 无星 | 无 | 极低分 |
| 淘汰 | 拒绝（`-1`） | 红 | 不采用 |

- RAW 仅写同名 `.xmp` 边车，首次修改第三方软件创建的 `.xmp` 前自动保留备份；JPEG 仅更新 XMP 元数据并逐字节核验图像像素零改动。
- 界面人读分数统一采用半分制显示（`display_score`），不改变内部精确分数、XMP 星级映射与 `Schema 2` 接力包传输字段。
