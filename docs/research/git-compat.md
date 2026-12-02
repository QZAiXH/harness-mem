# Git 2.25+ 历史查询、对象隔离与离线兼容事实

研究日期为 2026-12-02，对应 [核实 Git 2.25+ 的历史查询、对象隔离与离线兼容事实](https://github.com/QZAiXH/harness-mem/issues/2)。依据《下一代Agent记忆与自进化开发计划》§二.3、§二.4、T1/T3/T8，以及《蓝图》§三、§四。产品取舍交由后续工单确认。

主要修订点有三项。上游 2.25.0 已支持 `--show-object-format`。仅以 `>=2.45` 判断全面禁懒拉取能力存在漏洞。旧版 promisor 检测遗漏了 `remote.*.partialclonefilter`。下面将固定版本文献、本机实测与未来验收分别标明。

| 主题 | 官方文档或固定版本源码事实 | 对规格的影响 |
| --- | --- | --- |
| 对象格式 | **v2.25.0 已实现并记载** `--show-object-format`。其未知选项处理仍可能成功回显字面量。[^format] | 删除“2.25–2.28 不支持”的版本断言。可保留能力探测降级，但须先确认有效仓库、检查退出码，空 stdin 的 `hash-object --stdin` 必须精确匹配 SHA-1 空 blob `e69de29bb2d1d6434b8b29ae775ad8c2e48c5391`。 |
| worktree 身份 | v2.25.0 的 `--absolute-git-dir` 返回规范绝对路径。`--git-common-dir` 可能返回相对路径，linked worktree 共用 common dir，各自拥有 git dir。[^identity] | 身份继续使用各 worktree 的 git dir。common dir 按查询进程工作目录解析后规范化。路径迁移后的恢复策略另行确认。 |
| 配置隔离 | v2.25.0 支持 `GIT_CONFIG_NOSYSTEM`，仍从 HOME/XDG 读取用户配置。`GIT_CONFIG_GLOBAL` 在 v2.32.0 支持，v2.31.0 无该入口。仓级配置、`config.worktree` 及其 include 仍可生效。v2.25.0 明确把空 `core.fsmonitor` 转为禁用。[^config] | 保留旧版空 HOME/XDG 方案及配置注入变量清理。把“清外部配置”写成具体范围，并明确仓级 include 的处理规则。 |
| replace、graft 与对象路径 | 禁 replace refs 和读取 graft 文件是独立路径，须另设空 `GIT_GRAFT_FILE`。清除 `GIT_ALTERNATE_OBJECT_DIRECTORIES` 后，磁盘 `objects/info/alternates` 仍会加载。`GIT_DIR`、`GIT_WORK_TREE`、`GIT_COMMON_DIR` 等也能改变仓库定位。[^isolation] | 补全定位变量边界。对磁盘 alternates 明确支持或拒绝条件，避免将环境清理等同于对象来源封闭。 |
| 禁懒拉取版本 | 主线 **v2.45.0** 在环境初始化中读取 `GIT_NO_LAZY_FETCH`，v2.44.0 无此处理。但 v2.45.0 的 diff/改名预取可直接调用 `promisor_remote_get_direct`，其 fetch 入口尚未检查该变量。**v2.45.1** 补上入口检查，已核对的维护回补低至 **v2.39.4**。[^lazy] | `>=2.45` 无法单独支撑所有查询零外联，尤其原文使用 `-M`。此漏洞路径属于源码结论，未运行 2.45.0 二进制。 |
| 旧版 partial clone | v2.25.0 的 promisor 初始化同时读取 `extensions.partialclone`、值为真的 `remote.*.promisor`、**`remote.*.partialclonefilter`**。最后一项单独存在也会创建 promisor remote。`rev-list --objects --missing=print` 在解析修订参数前关闭自身 `fetch_if_missing`，输出 `?<oid>` 表示缺对象。[^partial] | 旧版预检必须覆盖三种入口及有效 include/worktree 配置。该命令只约束本次遍历，不能保证后续 diff/cat-file 的行为。 |
| 完整区间与主线 | `BASE..HEAD` 是 HEAD 可达且 BASE 不可达的提交集合。`--first-parent` 只沿第一父提交继续。`diff-tree -m` 分别比较各父，`--root` 使根提交相对空树产生差异。[^history] | 脱敏先枚举完整区间，再逐提交扫描。主线证据先检查提交属于 `BASE` 的第一父链，再比较它与第一父的树。Git 父序本身不证明团队审批或目标分支选择正确。 |
| blob、改名与模式 | raw diff 同时给出旧新 mode、OID 和状态。`-M` 进行改名检测，纯改名可以保持 OID 不变，执行位变化也可产生 `M` 而 blob 不变。[^diff] | “内容改变”须比较 OID。纯改名是否满足“新路径新增”，交由[明确目标分支解析与主线历史证据的使用规则](https://github.com/QZAiXH/harness-mem/issues/8)决定。扫描保留路径与 blob 的组合。 |
| Hook 路径与 index | 相对 `core.hooksPath` 以 Hook 执行目录为基准，非裸仓 pre-commit 的执行目录为工作树根。v2.25.0 的部分提交生成临时 index，并将其路径通过 `GIT_INDEX_FILE` 传给 Hook。`--show-origin` 在 2.25 可用，`--show-scope` 在 2.26 才加入。[^hook] | 安装器读取真实有效配置并追溯来源，2.25 需要来源/作用域查询降级。包装器及其后置扫描必须继承真实 index。配置作用域与路径是否跨仓共享需分别判断。 |

当前环境为 macOS 27.2.1（26B131）、arm64、`git version 2.54.0 (Apple Git-157)`。实验均在独立临时仓执行。以下是实际结果，历史版本仅做源码核对。

| 本机实验 | 观测结果 |
| --- | --- |
| SHA-1、SHA-256 与未知选项 | 格式分别返回 `sha1`、`sha256`，空 blob 分别为 40、64 位。未知选项成功回显，说明仅检查退出码不足。 |
| linked worktree | linked worktree 根目录和子目录的 absolute git dir 完全一致，与主工作树不同，common dir 相同。 |
| replace/graft | 禁 replace 后读取恢复原 blob。仅禁 replace 时 graft 仍把历史裁成 1 个提交，另设空 graft 文件后恢复为 6 个。 |
| 仓级 include/alternates | 空 HOME/XDG 后仓级 include 仍可读。没有 alternates 环境变量时，磁盘 alternates 仍可提供对象，移除该文件后读取失败。 |
| 历史、改名、执行位 | 包含被合并时丢弃的侧支及独立根的区间得到 4 个提交，first-parent 得到 2 个。`--root` 显示新增，`-m` 显示侧父差异。纯改名为 `R100`，仅执行位为 `M`，两者旧新 OID 均相同。 |
| 部分提交与相对 Hook | 从子目录执行 `git commit -- a` 的等价相对路径调用，Hook 在仓根运行。临时 index 为 `next-index-*.lock`，保留变量读到 `working-a`，清除后错读 `staged-a`。Hook 返回 1，提交中止。 |
| 非浅 partial clone 缺 blob | 通过本地裸仓 `file://` 及 `--filter=blob:none --no-checkout` 构造。随后把远端换成本地计数 helper。禁懒拉取的 cat-file 失败且 helper 调用 **0 次**，对照组 **1 次**。`--missing=print` 输出缺失 OID 且调用 **0 次**。仅保留 `partialclonefilter` 时仍调用 **1 次**。 |

上述远端探针在传输入口计数并立即退出。它验证这些调用路径有无尝试获取对象。Git 的失败退出码实测为 128，未来 `hm` 应按规格转换为 2。

原文建议按以下位置修改。

- **开发计划 §二.3 与 T8**修正格式探测版本描述，将回显测试标为能力降级路径。**§二.3 与 T3**补充 lazy-fetch 引入、维护回补和 2.45.0 直接预取缺口，补齐 promisor 检测及 include/alternates 边界。《蓝图》§四的离线承诺随已确认支持范围同步。
- **旧版零外联的必要条件**应写明预检发生在可能读对象的 `merge-base`、diff 和 cat-file 之前。若沿用“拒绝旧版 promisor 仓”的方案，检测须完整且失败即停止。对象完整性检查覆盖后续实际使用的端点、父树和历史对象，不能仅凭区间检查成功放行全部后续查询。具体兼容策略交给**[确认 v2.0 首发支持承诺与十日验收边界](https://github.com/QZAiXH/harness-mem/issues/4)**。
- **开发计划 §二.4、§二.5、§二.6 与《蓝图》§三**的第一父证据规则交给**[明确目标分支解析与主线历史证据的使用规则](https://github.com/QZAiXH/harness-mem/issues/8)**，确认目标 ref、快进/foxtrot 及纯改名的产品含义。
- **开发计划 §二.4 与 T1**补充 hooksPath 相对基准、2.25 的配置来源查询方式，以及包装器全链路保留临时 index 的要求，交给**[确认 v2.0 首发支持承诺与十日验收边界](https://github.com/QZAiXH/harness-mem/issues/4)**。

尚待未来实测的内容包括 Git 2.25 二进制与 2.45.0/2.45.1 预取差异、发行版回补、Windows 路径和空文件处理、includeIf/worktree 配置组合、缺 tree/commit、检查后对象变化，以及 linked worktree 中完整 Hook 包装器的 formatter/原钩子否决场景。本次已覆盖事实工单，无全版本矩阵或产品实现。

一手资料由 Git 官方仓库固定版本获取。已调用 web.run 与 Context7，web.run 本次未返回可用内容，固定版本文件通过 GitHub API 读取。

[^format]: [v2.25.0 rev-parse 实现](https://github.com/git/git/blob/v2.25.0/builtin/rev-parse.c#L924-L937) 与 [同版官方说明](https://github.com/git/git/blob/v2.25.0/Documentation/git-rev-parse.txt#L278-L283)。
[^identity]: [v2.25.0 路径实现](https://github.com/git/git/blob/v2.25.0/builtin/rev-parse.c#L842-L874) 与 [仓库布局](https://github.com/git/git/blob/v2.25.0/Documentation/gitrepository-layout.txt)。
[^config]: [v2.25.0 配置加载顺序](https://github.com/git/git/blob/v2.25.0/config.c#L1693-L1745)、[v2.31.0 配置实现](https://github.com/git/git/blob/v2.31.0/config.c)、[v2.32.0 GLOBAL 入口](https://github.com/git/git/blob/v2.32.0/config.c#L1841)、[v2.25.0 include 语义](https://github.com/git/git/blob/v2.25.0/Documentation/config.txt#L84-L105)、[空 fsmonitor 处理](https://github.com/git/git/blob/v2.25.0/config.c#L2318-L2327)。
[^isolation]: [v2.25.0 graft 读取](https://github.com/git/git/blob/v2.25.0/commit.c#L214-L227)、[环境路径入口](https://github.com/git/git/blob/v2.25.0/environment.c#L166-L191)、[磁盘 alternates 加载](https://github.com/git/git/blob/v2.25.0/sha1-file.c#L853-L865)、[replace 控制](https://github.com/git/git/blob/v2.25.0/replace-object.h)。
[^lazy]: [v2.44.0 environment.c](https://github.com/git/git/blob/v2.44.0/environment.c)、[v2.45.0 环境变量生效](https://github.com/git/git/blob/v2.45.0/environment.c#L211-L212)、[同版直接预取](https://github.com/git/git/blob/v2.45.0/diffcore-rename.c#L101-L126)、[同版 fetch 入口](https://github.com/git/git/blob/v2.45.0/promisor-remote.c#L17-L50)、[v2.45.1 入口检查](https://github.com/git/git/blob/v2.45.1/promisor-remote.c#L18-L34)、[v2.39.4 回补](https://github.com/git/git/blob/v2.39.4/promisor-remote.c#L23-L31)。
[^partial]: [v2.25.0 promisor 初始化](https://github.com/git/git/blob/v2.25.0/promisor-remote.c#L101-L166)、[rev-list 先禁 fetch 再解析修订](https://github.com/git/git/blob/v2.25.0/builtin/rev-list.c#L339-L418)、[missing 官方说明](https://github.com/git/git/blob/v2.25.0/Documentation/rev-list-options.txt#L789-L806)。
[^history]: [v2.25.0 rev-list 区间说明](https://github.com/git/git/blob/v2.25.0/Documentation/git-rev-list.txt)、[first-parent](https://github.com/git/git/blob/v2.25.0/Documentation/rev-list-options.txt#L124-L134)、[diff-tree 的 root 与 merge 比较](https://github.com/git/git/blob/v2.25.0/Documentation/git-diff-tree.txt#L42-L72)。
[^diff]: [v2.25.0 raw diff 字段](https://github.com/git/git/blob/v2.25.0/Documentation/diff-format.txt#L24-L67)、[改名检测](https://github.com/git/git/blob/v2.25.0/Documentation/diff-options.txt#L472-L499)。
[^hook]: [v2.25.0 hooksPath](https://github.com/git/git/blob/v2.25.0/Documentation/config/core.txt#L441-L457)、[Hook 执行目录](https://github.com/git/git/blob/v2.25.0/Documentation/githooks.txt#L18-L29)、[部分提交 index](https://github.com/git/git/blob/v2.25.0/builtin/commit.c#L447-L507)、[传递 index](https://github.com/git/git/blob/v2.25.0/commit.c#L1609-L1625)、[2.25 配置选项](https://github.com/git/git/blob/v2.25.0/builtin/config.c#L148-L162)、[2.26 新增 show-scope](https://github.com/git/git/blob/v2.26.0/builtin/config.c#L154-L160)。
