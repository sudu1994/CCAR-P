# Course 2: Advanced Agent Architecture and Orchestration (exam domain 17%, 12 lessons)

> <b>Sou</b>rce: <b>Skil</b>ljar "<b>Cla</b>ude <b>Certi</b>fied <b>Devel</b>oper – <b>Profes</b>sional <b>Pr</b>ep <b>Cour</b>ses", <b>cou</b>rse *<b>Adva</b>nced <b>Age</b>nt <b>Archit</b>ecture <b>a</b>nd <b>Orchest</b>ration*. <b>Paraph</b>rased.

## Skip list: already in the Architect notes

7 <b>o</b>f <b>t</b>he 12 <b>less</b>ons <b>a</b>re <b>t</b>he <b>sa</b>me <b>pag</b>es <b>a</b>s <b>Archi</b>tect-<b>pa</b>th <b>less</b>ons. <b>Sk</b>ip <b>th</b>em <b>i</b>f <b>y</b>ou'<b>v</b>e <b>re</b>ad <b>tho</b>se <b>not</b>es:

| <b>Les</b>son | <b>Sa</b>me <b>a</b>s |
|---|---|
| <b>Wh</b>at <b>a</b>re <b>subag</b>ents? | [<b>Archi</b>tect 08 §1](../claude-architect-path/08-introduction-to-subagents.md#1-what-subagents-are) |
| <b>Desig</b>ning <b>effec</b>tive <b>subag</b>ents | [<b>Archi</b>tect 08 §3](../claude-architect-path/08-introduction-to-subagents.md#3-designing-effective-subagents) |
| <b>Usi</b>ng <b>subag</b>ents <b>effect</b>ively | [<b>Archi</b>tect 08 §4](../claude-architect-path/08-introduction-to-subagents.md#4-when-to-use-and-avoid-subagents) |
| <b>Wh</b>at <b>i</b>s <b>to</b>ol <b>u</b>se? | [<b>Archi</b>tect 05 §5](../claude-architect-path/05-claude-platform-101.md#5-tool-use) |
| <b>Wh</b>at <b>a</b>re <b>mana</b>ged <b>age</b>nts? | [<b>Archi</b>tect 05 §11](../claude-architect-path/05-claude-platform-101.md#11-what-managed-agents-are) |
| <b>Buil</b>ding <b>yo</b>ur <b>fir</b>st <b>mana</b>ged <b>age</b>nt | [<b>Archi</b>tect 05 §12](../claude-architect-path/05-claude-platform-101.md#12-building-your-first-managed-agent) |
| <b>Cont</b>ext <b>manag</b>ement | [<b>Archi</b>tect 05 §10](../claude-architect-path/05-claude-platform-101.md#10-context-management-api) |

**New material below:** <b>cont</b>ext <b>a</b>nd <b>co</b>st, <b>shar</b>ing <b>ski</b>lls, <b>valid</b>ating <b>ski</b>lls, <b>ski</b>lls <b>a</b>s <b>institu</b>tional <b>knowl</b>edge (+ <b>hoo</b>ks <b>a</b>s <b>guard</b>rails), <b>plug</b>ins.

## Table of contents

- [1. <b>H</b>ow <b>cont</b>ext <b>affe</b>cts <b>perfor</b>mance <b>a</b>nd <b>co</b>st](#1-how-context-affects-performance-and-cost)
- [2. <b>Shar</b>ing <b>ski</b>lls](#2-sharing-skills)
- [3. <b>Valid</b>ating <b>ski</b>lls <b>f</b>or <b>plug</b>ins (<b>eva</b>ls)](#3-validating-skills-for-plugins-evals)
- [4. <b>Ski</b>lls <b>a</b>s <b>institu</b>tional <b>knowl</b>edge](#4-skills-as-institutional-knowledge)
- [5. <b>Plug</b>ins](#5-plugins)
- [<b>Qui</b>ck-<b>rec</b>all <b>summ</b>ary](#quick-recall-summary)

## 1. How context affects performance and cost

<b>Part</b>ial <b>over</b>lap <b>wi</b>th [<b>Archi</b>tect 01](../claude-architect-path/01-ai-capabilities-and-limitations.md) (<b>knowl</b>edge, <b>work</b>ing <b>mem</b>ory). <b>Wro</b>ng <b>answ</b>ers <b>usua</b>lly <b>co</b>me <b>fr</b>om **missing, incorrect or low-quality context**, <b>n</b>ot <b>decep</b>tion.

<b>Thr</b>ee <b>sour</b>ces <b>o</b>f <b>a</b>n <b>ans</b>wer, <b>i</b>n <b>ord</b>er:
1. **Parametric memory**: <b>knowl</b>edge <b>bak</b>ed <b>in</b>to <b>t</b>he <b>weig</b>hts, <b>a</b> <b>si</b>de <b>eff</b>ect <b>o</b>f <b>lear</b>ning <b>t</b>o <b>pred</b>ict <b>te</b>xt; <b>str</b>ong <b>o</b>n <b>com</b>mon <b>fac</b>ts, <b>wea</b>ker <b>o</b>n <b>nic</b>he/<b>rec</b>ent <b>on</b>es.
2. **Context you supply**: <b>past</b>ing <b>a</b> <b>fa</b>ct <b>o</b>r <b>attac</b>hing <b>a</b> <b>docu</b>ment <b>tur</b>ns <b>a</b>n <b>impos</b>sible <b>ques</b>tion ("<b>gue</b>st <b>wi</b>fi <b>pass</b>word <b>a</b>t <b>o</b>ur <b>Lake</b>side <b>off</b>ice?") <b>in</b>to <b>a</b>n <b>ea</b>sy <b>o</b>ne. <b>Giv</b>ing <b>i</b>t <b>every</b>thing = **context stuffing**; <b>i</b>t <b>wor</b>ks <b>wit</b>hin <b>lim</b>its.
3. **Agentic context**: <b>Cla</b>ude <b>deci</b>des <b>ea</b>ch <b>tu</b>rn <b>whet</b>her <b>t</b>o <b>ans</b>wer <b>fr</b>om <b>wh</b>at <b>i</b>t <b>h</b>as <b>o</b>r <b>ca</b>ll <b>a</b> <b>to</b>ol (<b>sea</b>rch, <b>cale</b>ndar, <b>mess</b>ages), <b>a</b>nd <b>on</b>ly <b>too</b>ls <b>actu</b>ally <b>loa</b>ded. <b>Hig</b>her **effort** → <b>mo</b>re <b>lik</b>ely <b>t</b>o <b>sea</b>rch/<b>re</b>ad/<b>che</b>ck (<b>bet</b>ter <b>ans</b>wer, <b>big</b>ger <b>win</b>dow).

- <b>Flag</b>ship <b>mod</b>els <b>ho</b>ld <b>u</b>p <b>t</b>o **~1M tokens** (~<b>thr</b>ee <b>cop</b>ies <b>o</b>f *<b>Mo</b>by-<b>Di</b>ck*). <b>I</b>t <b>sti</b>ll <b>fil</b>ls <b>beca</b>use <b>mo</b>st <b>tok</b>ens <b>ar</b>en'<b>t</b> <b>you</b>rs: <b>i</b>n <b>t</b>he <b>de</b>mo <b>t</b>he <b>typ</b>ed <b>ques</b>tion <b>w</b>as 28 <b>tok</b>ens, <b>sys</b>tem <b>pro</b>mpt 345, <b>o</b>ne <b>sea</b>rch <b>res</b>ult 184.
- **Compaction:** <b>ne</b>ar <b>t</b>he <b>lim</b>it <b>t</b>he <b>a</b>pp <b>withh</b>olds <b>yo</b>ur <b>tu</b>rn, <b>as</b>ks <b>Cla</b>ude <b>t</b>o <b>summa</b>rize <b>t</b>he <b>conver</b>sation, <b>repl</b>aces <b>hist</b>ory <b>wi</b>th <b>t</b>he <b>summ</b>ary, <b>th</b>en <b>sen</b>ds <b>yo</b>ur <b>tu</b>rn. <b>Bet</b>ter <b>th</b>an <b>ear</b>ly <b>vers</b>ions <b>b</b>ut <b>sti</b>ll <b>a</b> <b>summ</b>ary <b>th</b>at **can lose details**.
- **Written memory** (<b>v</b>s <b>param</b>etric): <b>Cla</b>ude <b>wri</b>tes <b>not</b>es <b>i</b>n <b>o</b>ne <b>conver</b>sation <b>th</b>at <b>a</b>re <b>inse</b>rted <b>a</b>t <b>t</b>he <b>sta</b>rt <b>o</b>f <b>t</b>he <b>ne</b>xt. <b>Cla</b>ude <b>Co</b>de <b>us</b>es **CLAUDE.md** <b>fil</b>es; <b>cla</b>ude.<b>a</b>i <b>kee</b>ps <b>mem</b>ory <b>i</b>n <b>sett</b>ings. <b>Go</b>od <b>mem</b>ory <b>kee</b>ps **durable** <b>fac</b>ts (<b>proj</b>ect, <b>prefer</b>ences, <b>relatio</b>nships) <b>a</b>nd **looks up** <b>chang</b>eable <b>deta</b>ils (RSVP <b>cou</b>nts, <b>quo</b>tes).
- **Prepended context** (<b>exam</b>ple ~19k <b>tok</b>ens <b>bef</b>ore <b>yo</b>ur <b>fir</b>st <b>mess</b>age): <b>sys</b>tem <b>pro</b>mpt (~9k, <b>writ</b>ten <b>b</b>y <b>t</b>he <b>a</b>pp <b>devel</b>oper), <b>mem</b>ory, <b>too</b>ls, <b>ski</b>lls, <b>e</b>tc. <b>Anthr</b>opic <b>publi</b>shes <b>i</b>ts <b>ap</b>ps' <b>sys</b>tem <b>prom</b>pts.
- **Context is re-sent every turn** → <b>a</b> <b>sho</b>rt <b>ques</b>tion <b>la</b>te <b>i</b>n <b>a</b> <b>lo</b>ng <b>ch</b>at <b>cos</b>ts <b>mo</b>re <b>th</b>an <b>i</b>n <b>a</b> <b>fre</b>sh <b>o</b>ne; **starting a new chat** <b>c</b>an <b>b</b>e <b>chea</b>pest <b>a</b>nd <b>fast</b>est.

## 2. Sharing skills

| <b>Met</b>hod | <b>H</b>ow | <b>Be</b>st <b>f</b>or |
|---|---|---|
| <b>Repos</b>itory | <b>Com</b>mit <b>t</b>o **`.claude/skills`**; <b>ever</b>yone <b>w</b>ho <b>clo</b>nes/<b>pul</b>ls <b>ge</b>ts <b>i</b>t | <b>Te</b>am <b>stand</b>ards, <b>proj</b>ect <b>workf</b>lows, <b>code</b>base-<b>spec</b>ific <b>ski</b>lls |
| <b>Plu</b>gin | `skills/<name>/SKILL.md` <b>ins</b>ide <b>a</b> <b>plu</b>gin, <b>distri</b>buted <b>v</b>ia <b>a</b> **marketplace** | <b>Ski</b>lls <b>use</b>ful <b>bey</b>ond <b>o</b>ne <b>proj</b>ect/<b>te</b>am |
| <b>Enter</b>prise <b>mana</b>ged <b>sett</b>ings | `.claude/skills/` <b>ins</b>ide <b>t</b>he <b>mana</b>ged <b>sett</b>ings <b>direc</b>tory (<b>e</b>.g. `/etc/claude-code/.claude/skills/` <b>o</b>n <b>Lin</b>ux) | **Must**-<b>ha</b>ve <b>stand</b>ards, <b>secu</b>rity, <b>compl</b>iance. **Highest priority**: <b>overr</b>ides <b>pers</b>onal <b>a</b>nd <b>proj</b>ect <b>ski</b>lls <b>wi</b>th <b>t</b>he <b>sa</b>me <b>na</b>me |

- <b>Mana</b>ged <b>sett</b>ings <b>al</b>so <b>cont</b>rol <b>plug</b>ins, <b>e</b>.g. **`strictKnownMarketplaces`** (<b>allow</b>list <b>o</b>f <b>market</b>place <b>sour</b>ces, <b>e</b>.g. `{"source": "github", "repo": "acme-corp/approved-plugins"}`, `{"source": "url", "url": ".../marketplace.json"}`).
- **Skills and subagents (gotcha):** <b>a</b> <b>suba</b>gent **doesn't see skills you already invoked**; <b>i</b>t <b>sta</b>rts <b>fre</b>sh (<b>unl</b>ess <b>i</b>t'<b>s</b> <b>a</b> **fork**, <b>whi</b>ch <b>cop</b>ies <b>yo</b>ur <b>conver</b>sation). <b>Wi</b>th <b>t</b>he **Skill tool** <b>i</b>t <b>c</b>an <b>sti</b>ll <b>fi</b>nd <b>a</b>nd <b>inv</b>oke <b>ski</b>lls.
- **Built-in agents (Explore, Plan) don't preload skills.** <b>On</b>ly **custom subagents** <b>prel</b>oad, <b>v</b>ia <b>t</b>he **`skills:` front-matter field**; <b>prelo</b>aded <b>ski</b>lls <b>lo</b>ad **in full** <b>a</b>t <b>sta</b>rt (<b>n</b>ot <b>o</b>n <b>dem</b>and). <b>I</b>f <b>y</b>ou <b>s</b>et <b>a</b> `tools` <b>li</b>st, <b>ke</b>ep **`Skill`** <b>i</b>n <b>i</b>t.

```yaml
---
name: frontend-security-accessibility-reviewer
tools: Bash, Glob, Grep, Read, WebFetch, WebSearch, Skill
model: sonnet
skills: accessibility-audit, performance-check
---
```

## 3. Validating skills for plugins (evals)

- A <b>sha</b>red <b>ski</b>ll <b>i</b>s <b>a</b> <b>sma</b>ll <b>prod</b>uct. <b>Yo</b>ur <b>o</b>wn <b>u</b>se <b>hid</b>es <b>ed</b>ge <b>cas</b>es; <b>teamm</b>ates <b>phr</b>ase <b>thi</b>ngs <b>differ</b>ently. <b>A</b>n **eval** = <b>reali</b>stic <b>requ</b>est <b>i</b>n, <b>jud</b>ge <b>wh</b>at <b>com</b>es <b>o</b>ut, <b>te</b>ll <b>Cla</b>ude <b>wh</b>at <b>t</b>o <b>f</b>ix. <b>N</b>o <b>co</b>de <b>nee</b>ded.
- **skill-creator** (<b>Cla</b>ude'<b>s</b> <b>bui</b>lt-<b>i</b>n <b>ski</b>ll-<b>buil</b>ding <b>hel</b>per) <b>gener</b>ates **2+ realistic prompts** <b>a</b>nd, <b>f</b>or <b>ea</b>ch, <b>a</b> **pair of outputs: with the skill and without it** (<b>base</b>line), <b>s</b>o <b>y</b>ou <b>s</b>ee <b>t</b>he <b>diffe</b>rence <b>t</b>he <b>ski</b>ll <b>mak</b>es.
- <b>Rev</b>iew <b>ea</b>ch <b>pa</b>ir: <b>wou</b>ld I <b>u</b>se <b>t</b>he <b>ski</b>ll <b>vers</b>ion? <b>I</b>f <b>n</b>ot, <b>b</b>e **specific** ("<b>skip</b>ped <b>t</b>he <b>execu</b>tive <b>summ</b>ary", <b>n</b>ot "<b>n</b>ot <b>qui</b>te <b>rig</b>ht"). <b>Sub</b>mit → <b>Cla</b>ude <b>revi</b>ses <b>t</b>he <b>ski</b>ll → <b>r</b>e-<b>r</b>un.
- **Change one thing at a time.** <b>Usua</b>lly 1–2 <b>rou</b>nds. <b>Sh</b>ip <b>b</b>ar: <b>t</b>he <b>cas</b>es <b>y</b>ou <b>ca</b>re <b>abo</b>ut <b>a</b>re **meaningfully better than baseline**, <b>a</b>nd <b>y</b>ou'<b>v</b>e **named the cases you don't handle yet**. <b>Gre</b>at <b>o</b>n <b>fir</b>st <b>pa</b>ss → <b>do</b>ne.
- <b>De</b>mo: <b>meet</b>ing-<b>rec</b>ap <b>ski</b>ll <b>chec</b>ked <b>agai</b>nst "<b>hou</b>se <b>rul</b>es" (<b>lea</b>ds <b>wi</b>th <b>decis</b>ions; <b>eve</b>ry <b>act</b>ion <b>it</b>em <b>h</b>as <b>own</b>er + <b>da</b>te; <b>op</b>en <b>quest</b>ions <b>cal</b>led <b>o</b>ut; <b>und</b>er 150 <b>wor</b>ds): <b>wi</b>th <b>ski</b>ll 4/4, <b>with</b>out 1/4.

## 4. Skills as institutional knowledge

> <b>Wri</b>te <b>a</b> <b>ski</b>ll <b>f</b>or <b>institu</b>tional <b>knowl</b>edge <b>th</b>at **must be applied consistently**; <b>d</b>on'<b>t</b> <b>wri</b>te <b>o</b>ne <b>f</b>or <b>thi</b>ngs <b>th</b>at <b>bel</b>ong <b>i</b>n CLAUDE.<b>m</b>d <b>o</b>r <b>a</b> <b>pro</b>mpt.

- <b>Prer</b>eqs: <b>no</b>ne (CLAUDE.<b>m</b>d <b>hel</b>ps). <b>Inf</b>ra: **one policy with a named owner and a written source of truth**.
- <b>Ste</b>ps: <b>pi</b>ck <b>o</b>ne <b>inconsi</b>stently <b>enfo</b>rced <b>ru</b>le (<b>secu</b>rity <b>stan</b>dard, API <b>conve</b>ntion, <b>bra</b>nd <b>ru</b>le) → <b>wri</b>te <b>i</b>t <b>a</b>s <b>a</b> <b>ski</b>ll (<b>fro</b>nt <b>mat</b>ter = <b>wh</b>en <b>i</b>t <b>trig</b>gers; <b>bo</b>dy = <b>wh</b>at <b>t</b>o <b>d</b>o), <b>fr</b>om <b>t</b>he <b>own</b>er'<b>s</b> <b>sou</b>rce → <b>p</b>ut <b>i</b>t <b>i</b>n `.claude/skills/<name>/` <b>o</b>r <b>a</b> <b>plu</b>gin → **test it triggers** <b>wi</b>th <b>differ</b>ently <b>phra</b>sed <b>requ</b>ests → <b>wh</b>en <b>pol</b>icy <b>chan</b>ges, <b>upd</b>ate <b>t</b>he <b>ski</b>ll <b>wi</b>th **owner sign-off** → <b>engin</b>eers <b>g</b>et <b>i</b>t <b>ne</b>xt <b>sess</b>ion.
- <b>Exam</b>ple `secure-api-review`: <b>gate</b>way JWT <b>o</b>n <b>eve</b>ry <b>endp</b>oint (<b>n</b>o <b>anony</b>mous <b>rou</b>tes <b>outs</b>ide `/health`); <b>vali</b>date <b>bod</b>ies <b>agai</b>nst OpenAPI, <b>rej</b>ect <b>unkn</b>own <b>fie</b>lds; <b>aud</b>it <b>eve</b>nt (<b>act</b>or, <b>act</b>ion, <b>ent</b>ity, <b>times</b>tamp) <b>o</b>n <b>sta</b>te <b>chan</b>ges; **pii-tagged fields never in logs or errors**; <b>r</b>un `scripts/check-endpoints.sh` <b>a</b>nd <b>incl</b>ude <b>out</b>put.
- **Governance:** <b>a</b> <b>ski</b>ll <b>i</b>s <b>a</b>n **advisory** <b>cont</b>rol; <b>noth</b>ing <b>for</b>ces <b>compl</b>iance. A <b>mu</b>st-<b>ho</b>ld <b>pol</b>icy <b>nee</b>ds <b>a</b> **deterministic** <b>lay</b>er: <b>a</b> **hook** <b>th</b>at <b>blo</b>cks <b>a</b>t <b>t</b>he <b>ed</b>it + <b>t</b>he <b>sa</b>me <b>che</b>ck <b>o</b>n <b>t</b>he **PR**. "<b>T</b>he <b>ski</b>ll <b>mak</b>es <b>viola</b>tions <b>ra</b>re <b>a</b>nd <b>t</b>he <b>ho</b>ok <b>mak</b>es <b>th</b>em <b>clo</b>se <b>t</b>o <b>impos</b>sible." <b>Ski</b>ll <b>invoca</b>tions <b>a</b>re <b>log</b>ged <b>i</b>n <b>sess</b>ion <b>tra</b>ces; <b>ski</b>ll <b>chan</b>ges <b>a</b>re <b>revi</b>ewed <b>li</b>ke <b>co</b>de.
- **Measure:** <b>lead</b>ing = <b>ti</b>me <b>fr</b>om <b>pol</b>icy <b>appr</b>oval <b>t</b>o <b>ski</b>ll <b>mer</b>ge; <b>lagg</b>ing = PR <b>find</b>ings <b>cit</b>ing <b>t</b>he <b>pol</b>icy (<b>sho</b>uld <b>tre</b>nd <b>t</b>o <b>ze</b>ro; <b>i</b>f <b>n</b>ot, <b>t</b>he <b>ski</b>ll <b>i</b>sn'<b>t</b> <b>trigg</b>ering <b>o</b>r <b>h</b>as <b>drif</b>ted).

**Hooks as build-time guardrails:** <b>blo</b>ck <b>edi</b>ts <b>t</b>o <b>prote</b>cted <b>pat</b>hs, <b>r</b>un <b>forma</b>tter/<b>lin</b>ter <b>aft</b>er <b>edi</b>ts, <b>ke</b>ep <b>creden</b>tials <b>o</b>ut <b>o</b>f <b>dif</b>fs, <b>ba</b>ck <b>a</b>ny <b>mu</b>st-<b>ho</b>ld <b>ski</b>ll. <b>Ke</b>ep <b>bui</b>ld <b>hoo</b>ks **fast and scoped to the changed file**; <b>hea</b>vy <b>che</b>cks (<b>fu</b>ll <b>te</b>st <b>sui</b>te) <b>a</b>t <b>com</b>mit/PR.

```json
{"hooks": {"PostToolUse": [{"matcher": "Edit|Write",
  "hooks": [{"type": "command", "command": "${CLAUDE_PROJECT_DIR}/.claude/hooks/api-policy.sh", "args": []}]}]}}
```

- <b>Emp</b>ty `args` <b>li</b>st → <b>scr</b>ipt <b>r</b>un **directly, not through a shell**.
- <b>T</b>he <b>scr</b>ipt <b>rea</b>ds `tool_input.file_path` (<b>j</b>q), <b>exi</b>ts 0 <b>f</b>or <b>n</b>on-<b>endp</b>oint <b>fil</b>es, <b>ru</b>ns <b>t</b>he <b>che</b>ck, <b>a</b>nd <b>o</b>n <b>fail</b>ure <b>pri</b>nts <b>t</b>o <b>std</b>err <b>a</b>nd **exits 2**.
- A **PostToolUse hook can't undo the edit**; <b>ex</b>it 2 <b>sho</b>ws <b>Cla</b>ude <b>t</b>he <b>mess</b>age <b>s</b>o <b>i</b>t <b>fix</b>es <b>t</b>he <b>li</b>ne.
- **Edit|Write hooks don't fire when a shell command rewrites a file** → <b>r</b>un <b>t</b>he <b>sa</b>me <b>scr</b>ipt <b>a</b>s <b>a</b> **required PR check** (<b>bra</b>nch <b>prote</b>ction).
- <b>Appr</b>oval-<b>ask</b>ing <b>hoo</b>ks <b>bel</b>ong <b>a</b>t **deploy** <b>gat</b>es, <b>n</b>ot <b>bui</b>ld (<b>a</b> <b>hum</b>an <b>pro</b>mpt <b>dur</b>ing <b>bui</b>ld <b>blo</b>cks <b>eve</b>ry <b>para</b>llel <b>sess</b>ion).

## 5. Plugins

- A **plugin** = <b>o</b>ne <b>instal</b>lable, <b>versi</b>oned <b>un</b>it <b>bund</b>ling **skills, subagents, hooks, MCP server configs**, <b>pl</b>us LSP <b>serv</b>ers, <b>backg</b>round <b>moni</b>tors, <b>the</b>mes, <b>a</b>nd <b>a</b> <b>sli</b>ce <b>o</b>f <b>sett</b>ings.
- <b>Inst</b>all: `/plugin install github@claude-plugins-official` (<b>sho</b>ws <b>deta</b>ils <b>a</b>nd <b>sco</b>pe <b>fir</b>st; <b>m</b>ay <b>pro</b>mpt `/reload-plugins`, <b>o</b>r `--force` <b>i</b>f <b>a</b> <b>rel</b>oad <b>wou</b>ld <b>r</b>e-<b>re</b>ad <b>t</b>he <b>who</b>le <b>conver</b>sation).
- <b>Te</b>am: <b>a</b>dd <b>a</b> <b>priv</b>ate **marketplace** <b>on</b>ce: `/plugin marketplace add your-org/claude-plugins` → <b>cent</b>ral <b>disco</b>very, <b>vers</b>ions, <b>upda</b>tes. <b>Bro</b>wse <b>i</b>n <b>t</b>he **Discover** <b>t</b>ab.
- **Read before you install:** <b>a</b> <b>plu</b>gin <b>ru</b>ns <b>co</b>de **with your privileges**; <b>i</b>ts <b>hoo</b>ks <b>fi</b>re <b>o</b>n <b>eve</b>ry <b>matc</b>hing <b>to</b>ol <b>ca</b>ll (<b>e</b>.g. <b>a</b> <b>St</b>op <b>ho</b>ok <b>cou</b>ld <b>ca</b>ll <b>a</b> <b>netw</b>ork <b>endp</b>oint <b>sile</b>ntly). <b>Cla</b>ude <b>Co</b>de <b>sho</b>ws <b>wh</b>at <b>i</b>t <b>inst</b>alls, <b>estim</b>ated <b>cont</b>ext <b>co</b>st, <b>a</b>nd <b>a</b> <b>warn</b>ing <b>th</b>at <b>Anthr</b>opic <b>doe</b>sn'<b>t</b> <b>cont</b>rol <b>thi</b>rd-<b>par</b>ty <b>plug</b>ins. <b>Commu</b>nity <b>market</b>place <b>list</b>ing = <b>t</b>he <b>aut</b>hor <b>submi</b>tted <b>i</b>t; <b>offi</b>cial <b>market</b>place <b>i</b>s <b>cura</b>ted <b>separ</b>ately. **Listed ≠ trusted.**
- **Components run alongside yours:** **hooks stack** (<b>plu</b>gin + <b>you</b>rs <b>bo</b>th <b>fi</b>re). <b>Ski</b>lls/<b>age</b>nts/<b>comm</b>ands <b>a</b>re **namespaced** <b>b</b>y <b>plu</b>gin <b>na</b>me. A <b>plu</b>gin `settings.json` <b>i</b>s <b>hono</b>red <b>f</b>or <b>on</b>ly **two keys**: `agent` <b>a</b>nd <b>t</b>he <b>suba</b>gent <b>sta</b>tus <b>li</b>ne. **`agent` promotes a plugin subagent to the main thread** (<b>i</b>ts <b>sys</b>tem <b>pro</b>mpt, <b>too</b>ls, <b>mod</b>el) → <b>chan</b>ges <b>defa</b>ult <b>behav</b>iour.
- **Packaging:** <b>sa</b>me `.claude` <b>sha</b>pe: <b>o</b>ne <b>fol</b>der <b>p</b>er <b>ski</b>ll, <b>o</b>ne <b>m</b>d <b>p</b>er <b>suba</b>gent <b>und</b>er `agents/`, `hooks/hooks.json` <b>a</b>nd `.mcp.json` <b>a</b>t <b>plu</b>gin <b>ro</b>ot; <b>disco</b>vered <b>b</b>y <b>conve</b>ntion. <b>Opti</b>onal <b>mani</b>fest **`.claude-plugin/plugin.json`** (<b>na</b>me, <b>vers</b>ion, <b>descri</b>ption, <b>aut</b>hor). **`name` is the only required field**; <b>i</b>t <b>names</b>paces <b>ski</b>lls <b>a</b>s **`/plugin-name:skill-name`**. <b>Vers</b>ion <b>i</b>t <b>li</b>ke <b>a</b> <b>depen</b>dency.

## Quick-recall summary

- <b>Answ</b>ers <b>co</b>me <b>fr</b>om <b>weig</b>hts, <b>supp</b>lied <b>cont</b>ext, <b>o</b>r <b>too</b>ls <b>Cla</b>ude <b>choo</b>ses <b>t</b>o <b>ca</b>ll; <b>eff</b>ort <b>rai</b>ses <b>to</b>ol <b>u</b>se.
- <b>Cont</b>ext <b>r</b>e-<b>se</b>nt <b>eve</b>ry <b>tu</b>rn; <b>compa</b>ction <b>i</b>s <b>los</b>sy; <b>writ</b>ten <b>mem</b>ory = <b>dura</b>ble <b>fac</b>ts <b>on</b>ly.
- <b>Ski</b>ll <b>distri</b>bution: <b>re</b>po `.claude/skills` < <b>plu</b>gin/<b>market</b>place < <b>enter</b>prise <b>mana</b>ged (<b>high</b>est <b>prio</b>rity); `strictKnownMarketplaces`.
- <b>Subag</b>ents <b>d</b>on'<b>t</b> <b>inhe</b>rit <b>invo</b>ked <b>ski</b>lls; <b>on</b>ly <b>cus</b>tom <b>subag</b>ents <b>prel</b>oad <b>v</b>ia `skills:`; <b>ke</b>ep `Skill` <b>i</b>n `tools`.
- <b>Eva</b>ls <b>v</b>ia <b>ski</b>ll-<b>crea</b>tor: <b>wi</b>th <b>v</b>s <b>with</b>out <b>ski</b>ll; <b>o</b>ne <b>cha</b>nge <b>a</b>t <b>a</b> <b>ti</b>me.
- <b>Ski</b>ll = <b>advi</b>sory; <b>ho</b>ok (<b>ex</b>it 2) + <b>requ</b>ired PR <b>che</b>ck = <b>determi</b>nistic. <b>Ed</b>it|<b>Wri</b>te <b>hoo</b>ks <b>mi</b>ss <b>she</b>ll <b>edi</b>ts.
- <b>Plug</b>ins: <b>re</b>ad <b>bef</b>ore <b>inst</b>all; <b>hoo</b>ks <b>sta</b>ck; `agent` <b>k</b>ey <b>c</b>an <b>ta</b>ke <b>ov</b>er <b>t</b>he <b>ma</b>in <b>thr</b>ead; `name` <b>i</b>s <b>t</b>he <b>on</b>ly <b>requ</b>ired <b>mani</b>fest <b>fie</b>ld.
