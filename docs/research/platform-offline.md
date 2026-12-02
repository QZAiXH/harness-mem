# Python、Windows 与离线依赖研究事实

2026-12-02，研究工单 [核实 Python、Windows 文件操作与离线依赖的可交付边界](https://github.com/QZAiXH/harness-mem/issues/3)。依据《下一代Agent记忆与自进化开发计划》§一.1、§二.1–5、T1/T3/T8，以及蓝图的跨平台离线承诺。下表为官方文档或固定源码事实，推论、实测与待验事项另行标明。候选版本供决策使用。

| 能力 | 已核实的保证与边界 |
|---|---|
| 私有临时目录 | `mkdtemp` 使用 `mkdir(..., 0o700)`。POSIX 按权限位与 umask 创建。Windows 从 **3.11.10、3.12.4、3.13 起**特殊处理 `0o700`，更早补丁版本忽略该 mode。固定 CPython 源码的受保护 DACL 授权 **owner、Administrators、SYSTEM**，因此规格中的“仅当前用户”需确认是否允许系统管理主体。旧版采用已验证私有父目录或显式 ACL 的方案仍需实现与验收。[P1] [P2] [P3] [P9] |
| junction、reparse point、硬链接 | `os.path.isjunction` 从 3.12 提供。3.11 已有 Windows `lstat` 属性、重解析标记与硬链接数。打开目录句柄需要 `FILE_FLAG_BACKUP_SEMANTICS`，`FILE_FLAG_OPEN_REPARSE_POINT` 用于取得重解析点本身，句柄信息提供属性和 `nNumberOfLinks`。对全部重解析点的拒绝范围包含 junction 以外的类型。`O_NOFOLLOW` 仅保护末级路径，祖先目录需逐级处理。对普通文件检查链接数应针对实际打开的对象，路径预检与打开之间的竞争仍须覆盖。[P1] [P4] [W1] [W2] [F1] |
| 替换与落盘 | `os.replace` 文档保证成功时单次重命名原子，跨文件系统可失败。CPython Windows 实现调用 `MoveFileExW(MOVEFILE_REPLACE_EXISTING)`，未传 `MOVEFILE_WRITE_THROUGH`。其他程序未授予 `FILE_SHARE_DELETE` 的打开句柄可阻止替换。同目录临时文件解决该次替换的跨卷问题。[P1] [P2] [W1] [W3] |
| 持久化与锁 | Python 缓冲文件需先 `flush` 再 `fsync`。Linux 文件 `fsync` 后仍需同步相关目录项；Windows `fsync` 对应 CRT `_commit`。这些原语不能直接推出多文件断电一致性。`msvcrt.locking` 从当前文件偏移锁指定字节，`LK_NBLCK` 冲突立即失败，统一偏移、50ms 重试及5秒截止由调用方实现。锁文件只协调遵守该协议的参与者。[P1] [P5] [F2] |
| 独立 venv 与 `-I` | `-I` 排除当前目录、用户 site-packages，忽略 `PYTHON*` 环境变量，同时保留标准库和 venv 已安装包。`site` 初始化及 venv 的 `.pth` 仍生效。发行 wheel 安装后可用该 venv 的 `sys.executable -I -m ...`；注入检查包目录后，可导入该目录模块及 venv 依赖。文件、网络权限仍由运行账户决定，仓内其他代码是否可被主动加载需由协议说明。[P6] [P7] [P8] |

候选包的维护、许可及发布条件如下。日期来自版本发布元数据，运行依赖与构建依赖分别检查。[D1] [D2] [D3]

| 候选 | 维护与 Python 门槛 | 许可 | 依赖和发行形态 |
|---|---|---|---|
| PyYAML 6.0.4 | 2026-11-20 发布，Python ≥3.10；6.0.3 为 2025-09-25、≥3.8，可作旧版比较 | MIT | 无运行依赖；平台 wheel 或 sdist。sdist 的构建依赖含 setuptools、Cython，Python ≥3.13 要求 Cython ≥3.0。C 扩展还涉及编译器与 LibYAML；源码支持纯 Python 构建路径。[D1] [D4] [D7] |
| pathspec 1.1.1 | 2026-04-27 发布，Python ≥3.9 | MPL-2.0 | 基础安装无强制运行依赖，`py3-none-any` wheel；extras 可引入 hyperscan/google-re2 等。sdist 使用 `flit_core >=3.2,<5`。[D2] [D5] |
| pathspec 0.12.1 | 2023-12-10 发布，Python ≥3.8 | MPL-2.0 | 无运行依赖，`py3-none-any` wheel，保留规格所写 `gitwildmatch` 接口。是否沿用须与匹配语义一起确认。[D3] [D6] |

本次核对 PyYAML 6.0.4 的 CPython 3.11–3.14 **常规 ABI** 发布文件。文件存在仅证明可供下载，平台运行结果仍需验证。[D1] [D2] [D3] [D7]

| 目标 | 已发布 wheel 的覆盖 |
|---|---|
| macOS | x86_64 标签最低 10.15，arm64 最低 11.0；6.0.3 的 x86_64 标签最低 10.13 |
| Linux | glibc ≥2.17 的 x86_64、aarch64、s390x；musl ≥1.2 的 x86_64、aarch64 |
| Windows | amd64 覆盖 3.11–3.14；win32 覆盖 3.11–3.13；arm64 覆盖 3.12–3.14 |
| pathspec 两候选 | 通用纯 Python wheel，仍受各自 Python 门槛约束 |

离线方案可选择按上述矩阵汇集官方 wheel，或在发布端构建并验证纯 Python wheel。前者需锁定每个归档哈希，后者增加构建产物验证责任。`pip --no-index --find-links ... --require-hashes --only-binary=:all:` 可使缺失 wheel 明确失败。直接交付 sdist 则还需带齐并锁定构建依赖，隔离构建会解析这些依赖。顶层 `hm` wheel 及其依赖也需列入完整锁定集合。[D4] [D5] [I1] [I2]

`RestrictedSafeLoader` 可继承纯 Python `yaml.SafeLoader`。在 `compose_node` 读取事件的 anchor、AliasEvent、显式 tag，并在递归组合时计算容器深度；在 mapping 构造阶段检查重复键，并在 `flatten_mapping` 前拒绝 `<<`；复制本子类 resolver 表后移除 YAML 1.1 bool/timestamp 隐式规则，按规格补回允许的布尔规则。单文档入口可拒绝第二文档。64 KiB、字段类型及真实日期仍需应用校验。默认 SafeLoader 接受重复键、锚点、合并键和日期，限制需要逐项实现。[Y1] [Y2] [Y3]

pathspec 1.x 将接口迁至 `gitignore`，`GitWildMatchPattern` 已弃用。升级文档明确区分 `PathSpec` 与 `GitIgnoreSpec` 的目录语义，例如 `foo/*` 对 `foo/bar/a.sql`，1.1.1 前者不匹配、后者匹配。旧版 `gitwildmatch` 的目录匹配行为应作为候选基线；`!`、注释、目录规则、`**` 和规则顺序均应纳入已选接口的验收样例。[D6]

已知安全事实为 PyYAML 5.4 修复 CVE-2020-14343，将相关 Python 对象标签移至 UnsafeLoader；6.0.4 更新还包含合并键性能修复。查询当日，表内候选的 PyPI `vulnerabilities` 均为空，GitHub `ecosystem=pip&affects=pathspec` 公告查询返回空列表。该结果只记录这些来源的公告状态。[Y4] [D1] [D2] [D3] [S1]

| 原生入口 | 团队外部前提 |
|---|---|
| pre-commit | `.pre-commit-config.yaml` 可用 `repo: local`、`entry: hm lint --staged`、`pass_filenames: false`、`always_run: true`。当前文档的 `language: unsupported` 复用已安装工具，旧名为 `system`；团队应按其 pre-commit 版本选名，并运行 `pre-commit install`。需要预装 pre-commit 及 PATH 可见的 hm。[H1] |
| Husky v9.1.7 | 用户命令写入 `.husky/pre-commit`；安装器设置 `core.hooksPath=.husky/_`，生成入口经 `sh -e` 调用用户脚本。安装阶段依赖 Node ≥18、包管理器及 Git，运行入口需要 POSIX sh 和 PATH 可见的 hm。Windows 通常由 Git for Windows 提供 sh，GUI 环境的 PATH 需另验。[H2] [H3] [H4] |

本机实测仅使用 macOS 27.2.1 arm64、CPython 3.14.4，全部文件位于独立临时目录。先下载两个 wheel 并逐个核对 PyPI SHA256，再在新 venv 使用 `--no-index --no-cache-dir --only-binary=:all: --require-hashes` 安装 PyYAML 6.0.4、pathspec 1.1.1，结果通过。安装阶段未禁用操作系统网络，故尚未完成 T8 的物理断网验收。

| 本机探针 | 观察结果 |
|---|---|
| `-I -m` 启动 venv 内测试模块 | 两依赖可导入，当前目录和 PYTHONPATH 测试模块均不可见；额外测试 `.pth` 执行成功 |
| SafeLoader 与匹配语义 | 重复键后值覆盖前值，`on` 键转 bool，裸日期转 date；`foo/*` 的两种接口结果分别 false/true |
| 文件原语 | 临时目录权限 `0700`，硬链接数为2；同目录文件 flush/fsync/replace 成功，另一硬链接仍保留旧内容 |

待验范围包括 Windows 真机 ACL/NTFS、junction 与其他重解析点、共享删除占用、字节锁竞争、目录替换竞争、跨卷工作树、崩溃/断电恢复、Linux 安装、全部 wheel 矩阵及真实 Git Hook 入口。未编写产品实现。

应交回已有决策工单的精确问题如下。

- 首发列明哪些 Python 补丁版本、ABI、CPU 架构和文件系统？Windows 旧补丁采用 ACL 适配还是提高门槛？允许 owner/Administrators/SYSTEM 的权限定义是否满足需求？Windows 真机验证是发布门槛还是后续接入条件？选择官方 wheel 集合还是发布端纯 Python wheel，并锁定哪组候选？Hook 外部工具由谁预装？[确认 v2.0 首发支持承诺与十日验收边界](https://github.com/QZAiXH/harness-mem/issues/4)
- 承诺覆盖进程崩溃还是断电，哪些目录项需要同步？Git common dir 与工作树异卷时，日志内容如何复制到目标同目录临时文件再替换？哪些命令启动恢复，读者是否获取同一锁，何时允许观察中间态？Windows 目标被占用时采用何种截止和保留日志策略？异卷问题由计划的 staged_content_path 位置与 `os.replace` 跨文件系统限制推导。[P1] [明确多文件事务的写入边界、恢复时机与读取一致性](https://github.com/QZAiXH/harness-mem/issues/9)
- 检查器可依赖哪些 venv 包？明确显式基础 YAML 标签白名单及布尔规则，并选定 `PathSpec`/`GitIgnoreSpec` 与 `foo/*` 目录语义，固化跨版本样例。[明确检查器协议与五模式回放的判定顺序](https://github.com/QZAiXH/harness-mem/issues/7) [确认规格交接与 T1–T8 的完整验收对应关系](https://github.com/QZAiXH/harness-mem/issues/12)

[P1]: https://docs.python.org/3.11/library/os.html
[P2]: https://github.com/python/cpython/blob/0c47759eee3e170e04a5dae82f12f6b375ae78f7/Modules/posixmodule.c
[P3]: https://docs.python.org/3.12/library/os.html#os.mkdir
[P4]: https://docs.python.org/3.12/library/os.path.html#os.path.isjunction
[P5]: https://docs.python.org/3.11/library/msvcrt.html#msvcrt.locking
[P6]: https://docs.python.org/3.11/using/cmdline.html#cmdoption-I
[P7]: https://docs.python.org/3.11/library/site.html
[P8]: https://docs.python.org/3.11/library/venv.html
[P9]: https://github.com/python/cpython/blob/0c47759eee3e170e04a5dae82f12f6b375ae78f7/Lib/tempfile.py
[W1]: https://learn.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-createfilew
[W2]: https://learn.microsoft.com/en-us/windows/win32/api/fileapi/ns-fileapi-by_handle_file_information
[W3]: https://learn.microsoft.com/en-us/windows/win32/api/winbase/nf-winbase-movefileexw
[F1]: https://man7.org/linux/man-pages/man2/open.2.html
[F2]: https://man7.org/linux/man-pages/man2/fsync.2.html
[D1]: https://pypi.org/pypi/PyYAML/6.0.4/json
[D2]: https://pypi.org/pypi/pathspec/1.1.1/json
[D3]: https://pypi.org/pypi/pathspec/0.12.1/json
[D4]: https://github.com/yaml/pyyaml/tree/575f0e87bcc3b95f4df8da4aaddb0bef4e4553fc
[D5]: https://github.com/cpburnz/python-pathspec/blob/ecf71a99ca739479d450b9830f43416ea0c519c7/pyproject.toml
[D6]: https://github.com/cpburnz/python-pathspec/blob/ecf71a99ca739479d450b9830f43416ea0c519c7/UPGRADING.rst
[D7]: https://pypi.org/pypi/PyYAML/6.0.3/json
[I1]: https://pip.pypa.io/en/stable/topics/secure-installs/
[I2]: https://pip.pypa.io/en/stable/reference/build-system/
[Y1]: https://github.com/yaml/pyyaml/blob/575f0e87bcc3b95f4df8da4aaddb0bef4e4553fc/lib/yaml/composer.py
[Y2]: https://github.com/yaml/pyyaml/blob/575f0e87bcc3b95f4df8da4aaddb0bef4e4553fc/lib/yaml/constructor.py
[Y3]: https://github.com/yaml/pyyaml/blob/575f0e87bcc3b95f4df8da4aaddb0bef4e4553fc/lib/yaml/resolver.py
[Y4]: https://github.com/yaml/pyyaml/blob/575f0e87bcc3b95f4df8da4aaddb0bef4e4553fc/CHANGES
[S1]: https://api.github.com/advisories?ecosystem=pip&affects=pathspec
[H1]: https://pre-commit.com/#unsupported
[H2]: https://github.com/typicode/husky/blob/799e84b716d0e03db80db5d5b0dcdd15b9d555fc/index.js
[H3]: https://github.com/typicode/husky/blob/799e84b716d0e03db80db5d5b0dcdd15b9d555fc/husky
[H4]: https://github.com/typicode/husky/blob/799e84b716d0e03db80db5d5b0dcdd15b9d555fc/package.json
