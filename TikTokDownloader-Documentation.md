# 快速入门

1. 安装不低于 `3.10` 版本的 [Python](https://www.python.org/) 解释器
2. 下载最新源码或 [Releases](https://github.com/JoeanAmier/TikTokDownloader/releases/latest) 发布的源码至本地
3. 安装 requirements.txt 包含的第三方模块
4. 运行 main.py 并选择 `终端命令行模式`，生成默认配置文件
5. 使用浏览器打开抖音网页版，复制全部 [Cookie](https://github.com/JoeanAmier/TikTokDownloader/blob/master/docs/Cookie%E6%95%99%E7%A8%8B.md) 至剪贴板
6. 再次运行 main.py，选择 `写入 Cookie 信息` 模式，按照提示将 Cookie 写入配置文件
7. 返回程序界面，依次选择 `终端命令行模式` -> `单独下载链接作品`
8. 输入抖音或 TikTok 作品链接即可下载作品文件

# 基础说明

## 链接类型

|                       链接格式                       |      链接内容      |  
|:------------------------------------------------:|:--------------:|
|           `https://v.douyin.com/分享码/`            | 账号、视频、图集、直播、合集 |
|           `https://vm.tiktok.com/分享码/`           |     视频、图集      |
|        `https://www.douyin.com/note/作品ID`        |       图集       |
|       `https://www.douyin.com/video/作品ID`        |       视频       |
|     `https://www.douyin.com/collection/合集ID`     |       合集       |
| `https://www.douyin.com/user/账号ID?modal_id=作品ID` |    账号、视频、图集    |
|          `https://live.douyin.com/直播ID`          |       直播       |
|    `https://www.tiktok.com/@账号昵称/video/作品ID`     |    账号、视频、图集    |

* 长链接：使用浏览器打开抖音或 TikTok 链接时，地址栏所显示的 URL 地址。
* 短链接：点击 APP 或网页版的分享按钮得到的 URL 地址，抖音平台以 `https://v.` 开头，掺杂中文和其他字符；TikTok 平台以 `https://vm` 开头，不掺杂其他字符。

## 链接输入

* 输入 `settings.json` 时，需要手动去除中文和其他字符，仅输入 URL 链接。
* 程序运行请求输入时，可直接粘贴全部内容后回车确认，程序会自动提取 URL 链接。

## 数据储存

* `settings.json` 的 `save` 参数可设置数据储存格式类型。
* `采集作品评论数据`、`批量采集账号数据`、`采集搜索结果数据`、`采集抖音热榜数据` 模式必须设置 `save` 参数才能正常使用。
* 程序所有数据均储存至 `root` 参数路径下的 `Data` 文件夹。

## 功能简介

|   程序功能   |    功能类型    |  
|:--------:|:----------:|
| 批量下载账号作品 | 文件下载, 数据采集 |
| 单独下载链接作品 | 文件下载, 数据采集 |
| 获取直播推流地址 |    文件下载    |
| 采集作品评论数据 |    数据采集    |
| 批量下载合集作品 | 文件下载, 数据采集 |
| 批量采集账号数据 |    数据采集    |
| 采集搜索结果数据 |    数据采集    |
| 采集抖音热榜数据 |    数据采集    |

# 配置文件

## 参数含义

|                      参数                       |                   类型                    |                                                                    说明                                                                    |
|:---------------------------------------------:|:---------------------------------------:|:----------------------------------------------------------------------------------------------------------------------------------------:|
|                     mark                      |                   str                   |                                        账号/合集标识, 设置为空字符串代表使用账号昵称/合集标题, **属于 accounts 和 mix 子参数**                                        |
|                      url                      |                   str                   |                                             账号主页链接, 批量下载时使用\(非视频/图集链接\), **属于 accounts 子参数**                                             |
|                     mode                      |                   str                   |                                批量下载类型, `post` 代表发布页, `favorite` 代表喜欢页<br>需要账号喜欢页公开可见, **属于 accounts 子参数**                                |
|                   earliest                    |                   str                   |                                      作品最早发布日期, 格式: `2023/1/1`, 设置为空字符串代表不限制, **属于 accounts 子参数**                                       |
|                    latest                     |                   str                   |                                      作品最晚发布日期, 格式: `2023/1/1`, 设置为空字符串代表不限制, **属于 accounts 子参数**                                       |
| accounts\[mark, url, mode, earliest, latest\] | list\[list\[str, str, str, str, str\]\] |                                  账号标识, 账号链接, 批量下载类型, 最早发布日期, 最晚发布日期; 批量下载账号作品时使用, 支持多账号, 以列表格式包含五个参数                                   |
|               mix\[mark, url\]                |        list\[list\[str, str\]\]         |                                            合集标识, 合集链接或作品链接, 批量下载合集作品时使用<br>支持多合集, 以列表格式包含两个参数                                            |
|                     root                      |                   str                   |                                                      作品文件和数据记录保存路径, 默认值: 当前路径 `./`                                                       |
|                    folder                     |                   str                   |                                                   下载单独链接作品时, 储存文件夹的名称, 默认值: `Download`                                                   |
|                     name                      |                   str                   | 文件保存时的命名规则, 值之间使用空格分隔<br>默认值: 发布时间-账号昵称-描述<br>`id`: 唯一值, `desc`: 描述, `create_time`: 发布时间<br>`nickname`: 账号昵称, `mark`: 账号标识, `uid`: 账号UID |
|                     time                      |                   str                   |                                      发布时间的格式, 默认值: `年-月-日 时.分.秒`<br>注意: Windows 系统的文件名称不能包含英文冒号 `:`                                      |
|                     split                     |                   str                   |                                                            文件命名的分隔符, 默认值: `-`                                                            |
|                     music                     |                  bool                   |                                                          是否下载作品音乐, 默认值: `False`                                                          |
|                     save                      |                   str                   |                                       采集数据持久化储存格式, 设置为空字符串代表不保存<br>支持: `csv`、`xlsx`、`sql`(SQLite)                                        |
|                    cookie                     |                  dict                   |                                                 抖音网页版 Cookie, 必需参数; 使用 `main.py` 写入配置文件                                                  |
|                    dynamic                    |                  bool                   |                                                         是否下载动态封面图, 默认值: `False`                                                          |
|                   original                    |                  bool                   |                                                         是否下载静态封面图, 默认值: `False`                                                          |
|                    proxies                    |                   str                   |                                                           代理地址, 设置为空字符串代表不使用代理                                                           |
|                      log                      |                  bool                   |                                                          是否记录运行日志, 默认值: `False`                                                          |
|                   download                    |                  bool                   |                                                 是否打开下载功能, 如果关闭, 程序将不会下载任何文件; 默认值: `True`                                                 |
|                   max_size                    |                   int                   |                                            作品文件大小限制, 单位字节, 超出大小限制的作品文件将会跳过下载<br>设置为 `0` 代表无限制                                            |
|                     chunk                     |                   int                   |                                                每次从服务器接收的数据块大小, 单位字节; 默认值：`524288`(512 KB)                                                |
|                     retry                     |                   int                   |                                            发送请求获取数据发生异常时重试的最大次数<br>设置为 `0` 代表关闭重试, 默认值: `10`                                             |

## 配置示例

```json
{
  "accounts": [
    [
      "账号标注1",
      "账号主页链接, 支持长链接与短链接",
      "post",
      "2023/7/1",
      ""
    ],
    [
      "账号标注2",
      "账号主页链接, 支持长链接与短链接",
      "favorite",
      "",
      "2023/8/1"
    ]
  ],
  "mix": [
    [
      "合集标识1",
      "https://www.douyin.com/collection/123, 支持合集链接与作品链接"
    ],
    [
      "合集标识2",
      "https://www.douyin.com/video/123, 支持长链接与短链接"
    ]
  ],
  "root": "./",
  "folder": "Download",
  "name": "create_time nickname id desc",
  "time": "%Y-%m-%d %H.%M.%S",
  "split": "-",
  "music": false,
  "save": "sql",
  "cookie": {
    "passport_csrf_token": "222",
    "passport_csrf_token_default": "222",
    "odin_tt": "222"
  },
  "dynamic": false,
  "original": false,
  "proxies": "http://127.0.0.1:9999",
  "log": false,
  "download": true,
  "max_size": 10485760,
  "chunk": 1048576,
  "retry": 20
}
```

**服务器部署模式：** 仅 `cookie`、`proxies`、`retry` 参数生效，其余参数均不生效，但仍需正确编辑配置文件。

## 参数详解

```json
{
  "root": "C:\\TikTokDownloader",
  "folder": "SOLO"
}
```

代表程序会将下载的文件和记录的数据储存至 `C:\TikTokDownloader` 文件夹内，单独下载的作品文件会储存至 `C:\TikTokDownloader\SOLO` 文件夹内。

```json
{
  "name": "create_time uid id",
  "split": " @ "
}
```

代表作品文件名称格式为: `发布时间 @ 作者UID @ 作品ID`

**修改命名格式会导致已下载的文件无法正常识别，建议慎重设置，避免后续修改。**

```json
{
  "time": "%Y-%m-%d"
}
```

代表发布时间格式为：XXXX年-XX月-XX日，详细设置规则可以 [查看文档](https://docs.python.org/zh-cn/3/library/time.html?highlight=strftime#time.strftime)

```json
{
  "save": "xlsx"
}
```

代表使用 `XLSX` 格式储存程序采集数据。

```json
{
  "max_size": 10485760
}
```

代表作品文件大小限制为 10485760 字节(10 MB)，超过该大小的作品文件会自动跳过下载；直播文件不受限制。

```json
{
  "chunk": 1048576
}
```

代表下载文件时每次从服务器接收 1048576 字节 (1 MB)的数据块。

* 影响下载速度：较大的 chunk 会增加每次下载的数据量，从而提高下载速度。相反，较小的 chunk 会降低每次下载的数据量，可能导致下载速度稍慢。
* 影响内存占用：较大的 chunk 会一次性加载更多的数据到内存中，可能导致内存占用增加。相反，较小的 chunk 会减少每次加载的数据量，从而降低内存占用。

# 功能介绍

## 写入 Cookie 信息

从浏览器复制全部 [Cookie](https://github.com/JoeanAmier/TikTokDownloader/blob/master/docs/Cookie%E6%95%99%E7%A8%8B.md) 至剪贴板，按照程序提示输入 Cookie 后回车确认，程序会自动提取并写入配置文件。

## 终端命令行模式

功能最全面的模式，支持全部功能。

### 批量下载账号作品

1. 使用 `settings.json` 的 `accounts` 参数中的账号链接。
2. 手动输入待采集的账号链接；此选项仅支持批量下载账号发布页作品，且不支持参数设置。

支持链接格式：

* `https://v.douyin.com/分享码/`
* `https://www.douyin.com/user/账号ID`
* `https://www.douyin.com/user/账号ID?modal_id=作品ID`

每个账号的作品会下载至 `root` 参数路径下的账号文件夹，账号文件夹格式为 `UID123456789_mark` 或者 `UID123456789_账号昵称`

### 单独下载链接作品

输入作品链接；**目前仅该模式支持 TikTok 平台。**

支持链接格式：

* `https://v.douyin.com/分享码/`
* `https://vm.tiktok.com/分享码/`
* `https://www.douyin.com/note/作品ID`
* `https://www.douyin.com/video/作品ID`
* `https://www.douyin.com/user/账号ID?modal_id=作品ID`
* `https://www.tiktok.com/@账号昵称/video/作品ID`

作品会下载至 `root` 参数和 `folder` 参数拼接成的文件夹。

### 获取直播推流地址

输入直播链接，不支持已结束的直播。

支持链接格式：

* `https://live.douyin.com/直播ID`
* `https://v.douyin.com/分享码/`

下载说明：

* 单次输入一个直播链接时，程序会询问用户是否下载直播视频，如果使用本程序下载，需要保持程序运行直到直播结束。
* 单次输入多个直播链接时，程序不会询问用户是否下载视频。
* 下载的直播视频时长会显示为直播总时长，实际视频内容是从下载时间开始，后面部分的片段无法播放。
* 直播视频会下载至 `root` 参数路径下的 `Live` 文件夹

### 采集作品评论数据

输入作品链接。

支持链接格式：

* `https://v.douyin.com/分享码/`
* `https://www.douyin.com/note/作品ID`
* `https://www.douyin.com/video/作品ID`
* `https://www.douyin.com/user/账号ID?modal_id=作品ID`

支持采集评论回复、评论表情、评论图片；必须设置 `save` 参数才能正常使用。

### 批量下载合集作品

1. 使用 `settings.json` 的 `mix` 参数中的合集链接或作品链接。
2. 输入合集链接，或者属于合集的任意一个作品链接。

支持链接格式：

* `https://v.douyin.com/分享码/`
* `https://www.douyin.com/note/作品ID`
* `https://www.douyin.com/video/作品ID`
* `https://www.douyin.com/user/账号ID?modal_id=作品ID`
* `https://www.douyin.com/collection/合集ID`

每个合集的作品会下载至 `root` 参数路径下的合集文件夹，合集文件夹格式为 `MIX123456789_mark` 或者 `MIX123456789_合集标题`

### 批量采集账号数据

1. 使用 `settings.json` 的 `accounts` 参数中的账号链接。
2. 手动输入待采集的账号链接。

支持链接格式：

* `https://v.douyin.com/分享码/`
* `https://www.douyin.com/user/账号ID`
* `https://www.douyin.com/user/账号ID?modal_id=作品ID`

必须设置 `save` 参数才能正常使用。

### 采集搜索结果数据

#### 输入格式

**格式：**`关键词` `类型` `页数` `排序规则` `时间筛选`

* 类型：`综合搜索` `视频搜索` `用户搜索`
* 排序规则：`综合排序` `最新发布` `最多点赞`
* 时间筛选：`0`：不限；`1`：一天内；`7`：一周内；`182`：半年内

参数之间使用空格分隔，`类型` 和 `排序规则` 支持输入中文或者对应索引，`页数` 和 `时间筛选` 仅支持输入整数。

程序采集的抖音搜索结果会储存至文件，不支持直接下载搜索结果作品；必须设置 `save` 参数才能正常使用。

#### 输入示例

**输入：**`猫咪`

**含义：** 关键词：`猫咪`；类型：`综合搜索`；页数：`1`；排序规则：`综合排序`；时间筛选：`不限`

<hr>

**输入：**`猫咪 1 2 1` 等效于 `猫咪 视频搜索 2 最新发布`

**含义：** 关键词：`猫咪`；类型：`视频搜索`；页数：`2`；排序规则：`最新发布`；时间筛选：`不限`

<hr>

**输入：**`猫咪 0 10 0 7` 等效于 `猫咪 综合搜索 10 综合排序 7`

**含义：** 关键词：`猫咪`；类型：`综合搜索`；页数：`10`；排序规则：`综合排序`；时间筛选：`一周内`

<hr>

**输入：**`猫咪 1 5 2 182` 等效于 `猫咪 视频搜索 5 最多点赞 182`

**含义：** 关键词：`猫咪`；类型：`视频搜索`；页数：`5`；排序规则：`最多点赞`；时间筛选：`半年内`

<hr>

**输入：**`猫咪 2 2` 等效于 `猫咪 用户搜索 2`

**含义：** 关键词：`猫咪`；类型：`用户搜索`；页数：`2`

### 采集抖音热榜数据

采集 `热榜`、`娱乐榜`、`社会榜`、`挑战榜` 数据并储存至文件；必须设置 `save` 参数才能正常使用。

## 来自未来的新模式

**功能待定，欢迎提出需求和建议。**

## Web UI 交互模式

提供浏览器可视化交互界面，支持单独下载链接作品功能和获取直播推流地址功能，支持局域网远程访问，可以部署至私有服务器，不可直接部署至公开服务器。

## 服务器部署模式

提供浏览器可视化交互界面，支持单独下载链接作品功能，用于部署至公开服务器，为网站访客提供作品下载服务。

为保护访客隐私，`服务器部署模式` 禁用了日志记录和数据存储功能，不会记录任何作品提取数据。

## 启用/禁用检查更新功能

启用检查更新功能后，运行程序时会向 `https://github.com/JoeanAmier/TikTokDownloader/releases/latest` 发送请求获取最新 `Releases` 版本号，并提示是否存在新版本。

如果存在新版本会提示新版本的 `URL` 地址，不会自动下载更新。

## 启用/禁用彩色交互提示

程序支持终端彩色交互提示；如果终端不支持控制符，程序会直接输出代码，此时建议禁用彩色交互提示。

## 启用/禁用作品下载记录

用于解决下载作品文件后移动作品文件导致重复下载的问题！

* 禁用该功能时，下载作品会检测作品文件是否存在，如果文件已存在将会跳过下载。
* 启用该功能时，下载作品会检测记录文件是否存在作品 ID，如果存在 ID 记录将会跳过下载(即使文件不存在)，如果删除作品文件后想要重新下载，需要删除记录文件中的作品 ID 后重新运行。

记录文件路径: `./cache/IDRecorder.txt`

**不建议在程序运行过程中访问记录文件！**

# 其他功能说明

## 单次输入多个链接

`单独下载链接作品`、`获取直播推流地址`、`采集作品评论数据`、`批量下载合集作品`、`批量采集账号数据` 支持单次输入多个链接，实现批量下载 / 提取功能；单次输入多个链接时，链接类型需要保持一致，不支持短链接与长链接混合输入。

### 输入示例

`提取账号数据模式` 输入多个长链接时，需要使用空格分隔，其余模式不需要分隔字符，此处示例使用空格分隔仅仅便于观察区分链接。

无需对复制的链接进行处理，程序会自动提取输入文本中的有效链接。

* 支持：`https://v.douyin.com/abc/` `https://v.douyin.com/abc/`
* 支持：`https://www.douyin.com/video/123456789` `https://www.douyin.com/note/123456789`
* 支持：`https://www.douyin.com/collection/123456789` `https://www.douyin.com/collection/123456789`
* 支持：`https://www.douyin.com/user/ABC?modal_id=123456789` `https://www.douyin.com/note/123456789`
* 不支持：`https://v.douyin.com/abc/` `https://www.douyin.com/video/123456789`
* 不支持：`https://www.douyin.com/collection/123456789` `https://www.douyin.com/video/123456789`
* 不支持：`https://www.douyin.com/video/123456789` `https://www.tiktok.com/@ABC/video/123456789`

## 账号/合集标识

### 标识设置规则

* `name` 参数中没有使用 `nickname` 时，`mark` 设置没有限制。
* `name` 参数中使用了 `nickname` 时，`mark` 与 `nickname` 不能设置为包含关系的字符串。

**示例：**

* ✔️ `nickname`：ABC，`mark`：DEF
* ✔️ `nickname`：ABC，`mark`：BCD
* ❌ `nickname`：ABC，`mark`：AB
* ❌ `nickname`：BC，`mark`：ABC

### 账号标识说明

* 账号标识 `mark` 参数相当于账号备注，便于用户识别账号作品文件夹，避免账号昵称修改导致无法识别已下载作品问题。
* `批量下载账号作品` 模式下，如果设置了 `mark` 参数，下载的作品将会保存至 `UID123456789_mark参数` 或 `UID123456789_mark参数_喜欢页` 文件夹内。
* `批量下载账号作品` 模式下，如果 `mark` 参数设置为空字符串，程序将会使用账号昵称作为账号标识，下载的作品将会保存至 `UID123456789_账号昵称` 或 `UID123456789_账号昵称_喜欢页` 文件夹内。

### 合集标识说明

与账号标识作用一致。

### 如何修改标识

**修改账号标识:** 修改 `accounts` 的 `mark` 参数，再次运行 `批量下载账号作品` 模式，程序会自动应用新的账号标识。

**修改合集标识:** 修改 `mix` 的 `mark` 参数，再次运行 `批量下载合集作品` 模式，程序会自动应用新的账号标识；或者手动输入合集链接，根据程序提示进行设置。

### 账户昵称修改

在 `批量下载账号作品` 和 `批量下载合集作品` 模式下，程序会判断账号昵称是否有修改，如果有修改，程序会自动识别已下载作品文件名称中的账户昵称，并修改至最新账户昵称。

### FileCache.json

**缓存文件**用于记录账号/合集标识和账号昵称，当账号/合集标识或账号昵称发生变化时，程序会读取文件内容，并对相应的文件夹和文件进行重命名更新处理，如果该文件不存在或者删除该文件，程序首次运行不会判断账号/合集标识和账号昵称是否发生变化，程序运行结束后会生成新的缓存文件，之后程序才能监控账号/合集标识和账号昵称变化。

**缓存文件仅供程序读取和写入，不建议手动编辑文件内容。**

## 服务器部署模式二次开发

### API 文档

请求URL：`/solo/`

请求类型：`POST`

请求格式：`JSON`

请求内容：

```json
{
  "url": "抖音作品链接或 TikTok 作品链接"
}
```

**后端会自动处理 `url` 参数中的作品链接，可以不在前端对 `url` 参数进行额外处理。**

支持链接：

* `https://v.douyin.com/分享码/`
* `https://vm.tiktok.com/分享码/`
* `https://www.douyin.com/note/作品ID`
* `https://www.douyin.com/video/作品ID`
* `https://www.douyin.com/user/账号ID?modal_id=作品ID`
* `https://www.tiktok.com/@账号昵称/video/作品ID`

响应格式：`JSON`

响应内容：

```json
{
  "text": "解析结果提示, 字符串",
  "author": "作者昵称, 字符串; 失败时返回 null",
  "describe": "作品描述, 字符串; 失败时返回 null",
  "download": "作品下载地址, 视频返回字符串, 图集返回由下载地址成的数组; 失败时返回 false",
  "music": "原声下载地址, 字符串, 失败时返回 false",
  "origin": "静态封面图地址, 字符串; 失败时返回 false",
  "dynamic": "动态封面图地址, 字符串; 失败时返回 false",
  "preview": "作品预览图地址, 字符串, 视频返回静态封面图, 图集返回首张图片; 失败时返回空白预览图地址"
}
```