# 一个扩展系统的四次重写：案例记录

这不是 API 文档。API 在 reflux 仓的 `docs/adr/0008-extensions-in-reflux.md` 里，实现是 `reflux/hooks.py` 与 `reflux/points.py`。这里记的是一条机制被推倒四次的经过：每一次的形态、哪一步暴露了它不够、换成什么、代价落在谁身上。写下来的原因是重复的模式比重复的代码更有用——四次重写里有三次是同一个错误换了一个层次出现。

## 起点：机制长在应用里

reSKILL 最初自带一套 `core/ext`：`hooks.py`、`api.py`、`manifest.py`、`loader.py`、`bus.py`，外加一个 `current.py` 持有进程级的 app 指针。这套东西是从 SkillForge 抄过来的底座，能跑，但每个新应用都要再抄一遍，而且抄的那一份和原版会各自演化。

形态大致是：

```python
# reskill/current.py
_app: App | None = None

def dispatch(name: str, event: Any) -> list[Any]:
    return _app.hooks.dispatch(name, event)

# reskill/ext/api.py
@api.hook("skill.filter")
async def filter_skills(ev): ...
```

三个问题在这段代码里同时存在，但当时只看得见第一个：

1. **机制和领域混在一起**。`hooks.py` 里的派发逻辑与 `skill.filter` 的语义无关，但它躺在应用里，下一个应用复制的是整包。
2. **进程级指针**。`current.py` 让任何模块都能派发，代价是同进程两个 app 互相污染，测试无法隔离。
3. **点名是字符串**。`"skill.filter"` 拼错要等线上没人提供才发现，`dispatch` 返回一个空列表，和"没人注册"无法区分。

第一个问题最急，于是有了第一次重写。

## 第一次：机制下沉到 reflux

裁决（reflux ADR 0008）：机制属于框架，领域契约属于应用。分界线是"谁需要知道 X 是什么意思"：

- reflux 拥有表（注册、排序、隔离、日志、回滚）、manifest 与 loader、扩展 API 的基类；
- 应用拥有点名的语义、事件的形状、handler 的契约；
- 应用不再有 `hooks.py`，只剩 `core/ext/__init__.py` 里的领域类型（`SkillSpec`、`ToolSpec`、`AuthRequest`…）。

代价立刻出现：`current.py` 必须死。表随对象走，引擎不能再去摸一个全局指针。`LLMAgent` 的构造者把 `hooks` 传进去：

```python
agent = LLMAgent(..., hooks=app.hooks)
```

这一步看着只是删了一个模块，实际是把"机制可被任何地方调用"的特权收掉了。收掉之后立刻暴露出之前被全局指针掩盖的问题：**引擎派发它不拥有的点**——`llm.tools`、`memory.open`、`llm.turn.complete` 都由扩展实现，引擎只知道名字。表里没有树，字符串是唯一契约。

## 第二次：契约从注册方移到派发点

原来的唯一性靠注册的人自己声明：

```python
@api.hook("skill.catalog", exclusive=True)
async def catalog(ev): ...
```

这个声明有三个漏洞：

- 第二个实现的人不必知道第一个声明过 `exclusive`；他只知道自己的调用失败了，错误信息指向别人；
- `dispatch_first` 静默吞掉第二个实现——如果第一个总是返回非 `None`，第二个永远不会被调用，也没有任何记录；
- 有些点需要"必须有人实现"，但 `exclusive` 只说了"至多一个"，没有说"至少一个"。

认识上的转折是：**唯一性和必填性是点的性质，不是注册者的性质**。点知道自己被期望成什么样，注册者只知道自己在实现它。

第一版方案是集中声明：`POINTS = {"skill.catalog": Spec(unique=True), ...}`。被否掉了，理由不是口味：声明写在 A 文件，使用写在 B 文件，加一个新点时漏掉 A 的概率接近一，而漏掉的后果是检查永远不触发——比没有检查更坏。

于是契约跟着点走。点在哪里被使用，契约就写在哪里。

## 第三次：从注解到类

第二版的形态是注解：

```python
class SkillHook(Point):
    filter: Callable[..., Any]                                  # 一轮
    execute: Annotated[Callable[..., Any], Uniq]                 # 替换
    runner: Annotated[Callable[..., Any], Uniq & Required]       # 恰好一个，且必须有
```

它解决了"契约与点同文件"，但带来了三个新问题，都在使用侧显形：

```python
@app.hooks.skill.filter
async def filter_skills(ev): ...

await app.hooks.skill.filter(ev)      # 注册还是派发？
await app.hooks.skill.filter.first(ev) # 还是这个？
handler = app.hooks.skill.filter.one() # 读实现
```

- **`__call__` 是双用的**，只能靠 `inspect.isroutine(arg)` 猜"这是 handler 还是 event"。猜错的后果是把 event 注册成 handler。
- **消费形态是方法**：`.first()`、`.one()`、`.blocking()` 是调用方临时决定的，同一个点在不同调用点可以有不同的消费方式——这正好是"点的性质藏在调用点"。
- **`Annotated[Callable, Uniq & Required]` 是写给 type checker 的**，不是写给读代码的人。`Uniq` 必须是实例而不是类，因为 `int & str` 是 TypeError；于是又需要 `Marker.__and__`、`_split`、`get_origin` 这一层元编程。

第三版把点做成类，三个问题同时消失：

```python
class Execute(Point):
    uniq = True          # 契约是类属性，读得懂
    mode = "all"         # 怎么消费，写在点上

class Filter(Point):
    """(ctx, user, names) -> set[str]"""

class Skill(Group):
    filter: Filter
    execute: Execute
```

```python
@app.hooks.skill.filter                       # 注册
async def filter_skills(ctx, user, names): ...

await app.hooks.skill.filter[ctx, user, names]  # 点火
```

- 注册与点火是两种语法，不需要猜；
- `mode` 是点的性质（`all` 收集、`first` 首个非 None、`read` 调唯一实现），`read` 与 `uniq` 的矛盾在类创建期就报错；
- 接口是签名。`__getitem__(self, args: tuple[Ctx, Turn])` 既是类型声明也是运行时入口（注意 `obj[a, b]` 传的是一个 tuple，写成 `__getitem__(self, a, b)` 会 TypeError）。

代价是"一个点一个类"：十四个点变成十四个小类。这是自觉的交换——多写几行类定义，换来删掉 `Spec`、`_Contract`、`Marker`、`_split`、`_is_handler` 和三个消费方法。

## 第四次：event 包也不要了

旧派发签名是 `dispatch(name, event)`。`event` 是一个 dataclass，把它包成单参数有历史原因：字符串派发没有任何类型信息，只能约定"永远传一个对象"。

有了点类之后，这个约定就只是负担：

```python
await hooks.dispatch("skill.execute", SkillExecuteEvent(context=ctx, skill=name, agent=a,
                                                        script=s, args=args, params=p,
                                                        task_id=tid))
# 对比
await app.hooks.skill.execute[ctx, name, a, s, args, p, tid]
```

包一层之后，handler 里的 `ev.skill` 和调用方的 `skill=name` 之间没有任何检查；参数错了，错误出现在 handler 内部的三层之后，通常是一个 `KeyError` 或 `AttributeError`，已经离出错点很远。不包之后，`handler(*args)` 的绑定由 Python 做，错参数就是 `TypeError`，栈顶就是调用点。

这一改把 `core/ext` 里一半的 event 类变成死代码。剩下的只有真正承载语义的类型：`SkillSpec`、`ToolSpec`、`MemoryHandle`、`AuthRequest`。

## 三次小修，同一个判据

重写之外还有三处改名，都遵循"名字要承载信息"：

- `reflux.login.request` → `reflux.login_request`。一个属性只能是一个角色：`login` 是叶（实现），`request` 只能另立一名。这一条无法通过命名技巧绕过。
- `Seams` 的工厂（`@app.hooks.login()`、`_seam`、`_seam_events`）→ `Hooks.on_add` 的 watch。工厂存在时，接缝有两条注册路径，一条带 auth 副作用，一条不带。副作用其实是"当这个点第一次有实现时，应用要做的事"，属于应用，不属于点的注册。
- `Hook` → `Registration`。表里的一行不是 hook，是一条注册记录（谁、什么优先级、哪个扩展）。`Hook` 这个名字让人以为它是基类——真正的基类是 `Node`/`Group`/`Point`。

## 如果重来

四次里哪些是必然的，哪些是当时的偶然：

- **必然**：机制与领域分离（否则每个应用复制一份）；契约随点走（否则声明与使用分离）；接口是签名（否则参数检查无处安放）。
- **偶然**：`_extra` 的存在是因为扩展只能在装载期声明子树——如果扩展的点在 import 期就能静态声明，子树可以并入类继承，`__getattr__` 的那条兜底路径就可以删掉。
- **偶然**：`audit()` 的存在是因为引擎仍然按字符串派发它不拥有的点。若引擎也持有树（即所有点都在应用侧静态声明），`_seen` 与 `audit` 都不需要。现在它们值这个价：`audit` 是唯一能抓住"引擎字符串拼错"的机制。
- **必然的代价**：每轮 dispatch 零检查。所有校验都压在两个时间点——类创建（契约自洽）与装载完成（`check()` 对账）。这是刻意的：一轮对话会派发很多次，装载只有一次。

## 判据清单

从这条路径上能拿走的、与语言无关的几条：

1. 声明必须贴着使用点写。集中的声明表一定会漂移，而且漂移的后果是"检查静默失效"。
2. 检查放在哪个时间点，是设计的一部分。注册期 O(1)、装载后 O(点数)、每轮零。
3. 能力放在拥有它的对象上：框架内置自己的点，应用声明自己的，扩展合并子树。放在"全局"上的能力最后都会变成两个 app 互相污染。
4. 一个属性一个角色。组和叶不能共用一个名字，`login` 与 `login_request` 因此是兄弟。
5. 抽象层级要匹配读者。`Annotated[Callable, Uniq & Required]` 对编写者友好，对读者不友好；类属性两边都友好。
6. 名字不承载信息就是噪音（`Hook`、`Spec`、`_seam`）。
7. 包装会隐藏签名。能直接传参就不要包一个 event 对象——除非那个对象本身有语义。