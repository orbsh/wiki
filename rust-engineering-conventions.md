# Rust 工程约定

这套约定是多个 Rust 仓（aura / effector / prism / gravity / okm / krystallizer / mudra 等）反复执行、返工后收敛出来的做法，覆盖语言层立场、测试结构、警告门禁、依赖与跨仓迁移、构建缓存、过程宏、PyO3 绑定、存储引擎测量八块。贯穿的判据只有两条：失败发生时调用方能不能做出反应；这条断言能不能被工具（编译器、lint、锁文件）证明。

## 语言层：错误、缺席、克隆

- panic 不是禁忌，禁忌是「调用方本来能处理，代码却直接中止」。能失败的操作返回 `Result`；「不可能发生」的分支写成命名了被破坏不变量的 error variant。
- 允许 panic 的是四类：本来就会停的程序（一次性 CLI、迁移、批处理、build script）、过程宏报告属性畸形、测试、读不懂的字节（生产者未知，没有解释可做）。把这些改造成 `Result` 只是把同一次中止上移一层，中间每行都背上 `?`。
- 缺席用 `Option`，只在拥有上下文、能给它命名的边界用 `ok_or_else` 转成错误。不用哨兵值、空字符串、默认行代替缺席。
- 库与服务代码不出现 `.unwrap()`；例外只有窄的几处，每处带 why 注释。`.expect()` 不是可失败路径的逃生门——它是带消息的 unwrap，只允许出现在「消息本身就是契约、且没有 `Result` 可用」的位置。
- 避免深 clone（复制容器的负载）。需要共享所有权时克隆 handle 并在调用点写出名字：`Arc::clone(&x)`、`Rc::clone(&h)`，不写 `state.clone()`——接收者形态读起来和深拷贝完全一样。
- 测试豁免 unwrap 与 clone 规则：panic 的测试就是失败的测试，带栈。
- 全仓采纳等于重构错误面，不是堆 allow。满屏 allow 说明这个接口表达不了失败，先修接口再上闸门。
- 刻意 panic 的位置要登记：workspace 级 deny，加 crate 根（或单点）`allow` 带理由，另有一篇文档列出全部位置；新增一处就要改那篇。没有登记表时，门禁要么落不了地，要么带着一片空白豁免落地。
- 生成代码在消费方 crate 展开，所以宏必须自己发出 `#[allow]`，库侧承载无效。

## 测试即 API 文档

- 集成测试放在 `crates/<crate>/tests/`，每个测试的注释写它演示的契约，按主题分节——读者只看测试文件就能学会这套 API。
- 集成测试只能 import lib target：需要被测逻辑的二元 crate 拆成 `src/lib.rs` 加一个薄的 `src/main.rs`。
- `src` 里的 `#[cfg(test)] mod tests` 是失败形态，移进 `tests/`。
- 真实运行时（python / nu / wasm）的测试必须真跑，不 mock；失败路径断言 error 值，不断言 panic。
- 时序敏感的断言用 2–3 秒窗口，断抗时序不变量（「水位以下不存活」），不断中间计数（压写路径可能已经删掉了那些行）。
- 用 `..Config::default()` 拼出来的「错值」fixture 可能等于默认值，测试什么都没证明——先对照默认值确认差异。
- `cargo test` 遇到第一个失败的 target 就停，除非 `--no-fail-fast`；报数一律从 `--no-fail-fast` 的汇总里取。
- 管道不是 verdict：退出码属于最后一个命令，取未被管道的退出码。
- 验证预算先靠读：说清「这次改动落在哪个分支、现有哪个测试覆盖它」；没有测试覆盖就说没有，并指出唯一能覆盖它的新用例。改动落在共享路径、或失败形态是挂起而非断言失败时，才必须跑。
- 函数签名把 `Result` 收窄成空前缀枚举、类型改成 `Option` 这类「值域收紧」的重构，编译期穷举会让所有旧站点浮出来，比补测试快。

## 警告与 clippy 门禁

- 警告不是噪音：动过的仓修到零 `cargo check`/`cargo test` 警告与 clippy 警告；自己引入的警告在同一工作单元清掉。
- 先程序化 survey：全 feature 加 `--all-targets`，解析 json 诊断里的主 span，按绝对路径去重，排除 registry 与 target 目录。缓存不会重放诊断，必须从真正编译的那一次取。
- 路径依赖的警告归拥有它的 crate：一个修复在所有消费者同时归零，在消费者仓提交它属于错误归因。
- 机械类先上 `cargo fix` / `cargo clippy --fix`（`--allow-dirty --allow-staged`；`-Z` 是 nightly 专有，不要用）。
- 一轮一跑 clippy：手工修复会立刻生出下一个 lint（删掉 `.to_string()` 之后 `needless_borrow` 就来了）。
- 未使用的依赖删除，不 allow——它既是构建成本，也是对 crate 需求的假陈述。
- 生成代码的 lint 在 `quote!` 模板里改，一处覆盖全部展开；改完删派生 crate 的 fingerprint 缓存，否则旧展开会被重新 emit。
- 收口闸门是 allow-by-default 的 restriction lint，必须显式 deny：`unwrap_used`、`expect_used`、`panic`、`unwrap_in_result`、`panic_in_result_fn`、`indexing_slicing`。
- `clippy::panic` 只管 `panic!`：`assert!`、`assert_eq!`、`debug_assert!`、`todo!`、`unreachable!`、`unimplemented!` 都能穿过去；后三者各有独立 lint，`assert!` 根本没有对应 lint，只能当 review 规则。
- 测试要自己的 allow：单元测试用 crate 根 `#![cfg_attr(test, allow(...))]`，集成测试（`tests/`、`benches/`、`examples/` 是独立 crate，`cfg(test)` 为假）各自在文件头写 `#![allow(...)]`。Cargo 没有 per-target 的 lint 配置。
- `[workspace.lints]` 需要成员在自身 manifest 写 `[lints] workspace = true` 才生效；带独立 `[workspace]` 的 binding crate 根目录命令根本到不了，要单独门禁。
- CI 的 `-D warnings` 关不掉上面那个洞：restriction lint 本来就不发警告，绿的 CI 不代表被门禁。
- 新加的 lint 表要证明它咬人：往那个 crate 丢一个带 `unwrap` 的临时测试文件跑 clippy，再删。
- clone 纪律无法门禁：`disallowed-methods` 只认通用路径 `core::clone::Clone::clone`（会连 `Arc::clone(&x)` 一起误伤），类型限定路径被报为不可达函数。所以它是 `rg '\.clone\(\)'` 加按接收者类型分类的 review 规则。
- fmt 不属于清扫：先 `cargo fmt --check` 看范围（不要 `head`，它会隐藏「几十个文件都脏」）；没有 `rustfmt.toml` 且代码是手压风格，说明这个仓没有格式契约，别动；既有漂移单独提交，不混进主题 commit。
- 前置失败归属先证明：用 `git worktree add` 到同级目录做 HEAD 基线（仓内相对 path 依赖不会因此失效），绝不用 `git stash` 取基线；同一二进制两次结果不同的是 flaky，不是 fixed，也不是 pre-existing。

## 依赖与跨仓迁移

- 已推送的上游库用 git 源（`{ git = "https://github.com/orbsh/<repo>", branch = "main" }`，rev 由 `Cargo.lock` 钉），不用 path 依赖：path 形态会让 CI 在 manifest 解析期就死，而 rev 也钉不住。
- 未推送时临时挂 `[patch."https://github.com/orbsh/okm"]` 指本地 checkout，验证完必删；删完 lock 里可能留下 path 源，这时跑整条 `cargo update` 恢复，`-p` 会报 did not match any packages。
- `cargo update -p` 在 branch-ful 与 branch-less 源共存时有歧义，用完整 pkgid；推送是否成功用 `git ls-remote` 验证，不信 push stdout（多 pushurl 会从第二个地址打印误导性的 up-to-date）。
- 上游 feature 改名死在 resolver（`failed to select a version … does not have that feature`），不是编译器；bump 前扫每个消费者的 `features` 列表。
- 消费者的 lock bump 是几条 `source =` 加新 rev 真实新增的依赖行；真跑一次 resolve 会拖进无关边的升级，手改完用 `cargo build --locked` 证明一致。
- 一个 crate family 必须在同一个坐下全部 bump，并对每个消费者跑 `cargo check --workspace --all-targets`；lib-only 检查会漏掉 test-only 的旧 API 站点。
- 有的仓 gitignore `Cargo.lock`（aura / prism / krystallizer），rev 在树里不可见，报告里要说；有的仓跟踪 lock（probe / mudra），刷新随迁移一起提交。
- 网络姿态分开：crates.io 要 `NO_PROXY='*'` 直连；github 的 git fetch 要代理加 `CARGO_NET_GIT_FETCH_WITH_CLI=true`；两者同时需要时 `NO_PROXY='index.crates.io,static.crates.io'`。
- 跨仓形状改动以编译器为工作清单：先 `cargo check --no-run` 拿 `file:line:col`，再按诊断逐条改；不要用正则批量插 `.unwrap()`——它漏多行调用，还会命中同名的无错方法。
- 迁移分波（wave）按编译单元切，不要按 grep 命中数估；中途停下要留一棵绿的树，并把剩余改动存成 patch 文件。

## 构建缓存与链接环境

- 策略集中在 `~/.cargo/config.toml`，不写进仓库：共享 `build-dir`、`[profile.dev.package."*"] debug = 0`、own crates `debug = "line-tables-only"`、`incremental = false`。
- 每个仓的 `target/` 是指向 `~/.cache/cargo/target/<name>` 的符号链接，只放最终产物；依赖的 build / fingerprint 在共享 build-dir 里。
- 共享遵循 artifact key 而不是目录布局：同一 crate 作为 workspace 成员和作为依赖不共享；worktree 同路径共享；git 源与本地 checkout 不共享。
- `cargo clean` 在任何仓都会清掉共享 build dir，用 `cargo clean -p` 或只删该项目的 store 子目录；`rm -rf target` 删的是符号链接，cargo 会静默重建真实目录。
- 两个 checkout 并发构建可能链到陈旧 rlib，症状像「源码里明明有的 API 找不到」；`CARGO_TARGET_DIR` 搬不动 build dir，只有 `CARGO_BUILD_BUILD_DIR` 能，隔离构建要设它。
- incremental 关掉的理由是收益被编辑 crate 自身的编译时间封顶、增长无界；单个贵的 crate 可以 `[profile.dev.package.<crate>] incremental = true`。
- 带 libpython 的二进制配 `python:<ver>-slim` 运行镜像；Nix 上链接 pyo3 要用 `RUSTFLAGS="-L native=$(python3 -c 'import sysconfig; print(sysconfig.get_config_var("LIBDIR"))')"`，别写死 store 路径。
- 容器化多仓 workspace：Dockerfile 放在拥有二进制的仓，staging 与 compose 在外面；有 path 依赖就要 workspace 形状的 build context（rsync 参与仓、排除 `target/` 与 `.git/`）；`COPY --from` 看不到 mount；`rust:*` 镜像的 `CARGO_HOME` 是 `/usr/local/cargo`。

## 过程宏

- `quote!` 打印 `syn::Type` 带空格，元变量不能插进「类型加调用」的语法位置——`#t((*v) as _)` 会把 `<` 解析成比较运算符。类型要从上下文推断（自由函数或 wrapper 关联函数），不要插值类型名。
- match 臂体必须是完整块 `#name => { #enc }`；裸语句序列展开成 `(/*ERROR*/)`，报错指向用户 crate 的 derive 行，看不出是缺花括号。
- 生成代码要引用 `self.field` 时只能生成固有方法；闭包或嵌套 fn 的参数不能叫 `self`（关键字不可绑定）。
- 生成代码自己的局部变量用 `Span::mixed_site()` 与调用方字段名隔离；item 名（调用方要能写出来）不走卫生性，保持 call_site 加 `__` 前缀。
- const 泛型参数插 `Literal::usize_unsuffixed`；表达式与 const 位置的泛型路径必须 turbofish（`Vector::<T, N>::CONST`）。
- `syn` 的 panic 不带 span：把 raw token 落盘，用 `rustc --crate-type lib --extern … raw.rs` 单文件编译拿真实行号——括号配平检查排不掉运算符级错误。
- 跨声明的唯一性用「重名即错」：每个值 emit 一个名字含值的 const（`__NS_42_ENTRY`），撞名由 `E0428` 报出并带上值，不需要链接技巧或运行时注册表；作用域是模块，合法重复要显式豁免属性，且该属性必须列进 `#[proc_macro_derive(X, attributes(...))]` 并写在 `#[derive(...)]` 之后。
- 派生出的类型名是公开 API，同时活在生成代码、用户 `use`、文档示例三处；改名前先扫全树和所有消费方。
- 同一张字段表养第二条走查（宽度、写缓冲）必须从同一次字段循环、同一张臂表产出；宽度求和用编码长度表达式而不是 `width`（变长字段那里恒为 0），且用表达式不解析数字。
- 越界要在构造点断言，不在消费点掩码——掩码把越界值变成另一个合法值，全程不报错。
- 标记项按它是什么命名（`__NS_42_ENTRY`），不按它防什么命名（`..._IS_UNIQUE` 等于把一条报错写成标识符）。

## PyO3 绑定

- `[lib] name` 不能与任何依赖 crate 的 lib 名相同（`E0464: multiple candidates for rlib`）；Python 模块名用 `#[pyo3(name = "…")]` 单独给。
- pyclass 的 Python 名默认等于 Rust 结构体名；要对外的名字与内部类型不同就写 `#[pyclass(name = "Log", module = "…")]`。
- `extension-module`（wheel 姿态，不链 libpython）与 `host-tests`（需要解释器）是两个 feature，测试用 `--no-default-features --features host-tests`；不要在 dev-dependencies 重声明 pyo3，feature 统一会把 `extension-module` 又打开。
- 编译通过不等于 Python 能 import：报告要写清哪一半跑了，「crate 编过了、验收脚本没跑」。
- wheel 必须 round trip：`maturin build` → 干净 venv → `--force-reinstall` → `python -P` 跑脚本；不加 `--force-reinstall` 或不用 `-P` 都会测到上一个 wheel。
- 只读能力用类型表达（`Reader` 类没有 `append`/`flush`/`seal`），不用 mode flag；两个类共享读面时写私有 trait 加泛型函数，不复制方法体。
- 错误映射：IO 用 `PyOSError`，拒绝用 `PyValueError`，保留 core 的消息原文；不在绑定层静默 clamp。
- 迭代器 pyclass：`__iter__` 返回 `PyRef<Self>`，`__next__` 返回 `Option<Py<Record>>`；一个 cursor 只走一条流，偏移从最后一条记录的自身偏移推进，绝不按行数累加。
- 0.29 的改名：`downcast` → `cast`、`downcast_into` → `cast_into`、`with_gil` → `attach`、`allow_threads` → `detach`；`py.None()` 是 `Py<PyAny>`，要 `Bound` 用 `into_bound`。

## 存储引擎与测量

- 引擎抉择先做三项测量：commit 能否在被加入的那一层跑（需要 runtime 的 commit 撑不起 sync trait）、链接成本（对裸 bin 的 delta，不是 crate 自身大小）、依赖闭包。
- 默认 fjall；slatedb mem 是测试引擎；redb 是可选读确定后端。
- 手写 KV mock 是错形状：它重新实现 batch / scan / 迭代语义，与真实引擎漂移而测试保持绿。测试绑真实引擎的 test-store enum，没有内存模式的用临时目录。
- 写动词若没有错误通道（`put`/`del` 返回 `()`），每个后端都会 `expect`——把这些 expect 计成签名缺口，先定写错误通道，再谈 no-unwrap。
- 追加型文件的缓存键 `(path, len)` 就是全部失效故事，不需要 mtime、轮询或失效协议；把这条理由写在注释里，否则下一个读者会「修」掉它。
- 性能结论要有 probe 而不是散文：大小、分配次数、drop 序、零成本各用一个单文件程序或计数 allocator 回答；std 的内部实现读 `rust-src` 的源码并按 `file:line` 引，同时说明版本。
- 二进制体积判断要分清结构性成因与打包问题（大体积常来自泛型单态化与依赖闭包，官方 release 同样大）。

## UI 构建：Builder 函数，不用 rsx／jsx

- 组件一律用 Builder 函数搭（`div().class(..).child(..)`、`frame(..)`、`text(..)`），不用 `view!`／`jsx!` 这类类 HTML 的宏。三条理由：**表达能力受限**（属性、条件、迭代都得用宏自己的语法绕，表达式位置也受限，很快就得写辅助闭包）；**多一层处理过程**（宏展开成另一种结构再构建，出问题时读的是展开后的代码）；**IDE 支持容易出问题**（补全与跳转落在宏内部，类型错误在展开后的位置上报）。它唯一的优势是照顾传统前端的阅读习惯——这个项目没有那个读者。
- 判据不是"能不能写"，而是"读谁"：Builder 调用就是普通 Rust 表达式，返回类型、参数名、迭代器组合都在类型系统里；rsx 把同一件事写进一段不认识的语言，再由宏翻译回来。
- 控制流本身也有专门节点，不是只能手拼：leptos 的 `Show(when = …, fallback = …)` 与 `For(each = …, key = …, children = …)`（按 key 复用行节点），Solid 的 `Show`／`For`／`Index`（`h` 形态下写 `h(For, { each, children })`，组件形态 `createComponent(For, …)`）。它们都是普通函数，Builder 形态下直接调用——不需要宏，也不等于手拼。
- 手拼 `if` / `map` / `collect` 拼 `Vec<AnyView>` 的场合是一次性组合：结构在这一刻定下，之后不按身份更新。按身份更新的列表要用 `For`（或它底下的 `leptos::tachys::view::keyed`——行内容会在同一个键下变时直接用它，fluxen 的 `tiles` 与 `tree` 都是这么写的：每行一个 `Owner` 加一个 `Memo`），否则每帧把行节点重建，行内状态（焦点、滚动、输入光标）跟着丢。判据是"这行要不要活过下一次更新"，不是"能不能写成 Vec"。
- `For` 只对**新键**重跑 children（`tachys::view::keyed::rebuild` 只 diff 键集合），所以"键不变、内容会变"的列表用 `For` 会显示旧内容；把内容塞进键又会让节点重建，等于放弃复用。
- 存量已清零：fluxen 的 `ui-core`（含 wasm 测试夹具）已无 `view!`；以后新增的一律用 Builder，review 时按这条拦。

## 适用范围与缺口

- 已被工具证明的：restriction lint 在 Rust 仓普遍已 deny（aura、effector、fluxen、gravity、induction、krystallizer、mudra、okm、prism、schematic、warpgate 的 manifest 都带 `unwrap_used`）；okm 的 CI 同时跑 `cargo fmt --all -- --check` 与 `cargo test --workspace`。
- 只靠 review 的：clone 纪律、`assert!` 类断言、panic 登记表的时效、测试注释是否真的写清契约。
- 明确不进 CI 的：整仓 fmt 格式化（工具链升级会重排没人碰过的文件），以及既有警告的清扫（按仓单独发起，不混进主题 commit）。