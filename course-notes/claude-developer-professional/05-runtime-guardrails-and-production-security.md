# Course 5: Runtime Guardrails and Production Security (exam domain 11%, 9 lessons)

> <b>Sou</b>rce: <b>Skil</b>ljar "<b>Cla</b>ude <b>Certi</b>fied <b>Devel</b>oper – <b>Profes</b>sional <b>Pr</b>ep <b>Cour</b>ses", <b>cou</b>rse *<b>Runt</b>ime <b>Guard</b>rails <b>a</b>nd <b>Produ</b>ction <b>Secu</b>rity*. <b>Paraph</b>rased; <b>scri</b>pts <b>short</b>ened. <b>T</b>he <b>Cla</b>ude <b>T</b>ag <b>adm</b>in <b>gui</b>de <b>i</b>s <b>ve</b>ry <b>lo</b>ng (~60k <b>chara</b>cters); <b>i</b>ts <b>k</b>ey <b>cont</b>rols <b>a</b>re <b>summa</b>rized <b>he</b>re.

## Skip list: already in the Architect notes

| <b>Les</b>son | <b>Sa</b>me <b>a</b>s |
|---|---|
| <b>Hoo</b>ks (<b>Cla</b>ude <b>Co</b>de 101) | [<b>Archi</b>tect 06 §12](../claude-architect-path/06-claude-code-101.md#12-hooks) |
| MCP | [<b>Archi</b>tect 05 §9](../claude-architect-path/05-claude-platform-101.md#9-mcp-model-context-protocol-via-the-api) |

<b>Part</b>ial <b>over</b>lap: <b>permi</b>ssion <b>mod</b>es (<b>fo</b>ur <b>o</b>f <b>s</b>ix <b>cove</b>red <b>i</b>n [<b>Archi</b>tect 06 §2](../claude-architect-path/06-claude-code-101.md#2-how-claude-code-works)); `/code-review` <b>a</b>nd <b>di</b>ff <b>read</b>ing ([<b>Archi</b>tect 06 §7](../claude-architect-path/06-claude-code-101.md#7-code-review)); <b>mana</b>ged <b>sett</b>ings <b>int</b>ro ([<b>Archi</b>tect 10 §3](../claude-architect-path/10-deployment-architecture.md#3-corporate-proxy-configuration)).

## Table of contents

- [1. <b>Hoo</b>ks (<b>de</b>ep <b>di</b>ve)](#1-hooks-deep-dive)
- [2. <b>Hoo</b>ks <b>a</b>s <b>appr</b>oval <b>gat</b>es + <b>regul</b>ated <b>mana</b>ged <b>sett</b>ings](#2-hooks-as-approval-gates--regulated-managed-settings)
- [3. <b>Permi</b>ssion <b>mod</b>es (<b>a</b>ll <b>s</b>ix)](#3-permission-modes-all-six)
- [4. <b>Verif</b>ying <b>unsupe</b>rvised <b>ru</b>ns](#4-verifying-unsupervised-runs)
- [5. <b>Conne</b>ctors: <b>thr</b>ee <b>gat</b>es](#5-connectors-three-gates)
- [6. <b>Cla</b>ude <b>T</b>ag <b>adm</b>in <b>gui</b>de](#6-claude-tag-admin-guide)
- [7. <b>Multip</b>layer <b>age</b>nts](#7-multiplayer-agents)
- [<b>Qui</b>ck-<b>rec</b>all <b>summ</b>ary](#quick-recall-summary)

## 1. Hooks (deep dive)

CLAUDE.<b>m</b>d <b>i</b>s <b>a</b> **request**; <b>a</b> <b>ho</b>ok <b>i</b>s <b>a</b> **guarantee** ("<b>Cla</b>ude <b>c</b>an'<b>t</b> <b>sk</b>ip <b>i</b>t"). ~**30 hook events** <b>exi</b>st; <b>t</b>he <b>on</b>es <b>th</b>at <b>mat</b>ter:

| <b>Eve</b>nt | <b>U</b>se |
|---|---|
| **PreToolUse** | <b>Enforc</b>ement <b>primi</b>tive; <b>c</b>an <b>st</b>op <b>a</b> <b>ca</b>ll <b>bef</b>ore <b>i</b>t <b>ru</b>ns |
| **PostToolUse** | <b>Aft</b>er <b>a</b> <b>succe</b>ssful <b>ca</b>ll: <b>for</b>mat, <b>li</b>nt |
| **Stop** / **SubagentStop** | <b>Ref</b>use <b>t</b>o <b>e</b>nd <b>t</b>he <b>tu</b>rn <b>unt</b>il <b>a</b> <b>condi</b>tion <b>hol</b>ds |
| **PreCompact** / **PostCompact** | <b>Aro</b>und <b>compa</b>ction |
| **InstructionsLoaded** | <b>Wh</b>en CLAUDE.md/<b>ru</b>le <b>fil</b>es <b>lo</b>ad (<b>aud</b>it <b>wh</b>at <b>reac</b>hed <b>cont</b>ext) |
| **SessionStart** | <b>Pri</b>me <b>t</b>he <b>enviro</b>nment; `startup` <b>sou</b>rce = <b>fre</b>sh <b>sta</b>rts <b>on</b>ly |

- **Gotcha:** <b>t</b>o <b>r</b>e-<b>inj</b>ect <b>cont</b>ext <b>aft</b>er <b>compa</b>ction <b>u</b>se **SessionStart with the `compact` matcher**, <b>n</b>ot PostCompact (<b>on</b>ly SessionStart'<b>s</b> <b>out</b>put <b>ge</b>ts <b>ba</b>ck <b>in</b>to <b>t</b>he <b>conver</b>sation).
- **PreToolUse JSON decision** (<b>pri</b>nt JSON, <b>ex</b>it 0): `hookSpecificOutput.permissionDecision` = **`allow` | `deny` | `ask`** (<b>pl</b>us `defer`, <b>on</b>ly <b>f</b>or <b>n</b>on-<b>intera</b>ctive `-p` <b>ru</b>ns <b>whe</b>re <b>a</b> <b>cal</b>ler <b>pau</b>ses <b>a</b>nd <b>resu</b>mes <b>t</b>he <b>to</b>ol); `permissionDecisionReason`; **`updatedInput`** <b>rewr</b>ites <b>t</b>he <b>ca</b>ll (<b>e</b>.g. <b>red</b>act <b>a</b> `sk_live_` <b>sec</b>ret <b>a</b>nd <b>sti</b>ll <b>r</b>un <b>i</b>t). `updatedInput` **replaces the whole input object**: <b>ec</b>ho <b>uncha</b>nged <b>fie</b>lds.
- **Exit codes:** **0** = <b>succ</b>ess (JSON <b>o</b>n <b>std</b>out <b>par</b>sed; <b>pla</b>in <b>te</b>xt <b>igno</b>red <b>exc</b>ept <b>o</b>n **SessionStart, UserPromptSubmit, UserPromptExpansion**, <b>whe</b>re <b>i</b>t'<b>s</b> <b>add</b>ed <b>t</b>o <b>cont</b>ext). **2** = <b>bloc</b>king <b>err</b>or, <b>std</b>err <b>f</b>ed <b>t</b>o <b>Cla</b>ude. **Anything else (including 1) = non-blocking**: <b>log</b>ged, <b>Cla</b>ude <b>carr</b>ies <b>o</b>n. **Exit 1 does not block.**
- <b>Ex</b>it 2 <b>c</b>an <b>blo</b>ck **Stop** (<b>te</b>ll <b>Cla</b>ude <b>i</b>t'<b>s</b> <b>n</b>ot <b>do</b>ne). **PostToolUse is too late to stop the call** <b>b</b>ut <b>c</b>an <b>fe</b>ed <b>te</b>xt <b>ba</b>ck. **Notification and SessionStart ignore blocking.**
- <b>Matc</b>her <b>pic</b>ks <b>t</b>he <b>to</b>ol; <b>a</b>n <b>opti</b>onal **`if`** <b>cla</b>use <b>narr</b>ows <b>t</b>o <b>a</b> <b>spec</b>ific <b>comm</b>and.
- <b>Patt</b>erns: <b>gua</b>rd <b>too</b>ls (PreToolUse), <b>ga</b>te <b>t</b>he <b>tu</b>rn (<b>St</b>op), <b>pres</b>erve <b>sta</b>te <b>acr</b>oss <b>compa</b>ction (SessionStart `compact` <b>prin</b>ting <b>a</b> <b>summ</b>ary <b>o</b>f <b>work</b>ing <b>fil</b>es).

## 2. Hooks as approval gates + regulated managed settings

<b>Hoo</b>ks <b>c</b>an **allow, ask, or block**; <b>wh</b>en <b>t</b>he <b>appr</b>over <b>i</b>s <b>some</b>one <b>el</b>se (<b>rele</b>ase <b>mana</b>ger), <b>t</b>he <b>ho</b>ok <b>che</b>cks <b>f</b>or <b>the</b>ir **recorded approval** <b>a</b>nd <b>blo</b>cks <b>unt</b>il <b>i</b>t <b>exi</b>sts. <b>N</b>ot <b>dep</b>loy-<b>spec</b>ific: <b>e</b>.g. <b>blo</b>ck <b>edi</b>ts <b>t</b>o <b>migra</b>tions/<b>inf</b>ra <b>with</b>out <b>a</b> <b>cha</b>nge <b>tic</b>ket (<b>bui</b>ld), <b>st</b>op <b>edi</b>ts <b>t</b>o <b>te</b>st <b>fil</b>es <b>dur</b>ing <b>a</b> <b>f</b>ix <b>ta</b>sk (<b>te</b>st).

- <b>Ste</b>ps: <b>leade</b>rship + <b>cha</b>nge <b>manag</b>ement + <b>compl</b>iance <b>li</b>st <b>t</b>he <b>hum</b>an <b>gat</b>es <b>th</b>at <b>mu</b>st <b>surv</b>ive → <b>plat</b>form <b>engi</b>neer <b>wri</b>tes <b>ea</b>ch <b>a</b>s <b>a</b> <b>ho</b>ok → **team hooks in `.claude/settings.json`**, **non-negotiable hooks in managed settings** (<b>engin</b>eers <b>c</b>an'<b>t</b> <b>disa</b>ble) → **a block explains itself** (<b>rea</b>son + <b>rou</b>te <b>t</b>o <b>appr</b>oval).
- <b>Exam</b>ple <b>matc</b>her **`mcp__deploy-.*__release`** (regex across servers), `args: []` to run without a shell. `release-gate.sh`: dev → allow; staging → allow if `GITHUB_REF` is main (pipeline), else **<b>a</b>sk**; prod → require `CHG-<n>` ticket + commit-hash version, look up the ticket via the change system CLI, **<b>all</b>ow <b>on</b>ly <b>i</b>f <b>appr</b>oved <b>f</b>or <b>th</b>at <b>vers</b>ion**, <b>el</b>se <b>de</b>ny <b>wi</b>th <b>t</b>he <b>rou</b>te; <b>unkn</b>own <b>to</b>ol → <b>de</b>ny.
- **Non-interactive runs can't answer `ask` → denied** (<b>hen</b>ce <b>stag</b>ing <b>all</b>ows <b>fr</b>om <b>ma</b>in, <b>whe</b>re <b>t</b>he <b>mer</b>ge <b>i</b>s <b>t</b>he <b>appr</b>oval).
- **`ask` reason is shown to the person; `deny` reason is shown to Claude** → <b>p</b>ut <b>t</b>he <b>appr</b>oval <b>rou</b>te <b>i</b>n <b>de</b>ny <b>mess</b>ages.
- <b>T</b>he <b>ga</b>te <b>rel</b>ies <b>o</b>n <b>t</b>he <b>age</b>nt <b>hav</b>ing **no write access to the records it reads**. <b>Limit</b>ation: <b>a</b>n <b>engi</b>neer <b>cou</b>ld <b>fa</b>ke `GITHUB_REF` <b>i</b>n <b>the</b>ir <b>o</b>wn <b>sess</b>ion (<b>on</b>ly <b>ski</b>ps <b>the</b>ir <b>o</b>wn <b>pro</b>mpt).
- <b>Gover</b>nance: <b>enfo</b>rced <b>eve</b>ry <b>ti</b>me <b>f</b>or <b>ever</b>yone; <b>all</b>ow/<b>blo</b>ck <b>decis</b>ions <b>log</b>ged <b>wi</b>th <b>times</b>tamps; <b>t</b>he <b>ga</b>te <b>defi</b>nes <b>wh</b>at <b>cou</b>nts <b>a</b>s <b>appr</b>oval.

**Managed settings for a regulated enterprise** (<b>depl</b>oyed <b>v</b>ia MDM <b>o</b>r <b>adm</b>in <b>cons</b>ole; <b>engin</b>eers <b>c</b>an'<b>t</b> <b>over</b>ride):

| <b>Sett</b>ing | <b>Cont</b>rol |
|---|---|
| `permissions.deny`: `Read(.env*)`, `Read(./secrets/**)`, `WebFetch`, `Bash(curl *)`, `Bash(wget *)` | <b>Secr</b>ets <b>o</b>ut <b>o</b>f <b>cont</b>ext; <b>n</b>o <b>to</b>ol-<b>lev</b>el <b>egr</b>ess |
| `permissions.allow`: `Bash(git *)`, `make build/test/lint` | <b>P</b>re-<b>appr</b>ove <b>t</b>he <b>sa</b>fe <b>inn</b>er <b>lo</b>op (<b>avo</b>id <b>pro</b>mpt <b>fati</b>gue) |
| `disableBypassPermissionsMode: "disable"` + `allowManagedPermissionRulesOnly: true` | <b>N</b>o <b>engi</b>neer, <b>proj</b>ect <b>fi</b>le <b>o</b>r <b>fl</b>ag <b>c</b>an <b>wid</b>en <b>rul</b>es |
| `sandbox.enabled`, **`failIfUnavailable`**, **`allowUnsandboxedCommands: false`**, `network.allowedDomains` | OS-<b>lev</b>el <b>egr</b>ess <b>allow</b>list (<b>a</b> <b>to</b>ol <b>de</b>ny <b>o</b>n WebFetch <b>doe</b>sn'<b>t</b> <b>st</b>op <b>a</b> <b>she</b>ll <b>comm</b>and); <b>ref</b>use <b>t</b>o <b>sta</b>rt <b>with</b>out <b>sand</b>box; <b>n</b>o <b>ret</b>ry <b>outs</b>ide <b>sand</b>box |
| `sandbox.credentials` (<b>de</b>ny `~/.ssh`, `~/.aws/credentials`; <b>str</b>ip `GITHUB_TOKEN`) | <b>She</b>ll <b>comm</b>ands <b>cou</b>ld <b>other</b>wise <b>re</b>ad <b>the</b>se; `permissions.deny` <b>on</b>ly <b>gove</b>rns <b>Cla</b>ude'<b>s</b> <b>fi</b>le <b>too</b>ls |
| **`allowManagedHooksOnly`** | <b>On</b>ly <b>mana</b>ged <b>hoo</b>ks <b>r</b>un (<b>proj</b>ect/<b>us</b>er <b>hoo</b>ks <b>bloc</b>ked, <b>s</b>o <b>p</b>ut <b>t</b>he <b>rele</b>ase <b>ga</b>te <b>i</b>n <b>t</b>he <b>mana</b>ged <b>fi</b>le) |
| `disableSideloadFlags` + `strictKnownMarketplaces` | <b>Every</b>thing <b>insta</b>lled <b>ca</b>me <b>v</b>ia <b>t</b>he <b>appr</b>oved <b>market</b>place; <b>p</b>er-<b>r</b>un <b>side</b>load <b>fla</b>gs <b>reje</b>cted |
| `allowManagedMcpServersOnly` | <b>To</b>ol <b>surf</b>ace = <b>plat</b>form-<b>own</b>ed <b>allow</b>list |
| `requiredMinimumVersion` | <b>Ref</b>use <b>t</b>o <b>sta</b>rt <b>bel</b>ow <b>t</b>he <b>asse</b>ssed <b>vers</b>ion |

<b>Meas</b>ure: <b>lead</b>ing = <b>wa</b>it <b>ti</b>me <b>p</b>er <b>ga</b>te (<b>ho</b>ok <b>decis</b>ions <b>i</b>n OTel <b>wi</b>th <b>times</b>tamps); <b>lagg</b>ing = <b>ga</b>te <b>viola</b>tions <b>reac</b>hing <b>produ</b>ction <b>bef</b>ore <b>v</b>s <b>aft</b>er.

## 3. Permission modes (all six)

| <b>Mo</b>de | <b>Behav</b>iour |
|---|---|
| <b>Man</b>ual | <b>Rea</b>ds <b>on</b>ly <b>with</b>out <b>promp</b>ting; <b>every</b>thing <b>el</b>se <b>as</b>ks |
| <b>Acc</b>ept <b>edi</b>ts | <b>Rea</b>ds, <b>fi</b>le <b>edi</b>ts, <b>com</b>mon <b>files</b>ystem <b>ba</b>sh <b>with</b>out <b>ask</b>ing |
| <b>Pl</b>an | <b>Rese</b>arch <b>a</b>nd <b>prop</b>ose, <b>n</b>o <b>edi</b>ts; <b>wi</b>th <b>au</b>to <b>avail</b>able, <b>t</b>he <b>class</b>ifier <b>le</b>ts <b>appr</b>oved <b>explor</b>ation <b>comm</b>ands <b>r</b>un |
| **Auto** | <b>Acce</b>pts <b>every</b>thing; <b>a</b> **separate classifier model** <b>revi</b>ews <b>mo</b>st <b>acti</b>ons <b>fir</b>st |
| **Don't ask** (`dontAsk`) | <b>Fi</b>le <b>rea</b>ds <b>i</b>n <b>work</b>ing <b>di</b>rs + <b>p</b>re-<b>appr</b>oved <b>too</b>ls; **anything that would prompt is auto-denied**. <b>F</b>or CI, <b>sched</b>uled <b>jo</b>bs, <b>overn</b>ight <b>batc</b>hes |
| **Bypass permissions** | <b>Ski</b>ps <b>a</b>ll <b>che</b>cks (= `--dangerously-skip-permissions`); **only in isolated containers/VMs** |

- <b>Shi</b>ft+<b>T</b>ab <b>cyc</b>les <b>man</b>ual, <b>acc</b>ept <b>edi</b>ts, <b>pl</b>an, <b>au</b>to.
- <b>Au</b>to <b>class</b>ifier **guards intent**: <b>blo</b>cks <b>pr</b>od <b>depl</b>oys/<b>migra</b>tions, <b>for</b>ce <b>pus</b>hes, <b>pip</b>ing <b>downl</b>oads <b>in</b>to <b>a</b> <b>she</b>ll, <b>send</b>ing <b>sensi</b>tive <b>da</b>ta <b>exter</b>nally, <b>irreve</b>rsibly <b>dele</b>ting <b>p</b>re-<b>exis</b>ting <b>fil</b>es; <b>all</b>ows <b>loc</b>al <b>edi</b>ts, <b>lo</b>ck-<b>fi</b>le <b>inst</b>alls, <b>re</b>ad-<b>on</b>ly <b>requ</b>ests, <b>push</b>ing <b>t</b>o <b>yo</b>ur <b>o</b>wn <b>bra</b>nch.
- <b>I</b>t **doesn't check correctness** → <b>pa</b>ir <b>au</b>to <b>wi</b>th <b>a</b> **Stop hook that runs tests** (<b>int</b>ent <b>bef</b>ore, <b>correc</b>tness <b>aft</b>er).

## 4. Verifying unsupervised runs

**Verify in proportion to how little you watched.**
- <b>Ke</b>ep <b>unatt</b>ended <b>ru</b>ns <b>i</b>n **auto, not bypass** (<b>class</b>ifier <b>sti</b>ll <b>scre</b>ens <b>dan</b>ger, <b>b</b>ut <b>nev</b>er <b>jud</b>ges <b>correc</b>tness).
- **Start with the diff, not the summary**: `/code-review`, <b>th</b>en `git diff`; <b>pl</b>an <b>fil</b>es <b>fir</b>st, <b>th</b>en <b>anyt</b>hing <b>outs</b>ide <b>t</b>he <b>pl</b>an.
- **Tests as a gate, not a promise**: <b>St</b>op <b>ho</b>ok <b>ru</b>ns <b>tes</b>ts <b>a</b>nd <b>refu</b>ses <b>t</b>o <b>e</b>nd <b>o</b>n <b>fail</b>ure; PostToolUse <b>lin</b>ts/<b>ty</b>pe-<b>che</b>cks <b>ea</b>ch <b>ed</b>it; **exit 2** <b>fee</b>ds <b>fail</b>ures <b>ba</b>ck <b>s</b>o <b>Cla</b>ude <b>fix</b>es <b>th</b>em.
- <b>Ver</b>ify **headless runs by JSON result and exit code**.
- **Cold second opinion**: <b>fre</b>sh <b>sess</b>ion/<b>suba</b>gent <b>revi</b>ews <b>wi</b>th <b>n</b>o <b>mem</b>ory <b>o</b>f <b>h</b>ow <b>i</b>t <b>w</b>as <b>bui</b>lt.

## 5. Connectors: three gates

(<b>Adm</b>in-<b>roll</b>out <b>les</b>son; <b>ficti</b>onal <b>comp</b>any <b>Plu</b>to.) A <b>conne</b>ctor <b>giv</b>es <b>Cla</b>ude <b>acc</b>ess <b>t</b>o <b>anot</b>her <b>a</b>pp (<b>dri</b>ve, <b>wi</b>ki, <b>trac</b>ker). <b>Ear</b>ly <b>conne</b>ctors <b>dri</b>ve <b>adop</b>tion.

| <b>Ga</b>te | <b>Cont</b>rols | <b>S</b>et <b>b</b>y | <b>Clo</b>sed <b>mea</b>ns |
|---|---|---|---|
| <b>Organi</b>zation | <b>Conne</b>ctor <b>avail</b>able <b>a</b>t <b>a</b>ll | <b>Own</b>er/<b>Prim</b>ary <b>Own</b>er | <b>Nob</b>ody <b>se</b>es <b>i</b>t |
| <b>Ro</b>le | <b>Gro</b>up'<b>s</b> <b>cus</b>tom <b>ro</b>le <b>incl</b>udes <b>i</b>t | <b>Own</b>er/<b>Prim</b>ary <b>Own</b>er | <b>Th</b>at <b>gro</b>up <b>lac</b>ks <b>i</b>t |
| <b>Mem</b>ber | <b>Mem</b>ber <b>conne</b>cted <b>the</b>ir <b>o</b>wn <b>acco</b>unt (<b>Cla</b>ude <b>ac</b>ts **as them**) | <b>Mem</b>ber | <b>Gran</b>ted <b>b</b>ut <b>unus</b>able |

- <b>P</b>re-<b>exis</b>ting <b>cus</b>tom <b>rol</b>es <b>we</b>re <b>s</b>et <b>t</b>o **"Always allow"** <b>o</b>n <b>eve</b>ry <b>conne</b>ctor; **new roles start at "Needs approval"**. <b>Che</b>ck <b>ea</b>ch <b>ro</b>le'<b>s</b> <b>Conne</b>ctors <b>t</b>ab.
- <b>Wri</b>te/<b>del</b>ete <b>too</b>ls <b>p</b>er <b>conne</b>ctor: **Always allow / Needs approval / Blocked** (<b>blo</b>ck = <b>re</b>ad-<b>on</b>ly).
- <b>Cla</b>ude **inherits the member's permissions** <b>i</b>n <b>t</b>he <b>sou</b>rce <b>sys</b>tem.
- **Enterprise-managed authorization (EMA):** <b>provi</b>sion <b>v</b>ia <b>t</b>he IdP <b>s</b>o <b>ever</b>yone <b>i</b>n <b>sco</b>pe <b>ge</b>ts <b>t</b>he <b>conne</b>ctor <b>o</b>n <b>fir</b>st <b>log</b>in <b>wi</b>th IdP-<b>gro</b>up <b>permis</b>sions; <b>on</b>ly <b>f</b>or <b>conne</b>ctors <b>who</b>se <b>prov</b>ider <b>supp</b>orts <b>i</b>t.
- <b>Defa</b>ult <b>post</b>ure: **read-only, scoped to groups whose work lives there**; **write phased in with the data-risk owner's sign-off**. <b>Wide</b>ning <b>i</b>s <b>fr</b>ee; <b>narro</b>wing <b>bre</b>aks <b>workf</b>lows (<b>anno</b>unce <b>chan</b>ges).
- <b>Cla</b>ude <b>Co</b>de'<b>s</b> <b>netw</b>ork <b>rea</b>ch (<b>mana</b>ged <b>allo</b>wed <b>doma</b>ins) <b>belo</b>ngs <b>i</b>n <b>t</b>he <b>sa</b>me <b>conver</b>sation.

## 6. Claude Tag admin guide

<b>Cla</b>ude <b>T</b>ag (<b>pub</b>lic <b>be</b>ta) = <b>Cla</b>ude <b>i</b>n <b>Sla</b>ck <b>chan</b>nels **with its own accounts in your tools**; <b>any</b>one <b>i</b>n <b>t</b>he <b>works</b>pace <b>c</b>an <b>t</b>ag <b>i</b>t (<b>Cla</b>ude <b>acco</b>unt <b>n</b>ot <b>requ</b>ired); <b>c</b>an <b>r</b>un <b>stan</b>ding <b>rout</b>ines.

**Prerequisites:** <b>Te</b>am <b>o</b>r <b>Enter</b>prise (<b>n</b>ot <b>indiv</b>idual <b>o</b>r <b>thi</b>rd-<b>par</b>ty <b>deploy</b>ments); <b>a</b>n **Owner** <b>o</b>f <b>t</b>he <b>Cla</b>ude <b>o</b>rg (<b>pair</b>ing <b>i</b>s <b>Own</b>er-<b>on</b>ly); <b>a</b> <b>Sla</b>ck <b>works</b>pace <b>adm</b>in (<b>sin</b>gle-<b>u</b>se <b>pair</b>ing <b>co</b>de, **expires in 15 min**); <b>a</b> <b>fun</b>ded <b>usa</b>ge <b>bala</b>nce (<b>Te</b>am); IP <b>allow</b>list <b>entr</b>ies <b>f</b>or <b>Anthr</b>opic'<b>s</b> <b>egr</b>ess <b>ran</b>ge <b>fil</b>ed <b>ear</b>ly; <b>a</b> <b>Cla</b>ude <b>o</b>rg **without ZDR, CMEK or the HIPAA config for Claude Code/Cowork local mode** (<b>u</b>se <b>a</b> <b>sepa</b>rate <b>o</b>rg <b>i</b>f <b>nee</b>ded); **Scheduled tasks** (<b>form</b>erly <b>Rout</b>ines) <b>enab</b>led; <b>o</b>ne <b>Cla</b>ude <b>o</b>rg <b>p</b>er <b>Sla</b>ck <b>works</b>pace/<b>Gr</b>id.

**Six decisions:** <b>whe</b>re <b>i</b>t <b>liv</b>es, <b>w</b>ho <b>ste</b>ers <b>i</b>t, <b>wh</b>at <b>i</b>t <b>c</b>an <b>tou</b>ch (<b>acc</b>ess <b>bund</b>les), <b>h</b>ow <b>i</b>t <b>beha</b>ves (<b>ambi</b>ent <b>v</b>s <b>ment</b>ion-<b>on</b>ly <b>p</b>er <b>chan</b>nel + <b>instru</b>ctions), <b>wh</b>at <b>i</b>t <b>remem</b>bers (<b>edit</b>able <b>chan</b>nel/<b>works</b>pace <b>mem</b>ory), <b>wh</b>at <b>i</b>t <b>cos</b>ts (<b>o</b>rg <b>ceil</b>ing + <b>p</b>er-<b>chan</b>nel <b>lim</b>its).

**Scopes and bundles:** <b>acc</b>ess <b>bund</b>les (<b>connec</b>tions, <b>re</b>po <b>gra</b>nts, <b>doma</b>ins, <b>plug</b>ins, <b>instru</b>ctions) <b>att</b>ach <b>t</b>o **Slack page (org root) → workspace → channel**. <b>Narr</b>ower <b>sco</b>pes **only add**. <b>Sa</b>me <b>ho</b>st <b>wi</b>th <b>t</b>wo <b>creden</b>tials → **narrowest scope's credential wins, no fallback** (401/403 <b>i</b>sn'<b>t</b> <b>retr</b>ied <b>wi</b>th <b>anot</b>her). <b>Instru</b>ctions <b>concat</b>enate <b>t</b>op-<b>do</b>wn. **A running thread keeps the skills/plugins/instructions it started with**; <b>te</b>st <b>con</b>fig <b>chan</b>ges <b>fr</b>om <b>a</b> <b>n</b>ew <b>t</b>op-<b>lev</b>el <b>thr</b>ead. A <b>bun</b>dle <b>o</b>n <b>a</b> **public channel is open to anyone who joins** → <b>ke</b>ep <b>elev</b>ated <b>creden</b>tials <b>o</b>n <b>priv</b>ate <b>chan</b>nels; <b>wat</b>ch <b>Sla</b>ck <b>Conn</b>ect <b>a</b>nd <b>gue</b>sts.

**Identity model:** <b>i</b>n <b>chan</b>nels <b>i</b>t <b>ac</b>ts <b>a</b>s **itself** (<b>Cla</b>ude <b>a</b>pp <b>i</b>n <b>Sla</b>ck, <b>Cla</b>ude GitHub <b>A</b>pp <b>o</b>n <b>co</b>de, <b>provis</b>ioned <b>serv</b>ice <b>acco</b>unts <b>elsew</b>here), <b>n</b>ot <b>t</b>he <b>reque</b>ster → <b>cle</b>an <b>aud</b>it; <b>lea</b>st <b>privi</b>lege <b>deci</b>ded <b>p</b>er <b>conne</b>ction. **Read broadly, write narrowly.** PRs <b>a</b>re <b>auth</b>ored <b>b</b>y <b>t</b>he GitHub <b>A</b>pp, <b>s</b>o <b>t</b>he <b>ask</b>er <b>cou</b>ld <b>appr</b>ove <b>the</b>ir <b>o</b>wn <b>requ</b>est → **require two approving reviews and dismiss stale approvals**. <b>O</b>ne-<b>t</b>o-<b>o</b>ne DMs <b>u</b>se <b>t</b>he <b>ask</b>er'<b>s</b> <b>o</b>wn <b>acco</b>unt. **Credentials never reach the sandbox.**

**Guests:** <b>defa</b>ult **Restrict** (<b>n</b>o <b>rep</b>ly <b>whe</b>re <b>a</b> <b>gue</b>st <b>i</b>s <b>pres</b>ent); **Channel only** (<b>on</b>ly <b>chan</b>nel-<b>lev</b>el <b>con</b>fig, <b>n</b>o <b>inher</b>ited <b>acc</b>ess/<b>mem</b>ory/<b>ski</b>lls); **Full access** (<b>works</b>pace <b>sea</b>rch <b>sti</b>ll <b>unavai</b>lable <b>wi</b>th <b>gue</b>sts).

**Hard boundaries:** <b>ambi</b>ent/<b>mu</b>te <b>sett</b>ings <b>a</b>re **guidance**; <b>the</b>re'<b>s</b> **no org-wide mention-only switch**. <b>Enfo</b>rced <b>cont</b>rols: <b>spe</b>nd <b>lim</b>its, <b>mem</b>ber-<b>acc</b>ess <b>tog</b>gle, <b>o</b>rg-<b>bloc</b>ked <b>conne</b>ctors, <b>t</b>he <b>o</b>rg <b>ena</b>ble <b>swi</b>tch, <b>p</b>er-<b>sco</b>pe <b>ena</b>ble <b>swit</b>ches.

**Cost:** <b>o</b>rg <b>mont</b>hly <b>ceil</b>ing + <b>p</b>er-<b>chan</b>nel <b>lim</b>its; <b>wo</b>rk <b>th</b>at <b>wou</b>ld <b>cro</b>ss <b>a</b> <b>lim</b>it <b>i</b>s <b>decl</b>ined <b>i</b>n-<b>thr</b>ead; <b>a</b> <b>sepa</b>rate <b>throu</b>ghput <b>lim</b>it <b>i</b>sn'<b>t</b> <b>clea</b>red <b>b</b>y <b>rais</b>ing <b>spe</b>nd. <b>Spe</b>nd <b>sho</b>wn **per channel** (<b>m</b>ap <b>chan</b>nels <b>t</b>o <b>tea</b>ms); <b>p</b>er-<b>us</b>er <b>ro</b>ws <b>v</b>ia <b>t</b>he **Analytics API grouped by `claude_tag_user_id`** (<b>Enter</b>prise).

**Rollout in rings:** (1) <b>a</b> <b>pil</b>ot <b>chan</b>nel <b>yo</b>ur <b>adm</b>in <b>te</b>am <b>us</b>es, (2) <b>o</b>ne <b>te</b>am <b>wi</b>th <b>re</b>al <b>wo</b>rk <b>a</b>nd <b>instru</b>ctions, (3) <b>ever</b>yone <b>w</b>ho <b>as</b>ks. <b>D</b>ay <b>o</b>ne: <b>pa</b>ir, <b>conn</b>ect GitHub/<b>too</b>ls <b>wi</b>th <b>Cla</b>ude <b>T</b>ag'<b>s</b> <b>o</b>wn <b>acco</b>unts, <b>fu</b>nd <b>a</b>nd <b>lim</b>it, <b>dec</b>ide <b>w</b>ho <b>m</b>ay <b>u</b>se <b>i</b>t, <b>bi</b>nd <b>pil</b>ot <b>acc</b>ess, <b>wri</b>te <b>pil</b>ot <b>instru</b>ctions, <b>r</b>un <b>a</b> <b>te</b>st <b>ta</b>sk.

## 7. Multiplayer agents

- <b>Sin</b>gle-<b>pla</b>yer <b>age</b>nt = <b>a</b>n <b>exten</b>sion <b>o</b>f <b>y</b>ou (<b>yo</b>ur <b>creden</b>tials, <b>yo</b>ur <b>knowl</b>edge). **Multiplayer agent acts as itself**: <b>t</b>he <b>te</b>am <b>deci</b>des <b>i</b>ts <b>acc</b>ess; <b>i</b>ts <b>mem</b>ory <b>gro</b>ws <b>fr</b>om <b>ever</b>yone; <b>sha</b>red <b>cont</b>ext <b>kee</b>ps <b>i</b>t <b>curr</b>ent.
- <b>Thr</b>ee <b>capabi</b>lities: **own identity and credentials, shared memory, shared context**.
- <b>Exer</b>cise: <b>i</b>s <b>yo</b>ur AI <b>to</b>ol <b>a</b> <b>to</b>ol <b>o</b>r <b>a</b> <b>team</b>mate? (<b>o</b>wn <b>si</b>gn-<b>i</b>n? <b>remem</b>bers <b>goa</b>ls? <b>rea</b>ds <b>sha</b>red <b>spa</b>ces?)

## Quick-recall summary

- <b>Hoo</b>ks: PreToolUse JSON `allow/deny/ask/defer` + `updatedInput` (<b>repl</b>aces <b>who</b>le <b>inp</b>ut); <b>ex</b>it 2 <b>blo</b>cks, <b>ex</b>it 1 <b>doe</b>sn'<b>t</b>; SessionStart `compact` <b>t</b>o <b>rest</b>ore <b>cont</b>ext.
- `ask` <b>rea</b>son → <b>hum</b>an; `deny` <b>rea</b>son → <b>Cla</b>ude; <b>n</b>on-<b>intera</b>ctive <b>ru</b>ns <b>de</b>ny `ask`.
- <b>Regul</b>ated <b>mana</b>ged <b>sett</b>ings: <b>de</b>ny <b>secr</b>ets/<b>egr</b>ess, <b>sand</b>box <b>wi</b>th `failIfUnavailable`, <b>crede</b>ntial <b>den</b>ies, <b>mana</b>ged-<b>on</b>ly <b>hoo</b>ks/MCP/<b>permis</b>sions, <b>n</b>o <b>sidelo</b>ading, <b>vers</b>ion <b>flo</b>or.
- <b>Mod</b>es: <b>au</b>to (<b>int</b>ent <b>class</b>ifier) + <b>St</b>op-<b>ho</b>ok <b>tes</b>ts; <b>dont</b>Ask <b>f</b>or CI; <b>byp</b>ass <b>on</b>ly <b>i</b>n <b>isol</b>ated VMs.
- <b>Ver</b>ify: <b>di</b>ff <b>fir</b>st, <b>tes</b>ts <b>a</b>s <b>hoo</b>ks, JSON/<b>ex</b>it <b>co</b>de, <b>co</b>ld <b>revi</b>ewer.
- <b>Conne</b>ctors: <b>o</b>rg/<b>ro</b>le/<b>mem</b>ber <b>gat</b>es; EMA; <b>re</b>ad-<b>on</b>ly <b>fir</b>st, <b>wri</b>te <b>wi</b>th <b>ri</b>sk-<b>own</b>er <b>si</b>gn-<b>o</b>ff.
- <b>Cla</b>ude <b>T</b>ag: <b>o</b>wn <b>iden</b>tity, <b>sco</b>ped <b>bund</b>les (<b>narro</b>west <b>crede</b>ntial <b>wi</b>ns), <b>t</b>wo <b>revie</b>wers <b>o</b>n <b>i</b>ts PRs, <b>n</b>o ZDR/CMEK <b>or</b>gs, <b>enfo</b>rced <b>cont</b>rols <b>v</b>s <b>guid</b>ance.
