# Croon 元数据刮削器

Croon Server 的刮削插件源码、插件协议说明和官方加密打包工具。

在 [Releases](https://github.com/sliencio/croon_scraper_releases/releases) 下载适合当前 Croon Server 版本的 `.croonplugin` 文件，再到管理后台的「刮削插件」页面上传。本页同时说明如何自己编写一个 WASM 刮削插件。

## 目录

| 路径 | 内容 |
| --- | --- |
| `audiobook-wasm` | 有声书插件源码 |
| `china-music-wasm` | 音乐插件源码 |
| `official` | 加密插件包与各平台解包器的构建工具 |
| `docs` | 构建、验证和官方发布流程 |
| `.github/workflows` | 官方插件与解包器的构建发布工作流 |

## 官方插件

| 插件 | 适用类型 | 能补充的资料 |
| --- | --- | --- |
| 通用音乐刮削 | 音乐 | 歌手、专辑、封面、同步歌词 |
| 通用有声书刮削 | 有声书 | 标题、简介、封面、可核实的作者和演播 |

两个插件都适配各大主流平台，内置多个数据来源：音乐刮削会按优先级依次查询，缺字段或匹配不上时自动切换到下一个来源；有声书刮削先用原始书名查询，必要时用简称和系列名重试，主来源没有符合 Croon 匹配规则的结果时自动换用备用来源。来源的可用性会随上游服务调整，插件会尽量在你现有的网络环境下完成补全。

## 安装与更新

在 Croon 管理后台的「刮削插件」上传插件文件，按包内清单选择「音乐」或「有声书」。已有插件可使用「替换 WASM」更新，保留原设置。服务器需支持 `croon.http_request`（Croon Server v0.1.12 或更新版本），并且能够访问对应来源。

官方 `.croonplugin` 上传后会显示「官方」标记和包内版本，适用类型由包内清单决定，不能在后台改。自己写的插件直接上传 `.wasm` 即可，不经过加密和签名，功能不受影响。

## 制作刮削器

### 先选插件形态

服务端支持两种刮削插件，二选一即可：

| 形态 | 运行位置 | 适合 |
| --- | --- | --- |
| WASM 插件（推荐） | Croon Server 进程内的 wazero 沙箱 | 单个 `.wasm` 文件，管理后台上传即用，不用自己部署 |
| HTTP 插件 | 独立进程或容器 | 已有服务，或需要 WASM 里跑不了的依赖 |

两种插件收到的查询 JSON 和要返回的结果 JSON 完全一样，区别只在调用方式：WASM 是服务端调用你导出的 `scrape`，HTTP 插件是服务端 `POST {base_url}/scrape`。下面以 WASM 为主，HTTP 插件照抄请求/响应格式即可。

### 插件协议（WASM v1）

模块必须是 **reactor** 模式（普通 `main` 模块跑完就退出，不能用）。服务端实例化后会先调用可选的 `_initialize`，再调用 `scrape`。

需要导出的内容：

| 导出 | 签名 | 说明 |
| --- | --- | --- |
| `memory` | — | 线性内存，必须导出 |
| `alloc` | `(size i32) -> ptr i32` | 分配 `size` 字节；也接受 `malloc` |
| `scrape` | `(ptr i32, len i32) -> i64` | 处理查询，返回结果 |
| `_initialize` | `() -> ()` | 可选，reactor 初始化 |

服务端提供的 host 函数，模块名固定为 `croon`：

| 函数 | 说明 |
| --- | --- |
| `http_get(url_ptr, url_len) -> i64` | GET，返回 `(ptr << 32) \| len`，0 表示失败 |
| `http_post(url_ptr, url_len, body_ptr, body_len, ctype_ptr, ctype_len) -> i64` | POST |
| `http_request(json_ptr, json_len) -> i64` | 结构化 HTTP 请求，成功返回 JSON，0 表示失败 |
| `log(level, ptr, len)` | `0` debug / `1` info / `2` warn / `3` error |
| `config() -> i64` | 注册插件时填的配置 JSON |
| `last_error() -> i64` | 最近一次 host 调用的错误文本 |

返回值约定：

- 所有 `ptr/len` 都是内存里的 UTF-8 字节，长度按字节算，不是字符数。
- 返回 `(ptr << 32) | len`；返回 `0` 视为失败。
- 传给插件的输入由服务端通过你的 `alloc` 写入内存；你返回的结果也必须是自己 `alloc` 出来的内存。

### 请求与响应

`scrape` 收到的是 UTF-8 JSON：

```json
{
  "title": "潮汐之间",
  "author": "林屿",
  "album": "潮汐之间",
  "duration_ms": 208000,
  "content_type": "music"
}
```

- `title` 是书名或歌名，正常情况非空。
- `author` 可能是空串，表示本地文件里没有作者/歌手线索。
- `album`、`duration_ms`、`content_type` 只在音乐查询里出现；值为 0 的 `duration_ms` 会被省略，`content_type` 固定为 `music`。
- 有声书查询只带 `title` 和 `author`，服务端会用原书名、去噪后的书名和系列名分别查一次，插件每次只处理收到的那一个。

返回：

```json
{
  "candidates": [
    {
      "title": "潮汐之间",
      "author": "林屿",
      "narrator": "",
      "summary": "专辑简介……",
      "cover_url": "https://example.com/cover.jpg",
      "album": "潮汐之间",
      "album_artist": "林屿",
      "album_id": "source:123456",
      "lyrics": "[00:12.00]第一句歌词",
      "duration_ms": 208000
    }
  ]
}
```

字段按媒体类型取用：

- 有声书：`title`、`author`、`narrator`、`summary`、`cover_url`。
- 音乐：`title`（歌曲名）、`author`（艺人）、`album`、`album_artist`、`album_id`、`cover_url`、`lyrics`（纯文本或 LRC）、`duration_ms`。
- `album_id` 用来把同一专辑的歌归到一组，同一来源的同一专辑必须给相同的值，建议写成 `来源:ID`。
- 不需要的字段可以省略或给空串；`plugin` 字段由服务端填，插件不用管。

**返回值语义很重要**：

- 查到了但都不匹配 → 返回 `{"candidates":[]}`，用户看到的是「没有结果」。
- 上游请求失败、页面结构变了、JSON 解析不了 → 返回 `0`，并在 `croon.log` 写清原因，用户看到的是插件报错，知道该重试或换插件。

不要把「上游挂了」当成「没搜到」，否则用户永远不知道资料为什么补不上。

### 最小可运行插件

不访问网络、固定返回一个候选，用来先跑通 ABI。

`Cargo.toml`：

```toml
[package]
name = "croon-example-scraper"
version = "0.1.0"
edition = "2021"
publish = false

[lib]
crate-type = ["cdylib"]

[dependencies]
serde_json = "1"

[profile.release]
opt-level = "s"
lto = true
strip = true
```

`src/lib.rs`：

```rust
use serde_json::{json, Value};

#[no_mangle]
pub extern "C" fn alloc(size: u32) -> u32 {
    Box::into_raw(vec![0u8; size as usize].into_boxed_slice()) as *mut u8 as u32
}

#[export_name = "scrape"]
pub extern "C" fn scrape_wasm(ptr: u32, len: u32) -> u64 {
    let input = unsafe { std::slice::from_raw_parts(ptr as *const u8, len as usize) };
    let query: Value = match serde_json::from_slice(input) {
        Ok(query) => query,
        Err(_) => return 0,
    };
    let title = query["title"].as_str().unwrap_or("").trim();
    let reply = if title == "示例" {
        json!({"candidates": [{
            "title": "示例",
            "author": "示例作者",
            "narrator": "",
            "summary": "这里填从来源拿到的简介",
            "cover_url": "https://example.com/cover.jpg"
        }]})
    } else {
        json!({"candidates": []})
    };
    let bytes = match serde_json::to_vec(&reply) {
        Ok(bytes) => bytes,
        Err(_) => return 0,
    };
    let len = bytes.len() as u32;
    let ptr = Box::into_raw(bytes.into_boxed_slice()) as *mut u8 as u32;
    (u64::from(ptr) << 32) | u64::from(len)
}
```

构建后上传，在后台把适用类型选成「有声书」，刮一本叫「示例」的书就能看到候选。

### 发网络请求

插件本身没有网络能力，所有请求都走 `http_request`。请求体是一个 JSON 字符串：

```json
{
  "url": "https://example.com/api/search?q=...",
  "method": "GET",
  "headers": {"Accept": "application/json"},
  "timeout_ms": 5000
}
```

`method` 可省略（默认 GET），支持 GET/HEAD/POST/PUT/PATCH/DELETE/OPTIONS。`body` 是字符串，二进制用 `body_base64`。`timeout_ms` 默认 15000，上限也是 15000。

返回值同样是 JSON 字符串，包含 `status`、`headers` 和 `body`（或 `body_base64`）：

```json
{"status": 200, "headers": {"content-type": ["application/json"]}, "body": "{\"data\":...}"}
```

Rust 里封装一层：

```rust
use serde_json::{json, Value};

#[link(wasm_import_module = "croon")]
extern "C" {
    fn http_request(ptr: u32, len: u32) -> u64;
    fn log(level: u32, ptr: u32, len: u32);
}

fn get_json(url: &str, timeout_ms: u32) -> Result<Value, &'static str> {
    let request = json!({
        "url": url,
        "timeout_ms": timeout_ms,
        "headers": {"Accept": "application/json"}
    })
    .to_string();
    let packed = unsafe { http_request(request.as_ptr() as u32, request.len() as u32) };
    if packed == 0 {
        return Err("上游请求失败或超时");
    }
    let bytes = unsafe {
        std::slice::from_raw_parts((packed >> 32) as *const u8, packed as u32 as usize)
    };
    let response: Value = serde_json::from_slice(bytes).map_err(|_| "HTTP 响应格式异常")?;
    if response["status"].as_u64() != Some(200) {
        return Err("上游返回非 200");
    }
    serde_json::from_str(response["body"].as_str().unwrap_or(""))
        .map_err(|_| "上游返回的 JSON 格式异常")
}
```

注意几个容易踩的点：

- 请求失败（DNS、超时、连接被拒）返回 `0`，错误文本用 `croon.last_error()` 取；非 2xx 状态会作为正常响应返回，由插件自己判断。
- **不会自动跟随重定向**，需要看 `status` 和 `Location` 自己决定。
- 请求体上限 1 MiB，响应体上限 4 MiB，请求头最多 32 个、合计 16 KiB。
- 只能访问 `http`/`https`，URL 里不能带用户名密码。
- 保留的连接控制请求头（如 `Host`、`Connection`）不能由插件设置。
- 一次刮削总共只有 30 秒，多步抓取要给每一步单独设 `timeout_ms`，并给剩余时间留余量（官方有声书插件的做法是记录开始时间，动态缩小后续请求的超时）。

### 匹配和返回值的写法

服务端会并发调用所有启用的插件，把候选合并后交给用户挑选，所以插件的工作是「尽量准确地找到这条记录」，不是「猜一个最像的」。

官方插件里验证过的做法：

1. **归一化再比较**：NFC、全半角、大小写、繁简（Rust 可用 `ferrous-opencc` 做 T2S）、空白和标点。艺人名去掉空格和标点再比，`G.E.M. 邓紫棋` 和 `G.E.M.邓紫棋` 要算同一个人。
2. **剥掉标题噪音**：`_HQ`、`_SQ` 之类的后缀，`(Live)`、`(Remix)`、`(feat. ...)` 之类的版本标记，`书名001`、`书名 - 演播` 之类的文件名残留。先按完整标题匹配，匹配不到再放宽一轮。
3. **用时长和作者交叉验证**：音乐查询如果有本地时长，候选时长差超过 5 秒就不算同一条；本地时长未知时，一分钟以内的多半是试听片段，直接排除。有作者线索时不能接受同名不同歌手的记录。
4. **同分时优先正式版**：Remix、Live、伴奏、翻唱、纯音乐这些标记排后面。
5. **只有确认过的记录才返回**，宁缺毋滥；搜索结果的第一条不一定是你要的。
6. **返回的 `title` 要能被 Croon 认出来**。服务端会按自己的标题规则过滤候选，候选标题要包含书名/歌名本身；有声书可以用 `书名|演播` 这类写法表达版本差异。
7. **同一专辑给相同的 `album_id`**，服务端用它归组；没有 ID 时只能用专辑名和专辑艺人。
8. **按来源的相关性顺序返回多个候选**，不要自己只留一个，用户可能在多个版本里挑演播。

有声书和音乐插件的现成实现可以直接当模板：`audiobook-wasm/src/` 和 `china-music-wasm/src/`，测试里也写了不少匹配用例。

### 构建

需要 Rust 和 `wasm32-wasip1` 目标：

```powershell
rustup target add wasm32-wasip1
cargo build --release --target wasm32-wasip1
```

产物在 `target/wasm32-wasip1/release/<crate名>.wasm`。官方插件的完整构建和测试命令见 「构建与验证」。

其他语言同样可以写：

```sh
# Go 1.24+，必须用 c-shared（reactor 模式）
GOOS=wasip1 GOARCH=wasm go build -buildmode=c-shared -o plugin.wasm .

# TinyGo
tinygo build -target=wasip1 -buildmode=c-shared -o plugin.wasm .
```

### 上传与调试

管理后台的「刮削插件」页可以直接上传 `.wasm`，上传后再选「音乐」或「有声书」。也可以走 API：

```sh
# 注册（服务端会先编译并检查导出和签名，不合格直接 400 invalid_wasm）
curl -X POST http://<host>:4966/plugins/wasm \
  -H "Authorization: Bearer $TOKEN" \
  -F name=my-scraper \
  -F config='{}' \
  -F file=@plugin.wasm

# 设置适用类型
curl -X PATCH http://<host>:4966/plugins/<id> \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"content_type":"music"}'

# 升级二进制，保留原配置
curl -X PUT http://<host>:4966/plugins/<id>/wasm \
  -H "Authorization: Bearer $TOKEN" \
  --data-binary @plugin.wasm
```

调试时：

- 先在本地 `cargo test` 用真实响应的 fixture 测解析和匹配逻辑，不要每次改一行都重新上传。
- 上传后用一本测试书或一首测试歌实际刮一次，核对作者、演播、专辑、封面和歌词。第三方来源的现场可用性取决于 NAS 网络和上游服务，和源码测试是两回事。
- 插件里的 `croon.log` 会写进服务端日志，按插件名过滤即可；返回 `0` 时服务端也会记一条。
- 插件注册时的配置通过 `croon.config()` 读取，可以用来放上游地址或 API Key，改配置不用重新编译。

### 限制与安全

- 单次刮削 30 秒，超时直接终止模块。
- 线性内存上限 256 MiB。
- 单次 HTTP 响应、插件返回值上限各 4 MiB。
- 上传的 wasm 上限 32 MiB。
- 沙箱只给 HTTP(S)，没有文件、环境变量、套接字等 WASI 能力。
- 插件代码的可信度等同于管理员：它能通过 `http_get` 访问内网地址，只应安装自己信任的插件。

### 官方插件与自建插件的区别

自己写的 `.wasm` 直接上传即可，不加密、不签名，功能上和官方包没有差别。官方 `.croonplugin` 只是多了一层加密和签名：后台显示「官方」标记和包内版本，适用类型由包内清单决定，不能修改。加密的作用是区分官方分发和自建插件、防止包被改过，不是保密——解包器跑在用户自己的机器上，运行时仍能取出密钥和解密结果。

加密插件包、解包器的构建和密钥配置见 「官方插件发布」，工具在 `official`。

## 历史归档

已下线的单源和补源插件以及它们的 WASM、源码和旧构建说明保留在归档中，不再维护。
