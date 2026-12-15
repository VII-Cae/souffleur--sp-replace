# souffleur

![souffleur：把Claude Code的系统提示词换成你自己的，终端、VS Code和Desktop都能换](docs/images/cover.png)

把Claude Code系统提示词的主体换成你自己写的文字，终端、background session、VS Code和Desktop都生效。MIT。

[English →](README.md)

一个插件，管两件事：

1. **mod**管主体。它挂在`prompt.compose`上，也就是Claude Code拼装自己那几段的地方，把规定“怎么做事”的主体段换成你的`prompt.md`。Claude Code拼出来的其余部分都留着（记忆、环境，以及background job、focus view这类会话机制），会话照样知道工作目录、日期、型号和你的记忆文件。别的插件加的段也留着。mod还会把一个可选的`websearch.md`拼在每一次内置WebSearch调用的搜索词前面。
2. **shim**管Desktop。Desktop在mod跑完之后，经CLI的stdin再追加一大段自己的说明（实测的几个版本都在两万字符以上）。shim守在Desktop原本放CLI的位置：先起一个小小的filter，逐行改写这条stdin，把那一段换成你的`append.md`；再exec真正的CLI，让CLI接着用Desktop起的那个进程。它由SessionStart hook安装，前提是你先点头同意。

| 入口 | 机制 | 验证方式 |
| :- | :- | :- |
| Desktop的Code tab（macOS） | mod＋shim | 真会话 |
| Desktop SSH session（Linux远端） | shim在远端手动装（`souffleur install`）；mod随远端装的插件 | 真会话（一场，连的是一台Linux虚拟机） |
| Desktop里的subagent | shim设`appendSubagentSystemPrompt` | 真会话；这个字段没有公开文档，算实验性 |
| WebSearch里的小模型 | mod把`websearch.md`拼在搜索词前面，所有会话都算 | 假API |
| 终端里的交互式CLI | mod | 真会话 |
| background session（`--bg`、agent view） | mod | 真会话 |
| VS Code扩展 | mod（扩展自己追加的那段保留） | 真会话 |
| JetBrains | mod（插件在IDE的终端里起CLI） | 没测过（没在真IDE里跑过） |
| `-p`、Agent SDK | 用它们自带的`--system-prompt`和`system_prompt`，主体不动（`websearch.md`照样生效） | `-p`真会话；Agent SDK加载本插件的情形没测过 |

`真会话`指真实会话的transcript里看到了结果：`prompt_snapshot`里是换过的文字（`-p`则是提示词原样没动）。`假API`指真CLI对着本地的一个假API跑，由它代替模型，能看到请求里带了什么，看不到模型怎么回答；WebSearch的前缀就是这样查的，没接过真的搜索模型。`没测过`指没有在真实的客户端里跑过。[docs/versions.md](docs/versions.md)列出了每一项检查用的是哪个build、只对着假API跑过的路径（预热的CLI被认领、会话中途改`off`和`schema`、CLI被SIGKILL），以及还没做完的事：真Desktop上由hook做的全新安装，和在现行build上重跑终端、background、VS Code、SSH、subagent的检查。

够不着的：

1. 云端会话：claude.ai/code、手机App、Cowork（Pro、Max、Ultra从2026-10-06起新任务只在云端跑）、cloud scheduled tasks、Claude Tag。
2. 请求离开本机之后服务端加上的块。
3. 最上面的billing header和身份句。故意不动：订阅登录靠它们。
4. 内置subagent自己的提示词，只能往后追加，换不掉。
5. Desktop的Linux版（beta），以及macOS或Windows的SSH远端。
6. Windows。

```
claude plugin marketplace add VII-Cae/souffleur--sp-replace
claude plugin install souffleur@souffleur
mkdir -p ~/.claude/souffleur && $EDITOR ~/.claude/souffleur/prompt.md
# Desktop（macOS），要换它的追加段：同时写好~/.claude/souffleur/append.md，然后在Code会话里跑
# /souffleur desktop on（这一步会改动Desktop的CLI文件，并对它重新做ad hoc签名）
```

然后开一场新会话，跑`/souffleur status`。在Desktop上，跑过`desktop on`之后要再开两场新会话才看结果：第一场装shim，自己不经过shim。

---

## 问题

模型收到的系统提示词分五层：

1. **billing header和身份句**：`You are Claude Code, Anthropic's official CLI for Claude.`，或者SDK下的两种说法。写死在CLI里。
2. **引擎拼出来的各段**。引擎指Claude Code里组装系统提示词的那部分。先是主体，规定怎么做事：什么时候先确认再动手、怎么写代码、怎么回答（短布局里只有一段`lean_body`，`/souffleur status`里显示为`layout lean`；完整布局里是`intro`到`tone`六段）。后面跟着会话机制：记忆规则、环境（工作目录、日期、型号），以及这场会话用得上的其他部分，比如background job、focus view。
3. **条件小段**：CLI在这些段之后按当前在场的工具补上几段。
4. **宿主追加的一段**：Desktop这段讲它自己的功能，开新会话、任务清单、浏览器、预览、模拟器。VS Code扩展也会加一段自己的。
5. **服务端加的部分**：请求到达之后才加上。

官方给的路：

1. `--system-prompt`和`--system-prompt-file`替换CLI和`-p`的第2层；Agent SDK的`system_prompt`最后也变成这两个旗标。整份替换会把记忆段和环境段一起换掉，得自己补回来。
2. `--agent`（或者`agent`设置）整份替换，会话之后以那个agent的身份运行。
3. 自定义output style只去掉写代码那部分说明，而且只在完整布局里去掉（短布局没有这一节，style在那里什么都去不掉）；style自己的文字随每个请求发送。

Desktop和VS Code都是自己起CLI，没有地方加旗标，也没有哪个设置能只换主体、保留其余各段（`agent`设置会整份换掉）。要求Desktop和VS Code支持自定义系统提示词的issue（[#60652](https://github.com/anthropics/claude-code/issues/60652)、[#91236](https://github.com/anthropics/claude-code/issues/91236)）被bot以长期无动静为由按stale关掉，没有维护者答复。

mod在每个加载插件的入口都碰得到第2层，除非有guard把它跳过（见[会踩的坑](#会踩的坑)第6条）。`prompt.compose`是官方的扩展点，没有给CLI打补丁，所以CLI升级以后它照样有效，前提是引擎的主体段id没变；引擎给某个主体段改了名，那一段会跟在你的文字后面一起发出。第4层它碰不到：Desktop那段经stdin以`appendSystemPrompt`送来，compose之后才接上。能下手的地方只剩Desktop和CLI之间那条流。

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

1. **mod**（`plugin/hooks/register.ts`）拿掉引擎的主体（`lean_body`，或者`intro`、`system`、`doing_tasks`、`actions`、`tools`、`tone`），再加上你在`drop-sections`里列出的引擎段，然后把`prompt.md`作为一段`scope: "session"`放进去，位置在缓存边界之后。其余各段都留着，引擎的和别的插件的一样。shared段（`scope: "shared"`：排在缓存边界之前，所有会话都相同）仍排在它前面，否则引擎会跳过这个hook。它只在有人在用的会话里换。引擎报了surface（渲染提示词时已经有客户端attach：终端、background、VS Code，以及大多数Desktop会话）的，一律换。Desktop会话也可能不报surface（从预热的CLI领来的，或者由别的会话启动的）：这时要同时满足entrypoint是`claude-desktop`、CLI的环境里没有设`CLAUDECODE`、这场会话的hook报告没有说这个CLI是别的程序，才换。Desktop起自己的CLI时不设`CLAUDECODE`，而Claude Code会给会话里运行的命令设上它，所以Desktop会话的Bash工具里再起的`claude -p`直接放行。`-p`、Agent SDK和进程内的teammate一律放行。一个`tool.call` hook把`websearch.md`拼在每次WebSearch的搜索词前面。mod不起进程，也不联网。
2. **shim**是同一个Go二进制，放在Desktop的CLI路径上，真CLI改名成旁边的`claude.real`。遇到stream-json会话，它先在Desktop的stdin上起一个filter（还是它自己的二进制，带`SOUFFLEUR_FILTER=1`），把filter那条pipe接成自己的stdin，然后exec `claude.real`。CLI沿用Desktop起的pid，所以Desktop的信号直接落到它身上，它的退出状态也直接交给Desktop。filter逐行转发stdin。只有提到它关心的字段名的行才解析，只改`initialize`、`claim_session`、`mcp_set_servers`三种消息：追加段换成`append.md`，原文里“会话是fork出来的”“会话由别的会话启动”那几节原样接在后面。其余每一行一个字节都不碰，任何一步出错都把这一行原样转发，每遇到这三种消息都重新看一眼`off`。stdin结束或者CLI没了，filter就退出。不是stream-json会话的调用，直接exec真CLI。
3. **hook**是一个SessionStart命令hook。`launch.sh`把本平台的二进制拷进插件的数据目录，跑`souffleur hook`：沿进程树越过shell往上找到CLI，按路径认出是哪种：版本目录里的CLI，或者Desktop的`claude-code-fixed`副本，后者会映射回这份副本当初复制自的那个版本目录。不在Desktop里，就写一份报告退出，不超过几十毫秒（真实的终端和`-p`会话里是11到14 ms，VS Code里是55 ms）。在Desktop里，你跑过`/souffleur desktop on`之后，它把shim装进那个版本目录，或者把shim升级到严格更新的版本（同一个版本号、另一个提交的shim它不动，只报告，要用`souffleur install`手动换），或者在`/souffleur desktop off`之后还原。它一个字都不打印（SessionStart hook的stdout会变成模型的上下文），永远退出0；安装到第25秒就收手，让慢的步骤赶在本插件`hooks.json`给这个hook设的30秒超时之前回滚（Claude Code自己给命令hook的默认超时是600秒）。同一步用同一个souffleur build、CLI文件大小也没变，连续失败三次，或者同一个版本7天内要第三次重新安装，它就不再尝试，并告诉你怎么让它再试；换了build就从零重新计数。
4. **marker**：shim在每条路径上都往真CLI的环境里写`SOUFFLEUR_SHIM`（`v`、`build`、`mode`、`why`、`pid`、`schema`、`dir`）。Desktop会话的Bash工具里再起的`claude`会继承它，所以只有`pid`等于这个CLI自己的pid时才算数；shim exec出来的CLI永远满足这一条。`dir`是shim所读配置目录的哈希，hook凭它看出两边读的是不是同一个目录。
5. **安装**：先拿版本目录记录文件旁边的那把锁，确认`claude`是大于50 MB、带team identifier签名的Mach-O文件；这个版本已有校验通过的备份就留着用，没有就把整个`claude.app`克隆一份、写下每个文件的sha256清单；读出entitlements，把`claude`克隆成`claude.real`，放进bundle旁边的`claude.staged/`文件夹（只用普通的mkdir建这一级，所以Desktop中途删掉的版本目录不会被建回来，安装会失败），用这些entitlements加hardened runtime做ad hoc签名；签好的shim放在它旁边，带`--version`跑一次当preflight；然后把两个一起挪进bundle，重签整个bundle并用`codesign -v --deep --strict`校验。挪进去之前bundle里一个字节都不动，因为公证过的bundle里多出文件，macOS会判它已损坏。在Desktop目录的一份副本上，对Anthropic原版的CLI 2.1.345手动安装一次，用了6.6秒。任何一步失败都回滚。卸载时，有校验通过的备份就按备份逐个文件还原，再对照清单检查一遍；没有这样的备份（接管自早期工具的shim，或者备份已损坏）就把`claude.real`挪回去再重新签名。

为什么要重签`claude.real`：Anthropic的签名把CLI封在交付时的那个bundle里、作为它的主程序，装shim恰好改动了这个bundle。实测中，带Anthropic签名的CLI挪到bundle外面跑，或者当一个复制出来的bundle的主程序跑，一启动就被杀掉；不过当时用的二进制来自一个被改动过的目录，没有在干净的副本上重测。用原件的entitlements加hardened runtime重新做ad hoc签名，是验证过能跑的布局。

Desktop起每个CLI都要经过`Contents/Helpers/disclaimer`，于是macOS把CLI本身当作responsible process，不算在Claude.app头上。实测里，SessionStart hook和这样起来的会话里的进程照样能在Desktop的版本目录里新建、改名、删除文件；launchd起的任务不行，终端要先在App Management里放行。

hook在每场会话开始时以你的身份跑一个本机二进制。它只用Go标准库，从本仓库编出来，发布流程按可复现来设计：`scripts/release.sh`在这个提交的干净worktree里打包插件zip，未提交的文件一个都进不去，再把sha256写进`.claude-plugin/marketplace.json`，Claude Code安装前会核对它。打tag之后，发布工作流配置为先跑完整套CI，再重新打包，sha256对不上就拒绝发布。

更多见[docs/how-it-works.md](docs/how-it-works.md)；各部件之间的约定在[docs/design.md](docs/design.md)。

---

## 安装

Claude Code 2.1.332或更高。macOS（arm64、amd64）或Linux（arm64、amd64）；两个arm64的build跑过，分别在一台Mac和一台Linux虚拟机里，两个amd64的build只编译过。Claude Code低于2.1.345时，`/souffleur on`和`/souffleur desktop on|off`删不掉它们要删的文件，会把要手敲的`rm`命令打印出来（见[会踩的坑](#会踩的坑)第10条）。

```
claude plugin marketplace add VII-Cae/souffleur--sp-replace
claude plugin install souffleur@souffleur
```

终端、background session、VS Code和Desktop的Code tab读的是同一套插件，这一步全部覆盖。JetBrains在IDE的终端里起CLI，按理和终端会话一样，但没有测过。把文字放好（见下），开新会话。

要换Desktop的追加段，先写好`append.md`（见配置；没有`append.md`，Desktop的追加段原样保留），然后在Desktop的Code会话里跑一次：

```
/souffleur desktop on
```

这一步会改动Desktop自己的CLI文件：shim取代它的位置，Desktop的CLI重新做ad hoc签名（见[原理](#原理)第5条）。命令本身只建一个`consent`文件；下一场Desktop会话的hook才做安装，装进那场会话的CLI所属的版本目录。那一场本身，有时连同再下一场，仍然不经过shim，所以要再开两场新会话才看结果（见[会踩的坑](#会踩的坑)第1、2条）。

Desktop经SSH连的Linux远端上，Desktop可能不跑插件hook，所以那边的hook只写报告。在远端手动装，每个Desktop版本装一次（步骤见[docs/surfaces.md](docs/surfaces.md#desktop-ssh-session-linux-host)）：

```
souffleur install
```

卸载按这个顺序：

1. 在Desktop会话里跑`/souffleur desktop off`。它会删掉`consent`，不然下一场Desktop会话又会把shim装回去。
2. 开一场新的Desktop会话。它的hook把这场会话所用版本的CLI还原。Desktop只启动当前版本，旧版本目录里的shim还留着，用`souffleur uninstall`清掉（二进制怎么找见[docs/verify.md](docs/verify.md#from-a-terminal)；终端要有App Management权限）。
3. `claude plugin uninstall souffleur@souffleur`。`~/.claude/souffleur`会留下。

顺序不能反，原因见[会踩的坑](#会踩的坑)第7条。

在终端里，这个二进制接受`install [path]`、`uninstall [path]`、`status`、`doctor`、`version`和`help`；它放在哪里，见[docs/verify.md](docs/verify.md#from-a-terminal)。

从源码：`sh scripts/build.sh`（Go 1.27.5，即`scripts/go-version`里写的版本）把四个二进制和`BUILD`放进`plugin/dist/`，`claude --plugin-dir ./plugin`在这一场会话里加载插件。

## 配置

所有文件放在同一个目录：`$SOUFFLEUR_DIR`是绝对路径时用它（开头的`~/`按你的home目录展开，其他相对路径一律不认），否则是`~/.claude/souffleur`。插件自己的目录每次更新都会换，所以那里什么都不放。

Desktop的shim只能从Desktop自己启动时的环境里看到`SOUFFLEUR_DIR`（macOS上用`launchctl setenv`，然后重开Desktop）。只写在Claude Code的设置里，mod和hook看得到，shim看不到，两边就读了不同的目录；真出现这种情况，`/souffleur status`会指出来。不设这个变量，就没有这个问题。

会话里的`/souffleur`接受`status`（默认）、`on`、`off`、`desktop on`、`desktop off`和`help`。

| 文件 | 谁读 | 作用 |
| :- | :- | :- |
| `prompt.md` | mod | 新的主体。不存在、读不出或只有空白：Claude Code自己的提示词原样发出。 |
| `drop-sections` | mod | 可选。除了主体之外还要去掉的引擎段id，一行一个，`#`后面是注释。每一行必须与某个id完全相同：引擎的id不含冒号，id里带冒号的段属于别的插件，永远不会被去掉。 |
| `websearch.md` | mod | 可选。有内容时，把这段文字（去掉首尾空白，后面接一个空行）拼在每一次内置WebSearch调用的搜索词前面，所有会话都算，`-p`、Agent SDK和subagent也在内，这些会话的提示词其余部分照旧不动（subagent里的WebSearch没试过）。WebSearch会把搜索词交给一个小模型去搜、写摘要，搜索词是mod够得着的、这个小模型提示词里唯一的部分；小模型自己的系统提示词还在。文件没有专门的长度上限，而WebSearch的结果上限是100,000字符，所以要写短。每次调用都现读，改了立刻生效。不存在、只有空白、读不出，或者`off`存在：搜索词原样；搜索词本身是空白的、或者已经以这段文字开头的，也原样。MCP的搜索工具不受影响。回到模型眼前的是什么，见[模型还会收到什么](#模型还会收到什么)第6条。 |
| `append.md` | shim | 替换Desktop的追加段。有内容就替换；只有空白就删掉，但属于本场会话的那几节照样带过去；不存在就不动。 |
| `subagent-append.md` | shim | 实验性。有内容时设成`appendSubagentSystemPrompt`，并给CLI设`CLAUDE_CODE_ENABLE_APPEND_SUBAGENT_PROMPT=1`，Desktop已经设过的除外。 |
| `drop-servers` | shim | 实验性。一行一个MCP服务器名，`#`后面是注释；从Desktop交给CLI的服务器名单里拿掉。比较时转小写，凡是不属于字母、组合附加符号和数字（不限文字）的字符都当`_`。 |
| `off` | 全部 | 存在时一切原样放行：mod发出Claude Code自己的提示词、不动WebSearch的搜索词，shim把每一行原样转发（每条消息都重新检查，所以已经在跑的CLI也听它的），hook什么都不装、不升级，但`/souffleur desktop off`之后照样还原。`/souffleur off`建它，`/souffleur on`删它。 |
| `consent` | hook | `/souffleur desktop on`建的。有它，hook才往Desktop里装。 |
| `uninstall` | hook | `/souffleur desktop off`建的，同时删掉`consent`。每个Desktop版本的下一场会话把自己的CLI还原，有`off`也一样；全部还原完，这个文件自己消失。 |
| `schema` | shim、hook | 一个整数，`1`。不存在或空白都当`1`。更大的数，或者内容不是一个整数：shim放行，hook不安装也不升级。 |

每个文件只有在它是不超过4 MiB的普通文件时才读，开头的BOM去掉。别的东西（FIFO、目录、更大的文件）一律不读，所以放错的文件永远卡不住会话：shim把它当不存在，mod把它算作读不出来，并在`/souffleur status`里说明。文件请用UTF-8写：不是合法UTF-8的`append.md`，shim当作不存在。

souffleur自己写`state/`（会话报告和compose记录各留200份：当前会话的那份，加上最新的199份；`installs.jsonl`，每次安装、升级、卸载或失败一行；`heal/`，hook对每个Desktop版本的退避状态；`originals/<版本>-<hash>/`，Desktop bundle逐字节的备份，每个版本目录一份）、`log/shim.log`和`log/shim.jsonl`（超过1 MiB轮转）、`originals/`（Desktop发来的原文，留最新50份）。安装锁不在这里，它放在每个版本目录旁边。[examples/](examples/)里有中性的`prompt.md`和`append.md`，可以拿来改。

想从Desktop的原文改起：装好shim、先不放`append.md`，每场会话都会把Desktop发来的那段存成`originals/latest.md`。复制成`append.md`再改。删掉开新会话、任务清单、浏览器、预览、模拟器那几部分说明，工具还在，模型却不知道该怎么用了。

除了主体还想去掉别的段，就把引擎段的id写进`drop-sections`。每场会话的compose记录`state/compose/<会话id>.json`在`sections`里列出了这场会话拼出来的全部id；mod认得的所有id见[docs/how-it-works.md](docs/how-it-works.md#3-the-body-the-mod)。

## 验证

```
/souffleur status
```

它报告这一场会话的情况：`prompt.md`换上了没有、是哪种布局，没换的话为什么，还去掉了哪些段、哪些段跟着一起发出；hook做了什么决定，只要有错误信息就一并列出；这个CLI经不经过shim、是哪个build、什么mode；有`websearch.md`的话，再加上它的长度；以及shim日志的最新几行。命令能跑，但`Prompt`那一行说`prompt.compose`从没跑过，就是有guard（比如`sec-default@builtin`）在跳过mod（见[会踩的坑](#会踩的坑)第6条）。

`Prompt`那一行报告的是最近一次compose的结果，不一定是线程实际发出的东西。线程会一直沿用它第一次请求时记下的系统提示词，直到下一次压缩，所以会话中途改了`off`、`prompt.md`或`drop-sections`之后，status说的可能是一回事，线程发出的是另一回事；同一个进程里两次compose的结果不一致时，status会多出一行说明。实际发出了什么，看下面的transcript。

`~/.claude/projects/<项目文件夹>/<会话id>.jsonl`（项目文件夹是工作目录里的`/`和`.`都换成`-`之后的样子）里第一个`prompt_snapshot`附件，把系统提示词分块列出来，身份句和服务端加的部分不在其中。线上传输时，Desktop的追加段是接在最后一个system块的末尾的，只有快照里才把它单独列成一块。

```
jq -rn 'first(inputs | select(.type == "attachment" and .attachment.type == "prompt_snapshot"))
        | .attachment.systemPrompt | to_entries[] | "\(.key)  \(.value | length)  \(.value[0:60] | gsub("\n"; " "))"' \
  ~/.claude/projects/<项目文件夹>/<会话id>.jsonl
```

你的`prompt.md`应该排在最前，除非有shared段（所有会话都相同的段，Claude Code自己的或者别的插件的）排在它前面；Desktop里最后一块应该是你的`append.md`。要查`websearch.md`，就搜一次，看transcript里那条结果的开头：它以`Web search results for query: "`开头，你的文字就在这个query的最前面。别去问模型它的系统提示词写了什么：它照着预期回答的时候，和照着手里真有的东西回答一样流利。

更多见[docs/verify.md](docs/verify.md)；出了问题看[docs/troubleshooting.md](docs/troubleshooting.md)。

---

## 模型还会收到什么

souffleur换的是主体和Desktop的追加段，你写了`websearch.md`的话，还会把它拼在每次WebSearch的搜索词前面。请求里其余的部分都不碰：

1. **billing header和身份句**。故意留着：用订阅登录时，服务端靠它们认出请求来自Claude Code。改掉它们，请求可能被拒，也可能被当成拿订阅跑第三方工具。它们只交代这是什么程序，不规定怎么做事。
2. **引擎的其余各段**：记忆规则、环境，以及会话离不开的那些机制（background job、focus view、发消息的工具等等），留着让会话照常运转。`drop-sections`去掉你列出来的那些。
3. **别的插件在`prompt.compose`里加的段**。`/souffleur status`会列出它们；哪一段看起来像另一个mod放进来的第二份主体，它会提醒你。
4. **compose之后才加的部分**：在场工具的说明，以及宿主的追加段，即VS Code扩展那段，和没被shim换掉时Desktop那段。
5. **CLAUDE.md和记忆索引**，在第一条消息里。
6. **工具定义**，带着Claude Code和你的MCP服务器写的说明，以及工具结果。WebSearch的结果以实际发出的搜索词开头，所以主模型会在那里读到你的`websearch.md`；这次搜索的权限确认提示里也看得到它，别的PreToolUse hook看到的则是已经拼好的搜索词。
7. **MCP服务器的instructions**、skills列表、deferred工具名单和环境说明，在下一条消息里。
8. **对话里的system reminder**，以及在用的output style的文字，它随每个请求发送。
9. **服务端加的块**，内容改不了。其中一块是安全规则，Desktop内置的浏览器、computer-use、模拟器工具出现在工具表里时才会触发；用`drop-servers`把这些服务器去掉，它就不出现。

souffleur不碰的三样东西，2026年12月时的原文收在[docs/prompts/](docs/prompts/)里：服务端的安全块（第一节就是"Instruction source boundary"）、内置subagent各自的提示词，以及WebSearch发给搜索模型的那条请求。

---

## 会踩的坑

1. **Desktop一升级，就有一场会话没有shim**。每次CLI升级都是一个新的版本目录。SessionStart hook在会话认领CLI时触发，Desktop预热CLI时不触发，所以新版本打开的第一场会话不经过shim，由它的hook装上。这场的报告写`installed`。这一场已经换上了你的主体，追加段从下一场开始换。
2. **预热的spare**。Desktop总会提前起好一个CLI。如果它起在安装完成之前，认领它的那场会话同样不经过shim，报告写`spare`；再下一场就经过了，前提是Desktop按第3条说的那样退回去。退出再重开Desktop会换掉这个spare。
3. **Desktop的fixed-path副本**。Desktop 19.9903.1启动会话时，先试着用`claude-code`旁边`claude-code-fixed/a`或`b`里的CLI副本。shim装好之后，Desktop拿它复制出来的副本验签通不过，就改从版本目录起CLI（Desktop的`main.log`里是“Starting it from the install”），shim靠这条退路生效。Desktop哪天改了这个退路，每一场会话都会报`spare`，没有一场经过shim。hook把shim装进这份副本当初复制自的那个版本目录。
4. **`--args-from-env`**。Desktop可以把CLI的参数放进`CLAUDE_CODE_ARGS_FROM_ENV`，不走argv；在19.9903.1里，只有一个服务端开关还关着它。两种方式shim都认。哪天Desktop换了第三种起法，shim会一路放行，`/souffleur status`会警告说没认出这种起法。
5. **改动只对新会话生效**。会话一直重发第一次请求时录下的系统提示词，所以改了`prompt.md`、`drop-sections`或`off`，已经开着的会话要到下一次压缩才换上。`append.md`、`subagent-append.md`和`drop-servers`在Desktop每发一条消息时现读，实际上就是下一场Desktop会话生效；但让CLI用上`subagent-append.md`的那个环境变量在CLI进程启动时就定了，所以新建的这个文件从下一个新起的进程开始生效。shim每看到一条消息也都会重新检查`off`，所以已经在跑的CLI也能收到。`websearch.md`在每次WebSearch调用时现读，改了立刻生效，已经开着的会话也一样。
6. **guard**。用Team或Enterprise账号`/login`，或者机器上有managed settings、`managed-mcp.json`时，内置guard `sec-default@builtin`会跳过用户mod的`prompt.compose`。主体换不了；shim由命令hook安装，照样有效。`--safe-mode`、`--bare`、`disableAllHooks`和没信任过的文件夹都会让mod不加载；`disableAllHooks`连SessionStart hook也一起停掉。
7. **卸了插件，shim还在**。shim住在Desktop的版本目录里，不在插件里；而`claude plugin uninstall`会删掉插件的数据目录，二进制就在那里。所以先`/souffleur desktop off`，再开一场新的Desktop会话。单跑`souffleur uninstall`不够：`consent`还在，下一场Desktop会话又把shim装回去。插件已经卸了的话，从release zip的`dist/`里拿出对应本机的二进制，改名为`souffleur`（叫别的名字它会把自己当成shim），再跑`souffleur uninstall`；或者`touch ~/.claude/souffleur/off`让shim一路放行。
8. **写在Claude Code设置里的`SOUFFLEUR_DIR`到不了shim**。Desktop用它自己的环境起shim。要么把变量放在Desktop启动的地方，要么哪里都不设；shim读的目录和会话不一样时，`/souffleur status`会说出来。
9. **一个版本老被还原，hook就不再修它**。如果有东西一次又一次把Desktop的文件放回原样，同一个版本7天内的第三次重新安装就不再进行，报告写`gave-up`。同一步、同一个souffleur build、CLI文件大小也没变，连续失败三次也会让它停手；换了build就从零重新计数。跑一次`/souffleur desktop on`，它就会再试。
10. **`$.fs.remove`要Claude Code 2.1.345**。更早的版本里，`/souffleur on`和`/souffleur desktop on|off`删不掉该删的文件，会把要跑的`rm`命令打印出来。
11. **SSH远端要手动**。Desktop每升级一次，就在远端再跑一次`souffleur install`。试过的那一次重连里，Desktop只看CLI文件在不在，所以重连没有盖掉它。实测里远端的SessionStart hook也跑了，但它在远端只写报告、不安装，所以手动这一步省不掉。
12. **App Management**。从终端跑`souffleur install`和`uninstall`，要先在“系统设置 › 隐私与安全性 › App管理（App Management）”里放行这个终端App。实测里Desktop起的会话写得进去。
13. **重签过的CLI**换了一个签名，而macOS的权限是跟着程序的签名走的，所以它可能让macOS再问一次桌面、文稿这类受保护文件夹的访问权限。
14. **Desktop那段会变**。你的`append.md`不会跟着上游改。`originals/`里冒出新文件（按Desktop发来内容的sha命名）是最早的信号；拿`originals/latest.md`和你当初的底稿diff一下。
15. **不支持Windows**。没有Windows版的二进制，hook命令也要一个POSIX `sh`：在Git Bash下`launch.sh`直接安静退出，没有Git Bash时Claude Code用PowerShell跑hook。

---

## 测试

```
go test ./...                    # Go 1.27.5，只用标准库
claude plugin test plugin        # mod
sh scripts/test-launch.sh        # launch.sh
sh scripts/test-release.sh       # release.sh
sh scripts/test-manifest.sh      # hooks.json的结构（要装jq）
```

在macOS 27 arm64、Go 1.27.5（带`-race`）和Claude Code 2.1.332上：

| 测试 | 数量 | 守的是什么 |
| :- | :- | :- |
| `internal/config` | 5个测试 | `SOUFFLEUR_DIR`（绝对路径、`~/`、不认相对路径），遇到FIFO不会卡住、有大小上限的读取函数，`schema`文件，以及读取函数拒读的`schema`当作不存在 |
| `internal/marker` | 1个测试 | marker写出再读回，以及它的五种状态 |
| `internal/proc` | 6个测试，11个子测试 | `ps`和`/proc`的解析，越过shell往上找 |
| `internal/shim` | 60个测试，34个子测试 | 早期shim测试集分成26节的79条断言；和早期shim输出逐字节对照的golden帧；角色规则、每条路径上的marker、schema、默认关的subagent开关、日志、originals上限；从`CLAUDE_CODE_ARGS_FROM_ENV`读参数，与从argv读一样；以及进程拓扑：CLI沿用shim的pid，SIGKILL之后不留进程，filter扛得住发给整个进程组的信号、CLI一走它也走并且先写下自己的记录（Linux上也查过），`off`和`schema`每条消息现读，读配置永远不卡，多个进程在同一把锁下轮转日志，等这把锁500 ms还没等到的shim不带锁直接追加，不让会话卡住 |
| `internal/hook` | 36个测试，102个子测试 | 各种进程链（终端、VS Code、Desktop、Desktop的fixed-path副本、SSH、Desktop里再起的`claude`、预热的spare）、marker的几种状态和目录核对、按设计顺序的每一种action、只自动升级到严格更新的版本、按souffleur build计的退避和7天窗口、把hook看到的build交给install，让等过锁的那一次不去动已经变了的目标、25秒期限和临时报告、清理；它写出的报告和mod测试共用的样本逐项对照；以及编出来的二进制端到端跑，stdout和stderr一个字都不能漏，终端路径在替身进程链上不超过50 ms（真会话的报告里，终端是11到14 ms，VS Code是55 ms） |
| `internal/install` | 74个测试，59个子测试 | 安装、升级、接管、卸载；每一步在改动之后依次失败，看回滚；任何一步被杀之后能恢复；在bundle外面暂存、跑preflight；Desktop的fixed-path副本对应到它的版本目录；被放回原样的和坏掉的bundle（shim旁边没有真CLI，有没有记录都算）、损坏的和保留的备份、还原和暂存时绝不重建已删的版本目录、卸载清掉暂存的残留、清理旧备份，以及Desktop自己的目录以外不认目标；跨进程的锁和期限，以及等过锁的那一次；`status`（marker的每种状态、每种action都用文字说清）和`doctor`；E7 |
| mod | 152个测试 | 会话判定规则（先看surface，再看`CLAUDECODE`，最后看hook报告）、主体和`drop-sections`按完整id匹配（和引擎段同名的插件，它的段不会被删）、段的顺序、`websearch.md`（拼在搜索词前面，以及它不动的几种情形）、读配置、记录及其清理、每一个`/souffleur`子命令、status的文字，喂进去的报告和hook实际写出的一模一样 |
| `launch.sh` | 43项检查 | 安静、二进制失败也退出0、拷贝和旧build清理、时钟错乱、别的会话同时清理、各种拒绝情形 |
| `release.sh` | 14项检查 | 未提交和未跟踪的文件永远进不了zip、各种拒绝情形、打包失败时工作区保持原样 |
| `hooks.json` | 13项检查 | SessionStart hook放在`"hooks"`这一层里、和`"modules"`并列，matcher、命令和timeout都对；拒绝没有这一层包裹的写法（`claude plugin validate`照样放行，Claude Code却会悄悄丢掉它），另外十一种错误写法也拒绝，其中包括根本不是JSON的文件 |

Go测试一共182个，连同子测试388个；install里有一个测试是锁测试用的辅助进程，单独跑时会自己跳过。

E7（`TestEndToEndOnARealBundle`）先编一个替身CLI，用真的`codesign`连同hardened runtime和entitlements签好一个bundle。它先要求第1步拒绝这个ad hoc签名的替身，不把它当原件。然后安装（暂存的CLI和shim在bundle外面签名、试跑），检查封印，确认CLI经shim照样能起、entitlements和hardened runtime都在；升级；卸载，要求版本目录里每个文件都和安装前逐字节相同。接着故意让`record`这一步在bundle重签之后失败，要求回滚还原出同样的字节；再用四种方式把目录弄成半途状态（swap之后被杀、原件被放回记录底下、`claude.real`被别的工具挪回去并重签、卸载还原到一半被杀），要求安装和卸载把每个字节都还回来；最后弄坏备份，要求卸载绕开它、下一次安装换掉它。Linux上换成改名布局的端到端测试。

CI配置为在macOS和Linux上跑`go vet`和`go test -race`，加上`launch.sh`和`release.sh`的检查、`hooks.json`的检查、用npm上的Claude Code 2.1.332跑`claude plugin validate`和`claude plugin test`、交叉编译和打包，以及shellcheck；发布工作流则在打tag的提交上把这些检查再跑一遍，然后才重新打包。CI在GitHub的macOS（arm64）和Ubuntu（x86-64）机器上都已通过；发布工作流在GitHub的macOS机器上重建的v0.1.0 zip，和`scripts/release.sh`在本地打出的逐字节相同。上面的数字是在Mac上数的；Go测试在本地一台Linux arm64虚拟机里带`-race`也能通过。macOS amd64的二进制只做过交叉编译，从没执行过。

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
