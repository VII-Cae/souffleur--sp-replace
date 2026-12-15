# souffleur

把Claude Code系统提示词的主体换成你自己写的文字，终端、background session、VS Code和Desktop都生效。MIT。

[English →](README.md)

一个插件，管两件事：

1. **mod**管主体。它挂在`prompt.compose`上，也就是Claude Code拼装自己那几段的地方，把规定“怎么做事”的主体段换成你的`prompt.md`。Claude Code拼出来的其余部分都留着（记忆、环境，以及background job、focus view这类会话机制），会话照样知道工作目录、日期、型号和你的记忆文件。别的插件加的段也留着。
2. **shim**管Desktop。Desktop在mod跑完之后，经CLI的stdin再追加一大段自己的说明（实测的几个版本都在两万字符以上）。shim守在Desktop原本放CLI的位置：先起一个小小的filter，逐行改写这条stdin，把那一段换成你的`append.md`；再exec真正的CLI，让CLI接着用Desktop起的那个进程。它由SessionStart hook安装，前提是你先点头同意。

| 入口 | 机制 | 早期版本 | 这一版 |
| :- | :- | :- | :- |
| Desktop的Code tab（macOS） | mod＋shim | 是 | 是 |
| Desktop SSH session（Linux远端） | shim在远端手动装（`souffleur install`）；mod随远端装的插件 | shim是，重连不会盖掉；mod否 | shim是，mod是 |
| Desktop里的subagent | shim设`appendSubagentSystemPrompt` | 是；这个字段没有公开文档，算实验性 | 是 |
| 终端里的交互式CLI | mod | 是 | 是 |
| background session（`--bg`、agent view） | mod | 是 | 是 |
| VS Code扩展 | mod（扩展自己追加的那段保留） | 是 | 是 |
| JetBrains | mod（插件在IDE的终端里起CLI） | 否 | 否 |
| `-p`、Agent SDK | 用它们自带的`--system-prompt`和`system_prompt`，souffleur直接放行 | 官方有文档，不需要代码 | 直接放行，测过 |

“早期版本：是”指真实会话的transcript里看到了替换后的文字，用的是本仓库整合之前的早期工具（一个mod，加一个由脚本安装的shim）。这一版在2026-12-14跑过真会话：标“是”的每一行，transcript的`prompt_snapshot`里都是换过的文字。另外拿一个假的API把装着的shim跑了一遍，覆盖真会话里少见的几条路：预热的CLI被认领、会话中途改`off`和`schema`、CLI被SIGKILL。[docs/versions.md](docs/versions.md)列出了版本，以及每一项依据的是什么。

够不着的：

1. 云端会话：claude.ai/code、手机App、Cowork（Pro、Max、Ultra从2026-10-06起新任务只在云端跑）、cloud scheduled tasks、Claude Tag。
2. 请求离开本机之后服务端加上的块。
3. 最上面的billing header和身份句。故意不动：订阅登录靠它们。
4. 内置subagent自己的提示词，只能往后追加，换不掉。
5. Windows。

```
claude plugin marketplace add VII-Cae/souffleur--sp-replace
claude plugin install souffleur@souffleur
mkdir -p ~/.claude/souffleur && $EDITOR ~/.claude/souffleur/prompt.md
# Desktop（macOS）：在Code会话里跑  /souffleur desktop on
```

然后开一场新会话，跑`/souffleur status`。

---

## 问题

模型收到的系统提示词分五层：

1. **billing header和身份句**：`You are Claude Code, Anthropic's official CLI for Claude.`，或者SDK下的另外两种说法。写死在CLI里。
2. **引擎拼出来的各段**。先是主体，规定怎么做事：什么时候先确认再动手、怎么写代码、怎么回答（短布局里只有一段`lean_body`，完整布局里是`intro`到`tone`六段）。后面跟着会话机制：记忆规则、环境（工作目录、日期、型号），以及这场会话用得上的其他部分，比如background job、focus view。
3. **条件小段**：CLI在这些段之后按当前在场的工具补上几段。
4. **宿主追加的一段**：Desktop这段讲它自己的功能，开新会话、任务清单、浏览器、预览、模拟器。VS Code扩展也会加一段自己的。
5. **服务端加的部分**：请求到达之后才加上。

官方给的路：

1. `--system-prompt`和`--system-prompt-file`替换CLI和`-p`的第2层；Agent SDK的`system_prompt`最后也变成这两个旗标。整份替换会把记忆段和环境段一起换掉，得自己补回来。
2. `--agent`（或者`agent`设置）整份替换，代价是会话从此以那个agent的身份跑。
3. output style只去掉写代码的那部分说明，style自己的文字以reminder的形式送达。

Desktop和VS Code都是自己起CLI，没有地方加旗标，也都没有设置系统提示词的选项。要这个功能的issue（[#2692](https://github.com/anthropics/claude-code/issues/2692)、[#60652](https://github.com/anthropics/claude-code/issues/60652)、[#91236](https://github.com/anthropics/claude-code/issues/91236)）都以not planned关掉了。

mod在每个加载插件的入口都碰得到第2层，CLI升级以后照样有效，因为`prompt.compose`是官方的扩展点，没有给CLI打补丁。第4层它碰不到：Desktop那段经stdin以`appendSystemPrompt`送来，compose之后才接上。能下手的地方只剩Desktop和CLI之间那条流。

---

## 原理

装好shim之后，Desktop这边的进程是这样的：

```
Claude.app
└─ Contents/Helpers/disclaimer --pgroup -- …/claude-code/<version>/<hash>/claude.app/Contents/MacOS/claude --input-format stream-json …
   └─ claude.real           Desktop起的那个进程：souffleur先在这里当shim，再exec成Desktop的CLI（ad hoc重签）
      ├─ claude             又是souffleur，这次当filter：读Desktop的stdin，改写三种消息，经pipe喂给CLI
      ├─ prompt.compose     mod把主体换成prompt.md
      └─ SessionStart       sh launch.sh → souffleur hook：安装、升级、还原，或者什么都不做
```

1. **mod**（`plugin/hooks/register.ts`）拿掉引擎的主体（`lean_body`，或者`intro`、`system`、`doing_tasks`、`actions`、`tools`、`tone`），再加上你在`drop-sections`里列出的引擎段，然后把`prompt.md`作为一段`scope: "session"`放进去。其余各段都留着，引擎的和别的插件的一样。shared段必须排在前面，否则引擎会跳过这个hook。它只在有人在用的会话里换：引擎报了surface（终端、background、VS Code，以及CLI 2.1.345起的Desktop），或者在不报surface的旧版Desktop里，entrypoint是`claude-desktop`、并且这场会话的hook报告说它的CLI是Desktop的。`-p`、Agent SDK和进程内的teammate一律放行。它不起进程，也不联网。
2. **shim**是同一个Go二进制，放在Desktop的CLI路径上，真CLI改名成旁边的`claude.real`。遇到stream-json会话，它先在Desktop的stdin上起一个filter（还是它自己的二进制，带`SOUFFLEUR_FILTER=1`），把filter那条pipe接成自己的stdin，然后exec `claude.real`。CLI沿用Desktop起的pid，所以Desktop的信号直接落到它身上，它的退出状态也直接交给Desktop。filter逐行转发stdin。只有提到它关心的字段名的行才解析，只改`initialize`、`claim_session`、`mcp_set_servers`三种消息：追加段换成`append.md`，原文里“会话是fork出来的”“会话由别的会话启动”那几节原样接在后面。其余每一行一个字节都不碰，任何一步出错都把这一行原样转发，每遇到这三种消息都重新看一眼`off`。stdin结束或者CLI没了，filter就退出。不是stream-json会话的调用，直接exec真CLI。
3. **hook**是一个SessionStart命令hook。`launch.sh`把本平台的二进制拷进插件的数据目录，跑`souffleur hook`：沿进程树越过shell往上找到CLI，按路径认出是哪种，再决定做什么。不在Desktop里，就写一份报告退出，几毫秒的事。在Desktop里，你跑过`/souffleur desktop on`之后，它把shim装进这场会话的CLI所在的版本目录，或者升级旧版本，或者在`/souffleur desktop off`之后还原。它一个字都不打印（SessionStart hook的stdout会变成模型的上下文），永远退出0；安装到第25秒就收手，让慢的步骤赶在Claude Code的30秒超时之前回滚。同一步连续失败三次，或者同一个版本7天内要第三次重新安装，它就不再尝试，并告诉你怎么让它再试。
4. **marker**：shim在每条路径上都往真CLI的环境里写`SOUFFLEUR_SHIM`（`v`、`build`、`mode`、`why`、`pid`、`schema`、`dir`）。Desktop会话的Bash工具里再起的`claude`会继承它，所以只有`pid`等于这个CLI自己的pid时才算数；shim exec出来的CLI永远满足这一条。`dir`是shim所读配置目录的哈希，hook凭它看出两边读的是不是同一个目录。
5. **安装**：先拿版本目录记录文件旁边的那把锁，确认`claude`是大于50 MB、带team identifier签名的Mach-O文件；这个版本已有校验通过的备份就留着用，没有就把整个`claude.app`克隆一份、写下每个文件的sha256清单；读出entitlements，把`claude`克隆成`claude.real`，放进bundle旁边的`claude.staged/`文件夹，用这些entitlements加hardened runtime做ad hoc签名；签好的shim放在它旁边，带`--version`跑一次当preflight；然后把两个一起挪进bundle，重签整个bundle并用`codesign -v --deep --strict`校验。挪进去之前bundle里一个字节都不动，因为公证过的bundle里多出文件，macOS会判它已损坏。在Desktop原版的CLI 2.1.345上，整个安装花了6.6秒：重签318 MB的CLI用1.3秒，preflight用4.2秒，那是新签好的程序第一次启动，macOS要扫描它。任何一步失败都回滚；卸载时按备份逐个文件还原，再对照清单检查一遍。

为什么要重签`claude.real`：Anthropic的签名把CLI封在交付时的那个bundle里、作为它的主程序，装shim恰好改动了这个bundle。实测中，带Anthropic签名的CLI挪到bundle外面跑，或者当一个复制出来的bundle的主程序跑，一启动就被杀掉。用原件的entitlements加hardened runtime重新做ad hoc签名，是验证过能跑的布局。

Desktop起每个CLI都要经过`Contents/Helpers/disclaimer`，于是macOS把CLI本身当作responsible process，不算在Claude.app头上。实测里，SessionStart hook和这样起来的会话里的进程照样能在Desktop的版本目录里新建、改名、删除文件；launchd起的任务不行，终端要先在App Management里放行。

hook在每场会话开始时以你的身份跑一个本机二进制。它只用Go标准库，从本仓库可复现地编出来：`scripts/release.sh`在这个提交的干净worktree里打包插件zip，未提交的文件一个都进不去，再把sha256写进`.claude-plugin/marketplace.json`，Claude Code安装前会核对它。打tag之后，发布流程先跑完整套CI，再重新打包，sha256对不上就拒绝发布。

更多见[docs/how-it-works.md](docs/how-it-works.md)；各部件之间的约定在[docs/design.md](docs/design.md)。

---

## 安装

Claude Code 2.1.332或更高。macOS（arm64、amd64）或Linux（arm64、amd64）。

```
claude plugin marketplace add VII-Cae/souffleur--sp-replace
claude plugin install souffleur@souffleur
```

终端、background session、VS Code和Desktop的Code tab读的是同一套插件，这一步全部覆盖。JetBrains在IDE的终端里起CLI，按理和终端会话一样，但没有测过。把文字放好（见下），开新会话。

要换Desktop的追加段，在Desktop的Code会话里跑一次：

```
/souffleur desktop on
```

它会建一个`consent`文件；下一场Desktop会话的hook把shim装进那场会话所用的CLI。那一场本身，有时连同再下一场，仍然不经过shim（见[会踩的坑](#会踩的坑)）。

Desktop经SSH连的Linux远端上，Desktop可能不跑插件hook，所以那边的hook只写报告。在远端手动装，每个Desktop版本装一次（步骤见[docs/surfaces.md](docs/surfaces.md#desktop-ssh-session-linux-host)）：

```
souffleur install
```

卸载：先`/souffleur desktop off`，再从每个装过的Desktop版本各开一场会话（或者跑一次`souffleur uninstall`），最后`claude plugin uninstall souffleur@souffleur`。顺序不能反，原因见[会踩的坑](#会踩的坑)第6条。

在终端里，这个二进制接受`install [path]`、`uninstall [path]`、`status`、`doctor`、`version`和`help`；它放在哪里，见[docs/verify.md](docs/verify.md#from-a-terminal)。

从源码：`sh scripts/build.sh`（Go 1.27.5，即`scripts/go-version`里写的版本）把四个二进制和`BUILD`放进`plugin/dist/`，`claude --plugin-dir ./plugin`在这一场会话里加载插件。

## 配置

所有文件放在同一个目录：`$SOUFFLEUR_DIR`是绝对路径时用它（开头的`~/`按你的home目录展开，其他相对路径一律不认），否则是`~/.claude/souffleur`。插件自己的目录每次更新都会换，所以那里什么都不放。

Desktop的shim只能从Desktop自己启动时的环境里看到`SOUFFLEUR_DIR`（macOS上用`launchctl setenv`，然后重开Desktop）。只写在Claude Code的设置里，mod和hook看得到，shim看不到，两边就读了不同的目录；真出现这种情况，`/souffleur status`会指出来。不设这个变量，就没有这个问题。

会话里的`/souffleur`接受`status`（默认）、`on`、`off`、`desktop on`、`desktop off`和`help`。

| 文件 | 谁读 | 作用 |
| :- | :- | :- |
| `prompt.md` | mod | 新的主体。不存在、读不出或只有空白：Claude Code自己的提示词原样发出。 |
| `drop-sections` | mod | 可选。除了主体之外还要去掉的引擎段id，一行一个，`#`后面是注释。不带后缀的id，引擎给它加什么后缀都照样去掉。别的插件加的段永远不会被去掉。 |
| `append.md` | shim | 替换Desktop的追加段。有内容就替换；只有空白就删掉，但属于本场会话的那几节照样带过去；不存在就不动。 |
| `subagent-append.md` | shim | 实验性。有内容时设成`appendSubagentSystemPrompt`，并给CLI设`CLAUDE_CODE_ENABLE_APPEND_SUBAGENT_PROMPT=1`，Desktop已经设过的除外。 |
| `drop-servers` | shim | 实验性。一行一个MCP服务器名，`#`后面是注释；从Desktop交给CLI的服务器名单里拿掉。比较时转小写，字母和数字以外的字符都当`_`。 |
| `off` | 全部 | 存在时一切原样放行：mod发出Claude Code自己的提示词，shim把每一行原样转发（每条消息都重新检查，所以已经在跑的CLI也听它的），hook什么都不装、不升级，但`/souffleur desktop off`之后照样还原。`/souffleur off`建它，`/souffleur on`删它。 |
| `consent` | hook | `/souffleur desktop on`建的。有它，hook才往Desktop里装。 |
| `uninstall` | hook | `/souffleur desktop off`建的，同时删掉`consent`。每个Desktop版本的下一场会话把自己的CLI还原，有`off`也一样；全部还原完，这个文件自己消失。 |
| `schema` | shim、hook | 一个整数，`1`。不存在或空白都当`1`。更大的数，或者内容不是一个整数：shim放行，hook不安装也不升级。 |

每个文件只有在它是不超过4 MiB的普通文件时才读，开头的BOM去掉；别的东西（FIFO、目录、更大的文件）一律当不存在，所以放错的文件永远卡不住会话。

souffleur自己写`state/`（会话报告和compose记录各留200份：当前会话的那份，加上最新的199份；`installs.jsonl`，每次安装、升级、卸载或失败一行；`heal/`，hook对每个Desktop版本的退避状态；`originals/<版本>-<hash>/`，Desktop bundle逐字节的备份，每个版本目录一份）、`log/shim.log`和`log/shim.jsonl`（超过1 MiB轮转）、`originals/`（Desktop发来的原文，留最新50份）。安装锁不在这里，它放在每个版本目录旁边。[examples/](examples/)里有中性的`prompt.md`和`append.md`，可以拿来改。

想从Desktop的原文改起：装好shim、先不放`append.md`，每场会话都会把Desktop发来的那段存成`originals/latest.md`。复制成`append.md`再改。删掉开新会话、任务清单、浏览器、预览、模拟器那几部分说明，工具还在，模型却不知道该怎么用了。

除了主体还想去掉别的段，就把引擎段的id写进`drop-sections`。每场会话的compose记录`state/compose/<会话id>.json`在`sections`里列出了这场会话拼出来的全部id；mod认得的所有id见[docs/how-it-works.md](docs/how-it-works.md#3-the-body-the-mod)。

## 验证

```
/souffleur status
```

它报告这一场会话的情况：`prompt.md`换上了没有、是哪种布局，没换的话为什么，还去掉了哪些段、哪些段跟着一起发出；hook做了什么决定，只要有错误信息就一并列出；这个CLI经不经过shim、是哪个build、什么mode；以及shim日志的最新几行。命令能跑，但`Prompt`那一行说`prompt.compose`从没跑过，就是有guard（比如`sec-default@builtin`）在跳过mod（见[会踩的坑](#会踩的坑)第5条）。

证据在transcript里。`~/.claude/projects/<项目文件夹>/<会话id>.jsonl`里第一个`prompt_snapshot`附件，存着实际发出去的系统提示词各块，身份句和服务端加的部分不在其中：

```
jq -rn 'first(inputs | select(.type == "attachment" and .attachment.type == "prompt_snapshot"))
        | .attachment.systemPrompt | to_entries[] | "\(.key)  \(.value | length)  \(.value[0:60] | gsub("\n"; " "))"' \
  ~/.claude/projects/<项目文件夹>/<会话id>.jsonl
```

你的`prompt.md`应该排在最前，除非有shared段（Claude Code自己的或者别的插件的）排在它前面；Desktop里最后一块应该是你的`append.md`。别去问模型它的系统提示词写了什么：它照着预期回答的时候，和照着手里真有的东西回答一样流利。

更多见[docs/verify.md](docs/verify.md)；出了问题看[docs/troubleshooting.md](docs/troubleshooting.md)。

---

## 模型还会收到什么

souffleur换的是主体和Desktop的追加段，请求里其余的部分都不碰：

1. **billing header和身份句**。故意留着：用订阅登录时，服务端靠它们认出请求来自Claude Code。改掉它们，轻则请求被拒，重则被当成拿订阅跑第三方工具。它们只交代这是什么程序，不规定怎么做事。
2. **引擎的其余各段**：记忆规则、环境，以及会话离不开的那些机制（background job、focus view、发消息的工具等等），留着让会话照常运转。`drop-sections`去掉你列出来的那些。
3. **别的插件在`prompt.compose`里加的段**。`/souffleur status`会列出它们；哪一段看起来像另一个mod放进来的第二份主体，它会提醒你。
4. **compose之后才加的部分**：在场工具的说明，以及宿主的追加段，即VS Code扩展那段，和没被shim换掉时Desktop那段。
5. **CLAUDE.md和记忆索引**，在第一条消息里。
6. **工具定义**，带着Claude Code和你的MCP服务器写的说明。
7. **MCP服务器的instructions**、skills列表、deferred工具名单和环境说明，在下一条消息里。
8. **对话里的system reminder**，output style的说明也在其中。
9. **服务端加的块**：工具调用的格式说明，以及Desktop内置的浏览器、computer-use、模拟器工具在场时带出来的一段安全规则。本机上任何办法都碰不到它们。

---

## 会踩的坑

1. **Desktop一升级，就有一场会话没有shim**。每次CLI升级都是一个新的版本目录。SessionStart hook在会话认领CLI时触发，Desktop预热CLI时不触发，所以新版本打开的第一场会话不经过shim，由它的hook装上。这场的报告写`installed`。这一场已经换上了你的主体，追加段从下一场开始换。
2. **预热的spare**。Desktop总会提前起好一个CLI。如果它起在安装完成之前，认领它的那场会话同样不经过shim，报告写`spare`；再下一场就经过了。退出再重开Desktop会换掉这个spare。
3. **`--args-from-env`**。Desktop可以把CLI的参数放进`CLAUDE_CODE_ARGS_FROM_ENV`，不走argv；在19.9903.1里，只有一个服务端开关还关着它。两种方式shim都认。哪天Desktop换了第三种起法，shim会一路放行，`/souffleur status`会警告说没认出这种起法。
4. **改动只对新会话生效**。会话一直重发第一次请求时录下的系统提示词，所以改了`prompt.md`或`drop-sections`，已经开着的会话要到下一次压缩才换上。`append.md`、`subagent-append.md`和`drop-servers`在Desktop每发一条消息时现读，实际上就是下一场Desktop会话生效；但让CLI用上`subagent-append.md`的那个环境变量在CLI进程启动时就定了，所以新建的这个文件从下一个新起的进程开始生效。`off`每条消息都重新检查，已经在跑的CLI也能收到。
5. **guard**。用Team或Enterprise账号`/login`，或者机器上有managed settings、`managed-mcp.json`时，内置guard `sec-default@builtin`会跳过用户mod的`prompt.compose`。主体换不了；shim由命令hook安装，照样有效。`--safe-mode`、`--bare`、`disableAllHooks`和没信任过的文件夹都会让mod不加载；`disableAllHooks`连SessionStart hook也一起停掉。
6. **卸了插件，shim还在**。shim住在Desktop的版本目录里，不在插件里；而`claude plugin uninstall`会删掉插件的数据目录，二进制就在那里。先`/souffleur desktop off`，再从每个装过的Desktop版本各开一场会话，或者跑一次`souffleur uninstall`。插件已经卸了的话，从release zip的`dist/`里拿出对应本机的二进制，改名为`souffleur`（叫别的名字它会把自己当成shim），再跑`souffleur uninstall`；或者`touch ~/.claude/souffleur/off`让shim一路放行。
7. **写在Claude Code设置里的`SOUFFLEUR_DIR`到不了shim**。Desktop用它自己的环境起shim。要么把变量放在Desktop启动的地方，要么哪里都不设；shim读的目录和会话不一样时，`/souffleur status`会说出来。
8. **一个版本老被还原，hook就不再修它**。如果有东西一次又一次把Desktop的文件放回原样，同一个版本7天内的第三次重新安装就不再进行，报告写`gave-up`。同一步连续失败三次也会让它停手。跑一次`/souffleur desktop on`，它就会再试。
9. **`$.fs.remove`要Claude Code 2.1.345**。更早的版本里，`/souffleur on`和`/souffleur desktop on|off`删不掉该删的文件，会把要跑的`rm`命令打印出来。
10. **SSH远端要手动**。Desktop每升级一次，就在远端再跑一次`souffleur install`。重连不会盖掉：Desktop只看CLI文件在不在。实测里远端的SessionStart hook也跑了，但它在远端只写报告、不安装，所以手动这一步省不掉。
11. **App Management**。从终端跑`souffleur install`和`uninstall`，要先在“系统设置 › 隐私与安全性 › App管理（App Management）”里放行这个终端App。实测里Desktop起的会话写得进去。
12. **重签过的CLI**可能让macOS再问一次桌面、文稿这类受保护文件夹的访问权限。
13. **Desktop那段会变**。你的`append.md`不会跟着上游改。`originals/`里冒出新文件（按Desktop发来内容的sha命名）是最早的信号；拿`originals/latest.md`和你当初的底稿diff一下。
14. **不支持Windows**。没有Windows版的二进制，hook命令也要一个POSIX `sh`：在Git Bash下`launch.sh`直接安静退出，没有Git Bash时Claude Code用PowerShell跑hook。

---

## 测试

```
go test ./...                    # Go 1.27.5，只用标准库
claude plugin test plugin        # mod
sh scripts/test-launch.sh        # launch.sh
sh scripts/test-release.sh       # release.sh
sh scripts/test-manifest.sh      # hooks.json的结构（要装jq）
```

在macOS 27 arm64、Go 1.27.5和Claude Code 2.1.332上：

| 测试 | 数量 | 守的是什么 |
| :- | :- | :- |
| `internal/config` | 5个测试 | `SOUFFLEUR_DIR`（绝对路径、`~/`、不认相对路径），遇到FIFO不会卡住、有大小上限的读取函数，`schema`文件，以及读取函数拒读的`schema`当作不存在 |
| `internal/marker` | 1个测试 | marker写出再读回，以及它的五种状态 |
| `internal/proc` | 6个测试，11个子测试 | `ps`和`/proc`的解析，越过shell往上找 |
| `internal/shim` | 58个测试，6个子测试 | 早期shim测试集分成26节的79条断言；和早期shim输出逐字节对照的golden帧；角色规则、每条路径上的marker、schema、默认关的subagent开关、日志、originals上限；以及进程拓扑：CLI沿用shim的pid，SIGKILL之后不留进程，filter扛得住发给整个进程组的信号、CLI一走它也走，`off`和`schema`每条消息现读，读配置永远不卡，多个进程在同一把锁下轮转日志，等这把锁500 ms还没等到的shim不带锁直接追加，不让会话卡住 |
| `internal/hook` | 33个测试，92个子测试 | 各种进程链（终端、VS Code、Desktop、SSH、Desktop里再起的`claude`、预热的spare）、marker的几种状态和目录核对、按设计顺序的每一种action、只自动升级到严格更新的版本、退避和7天窗口、25秒期限和临时报告、清理；它写出的报告和mod测试共用的样本逐项对照；以及编出来的二进制端到端跑，stdout和stderr一个字都不能漏，终端路径不超过50 ms |
| `internal/install` | 68个测试，55个子测试 | 安装、升级、接管、卸载；每一步在改动之后依次失败，看回滚；任何一步被杀之后能恢复；被放回原样的和坏掉的bundle（shim旁边没有真CLI，有没有记录都算）、损坏的和保留的备份、还原时绝不重建已删的版本目录、清理旧备份，以及Desktop自己的目录以外不认目标；跨进程的锁和期限；`status`（marker的每种状态、每种action都用文字说清）和`doctor`；E7 |
| mod | 114个测试 | 会话判定规则和Desktop兜底、主体和`drop-sections`、段的顺序、读配置、记录及其清理、每一个`/souffleur`子命令、status的文字，喂进去的报告和hook实际写出的一模一样 |
| `launch.sh` | 43项检查 | 安静、二进制失败也退出0、拷贝和旧build清理、时钟错乱、别的会话同时清理、各种拒绝情形 |
| `release.sh` | 14项检查 | 未提交和未跟踪的文件永远进不了zip、各种拒绝情形、打包失败时工作区保持原样 |
| `hooks.json` | 13项检查 | SessionStart hook放在`"hooks"`这一层里、和`"modules"`并列，matcher、命令和timeout都对；拒绝没有这一层包裹的写法（`claude plugin validate`照样放行，Claude Code却会悄悄丢掉它），另外十一种错误写法也拒绝，其中包括根本不是JSON的文件 |

Go测试一共171个，连同子测试335个；install里有一个测试是锁测试用的辅助进程，单独跑时会自己跳过。

E7（`TestEndToEndOnARealBundle`）先编一个替身CLI，用真的`codesign`连同hardened runtime和entitlements签好一个bundle。它先要求第1步拒绝这个ad hoc签名的替身，不把它当原件。然后安装，检查封印，确认CLI经shim照样能起、entitlements和hardened runtime都在；升级；卸载，要求版本目录里每个文件都和安装前逐字节相同。接着故意让`record`这一步在bundle重签之后失败，要求回滚还原出同样的字节；再用四种方式把目录弄成半途状态（swap之后被杀、原件被放回记录底下、`claude.real`被别的工具挪回去并重签、卸载还原到一半被杀），要求安装和卸载把每个字节都还回来；最后弄坏备份，要求卸载绕开它、下一次安装换掉它。Linux上换成改名布局的端到端测试。

CI在macOS和Linux上跑`go vet`和`go test -race`，加上`launch.sh`和`release.sh`的检查、`hooks.json`的检查、用npm上的Claude Code 2.1.332跑`claude plugin validate`和`claude plugin test`、交叉编译和打包，以及shellcheck。发布流程在重新打包之前，先在打tag的提交上把这些检查再跑一遍。

---

## 关于名字

souffleur是剧场里的提词人：藏在舞台前沿那个带罩子的提词箱里，摊开剧本，用观众听不见的声音给演员递下一句词。prompt说的本来就是这件事，从箱子里递出去的那一句。shim守的也是这个位置，蹲在Desktop和演员之间，台词必经的那一处。

从这个形状里还能读出两件事。

提词人从不上台。观众看见的是演员，听见的是戏，箱子一直暗着。souffleur换的是台词，演员还是原来那位：型号、工具，以及它被赋予的那句身份句，都留在原处。

提词人也不写戏。词来自摊在台口的剧本，箱子里的人只管让它们准时送到、递给对的人。这里的剧本是`prompt.md`和`append.md`，执笔的是你。

## 致谢

架构讨论：Claude Fable 5.2；工程实现：Claude Opus 5.5（Anthropic），与VII-Cae（VII）结对完成；VII-Cae负责方向。

## 未验证的路线

以下为未验证方法，具体不予说明，可以自行测试。

1. mod可以在`tool.offer`里把内置工具从模型的工具表中藏起来，再注册一个自己的工具，用`$.tool.call`转调原来那个。
2. `http.fetch`钩子可以改写引擎发给模型的请求体。

## 许可

MIT © 2026 VII-Cae (VII)。
