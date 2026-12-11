# Course 8: Cost and Latency Optimization at Scale (exam domain 8%, 6 lessons)

> <b>Sou</b>rce: <b>Skil</b>ljar "<b>Cla</b>ude <b>Certi</b>fied <b>Devel</b>oper – <b>Profes</b>sional <b>Pr</b>ep <b>Cour</b>ses", <b>cou</b>rse *<b>Co</b>st <b>a</b>nd <b>Late</b>ncy <b>Optimi</b>zation <b>a</b>t <b>Sca</b>le*. <b>Paraph</b>rased; <b>co</b>de <b>short</b>ened. <b>Dem</b>os <b>reco</b>rded <b>Se</b>pt 2026 <b>o</b>n <b>Cla</b>ude <b>Son</b>net 5; <b>pri</b>ces <b>a</b>s <b>o</b>f <b>Se</b>pt 2026.

## Skip list: already in the Architect notes

| <b>Les</b>son | <b>Sa</b>me <b>a</b>s |
|---|---|
| <b>Choo</b>sing <b>t</b>he <b>rig</b>ht <b>mod</b>el | [<b>Archi</b>tect 05 §3](../claude-architect-path/05-claude-platform-101.md#3-choosing-the-right-model-api) |
| <b>Wh</b>at <b>i</b>s <b>thin</b>king? (<b>sa</b>me <b>tit</b>le <b>a</b>s <b>t</b>he <b>Plat</b>form 101 <b>les</b>son) | [<b>Archi</b>tect 05 §6](../claude-architect-path/05-claude-platform-101.md#6-extended-thinking) |

<b>Part</b>ial <b>over</b>lap: "<b>eff</b>ort <b>bef</b>ore <b>mod</b>el" <b>i</b>n [<b>Archi</b>tect 04](../claude-architect-path/04-choosing-the-right-claude-model.md) <b>a</b>nd <b>pro</b>mpt <b>cach</b>ing <b>bas</b>ics <b>i</b>n [<b>Archi</b>tect 05 §10](../claude-architect-path/05-claude-platform-101.md#10-context-management-api).

## Table of contents

- [1. <b>Choo</b>sing <b>t</b>he <b>rig</b>ht <b>eff</b>ort <b>lev</b>el <b>i</b>n <b>Cla</b>ude <b>Co</b>de](#1-choosing-the-right-effort-level-in-claude-code)
- [2. <b>C</b>ut <b>t</b>he <b>co</b>st <b>o</b>f <b>to</b>ol-<b>hea</b>vy <b>workf</b>lows](#2-cut-the-cost-of-tool-heavy-workflows)
- [3. <b>Para</b>llel <b>to</b>ol <b>call</b>ing: <b>c</b>ut <b>t</b>he <b>late</b>ncy](#3-parallel-tool-calling-cut-the-latency)
- [4. <b>Strea</b>ming <b>to</b>ol <b>cal</b>ls](#4-streaming-tool-calls)
- [<b>Qui</b>ck-<b>rec</b>all <b>summ</b>ary](#quick-recall-summary)

## 1. Choosing the right effort level in Claude Code

- **Effort = how hard the model works, not what it knows.** <b>Lev</b>els: **low, medium, high, xhigh, max** (<b>defa</b>ult <b>i</b>s <b>o</b>ne <b>o</b>f <b>t</b>he <b>mid</b>dle <b>t</b>wo, <b>depen</b>ding <b>o</b>n <b>t</b>he <b>mod</b>el; <b>tun</b>ed <b>s</b>o <b>mo</b>st <b>tas</b>ks <b>fin</b>ish <b>with</b>out <b>oversp</b>ending).
- <b>Tow</b>ard <b>l</b>ow: <b>le</b>ss <b>read</b>ing/<b>to</b>ol <b>cal</b>ls, <b>le</b>ss <b>thin</b>king, <b>few</b>er <b>tur</b>ns, <b>lit</b>tle <b>dou</b>ble-<b>chec</b>king. <b>Tow</b>ard <b>m</b>ax: <b>t</b>he <b>reve</b>rse.
- **Too low** <b>sho</b>ws <b>i</b>n <b>a</b> <b>sin</b>gle <b>rep</b>ly: <b>sto</b>ps <b>ear</b>ly <b>wi</b>th <b>unfin</b>ished <b>wo</b>rk (<b>r</b>e-<b>promp</b>ting <b>c</b>an <b>co</b>st <b>mo</b>re). **Too high** <b>sho</b>ws <b>on</b>ly <b>a</b>s <b>a</b> <b>patt</b>ern: <b>mo</b>re <b>tok</b>ens, <b>lon</b>ger <b>wai</b>ts, <b>overth</b>inking, <b>inven</b>ting <b>ext</b>ra <b>tas</b>ks.
- <b>Adj</b>ust <b>fr</b>om <b>t</b>he <b>defa</b>ult **one level at a time**: <b>do</b>wn <b>f</b>or <b>tas</b>ks <b>y</b>ou <b>kn</b>ow <b>a</b>re <b>sim</b>ple (<b>i</b>f <b>n</b>o <b>qual</b>ity <b>lo</b>ss, <b>ke</b>ep <b>goi</b>ng <b>do</b>wn); <b>u</b>p <b>f</b>or <b>lo</b>ng <b>mul</b>ti-<b>tu</b>rn <b>tas</b>ks <b>o</b>r <b>wo</b>rk **you can't quickly check yourself** (<b>mo</b>re <b>se</b>lf-<b>chec</b>king).
- **Effort or model?** <b>D</b>id <b>i</b>t <b>n</b>ot <b>t</b>ry <b>ha</b>rd <b>eno</b>ugh (<b>eff</b>ort) <b>o</b>r <b>n</b>ot <b>kn</b>ow <b>eno</b>ugh (<b>mod</b>el)? <b>Cha</b>nge <b>mod</b>el <b>on</b>ly <b>i</b>f <b>mo</b>re <b>eff</b>ort <b>di</b>dn'<b>t</b> <b>f</b>ix <b>i</b>t. <b>Exam</b>ple: <b>a</b> <b>f</b>ix <b>gues</b>sing <b>a</b>t <b>a</b>n <b>unco</b>mmon <b>libr</b>ary'<b>s</b> <b>ti</b>me-<b>zo</b>ne <b>rul</b>es = **knowledge miss**.
- **Changing model → restart at the default effort.** <b>Lev</b>el <b>nam</b>es <b>mat</b>ch <b>b</b>ut <b>me</b>an <b>diffe</b>rent <b>amou</b>nts <b>o</b>f <b>wo</b>rk <b>p</b>er <b>mod</b>el; <b>a</b> <b>mo</b>re <b>capa</b>ble <b>mod</b>el <b>m</b>ay <b>fin</b>ish <b>low</b>er <b>o</b>n <b>i</b>ts <b>di</b>al. <b>Revi</b>sit <b>g</b>o-<b>t</b>o <b>tas</b>ks <b>o</b>n <b>n</b>ew <b>mod</b>els <b>a</b>t <b>low</b>er <b>eff</b>ort.

**Setting effort:**

| <b>Met</b>hod | <b>Sco</b>pe |
|---|---|
| `--effort <level>` <b>a</b>t <b>lau</b>nch | <b>Th</b>is <b>sess</b>ion <b>on</b>ly |
| `/effort` (<b>sli</b>der), `/effort <level>`, `/effort auto` (<b>res</b>et <b>t</b>o <b>mod</b>el <b>defa</b>ult) | <b>Th</b>is <b>a</b>nd <b>fut</b>ure <b>sess</b>ions |
| ← → <b>i</b>n `/model` | <b>Th</b>is <b>a</b>nd <b>fut</b>ure <b>sess</b>ions |
| `effortLevel` <b>i</b>n <b>sett</b>ings (<b>l</b>ow–<b>xhi</b>gh, **not max**) | <b>Defa</b>ult <b>f</b>or <b>n</b>ew <b>sess</b>ions |
| `CLAUDE_CODE_EFFORT_LEVEL` <b>e</b>nv <b>v</b>ar (<b>lev</b>el <b>o</b>r `auto`) | <b>Every</b>thing |
| `effort` <b>i</b>n <b>ski</b>ll/<b>suba</b>gent <b>fro</b>nt <b>mat</b>ter | <b>Whi</b>le <b>th</b>at <b>ski</b>ll/<b>suba</b>gent <b>ru</b>ns |

- **Max is session-only** <b>unl</b>ess <b>s</b>et <b>b</b>y <b>e</b>nv <b>v</b>ar (<b>c</b>an'<b>t</b> <b>lea</b>ve <b>i</b>t <b>o</b>n <b>b</b>y <b>acci</b>dent).
- **Precedence (highest first):** <b>e</b>nv <b>v</b>ar → <b>ski</b>ll/<b>suba</b>gent <b>fro</b>nt <b>mat</b>ter (<b>whi</b>le <b>runn</b>ing) → <b>lev</b>el <b>s</b>et <b>i</b>n <b>th</b>is <b>sess</b>ion → `effortLevel` <b>i</b>n <b>sett</b>ings → <b>mod</b>el <b>defa</b>ult.
- **Ultracode** <b>i</b>s <b>n</b>ot <b>a</b>n <b>eff</b>ort <b>lev</b>el: <b>a</b> <b>sess</b>ion-<b>on</b>ly <b>sett</b>ing <b>runn</b>ing **xhigh** <b>a</b>nd, <b>f</b>or <b>substa</b>ntive <b>tas</b>ks, <b>orchest</b>rating <b>dyna</b>mic <b>mul</b>ti-<b>age</b>nt <b>workf</b>lows.

## 2. Cut the cost of tool-heavy workflows

<b>A</b>n <b>age</b>nt **re-sends everything every request** (<b>to</b>ol <b>defini</b>tions, <b>sys</b>tem <b>pro</b>mpt, <b>ques</b>tion, <b>a</b>ll <b>pri</b>or <b>to</b>ol <b>resu</b>lts) → <b>co</b>st <b>gro</b>ws <b>wi</b>th <b>ea</b>ch <b>ca</b>ll. <b>Meas</b>ure <b>wi</b>th `resp.usage.input_tokens` <b>p</b>er <b>resp</b>onse (<b>e</b>.g. <b>requ</b>est 1 = 606 <b>tok</b>ens; <b>requ</b>est 37 = 47,905).

**Programmatic tool calling (PTC):** <b>Cla</b>ude <b>wri</b>tes <b>a</b> **script** <b>th</b>at <b>cal</b>ls <b>yo</b>ur <b>too</b>ls; <b>t</b>he **code execution tool** <b>ru</b>ns <b>i</b>t <b>i</b>n <b>a</b> <b>conta</b>iner; **only what the script prints reaches Claude** (<b>r</b>aw <b>resu</b>lts <b>st</b>ay <b>i</b>n <b>t</b>he <b>scr</b>ipt).
- <b>Lim</b>its (<b>a</b>s <b>o</b>f <b>O</b>ct 2026): <b>n</b>ot <b>wi</b>th **`strict: true`** <b>too</b>ls; <b>n</b>ot <b>wi</b>th **`disable_parallel_tool_use`**; `tool_choice` <b>c</b>an'<b>t</b> <b>for</b>ce <b>a</b> <b>ca</b>ll <b>fr</b>om <b>t</b>he <b>scr</b>ipt; **not on Claude Haiku 4.5**; <b>ru</b>ns <b>o</b>n <b>t</b>he <b>Cla</b>ude API, <b>Cla</b>ude <b>Plat</b>form <b>o</b>n AWS, <b>a</b>nd <b>Foun</b>dry <b>deploy</b>ments <b>hos</b>ted <b>o</b>n <b>Anthr</b>opic.
- <b>Fo</b>ur <b>chan</b>ges: <b>a</b>dd <b>t</b>he <b>co</b>de <b>execu</b>tion <b>to</b>ol; <b>gi</b>ve <b>call</b>able <b>too</b>ls **`allowed_callers: ["code_execution_20260120"]`** (<b>th</b>at <b>vers</b>ion <b>o</b>r <b>lat</b>er); **send the container ID back** <b>wi</b>th <b>to</b>ol <b>resu</b>lts; **describe each tool's result shape** (<b>t</b>he <b>scr</b>ipt <b>par</b>ses <b>i</b>t).
- <b>Lo</b>op <b>conti</b>nues <b>o</b>n `tool_use` **and `pause_turn`**; <b>to</b>ol <b>resu</b>lts <b>g</b>o <b>t</b>o <b>t</b>he <b>scr</b>ipt, <b>n</b>ot <b>Cla</b>ude; <b>t</b>he <b>scr</b>ipt <b>c</b>an <b>ca</b>ll <b>too</b>ls <b>i</b>n <b>para</b>llel.

| <b>R</b>un | <b>Requ</b>ests | <b>To</b>ol <b>cal</b>ls | <b>Inp</b>ut <b>tok</b>ens | <b>Tok</b>en <b>co</b>st |
|---|---|---|---|---|
| <b>Clas</b>sic <b>lo</b>op | 42 | 41 | 1,124,799 | $2.29 |
| <b>Progra</b>mmatic | 3 | 41 | 28,486 | $0.0667 |

<b>Co</b>de <b>execu</b>tion <b>ti</b>me <b>i</b>s <b>bil</b>led <b>separ</b>ately. PTC <b>fi</b>ts **independent lookups**; <b>hel</b>ps <b>lit</b>tle <b>wh</b>en <b>Cla</b>ude <b>mu</b>st <b>rea</b>son <b>ov</b>er <b>ea</b>ch <b>res</b>ult <b>bef</b>ore <b>t</b>he <b>ne</b>xt <b>ca</b>ll.

**Prompt caching for tool definitions:** `TOOLS[-1]["cache_control"] = {"type": "ephemeral"}` <b>cac</b>hes <b>t</b>he <b>who</b>le <b>to</b>ol <b>li</b>st (<b>pre</b>fix <b>u</b>p <b>t</b>o <b>t</b>he <b>cac</b>he <b>poi</b>nt).
- <b>Son</b>net 5: **cache read = 0.1×** <b>inp</b>ut <b>pri</b>ce; **write = 1.25×**; <b>defa</b>ult TTL **5 min** (<b>rene</b>wed <b>o</b>n <b>u</b>se); `"ttl": "1h"` <b>cos</b>ts **2×** <b>t</b>o <b>wri</b>te.
- **Automatic caching:** <b>o</b>ne <b>t</b>op-<b>lev</b>el `cache_control` <b>fie</b>ld; API <b>pla</b>ces <b>t</b>he <b>cac</b>he <b>poi</b>nt.
- <b>Gotc</b>has: **changing any tool definition invalidates the whole cache**; <b>mini</b>mum <b>cache</b>able <b>pre</b>fix <b>o</b>n <b>Son</b>net 5 = **1,024 tokens** (<b>shor</b>ter → <b>sile</b>ntly <b>n</b>ot <b>cac</b>hed); <b>wi</b>th <b>cach</b>ing, `input_tokens` **excludes** <b>cac</b>hed <b>pre</b>fix → <b>tr</b>ue <b>tot</b>al = `input_tokens + cache_read_input_tokens + cache_creation_input_tokens`.
- <b>Exam</b>ple: 14 <b>too</b>ls / 3,305 <b>tok</b>ens, 8 <b>quest</b>ions: $0.0554 → $0.0154.
- <b>Ord</b>er: **caching first (one line), then test PTC** <b>o</b>n <b>re</b>al <b>traf</b>fic <b>compa</b>ring <b>bil</b>led <b>inp</b>ut <b>tok</b>ens.

## 3. Parallel tool calling: cut the latency

- <b>Cla</b>ude <b>requ</b>ests **independent tools in one response by default** (<b>seve</b>ral `tool_use` <b>blo</b>cks, <b>ea</b>ch <b>wi</b>th <b>i</b>ts <b>o</b>wn `id`). <b>De</b>mo: 19.9 <b>s</b> <b>seque</b>ntial <b>v</b>s **10.8 s** <b>para</b>llel.
- A <b>lo</b>op <b>read</b>ing <b>on</b>ly <b>t</b>he <b>fir</b>st <b>blo</b>ck <b>sen</b>ds <b>o</b>ne <b>res</b>ult → **the API rejects the request**. <b>Coll</b>ect <b>a</b>ll: `calls = [b for b in resp.content if b.type == "tool_use"]`.
- <b>R</b>un <b>th</b>em <b>concur</b>rently (`ThreadPoolExecutor().map`) <b>wh</b>en <b>th</b>ey **only read and don't depend on each other**; <b>r</b>un <b>sequen</b>tially <b>i</b>f <b>th</b>ey <b>cha</b>nge <b>da</b>ta <b>o</b>r <b>ne</b>ed <b>orde</b>ring.
- **One `tool_result` per `tool_use` (matching `tool_use_id`), all in ONE user message.** <b>Sepa</b>rate <b>mess</b>ages <b>ma</b>ke <b>t</b>he <b>hist</b>ory <b>lo</b>ok <b>seque</b>ntial → <b>Cla</b>ude <b>mak</b>es **fewer** <b>para</b>llel <b>cal</b>ls.
- <b>Fail</b>ures: <b>ret</b>urn <b>a</b> `tool_result` <b>wi</b>th <b>t</b>he <b>err</b>or <b>te</b>xt <b>a</b>nd **`is_error: true`** (<b>s</b>ay <b>wh</b>at <b>we</b>nt <b>wro</b>ng <b>a</b>nd <b>wh</b>at <b>t</b>o <b>t</b>ry) <b>s</b>o <b>o</b>ne <b>b</b>ad <b>ca</b>ll <b>doe</b>sn'<b>t</b> <b>ki</b>ll <b>t</b>he <b>lo</b>op. <b>Cont</b>ent <b>i</b>s <b>a</b> <b>str</b>ing <b>o</b>r <b>li</b>st <b>o</b>f <b>blo</b>cks.

## 4. Streaming tool calls

- <b>Prob</b>lem: <b>spin</b>ner <b>whi</b>le <b>Cla</b>ude <b>pic</b>ks <b>a</b> <b>to</b>ol, <b>wri</b>tes <b>inp</b>ut, <b>to</b>ol <b>ru</b>ns, <b>Cla</b>ude <b>answ</b>ers.
- <b>U</b>se **`client.messages.stream(...)`** → <b>ser</b>ver-<b>se</b>nt <b>eve</b>nts. A <b>to</b>ol <b>ca</b>ll <b>blo</b>ck: **`content_block_start`** (<b>cont</b>ains `type: tool_use`, `id`, **`name`**, <b>emp</b>ty <b>inp</b>ut) → **`content_block_delta`** <b>eve</b>nts <b>wi</b>th **`input_json_delta` / `partial_json`** <b>pie</b>ces → **`content_block_stop`**. (<b>Thin</b>king <b>blo</b>cks <b>m</b>ay <b>al</b>so <b>app</b>ear.)
- <b>O</b>n `content_block_start` <b>wi</b>th <b>a</b> `tool_use` <b>blo</b>ck, <b>sh</b>ow <b>a</b> <b>frie</b>ndly <b>sta</b>tus ("<b>Look</b>ing <b>u</b>p <b>proj</b>ect...") <b>fr</b>om <b>a</b> <b>na</b>me→<b>te</b>xt <b>m</b>ap.
- **`stream.get_final_message()`** <b>retu</b>rns <b>t</b>he <b>sa</b>me <b>obj</b>ect <b>a</b>s `messages.create`, <b>s</b>o <b>t</b>he <b>re</b>st <b>o</b>f <b>t</b>he <b>lo</b>op <b>i</b>s <b>uncha</b>nged.

## Quick-recall summary

- <b>Eff</b>ort: <b>knowl</b>edge <b>v</b>s <b>eff</b>ort <b>diagn</b>osis; <b>adj</b>ust <b>o</b>ne <b>lev</b>el <b>a</b>t <b>a</b> <b>ti</b>me; <b>res</b>et <b>t</b>o <b>defa</b>ult <b>wh</b>en <b>switc</b>hing <b>mod</b>el; <b>prece</b>dence <b>e</b>nv > <b>frontm</b>atter > <b>sess</b>ion > <b>sett</b>ings > <b>defa</b>ult; <b>m</b>ax <b>sess</b>ion-<b>on</b>ly; <b>Ultra</b>code ≠ <b>eff</b>ort.
- <b>To</b>ol-<b>hea</b>vy <b>co</b>st: PTC (`allowed_callers`, <b>conta</b>iner ID, <b>res</b>ult-<b>sha</b>pe <b>descri</b>ptions; <b>n</b>ot <b>Hai</b>ku 4.5, <b>n</b>ot <b>str</b>ict <b>too</b>ls) <b>a</b>nd <b>cach</b>ing (0.1× <b>re</b>ad, 1.25× <b>wri</b>te, 2× <b>f</b>or 1 <b>h</b>, 1,024-<b>tok</b>en <b>mini</b>mum, <b>a</b>ny <b>to</b>ol <b>cha</b>nge <b>invali</b>dates).
- <b>Para</b>llel <b>too</b>ls: <b>han</b>dle <b>eve</b>ry `tool_use`, <b>a</b>ll <b>resu</b>lts <b>i</b>n <b>o</b>ne <b>mess</b>age, `is_error` <b>f</b>or <b>fail</b>ures.
- <b>Strea</b>ming: <b>na</b>me <b>arri</b>ves <b>fir</b>st <b>i</b>n `content_block_start`; `partial_json` <b>del</b>tas; `get_final_message()`.
