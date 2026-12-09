# Course 6: Claude Code 101 (~60 min, 13 lessons)

> <b>Sou</b>rce: <b>Skil</b>ljar <b>pa</b>th "<b>Cla</b>ude <b>Archi</b>tect", <b>cou</b>rse *<b>Cla</b>ude <b>Co</b>de 101*. <b>Paraph</b>rased. <b>Comm</b>ands <b>a</b>nd <b>behav</b>iour <b>a</b>s <b>tau</b>ght; <b>che</b>ck <b>curr</b>ent <b>do</b>cs.

## Table of contents

- [1. <b>Wh</b>at <b>Cla</b>ude <b>Co</b>de <b>i</b>s](#1-what-claude-code-is)
- [2. <b>H</b>ow <b>Cla</b>ude <b>Co</b>de <b>wor</b>ks](#2-how-claude-code-works)
- [3. <b>Insta</b>lling](#3-installing)
- [4. <b>Yo</b>ur <b>fir</b>st <b>pro</b>mpt: <b>permi</b>ssion <b>mod</b>es <b>a</b>nd <b>Pl</b>an <b>Mo</b>de](#4-your-first-prompt-permission-modes-and-plan-mode)
- [5. <b>Expl</b>ore → <b>Pl</b>an → <b>Co</b>de → <b>Com</b>mit](#5-explore--plan--code--commit)
- [6. <b>Cont</b>ext <b>manag</b>ement](#6-context-management)
- [7. <b>Co</b>de <b>rev</b>iew](#7-code-review)
- [8. CLAUDE.<b>m</b>d](#8-claudemd)
- [9. <b>Subag</b>ents](#9-subagents)
- [10. <b>Ski</b>lls (<b>Cla</b>ude <b>Co</b>de)](#10-skills-claude-code)
- [11. MCP <b>i</b>n <b>Cla</b>ude <b>Co</b>de](#11-mcp-in-claude-code)
- [12. <b>Hoo</b>ks](#12-hooks)
- [<b>Qui</b>ck-<b>rec</b>all <b>summ</b>ary](#quick-recall-summary)

## 1. What Claude Code is

- <b>Agen</b>tic <b>cod</b>ing <b>to</b>ol: <b>unders</b>tands <b>t</b>he <b>code</b>base, <b>edi</b>ts <b>fil</b>es, <b>ru</b>ns <b>comm</b>ands, <b>integ</b>rates <b>wi</b>th <b>d</b>ev <b>too</b>ls. <b>Avail</b>able <b>i</b>n <b>term</b>inal, VS <b>Co</b>de, JetBrains, <b>Cla</b>ude <b>Desk</b>top, <b>w</b>eb.
- <b>Diffe</b>rence <b>fr</b>om <b>Cla</b>ude.ai: **direct access to files, terminal and codebase**; <b>i</b>t <b>do</b>es <b>t</b>he <b>wo</b>rk <b>inst</b>ead <b>o</b>f <b>co</b>py-<b>pas</b>te.
- **Agent** = <b>soft</b>ware <b>th</b>at <b>inter</b>acts <b>wi</b>th <b>i</b>ts <b>enviro</b>nment <b>t</b>o <b>rea</b>ch <b>a</b> <b>go</b>al: <b>a</b>n LLM <b>i</b>n <b>a</b> <b>lo</b>op, <b>wi</b>th <b>too</b>ls, <b>serv</b>ices <b>o</b>r <b>oth</b>er <b>age</b>nts.
- <b>C</b>an: <b>re</b>ad/<b>expl</b>ain <b>co</b>de <b>a</b>nd <b>tra</b>ce <b>bu</b>gs; <b>ed</b>it <b>acr</b>oss <b>fil</b>es (<b>refa</b>ctor + <b>upd</b>ate <b>refer</b>ences); <b>r</b>un <b>bui</b>lds/<b>tes</b>ts/<b>inst</b>alls <b>a</b>nd <b>u</b>se <b>out</b>put; <b>sea</b>rch <b>t</b>he <b>w</b>eb.
- <b>Thr</b>ee <b>thi</b>ngs <b>t</b>o <b>reme</b>mber: **context window** (<b>i</b>t <b>sear</b>ches <b>strateg</b>ically <b>rat</b>her <b>th</b>an <b>load</b>ing <b>every</b>thing), **you control permissions**, **it can make mistakes** (<b>misr</b>ead <b>int</b>ent, <b>bu</b>gs, <b>ov</b>er-<b>engine</b>ering) → <b>st</b>ay <b>i</b>n <b>t</b>he <b>lo</b>op.

## 2. How Claude Code works

**Agentic loop:** <b>pro</b>mpt → <b>gat</b>her <b>cont</b>ext (<b>mod</b>el <b>retu</b>rns <b>te</b>xt <b>o</b>r <b>a</b> <b>to</b>ol <b>ca</b>ll) → <b>a</b>ct (<b>ed</b>it, <b>r</b>un) → <b>ver</b>ify <b>agai</b>nst <b>t</b>he <b>go</b>al → <b>do</b>ne, <b>o</b>r <b>lo</b>op <b>aga</b>in. <b>Y</b>ou <b>c</b>an <b>a</b>dd <b>cont</b>ext, <b>inter</b>rupt <b>o</b>r <b>ste</b>er <b>a</b>ny <b>ti</b>me.

- **Context:** <b>wh</b>en <b>fu</b>ll, <b>Cla</b>ude <b>Co</b>de **compacts** (<b>summa</b>rizes/<b>remo</b>ves) <b>automat</b>ically.
- **Tools:** <b>l</b>et <b>Cla</b>ude <b>dec</b>ide *<b>wh</b>en* <b>t</b>o <b>exec</b>ute <b>somet</b>hing; <b>cho</b>sen <b>b</b>y <b>sema</b>ntic <b>underst</b>anding.
- **Permission modes:**

| <b>Mo</b>de | <b>Behav</b>iour |
|---|---|
| <b>Man</b>ual | <b>As</b>ks <b>bef</b>ore <b>edit</b>ing <b>o</b>r <b>runn</b>ing <b>comm</b>ands, <b>exc</b>ept <b>a</b> <b>bui</b>lt-<b>i</b>n <b>re</b>ad-<b>on</b>ly <b>s</b>et (`ls`, `git status`) |
| <b>Acc</b>ept <b>edi</b>ts | <b>Au</b>to-<b>appr</b>oves <b>fi</b>le <b>edi</b>ts <b>a</b>nd <b>com</b>mon <b>files</b>ystem <b>comm</b>ands (`mkdir`, `mv`, `rm`); <b>oth</b>ers <b>a</b>sk |
| <b>Pl</b>an | <b>Rea</b>ds <b>fil</b>es <b>a</b>nd <b>ru</b>ns <b>she</b>ll <b>comm</b>ands <b>t</b>o <b>expl</b>ore; **no source edits**; <b>prod</b>uces <b>a</b> <b>pl</b>an |
| <b>Au</b>to | <b>N</b>o <b>rout</b>ine <b>prom</b>pts; <b>a</b> <b>backg</b>round **classifier** <b>scre</b>ens <b>mo</b>st <b>acti</b>ons, <b>aim</b>ed <b>a</b>t <b>bloc</b>king <b>irreve</b>rsible, <b>destru</b>ctive <b>o</b>r <b>o</b>ut-<b>o</b>f-<b>enviro</b>nment <b>acti</b>ons; <b>bloc</b>ked → <b>saf</b>er <b>appr</b>oach <b>o</b>r <b>as</b>ks |

- <b>Star</b>ting <b>mo</b>de <b>depe</b>nds <b>o</b>n <b>vers</b>ion <b>a</b>nd <b>sett</b>ings; <b>config</b>urable <b>i</b>n <b>t</b>he <b>sett</b>ings <b>fi</b>le. <b>B</b>e <b>care</b>ful <b>skip</b>ping <b>permis</b>sions.

## 3. Installing

- <b>Nee</b>ds **Pro, Max, Ultra, Team or Enterprise**, <b>a</b> <b>Cla</b>ude <b>Cons</b>ole <b>acco</b>unt, <b>o</b>r <b>a</b> <b>suppo</b>rted <b>clo</b>ud <b>prov</b>ider (<b>e</b>.g. <b>Ama</b>zon <b>Bedr</b>ock). <b>Fr</b>ee <b>pl</b>an <b>excl</b>uded.
- macOS/<b>Lin</b>ux/WSL: `curl -fsSL https://claude.ai/install.sh | bash`. <b>Home</b>brew: `brew install --cask claude-code` (<b>n</b>o <b>au</b>to-<b>upd</b>ate <b>b</b>y <b>defa</b>ult).
- <b>Wind</b>ows PowerShell: `irm https://claude.ai/install.ps1 | iex`; CMD: <b>down</b>load <b>a</b>nd <b>r</b>un `install.cmd`; <b>o</b>r `winget install Anthropic.ClaudeCode` (<b>n</b>o <b>au</b>to-<b>upd</b>ate <b>b</b>y <b>defa</b>ult).
- <b>R</b>un `claude` <b>i</b>n <b>t</b>he <b>proj</b>ect <b>direc</b>tory; <b>i</b>t <b>ge</b>ts <b>acc</b>ess <b>t</b>o **that directory and all subfolders**. <b>Si</b>gn <b>i</b>n <b>wi</b>th <b>a</b> <b>Cla</b>ude <b>acco</b>unt <b>o</b>r API <b>k</b>ey; <b>pi</b>ck <b>Enter</b>prise <b>i</b>f <b>yo</b>ur <b>o</b>rg <b>h</b>as <b>i</b>t.
- VS <b>Co</b>de: <b>Anthr</b>opic <b>exten</b>sion (<b>bl</b>ue <b>che</b>ck) → "<b>Cla</b>ude <b>Co</b>de: <b>Op</b>en <b>i</b>n <b>N</b>ew <b>T</b>ab". JetBrains: <b>plu</b>gin <b>ru</b>ns <b>t</b>he `claude` CLI, <b>s</b>o <b>inst</b>all CLI <b>fir</b>st. <b>Desk</b>top <b>a</b>pp: "<b>Co</b>de" <b>t</b>ab (<b>pa</b>id <b>pla</b>ns), <b>fol</b>der-<b>sco</b>ped, <b>c</b>an <b>u</b>se <b>a</b> <b>clo</b>ud <b>enviro</b>nment. <b>W</b>eb: <b>cla</b>ude.ai/<b>co</b>de, **GitHub repos only**.
- <b>Whi</b>ch: <b>term</b>inal <b>ge</b>ts <b>feat</b>ures <b>fir</b>st; IDE ≈ <b>sa</b>me; <b>Desk</b>top <b>go</b>od <b>f</b>or <b>backg</b>round <b>wo</b>rk; <b>w</b>eb <b>f</b>or <b>rem</b>ote GitHub <b>wo</b>rk.

## 4. Your first prompt: permission modes and Plan Mode

- **Shift+Tab** <b>cyc</b>les <b>mod</b>es (<b>man</b>ual, <b>acc</b>ept <b>edi</b>ts, <b>au</b>to, <b>pl</b>an).
- **Plan Mode:** <b>rea</b>ds <b>a</b>nd <b>ru</b>ns <b>comm</b>ands <b>t</b>o <b>rese</b>arch, <b>as</b>ks <b>clari</b>fying <b>quest</b>ions, <b>retu</b>rns <b>a</b> <b>deta</b>iled <b>execu</b>table <b>pl</b>an; <b>edi</b>ts <b>noth</b>ing. <b>U</b>se <b>f</b>or <b>comp</b>lex <b>mul</b>ti-<b>st</b>ep <b>chan</b>ges <b>a</b>nd <b>sa</b>fe <b>co</b>de <b>rev</b>iew.
- <b>Che</b>ck <b>t</b>he <b>pl</b>an <b>nam</b>es <b>t</b>he <b>fil</b>es <b>y</b>ou <b>expe</b>cted <b>bef</b>ore <b>accep</b>ting.
- <b>B</b>e <b>a</b>s <b>descri</b>ptive <b>a</b>s <b>poss</b>ible <b>i</b>n <b>prom</b>pts.

## 5. Explore → Plan → Code → Commit

<b>T</b>he <b>work</b>flow <b>t</b>o <b>reme</b>mber. <b>Skip</b>ping <b>stra</b>ight <b>t</b>o "<b>wri</b>te <b>co</b>de" <b>cau</b>ses <b>cou</b>rse-<b>corre</b>ction <b>lat</b>er.

- **Explore + Plan:** <b>Pl</b>an <b>Mo</b>de; <b>rev</b>iew <b>a</b>nd <b>rev</b>ise <b>t</b>he <b>pl</b>an *<b>bef</b>ore* <b>co</b>de <b>exi</b>sts (<b>chea</b>pest <b>pla</b>ce <b>t</b>o <b>corr</b>ect). <b>T</b>he **Explore subagent** <b>c</b>an <b>summa</b>rize <b>a</b> <b>code</b>base <b>with</b>out <b>pl</b>an <b>mo</b>de.
- **Code:** <b>accep</b>ting <b>t</b>he <b>pl</b>an <b>se</b>ts <b>t</b>he <b>permi</b>ssion <b>mo</b>de (<b>a</b>sk <b>p</b>er <b>ed</b>it, <b>o</b>r <b>au</b>to / <b>au</b>to-<b>acc</b>ept <b>edi</b>ts). <b>Ti</b>ps: **define success criteria**; **add tools** (<b>e</b>.g. <b>Cla</b>ude <b>i</b>n <b>Chr</b>ome <b>s</b>o <b>i</b>t <b>c</b>an <b>te</b>st UI <b>i</b>n <b>a</b> <b>brow</b>ser <b>t</b>ab); **give it a reliable test suite** (<b>bew</b>are <b>fal</b>se <b>posit</b>ives). <b>Recur</b>ring <b>iss</b>ue → <b>a</b>sk <b>Cla</b>ude <b>t</b>o <b>sa</b>ve <b>t</b>he <b>f</b>ix <b>t</b>o CLAUDE.md.
- **Commit:** <b>te</b>st <b>your</b>self, <b>th</b>en <b>r</b>un <b>a</b> **subagent code reviewer** (<b>fre</b>sh <b>cont</b>ext, <b>n</b>o <b>sess</b>ion <b>bi</b>as), <b>th</b>en <b>ha</b>ve <b>Cla</b>ude <b>wri</b>te <b>t</b>he <b>com</b>mit <b>mess</b>age <b>i</b>n <b>yo</b>ur <b>sty</b>le.

## 6. Context management

- <b>Every</b>thing (<b>prom</b>pts, <b>fi</b>le <b>rea</b>ds, <b>to</b>ol <b>cal</b>ls <b>a</b>nd <b>resu</b>lts) <b>cons</b>umes <b>t</b>he <b>win</b>dow. <b>Ne</b>ar <b>t</b>he <b>lim</b>it → **auto-compaction** (<b>m</b>ay <b>lo</b>se <b>det</b>ail).
- `/compact` = <b>summa</b>rize <b>s</b>o <b>f</b>ar, <b>ke</b>ep <b>goi</b>ng <b>o</b>n <b>t</b>he <b>sa</b>me <b>feat</b>ure. `/clear` = <b>wi</b>pe <b>every</b>thing; <b>u</b>se <b>f</b>or <b>a</b> **new feature** <b>t</b>o <b>avo</b>id <b>bi</b>as. `/context` = <b>si</b>ze, <b>bigg</b>est <b>categ</b>ories, <b>vis</b>ual <b>break</b>down.
- <b>Cro</b>ss-<b>sess</b>ion <b>knowl</b>edge → **CLAUDE.md**.
- <b>Sa</b>ve <b>cont</b>ext: **be specific** (<b>vag</b>ue <b>prom</b>pts <b>cau</b>se <b>mo</b>re <b>explor</b>ation = <b>mo</b>re <b>cont</b>ext); **manage MCP servers** (<b>ea</b>ch <b>loa</b>ds <b>to</b>ol <b>nam</b>es + <b>instru</b>ctions <b>b</b>y <b>defa</b>ult, <b>fu</b>ll <b>deta</b>ils <b>o</b>n <b>dem</b>and; <b>tu</b>rn <b>o</b>ff <b>unrel</b>ated <b>on</b>es); **use subagents** (<b>sepa</b>rate <b>cont</b>ext <b>win</b>dow, <b>ret</b>urn <b>on</b>ly <b>a</b> <b>summ</b>ary).

## 7. Code review

A <b>tr</b>ue <b>summ</b>ary <b>c</b>an <b>sti</b>ll <b>om</b>it <b>chan</b>ges <b>y</b>ou'<b>d</b> <b>wa</b>nt <b>t</b>o <b>kn</b>ow <b>abo</b>ut, <b>a</b>nd <b>t</b>he <b>writ</b>ing <b>sess</b>ion <b>i</b>sn'<b>t</b> <b>t</b>he <b>be</b>st <b>jud</b>ge. **Check twice:** <b>re</b>ad <b>t</b>he <b>di</b>ff <b>your</b>self, <b>th</b>en <b>g</b>et <b>a</b> <b>cle</b>an-<b>cont</b>ext <b>rev</b>iew.

- `/diff` <b>sho</b>ws <b>uncomm</b>itted <b>chan</b>ges (<b>a</b>nd <b>p</b>er-<b>tu</b>rn <b>chan</b>ges). <b>Untra</b>cked <b>n</b>ew <b>fil</b>es <b>sh</b>ow <b>with</b>out <b>lin</b>es; <b>op</b>en <b>th</b>em. `/diff` <b>a</b>nd `/code-review` <b>ne</b>ed **git**; <b>with</b>out <b>g</b>it, <b>a</b>sk <b>Cla</b>ude <b>t</b>o <b>in</b>it + <b>fir</b>st <b>com</b>mit, <b>o</b>r <b>rev</b>iew <b>i</b>n <b>pla</b>in <b>wor</b>ds.
- <b>Lo</b>ok <b>eve</b>ry <b>ti</b>me <b>f</b>or: **changes you didn't ask for** (<b>con</b>fig <b>val</b>ues, <b>rewri</b>tten <b>help</b>ers); **weakened tests** (<b>skip</b>ped, <b>dele</b>ted, <b>loos</b>ened); **new packages and hard-coded values** (<b>depen</b>dency <b>f</b>or <b>o</b>ne <b>func</b>tion, <b>ke</b>ys <b>i</b>n <b>co</b>de).
- <b>Exam</b>ple (<b>sig</b>nup <b>fo</b>rm, 8 <b>fil</b>es): <b>suspi</b>cious = `SignupForm.test.tsx` (+2 −8, <b>te</b>st <b>skip</b>ped/<b>asser</b>tion <b>weak</b>ened), `package.json`/<b>lo</b>ck (<b>n</b>ew <b>depen</b>dency), `config.ts` (API_URL <b>ha</b>rd-<b>cod</b>ed <b>t</b>o <b>local</b>host).
- **Undo:** `/rewind` <b>o</b>r <b>E</b>sc <b>twi</b>ce <b>o</b>n <b>emp</b>ty <b>pro</b>mpt → <b>pi</b>ck <b>pro</b>mpt → "<b>Rest</b>ore <b>co</b>de <b>a</b>nd <b>conver</b>sation". <b>Rol</b>ls <b>ba</b>ck <b>fil</b>es <b>Cla</b>ude <b>edi</b>ted <b>wi</b>th <b>i</b>ts <b>ed</b>it <b>too</b>ls (<b>a</b>nd <b>lat</b>er <b>she</b>ll <b>chan</b>ges <b>t</b>o <b>tho</b>se <b>fil</b>es); **not** <b>fil</b>es <b>chan</b>ged <b>on</b>ly <b>b</b>y <b>she</b>ll <b>comm</b>ands (<b>e</b>.g. <b>pack</b>age <b>inst</b>alls).
- **Second opinion:** `/code-review` <b>ru</b>ns <b>fr</b>om <b>a</b> **clean context** <b>i</b>n <b>t</b>he <b>backg</b>round (<b>seco</b>nds <b>t</b>o <b>minu</b>tes), <b>repo</b>rts, <b>edi</b>ts <b>noth</b>ing <b>unl</b>ess <b>ask</b>ed; <b>cos</b>ts <b>usa</b>ge. `/code-review low` = <b>on</b>ly <b>hi</b>gh-<b>confi</b>dence <b>find</b>ings; `high` = <b>wid</b>er <b>n</b>et. <b>Lat</b>er <b>revi</b>ews <b>reu</b>se <b>t</b>he <b>la</b>st <b>lev</b>el.
- <b>Tri</b>age <b>ea</b>ch <b>find</b>ing: **Fix now / Ask why / Leave it.** <b>Revie</b>wers <b>c</b>an <b>b</b>e <b>wro</b>ng (<b>e</b>.g. "<b>doe</b>sn'<b>t</b> <b>tr</b>im" <b>wh</b>en <b>li</b>ne 4 <b>cal</b>ls `trim()` → <b>a</b>sk <b>w</b>hy). <b>A</b>sk <b>f</b>or **evidence** <b>wi</b>th <b>fix</b>es ("<b>r</b>un <b>t</b>he <b>tes</b>ts <b>a</b>nd <b>sh</b>ow <b>out</b>put"). <b>B</b>ig <b>f</b>ix → <b>rev</b>iew <b>aga</b>in.
- <b>D</b>o <b>bo</b>th <b>che</b>cks <b>wh</b>en <b>a</b> <b>cha</b>nge <b>i</b>s <b>b</b>ig, <b>sensi</b>tive/<b>destru</b>ctive, <b>o</b>r <b>abo</b>ut <b>t</b>o <b>b</b>e <b>sha</b>red.
- <b>N</b>ot <b>t</b>he <b>sa</b>me <b>a</b>s **Claude Code Review** (<b>sepa</b>rate <b>te</b>am <b>prod</b>uct <b>a</b>n <b>o</b>rg <b>Own</b>er <b>enab</b>les <b>p</b>er GitHub <b>re</b>po; <b>pos</b>ts <b>find</b>ings <b>o</b>n PRs).
- <b>Repe</b>ated <b>revi</b>ewer <b>find</b>ing → <b>wri</b>te <b>a</b> <b>ru</b>le <b>i</b>n CLAUDE.md.

## 8. CLAUDE.md

- <b>Mark</b>down <b>fi</b>le <b>a</b>t <b>proj</b>ect <b>ro</b>ot, **read automatically every session** <b>a</b>nd <b>appe</b>nded <b>t</b>o <b>t</b>he <b>pro</b>mpt: <b>a</b>n <b>onboa</b>rding <b>scr</b>ipt (<b>sta</b>ck, <b>comm</b>ands, <b>co</b>de <b>sty</b>le).
- <b>I</b>f <b>the</b>re'<b>s</b> <b>n</b>o CLAUDE.<b>m</b>d <b>o</b>r CLAUDE.local.<b>m</b>d <b>i</b>n <b>t</b>he <b>work</b>ing <b>direc</b>tory <b>o</b>r <b>abo</b>ve, <b>Cla</b>ude <b>Co</b>de <b>rea</b>ds **AGENTS.md** <b>inst</b>ead <b>b</b>y <b>defa</b>ult.
- <b>Hiera</b>rchy: **project-level** (<b>re</b>po <b>ro</b>ot, <b>com</b>mit <b>i</b>t, <b>sha</b>red) <b>a</b>nd **user-level** (<b>yo</b>ur <b>con</b>fig <b>fol</b>der, <b>pers</b>onal, <b>a</b>ll <b>proj</b>ects).
- <b>Ti</b>ps: <b>sa</b>ve <b>repe</b>ated <b>correc</b>tions <b>in</b>to <b>i</b>t; <b>imp</b>ort <b>do</b>cs <b>wi</b>th `@path` (<b>e</b>.g. `See @README.md`), <b>b</b>ut <b>impo</b>rts <b>lo</b>ad <b>eve</b>ry <b>sess</b>ion, <b>s</b>o <b>on</b>ly <b>wh</b>at'<b>s</b> <b>alw</b>ays <b>nee</b>ded; **start without one** <b>t</b>o <b>s</b>ee <b>whe</b>re <b>y</b>ou <b>corr</b>ect <b>t</b>he <b>mod</b>el, <b>th</b>en `/init` <b>t</b>o <b>gene</b>rate; <b>pru</b>ne <b>lin</b>es <b>y</b>ou <b>wou</b>ldn'<b>t</b> <b>te</b>ll <b>a</b> <b>n</b>ew <b>team</b>mate.

## 9. Subagents

- <b>Cla</b>ude <b>deleg</b>ates <b>a</b> <b>ta</b>sk <b>t</b>o <b>a</b> <b>suba</b>gent <b>th</b>at <b>ru</b>ns **in parallel in its own isolated context window**, <b>do</b>es <b>t</b>he <b>explor</b>ation, <b>a</b>nd <b>retu</b>rns **only a summary**. <b>Kee</b>ps <b>t</b>he <b>ma</b>in <b>cont</b>ext <b>cle</b>an.
- <b>Defi</b>ned <b>a</b>s **Markdown with YAML front matter** (<b>na</b>me, <b>descri</b>ption, <b>pro</b>mpt). <b>Easi</b>est: <b>a</b>sk <b>Cla</b>ude <b>t</b>o <b>gene</b>rate <b>o</b>ne, <b>e</b>.g. <b>a</b> <b>re</b>ad-<b>on</b>ly <b>co</b>de-<b>revi</b>ewer <b>i</b>n `.claude/agents/`.
- `.claude/agents/` = <b>th</b>is <b>proj</b>ect; `~/.claude/agents/` = <b>a</b>ll <b>proj</b>ects. <b>N</b>ew <b>fol</b>der <b>crea</b>ted <b>m</b>id-<b>sess</b>ion → <b>rest</b>art <b>t</b>o <b>lo</b>ad.
- <b>T</b>he <b>descri</b>ption <b>tel</b>ls <b>Cla</b>ude **when** <b>t</b>o <b>ca</b>ll <b>i</b>t.
- <b>Ext</b>ras: **persistent memory** <b>acr</b>oss <b>convers</b>ations; **preload skills** <b>v</b>ia <b>a</b> `skills` <b>k</b>ey (<b>unl</b>ike <b>t</b>he <b>ma</b>in <b>conver</b>sation, <b>t</b>he **whole** <b>ski</b>ll <b>loa</b>ds <b>in</b>to <b>t</b>he <b>suba</b>gent'<b>s</b> <b>cont</b>ext).

## 10. Skills (Claude Code)

- <b>Mos</b>tly <b>a</b> <b>vid</b>eo <b>les</b>son. <b>Upd</b>ate <b>not</b>ed <b>o</b>n <b>t</b>he <b>pa</b>ge: **custom slash commands have been merged into skills.** `/name` <b>ru</b>ns <b>a</b> <b>ski</b>ll <b>o</b>r <b>cus</b>tom <b>comm</b>and, <b>a</b>nd <b>Cla</b>ude <b>c</b>an <b>al</b>so <b>r</b>un <b>eit</b>her <b>its</b>elf <b>wh</b>en <b>i</b>t <b>recog</b>nizes <b>t</b>he <b>situa</b>tion. <b>A</b>dd `disable-model-invocation: true` <b>t</b>o <b>t</b>he <b>fro</b>nt <b>mat</b>ter <b>t</b>o <b>st</b>op <b>autom</b>atic <b>invoc</b>ation.

## 11. MCP in Claude Code

- MCP = <b>op</b>en <b>stan</b>dard <b>conne</b>cting <b>Cla</b>ude <b>Co</b>de <b>t</b>o <b>exte</b>rnal <b>too</b>ls/<b>da</b>ta (<b>e</b>.g. <b>Lin</b>ear <b>iss</b>ues, Context7 <b>do</b>cs <b>ser</b>ver).
- `claude mcp add`. <b>T</b>wo <b>typ</b>es: **HTTP** (<b>rem</b>ote, <b>prov</b>ider-<b>hos</b>ted) <b>a</b>nd **stdio** (<b>loc</b>al <b>proc</b>ess).
- `/mcp` <b>ins</b>ide <b>a</b> <b>sess</b>ion: <b>s</b>ee <b>conne</b>cted <b>serv</b>ers, <b>sta</b>tus, <b>disa</b>ble.
- <b>Sco</b>pes: **Local** (<b>th</b>is <b>proj</b>ect, <b>ju</b>st <b>y</b>ou), **User** (<b>a</b>ll <b>yo</b>ur <b>proj</b>ects), **Project** (`.mcp.json` <b>chec</b>ked <b>in</b>to <b>t</b>he <b>re</b>po; <b>who</b>le <b>te</b>am <b>ge</b>ts <b>t</b>he <b>sa</b>me <b>serv</b>ers).
- <b>Cont</b>ext <b>co</b>st: <b>ea</b>ch <b>ser</b>ver <b>ad</b>ds <b>to</b>ol <b>nam</b>es + <b>instru</b>ctions <b>ev</b>en <b>wh</b>en <b>id</b>le → <b>disa</b>ble <b>unu</b>sed <b>on</b>es. A **CLI equivalent** (`gh`, `aws`) <b>i</b>s <b>mo</b>re <b>cont</b>ext-<b>effic</b>ient. <b>Pa</b>ir <b>a</b> <b>ser</b>ver <b>wi</b>th <b>a</b> **Skill** <b>th</b>at <b>teac</b>hes <b>go</b>od <b>u</b>se. **Tool search is on by default**: <b>fu</b>ll <b>to</b>ol <b>defini</b>tions <b>st</b>ay <b>o</b>ut <b>o</b>f <b>cont</b>ext <b>unt</b>il <b>nee</b>ded.

## 12. Hooks

- <b>R</b>un <b>comm</b>ands <b>a</b>t <b>lifec</b>ycle <b>poi</b>nts. **Deterministic: they always run** (<b>v</b>s CLAUDE.<b>m</b>d <b>instru</b>ctions, <b>whi</b>ch <b>Cla</b>ude <b>usua</b>lly <b>foll</b>ows).
- <b>Us</b>es: <b>au</b>to-<b>for</b>mat <b>aft</b>er <b>edi</b>ts, <b>l</b>og <b>comm</b>ands <b>f</b>or <b>compl</b>iance, <b>blo</b>ck <b>dange</b>rous <b>o</b>ps (<b>e</b>.g. <b>produ</b>ction <b>fil</b>es), <b>not</b>ify <b>wh</b>en <b>do</b>ne.
- <b>Confi</b>gured <b>i</b>n `settings.json`: <b>eve</b>nt + <b>opti</b>onal **matcher** (<b>to</b>ol <b>nam</b>es) + <b>comm</b>and. `/hooks` <b>sho</b>ws <b>a</b> <b>re</b>ad-<b>on</b>ly <b>li</b>st.
- <b>Com</b>mon <b>eve</b>nts: **PreToolUse**, **PostToolUse**, **UserPromptSubmit**, **Stop**, **Notification** (<b>ma</b>ny <b>mo</b>re <b>exi</b>st).
- <b>Exam</b>ple: PostToolUse, <b>matc</b>her `"Edit|Write"`, <b>r</b>un <b>Pret</b>tier <b>o</b>n `tool_input.file_path` (<b>v</b>ia `jq`). <b>Edi</b>ts <b>ma</b>de <b>b</b>y <b>she</b>ll <b>comm</b>ands (<b>e</b>.g. `sed`) <b>d</b>on'<b>t</b> <b>trig</b>ger <b>i</b>t.
- **PreToolUse can block.** <b>Ho</b>ok <b>ge</b>ts <b>to</b>ol <b>na</b>me + <b>inp</b>ut <b>a</b>s JSON <b>o</b>n <b>std</b>in. <b>Ex</b>it **0** = <b>proc</b>eed; <b>ex</b>it **2** = **block**, <b>std</b>err <b>f</b>ed <b>ba</b>ck <b>t</b>o <b>Cla</b>ude; <b>a</b>ny <b>oth</b>er <b>co</b>de = <b>n</b>on-<b>bloc</b>king <b>err</b>or <b>sho</b>wn <b>t</b>o <b>y</b>ou.
- <b>Enfo</b>rce <b>ha</b>rd <b>rul</b>es: <b>blo</b>ck <b>wri</b>tes <b>t</b>o <b>pr</b>od <b>con</b>fig, `rm -rf`, <b>comm</b>its <b>t</b>o <b>ma</b>in.
- `.claude/settings.json` = <b>proj</b>ect-<b>lev</b>el, <b>com</b>mit <b>f</b>or <b>t</b>he <b>te</b>am; <b>u</b>se `$CLAUDE_PROJECT_DIR` <b>t</b>o <b>refer</b>ence <b>proj</b>ect <b>scri</b>pts.
- <b>Ru</b>le: *<b>i</b>f <b>i</b>t <b>mu</b>st <b>hap</b>pen <b>eve</b>ry <b>ti</b>me <b>with</b>out <b>fa</b>il, <b>p</b>ut <b>i</b>t <b>i</b>n <b>a</b> <b>ho</b>ok, <b>n</b>ot <b>a</b> <b>pro</b>mpt.*

## 13. Quiz

7 <b>quest</b>ions; <b>n</b>ot <b>capt</b>ured (<b>star</b>ting <b>i</b>t <b>wou</b>ld <b>beg</b>in <b>a</b>n <b>atte</b>mpt).

## Quick-recall summary

- <b>Agen</b>tic <b>lo</b>op: <b>gat</b>her <b>cont</b>ext → <b>a</b>ct → <b>ver</b>ify → <b>rep</b>eat.
- <b>Mod</b>es: <b>man</b>ual, <b>acc</b>ept <b>edi</b>ts, <b>pl</b>an (<b>n</b>o <b>edi</b>ts), <b>au</b>to (<b>class</b>ifier <b>scre</b>ens). <b>Shi</b>ft+<b>T</b>ab <b>cyc</b>les.
- <b>Work</b>flow: <b>Expl</b>ore → <b>Pl</b>an → <b>Co</b>de → <b>Com</b>mit; <b>rev</b>iew <b>wi</b>th <b>a</b> <b>cle</b>an-<b>cont</b>ext <b>suba</b>gent / `/code-review`.
- <b>Cont</b>ext: `/compact` (<b>sa</b>me <b>feat</b>ure), `/clear` (<b>n</b>ew <b>feat</b>ure), `/context` (<b>insp</b>ect).
- <b>Rev</b>iew: `/diff`; <b>wat</b>ch <b>unrequ</b>ested <b>chan</b>ges, <b>weak</b>ened <b>tes</b>ts, <b>n</b>ew <b>de</b>ps/<b>ha</b>rd-<b>cod</b>ed <b>val</b>ues; `/rewind` <b>t</b>o <b>un</b>do; <b>tri</b>age <b>f</b>ix/<b>a</b>sk/<b>lea</b>ve.
- CLAUDE.md: <b>au</b>to-<b>loa</b>ded, <b>proj</b>ect <b>v</b>s <b>us</b>er <b>lev</b>el, `@` <b>impo</b>rts, `/init`, AGENTS.<b>m</b>d <b>fall</b>back.
- <b>Subag</b>ents: <b>o</b>wn <b>cont</b>ext, <b>ret</b>urn <b>summ</b>ary; `.claude/agents/`.
- MCP <b>sco</b>pes: <b>loc</b>al / <b>us</b>er / <b>proj</b>ect (`.mcp.json`); HTTP <b>v</b>s <b>std</b>io.
- <b>Hoo</b>ks: <b>determi</b>nistic; PreToolUse <b>ex</b>it 2 <b>blo</b>cks.
