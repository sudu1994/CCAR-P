# Domain 3: Integration (21%)

> **Reading note.** <b>Th</b>is <b>fi</b>le <b>i</b>s <b>se</b>lf-<b>conta</b>ined. <b>To</b>ol <b>u</b>se, MCP, <b>retri</b>eval, <b>idempo</b>tency <b>a</b>nd <b>st</b>op <b>reas</b>ons <b>a</b>re <b>expla</b>ined <b>he</b>re <b>a</b>nd <b>i</b>n <b>mo</b>re <b>dep</b>th <b>i</b>n [<b>t</b>he <b>bas</b>ics <b>pa</b>ge](00-claude-basics.md). <b>Abbrevi</b>ations <b>a</b>re <b>spel</b>led <b>o</b>ut <b>o</b>n <b>fir</b>st <b>u</b>se <b>a</b>nd <b>lis</b>ted <b>i</b>n <b>t</b>he [<b>glos</b>sary](00-abbreviations-glossary.md).

> **About 13 of the 60 scored items. The biggest domain.**
>
> <b>Tes</b>ts <b>h</b>ow <b>Cla</b>ude <b>syst</b>ems <b>conn</b>ect <b>t</b>o <b>t</b>he <b>re</b>st <b>o</b>f <b>t</b>he <b>enter</b>prise: <b>to</b>ol <b>permis</b>sions, <b>creden</b>tials, <b>perfor</b>mance <b>tra</b>de-<b>of</b>fs, <b>monit</b>oring, <b>retri</b>eval <b>des</b>ign, <b>conne</b>ction <b>mecha</b>nisms (<b>Mod</b>el <b>Cont</b>ext <b>Prot</b>ocol [MCP], <b>dir</b>ect API, <b>age</b>nt-<b>t</b>o-<b>age</b>nt), <b>h</b>ow <b>mu</b>ch <b>cont</b>ext <b>t</b>o <b>lo</b>ad <b>u</b>p <b>fro</b>nt, <b>a</b>nd <b>produ</b>ction <b>reliab</b>ility (<b>ra</b>te <b>lim</b>its, <b>retr</b>ies, <b>idempo</b>tency, <b>fallb</b>acks).
>
> <b>Ta</b>gs <b>li</b>ke `[also: SCS]` <b>ma</b>rk <b>mate</b>rial <b>y</b>ou <b>m</b>et <b>i</b>n <b>anot</b>her <b>ex</b>am. <b>I</b>t'<b>s</b> <b>sti</b>ll <b>cove</b>red <b>i</b>n <b>fu</b>ll <b>he</b>re.

## Table of contents

- [<b>Ex</b>am <b>ski</b>lls](03-integration.md#exam-skills)
- [3.1 <b>Lea</b>st-<b>privi</b>lege <b>to</b>ol <b>configu</b>ration](03-integration.md#31-least-privilege-tool-configuration)
- [3.2 <b>Authent</b>ication <b>a</b>nd <b>authori</b>zation <b>post</b>ure](03-integration.md#32-authentication-and-authorization-posture)
- [3.3 <b>Relie</b>ving <b>t</b>he <b>bind</b>ing <b>perfor</b>mance <b>const</b>raint](03-integration.md#33-relieving-the-binding-performance-constraint)
- [3.4 <b>Instrume</b>ntation <b>a</b>nd <b>monit</b>oring <b>ga</b>ps](03-integration.md#34-instrumentation-and-monitoring-gaps)
- [3.5 <b>Retri</b>eval <b>archit</b>ecture <b>selec</b>tion](03-integration.md#35-retrieval-architecture-selection)
- [3.6 <b>Conne</b>ction <b>mecha</b>nism <b>selec</b>tion](03-integration.md#36-connection-mechanism-selection)
- [3.7 <b>Progre</b>ssive <b>disco</b>very <b>v</b>s <b>monol</b>ithic <b>cont</b>ext <b>load</b>ing](03-integration.md#37-progressive-discovery-vs-monolithic-context-loading)
- [3.8 <b>Produ</b>ction <b>reliab</b>ility <b>cont</b>rols](03-integration.md#38-production-reliability-controls)
- [<b>Gotc</b>has <b>a</b>nd <b>ex</b>am <b>tra</b>ps](03-integration.md#gotchas-and-exam-traps)
- [<b>Qui</b>ck-<b>rec</b>all <b>summ</b>ary](03-integration.md#quick-recall-summary)

## Exam skills

> <b>Summa</b>rized <b>fr</b>om <b>t</b>he <b>offi</b>cial CCAR-P <b>ex</b>am <b>gui</b>de <b>v</b>1.1 (<b>effec</b>tive <b>Dece</b>mber 7, 2026).

- **3.1** <b>Rev</b>iew <b>a</b>n <b>age</b>nt'<b>s</b> <b>o</b>r <b>suba</b>gent'<b>s</b> <b>too</b>ls <b>agai</b>nst **least privilege** <b>a</b>nd **minimal footprint**; <b>dec</b>ide <b>whi</b>ch <b>connec</b>tions <b>t</b>o <b>rem</b>ove, <b>nar</b>row <b>o</b>r <b>repl</b>ace <b>wi</b>th <b>a</b> <b>mo</b>re <b>cont</b>ext-<b>effic</b>ient <b>patt</b>ern.
- **3.2** <b>Fi</b>nd **credential exposure** <b>a</b>nd **privilege escalation** <b>ris</b>ks <b>i</b>n <b>a</b>n <b>integr</b>ation <b>des</b>ign; <b>spec</b>ify <b>a</b> <b>mitig</b>ation <b>f</b>or <b>ea</b>ch.
- **3.3** <b>Wh</b>en <b>accu</b>racy <b>o</b>r <b>late</b>ncy <b>i</b>s <b>t</b>he <b>domi</b>nant <b>const</b>raint, <b>comp</b>are <b>retri</b>eval <b>dep</b>th, <b>mod</b>el <b>ti</b>er, <b>cach</b>ing <b>a</b>nd <b>ca</b>ll <b>patt</b>ern; <b>pi</b>ck <b>t</b>he <b>cha</b>nge <b>th</b>at <b>reli</b>eves <b>i</b>t <b>a</b>t <b>lea</b>st <b>co</b>st <b>t</b>o <b>t</b>he <b>oth</b>er.
- **3.4** <b>Wh</b>en <b>a</b> <b>fail</b>ure <b>we</b>nt **undetected** <b>i</b>n <b>a</b> <b>sca</b>led <b>agen</b>tic <b>sys</b>tem, <b>fi</b>nd <b>t</b>he <b>monit</b>oring <b>g</b>ap <b>a</b>nd <b>t</b>he <b>stra</b>tegy <b>th</b>at <b>wou</b>ld <b>ha</b>ve <b>cau</b>ght <b>i</b>t.
- **3.5** <b>Cho</b>ose <b>p</b>re-<b>bui</b>lt RAG, <b>agen</b>tic <b>sea</b>rch <b>wi</b>th <b>too</b>ls, <b>o</b>r <b>fu</b>ll-<b>cor</b>pus <b>cont</b>ext <b>b</b>y <b>cor</b>pus, <b>que</b>ry <b>patt</b>ern, <b>late</b>ncy <b>a</b>nd <b>co</b>st. <b>I</b>f <b>inde</b>xing, <b>spec</b>ify <b>conte</b>xtual <b>retri</b>eval <b>a</b>nd <b>fall</b>back <b>sett</b>ings.
- **3.6** <b>Comp</b>are MCP, <b>dir</b>ect API/CLI <b>a</b>nd <b>age</b>nt-<b>t</b>o-<b>age</b>nt <b>hand</b>off <b>agai</b>nst <b>late</b>ncy, <b>secu</b>rity <b>a</b>nd <b>statef</b>ulness.
- **3.7** <b>Dec</b>ide <b>betw</b>een **progressive discovery** <b>a</b>nd <b>load</b>ing <b>every</b>thing <b>u</b>p <b>fro</b>nt, <b>b</b>y <b>cont</b>ext <b>dema</b>nds <b>a</b>nd <b>late</b>ncy <b>toler</b>ance.
- **3.8** <b>Re</b>ad <b>err</b>or <b>tra</b>ces <b>o</b>r <b>throu</b>ghput <b>da</b>ta, <b>fi</b>nd <b>t</b>he <b>fail</b>ure <b>patt</b>ern, <b>a</b>nd <b>spec</b>ify <b>ra</b>te-<b>lim</b>it <b>hand</b>ling, <b>ret</b>ry <b>a</b>nd <b>back</b>off, **idempotency** <b>f</b>or <b>si</b>de-<b>effec</b>ting <b>too</b>ls, <b>o</b>r <b>fall</b>back <b>rout</b>ing, **without creating duplicate effects**.

---

## 3.1 Least-privilege tool configuration

`[also: SCS]`

**What it is.** <b>Gi</b>ve <b>ea</b>ch <b>age</b>nt <b>a</b>nd <b>suba</b>gent **only** <b>t</b>he <b>too</b>ls, <b>sco</b>pes <b>a</b>nd <b>da</b>ta <b>i</b>t <b>nee</b>ds <b>f</b>or <b>i</b>ts <b>ta</b>sk, <b>a</b>nd <b>noth</b>ing <b>mo</b>re (**least privilege**). <b>Ke</b>ep <b>i</b>ts <b>footp</b>rint <b>sma</b>ll: <b>few</b>er <b>too</b>ls, <b>narr</b>ower <b>sco</b>pes, <b>re</b>ad-<b>on</b>ly <b>whe</b>re <b>poss</b>ible (**minimal footprint**). <b>Li</b>ke <b>a</b> <b>hot</b>el <b>k</b>ey <b>ca</b>rd: <b>i</b>t <b>ope</b>ns <b>yo</b>ur <b>ro</b>om <b>a</b>nd <b>t</b>he <b>g</b>ym, <b>n</b>ot <b>eve</b>ry <b>ro</b>om <b>o</b>n <b>t</b>he <b>flo</b>or.

**Review checklist.**

| <b>Ques</b>tion | <b>Act</b>ion |
|---|---|
| <b>Do</b>es <b>th</b>is <b>age</b>nt <b>ev</b>er <b>u</b>se <b>th</b>is <b>to</b>ol? | <b>Rem</b>ove <b>unu</b>sed <b>too</b>ls (<b>th</b>ey <b>al</b>so <b>co</b>st <b>cont</b>ext <b>a</b>nd <b>conf</b>use <b>to</b>ol <b>selec</b>tion) |
| <b>Do</b>es <b>i</b>t <b>ne</b>ed <b>wri</b>te, <b>o</b>r <b>on</b>ly <b>re</b>ad? | <b>Nar</b>row <b>t</b>o <b>re</b>ad-<b>on</b>ly |
| <b>Do</b>es <b>i</b>t <b>ne</b>ed <b>t</b>he <b>who</b>le <b>reso</b>urce? | <b>Sco</b>pe <b>t</b>o <b>a</b> <b>pa</b>th, <b>tab</b>le, <b>proj</b>ect <b>o</b>r <b>ten</b>ant |
| <b>I</b>s <b>a</b> <b>gene</b>ric <b>to</b>ol (`run_sql`, `bash`) <b>us</b>ed <b>f</b>or <b>o</b>ne <b>nar</b>row <b>j</b>ob? | <b>Repl</b>ace <b>wi</b>th <b>a</b> <b>spec</b>ific <b>to</b>ol (`get_order_status(order_id)`) |
| <b>D</b>o <b>subag</b>ents <b>inhe</b>rit <b>t</b>he <b>orches</b>trator'<b>s</b> <b>fu</b>ll <b>tool</b>set? | <b>Gi</b>ve <b>ea</b>ch <b>suba</b>gent <b>i</b>ts <b>o</b>wn <b>mini</b>mal <b>s</b>et |
| <b>I</b>s <b>a</b> <b>b</b>ig MCP <b>ser</b>ver <b>loa</b>ded <b>f</b>or <b>o</b>ne <b>ca</b>ll? | <b>Repl</b>ace <b>wi</b>th <b>a</b> <b>dir</b>ect <b>ca</b>ll <b>o</b>r <b>lo</b>ad <b>o</b>n <b>dem</b>and |

**Exam traps.**
- A <b>rese</b>arch <b>suba</b>gent <b>wi</b>th <b>ema</b>il-<b>se</b>nd <b>o</b>r <b>fi</b>le-<b>del</b>ete <b>too</b>ls "<b>ju</b>st <b>i</b>n <b>ca</b>se" → <b>rem</b>ove <b>th</b>em.
- A <b>gene</b>ric <b>she</b>ll <b>o</b>r SQL <b>to</b>ol <b>whe</b>re <b>a</b> <b>nar</b>row <b>func</b>tion <b>wou</b>ld <b>d</b>o → <b>repl</b>ace; <b>i</b>t'<b>s</b> <b>bo</b>th <b>a</b> <b>secu</b>rity <b>ri</b>sk <b>a</b>nd <b>a</b> <b>cont</b>ext <b>co</b>st.
- "<b>Mo</b>re <b>too</b>ls = <b>mo</b>re <b>capa</b>ble" <b>i</b>s <b>wro</b>ng: <b>overla</b>pping <b>too</b>ls <b>red</b>uce <b>selec</b>tion <b>accu</b>racy.

### Going deeper: tool design and first-party tools

**Tool choice modes** (`tool_choice`): `auto` (<b>defa</b>ult; <b>t</b>he <b>mod</b>el <b>deci</b>des), `any` (<b>mu</b>st <b>ca</b>ll <b>so</b>me <b>to</b>ol), `tool` (<b>mu</b>st <b>ca</b>ll <b>t</b>he <b>nam</b>ed <b>o</b>ne), `none` (<b>n</b>o <b>too</b>ls).

**Parallel tool use:** <b>t</b>he <b>mod</b>el <b>c</b>an <b>a</b>sk <b>f</b>or <b>seve</b>ral <b>too</b>ls <b>i</b>n <b>o</b>ne <b>tu</b>rn. <b>Y</b>ou <b>mu</b>st <b>ret</b>urn **all** <b>t</b>he <b>resu</b>lts <b>toge</b>ther <b>i</b>n <b>t</b>he <b>ne</b>xt <b>mess</b>age. <b>Y</b>ou <b>c</b>an <b>swi</b>tch <b>th</b>is <b>o</b>ff <b>wh</b>en <b>cal</b>ls <b>mu</b>st <b>r</b>un <b>i</b>n <b>ord</b>er.

**Tool sprawl:** <b>pa</b>st <b>roug</b>hly 20 <b>too</b>ls, <b>mod</b>els <b>pi</b>ck <b>t</b>he <b>wro</b>ng <b>o</b>ne <b>mo</b>re <b>oft</b>en <b>a</b>nd <b>eve</b>ry <b>defin</b>ition <b>cos</b>ts <b>cont</b>ext. <b>Pru</b>ne, <b>mer</b>ge <b>rela</b>ted <b>too</b>ls, <b>o</b>r <b>lo</b>ad <b>th</b>em <b>o</b>n <b>dem</b>and (3.7). **Descriptions are prompts:** <b>s</b>ay <b>wh</b>at <b>t</b>he <b>to</b>ol <b>do</b>es, <b>wh</b>en <b>t</b>o <b>u</b>se <b>i</b>t, <b>wh</b>en **not** <b>t</b>o, <b>a</b>nd <b>gi</b>ve <b>a</b>n <b>exam</b>ple <b>wh</b>en <b>a</b> <b>param</b>eter <b>i</b>sn'<b>t</b> <b>obvi</b>ous.

**Errors:** <b>ret</b>urn <b>a</b> <b>to</b>ol <b>res</b>ult <b>mar</b>ked `is_error: true` <b>wi</b>th <b>a</b> <b>use</b>ful <b>mess</b>age ("customer ID not found; IDs look like C-12345"), <b>s</b>o <b>Cla</b>ude <b>c</b>an <b>corr</b>ect <b>its</b>elf <b>inst</b>ead <b>o</b>f <b>gues</b>sing.

**Anthropic-defined tools.** <b>W</b>ho <b>ru</b>ns <b>t</b>he <b>to</b>ol <b>deci</b>des <b>w</b>ho <b>secu</b>res <b>i</b>t.

| <b>Ru</b>ns <b>o</b>n <b>Anthr</b>opic'<b>s</b> <b>si</b>de (<b>ser</b>ver <b>too</b>ls) | <b>Ru</b>ns <b>o</b>n <b>yo</b>ur <b>si</b>de (<b>y</b>ou <b>exec</b>ute) |
|---|---|
| <b>W</b>eb <b>sea</b>rch, <b>w</b>eb <b>fet</b>ch, <b>co</b>de <b>execu</b>tion (<b>sandb</b>oxed) | <b>Ba</b>sh, <b>te</b>xt <b>edi</b>tor, <b>comp</b>uter <b>u</b>se (<b>mou</b>se, <b>keyb</b>oard, <b>screen</b>shots), <b>mem</b>ory |

<b>T</b>he **Files API** <b>le</b>ts <b>y</b>ou <b>upl</b>oad <b>a</b> <b>docu</b>ment <b>on</b>ce <b>a</b>nd <b>ref</b>er <b>t</b>o <b>i</b>t <b>b</b>y ID <b>i</b>n <b>lat</b>er <b>requ</b>ests, <b>inst</b>ead <b>o</b>f <b>resen</b>ding <b>i</b>t.

### From the prep courses

#### CCDV-P Evaluation Engineering: Creating tools that Claude picks

<b>Symp</b>toms: <b>wro</b>ng <b>to</b>ol; <b>thr</b>ee <b>cal</b>ls <b>f</b>or <b>o</b>ne <b>fa</b>ct; <b>pas</b>ses `0142` <b>wh</b>en <b>co</b>de <b>wan</b>ts `MEG-2026-0142`. **Claude never sees your function**, <b>on</b>ly <b>t</b>he **definition** <b>y</b>ou <b>se</b>nd <b>a</b>nd <b>t</b>he **results** <b>y</b>ou <b>ret</b>urn → <b>f</b>ix <b>t</b>he <b>defin</b>ition <b>fir</b>st.

<b>Res</b>ult: <b>rewri</b>ting <b>defini</b>tions <b>to</b>ok <b>a</b>n <b>inte</b>rnal <b>assis</b>tant <b>fr</b>om **14/30 to 26/30** <b>o</b>n <b>t</b>he <b>sa</b>me <b>mod</b>el.

**Four parts of a definition:**
- `name`.
- `description`: <b>pla</b>in <b>te</b>xt <b>Cla</b>ude <b>rea</b>ds <b>t</b>o <b>dec</b>ide <b>whet</b>her <b>t</b>o <b>ca</b>ll.
- `input_schema`: JSON <b>Sch</b>ema <b>par</b>ams, <b>ea</b>ch <b>wi</b>th <b>ty</b>pe + **own description**; `required`.
- **`input_examples`** (<b>opti</b>onal): <b>sam</b>ple <b>val</b>id <b>inp</b>uts (<b>e</b>.g. <b>fu</b>ll <b>j</b>ob <b>numb</b>ers, <b>fie</b>ld <b>subs</b>ets). **Each must validate against `input_schema` or the API returns 400.**

```json
{"name": "lookup_project_status",
 "input_schema": {"type": "object", "properties": {
   "project_id": {"type": "string", "description": "Full job number MEG-YYYY-NNNN, e.g. MEG-2026-0142."},
   "fields": {"type": "array", "items": {"type": "string",
              "enum": ["phase","status","lead","hours","deadline","site","client"]},
              "description": "Which fields to return. Omit to return everything."}},
   "required": ["project_id"]},
 "input_examples": [{"project_id": "MEG-2026-0142", "fields": ["phase","status"]}, {"project_id": "MEG-2024-0233"}]}
```

**Description does the most work.** <b>A</b>t <b>lea</b>st **3–4 sentences**, <b>cove</b>ring: **what it does; when to use it and when not; what each parameter means; what it doesn't return** (<b>a</b>nd <b>whi</b>ch <b>to</b>ol <b>t</b>o <b>u</b>se <b>inst</b>ead, <b>e</b>.g. "<b>f</b>or <b>perm</b>its <b>u</b>se `get_permit_status`"). <b>C</b>an <b>incl</b>ude <b>normali</b>zation <b>rul</b>es ("<b>norma</b>lize '<b>t</b>he 0142 <b>j</b>ob' <b>t</b>o MEG-YYYY-NNNN").

**Consolidate overlapping tools:** <b>s</b>ix <b>th</b>in <b>too</b>ls (<b>fo</b>ur <b>retur</b>ning <b>o</b>ne <b>proj</b>ect <b>fa</b>ct <b>ea</b>ch) → <b>thr</b>ee (<b>o</b>ne `lookup_project_status` <b>wi</b>th <b>a</b> `fields` <b>param</b>eter + <b>perm</b>its + <b>bill</b>ing).

| <b>Too</b>ls | <b>Cou</b>nt | <b>Sco</b>re |
|---|---|---|
| <b>Th</b>in | 6 | 14/30 (47%) |
| <b>Consol</b>idated | 3 | 26/30 (87%) |

**Tool-selection eval:** 30 <b>reali</b>stic <b>quest</b>ions <b>ea</b>ch <b>labe</b>lled <b>wi</b>th <b>t</b>he <b>corr</b>ect <b>to</b>ol <b>cal</b>ls; <b>r</b>un <b>bef</b>ore/<b>aft</b>er <b>o</b>n <b>t</b>he <b>sa</b>me <b>mod</b>el.

| <b>Symp</b>tom | <b>Pa</b>rt <b>t</b>o <b>cha</b>nge | <b>F</b>ix |
|---|---|---|
| <b>Wro</b>ng <b>to</b>ol, <b>o</b>r <b>mo</b>re <b>too</b>ls <b>th</b>an <b>nee</b>ded | <b>Descri</b>ption | <b>S</b>ay <b>wh</b>at/<b>wh</b>en; <b>mer</b>ge <b>overla</b>pping <b>too</b>ls |
| <b>Wro</b>ng <b>ty</b>pe/<b>for</b>mat <b>o</b>f <b>val</b>ue | <b>Sch</b>ema + <b>exam</b>ples | <b>For</b>mat <b>i</b>n <b>t</b>he <b>par</b>am <b>descri</b>ption; <b>a</b>dd `input_examples` |

**Fix only the part at fault**, <b>th</b>en <b>rer</b>un <b>t</b>he <b>ev</b>al.

#### CCDV-P Runtime Guardrails: Connectors: three gates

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


## 3.2 Authentication and authorization posture

`[also: SCS]`

**What it is.** <b>Mak</b>ing <b>su</b>re <b>creden</b>tials <b>c</b>an'<b>t</b> <b>le</b>ak <b>a</b>nd <b>a</b>n <b>age</b>nt <b>c</b>an'<b>t</b> <b>ga</b>in <b>mo</b>re <b>pow</b>er <b>th</b>an <b>inte</b>nded.

| <b>Ri</b>sk | <b>Exam</b>ple | <b>Mitig</b>ation |
|---|---|---|
| **Credential in context** | API <b>k</b>ey <b>i</b>n <b>t</b>he <b>sys</b>tem <b>pro</b>mpt <b>o</b>r <b>a</b> <b>to</b>ol <b>res</b>ult | <b>Ke</b>ep <b>secr</b>ets <b>o</b>ut <b>o</b>f <b>mod</b>el <b>cont</b>ext; <b>inj</b>ect <b>th</b>em <b>i</b>n <b>t</b>he <b>to</b>ol <b>lay</b>er <b>a</b>t <b>ca</b>ll <b>ti</b>me |
| **Long-lived static keys** | <b>O</b>ne <b>sha</b>red <b>adm</b>in <b>k</b>ey <b>f</b>or <b>a</b>ll <b>age</b>nts | <b>Sho</b>rt-<b>liv</b>ed, <b>sco</b>ped <b>tok</b>ens; <b>work</b>load <b>iden</b>tity; <b>a</b> <b>secr</b>ets <b>mana</b>ger; <b>rota</b>tion |
| **Shared service identity** | <b>Age</b>nt <b>ac</b>ts <b>a</b>s <b>a</b> <b>sup</b>er-<b>us</b>er <b>regar</b>dless <b>o</b>f <b>t</b>he <b>reque</b>sting <b>us</b>er | <b>A</b>ct **on behalf of** <b>t</b>he <b>us</b>er (<b>deleg</b>ated OAuth <b>sco</b>pes); <b>enfo</b>rce <b>t</b>he <b>us</b>er'<b>s</b> <b>o</b>wn <b>permis</b>sions |
| **Confused deputy / escalation** | <b>Us</b>er <b>as</b>ks <b>t</b>he <b>age</b>nt <b>t</b>o <b>re</b>ad <b>anot</b>her <b>ten</b>ant'<b>s</b> <b>da</b>ta, <b>a</b>nd <b>t</b>he <b>age</b>nt'<b>s</b> <b>iden</b>tity <b>all</b>ows <b>i</b>t | <b>Autho</b>rize <b>p</b>er <b>requ</b>est <b>agai</b>nst <b>t</b>he <b>e</b>nd <b>us</b>er <b>a</b>nd <b>ten</b>ant, <b>n</b>ot <b>t</b>he <b>age</b>nt'<b>s</b> <b>bro</b>ad <b>iden</b>tity |
| **Secrets in logs** | <b>Tra</b>ces <b>sto</b>re <b>fu</b>ll <b>to</b>ol <b>inp</b>uts, <b>inclu</b>ding <b>tok</b>ens | <b>Red</b>act <b>secr</b>ets <b>a</b>nd PII <b>i</b>n <b>telem</b>etry |
| **Over-broad MCP server credentials** | <b>A</b>n MCP <b>ser</b>ver <b>hol</b>ds <b>o</b>rg-<b>wi</b>de <b>wri</b>te <b>acc</b>ess | <b>Sco</b>pe <b>t</b>he <b>ser</b>ver'<b>s</b> <b>creden</b>tials; <b>p</b>er-<b>us</b>er <b>au</b>th <b>whe</b>re <b>suppo</b>rted |

**Exam traps.** "<b>Te</b>ll <b>t</b>he <b>mod</b>el <b>n</b>ot <b>t</b>o <b>rev</b>eal <b>t</b>he <b>k</b>ey" <b>i</b>sn'<b>t</b> <b>a</b> <b>cont</b>rol; <b>t</b>he <b>k</b>ey <b>shou</b>ldn'<b>t</b> <b>b</b>e <b>i</b>n <b>cont</b>ext <b>a</b>t <b>a</b>ll. <b>Authori</b>zation <b>belo</b>ngs <b>i</b>n <b>t</b>he <b>to</b>ol <b>o</b>r API <b>lay</b>er, <b>nev</b>er <b>i</b>n <b>t</b>he <b>pro</b>mpt.

## 3.3 Relieving the binding performance constraint

**What it is.** <b>Wh</b>en **accuracy** <b>o</b>r **latency** <b>i</b>s <b>t</b>he <b>prob</b>lem, <b>pi</b>ck <b>t</b>he <b>lev</b>er <b>th</b>at <b>fix</b>es <b>i</b>t <b>whi</b>le <b>cost</b>ing <b>t</b>he **least** <b>o</b>n <b>t</b>he <b>oth</b>er <b>dimen</b>sion.

| <b>Lev</b>er | <b>Hel</b>ps <b>accu</b>racy | <b>Hel</b>ps <b>late</b>ncy | <b>Co</b>st <b>t</b>o <b>t</b>he <b>oth</b>er |
|---|---|---|---|
| **Retrieval depth** (<b>mo</b>re <b>o</b>r <b>bet</b>ter <b>chu</b>nks, <b>reran</b>king) | <b>Oft</b>en <b>y</b>es | <b>Usua</b>lly <b>wor</b>se | <b>Mo</b>re <b>tok</b>ens <b>a</b>nd <b>late</b>ncy |
| **Model tier** <b>u</b>p / <b>do</b>wn | <b>U</b>p <b>hel</b>ps | <b>Do</b>wn <b>hel</b>ps | <b>Tra</b>de-<b>o</b>ff <b>bo</b>th <b>wa</b>ys |
| **Caching** (<b>pro</b>mpt <b>cac</b>he, <b>resp</b>onse <b>cac</b>he) | <b>Neut</b>ral | <b>Y</b>es | <b>Lit</b>tle <b>o</b>r <b>no</b>ne |
| **Call pattern** (<b>parall</b>elize <b>indepe</b>ndent <b>cal</b>ls, <b>few</b>er <b>rou</b>nd <b>tri</b>ps, <b>strea</b>ming) | <b>Neut</b>ral | <b>Y</b>es | <b>Lit</b>tle <b>o</b>r <b>no</b>ne |
| **Effort** <b>u</b>p / <b>do</b>wn | <b>U</b>p <b>hel</b>ps | <b>Do</b>wn <b>hel</b>ps | <b>Tra</b>de-<b>o</b>ff |

**Method.** <b>Iden</b>tify <b>whi</b>ch <b>const</b>raint <b>i</b>s <b>bind</b>ing. <b>I</b>f <b>i</b>t'<b>s</b> <b>late</b>ncy <b>a</b>nd <b>accu</b>racy <b>i</b>s <b>alre</b>ady OK → <b>cach</b>ing, <b>para</b>llel <b>cal</b>ls, <b>strea</b>ming (<b>perce</b>ived <b>late</b>ncy), <b>low</b>er <b>eff</b>ort <b>o</b>n <b>rout</b>ine <b>ste</b>ps. <b>I</b>f <b>i</b>t'<b>s</b> <b>accu</b>racy <b>a</b>nd <b>late</b>ncy <b>h</b>as <b>head</b>room → <b>bet</b>ter <b>retri</b>eval (<b>reran</b>king, <b>conte</b>xtual <b>retri</b>eval), <b>hig</b>her <b>ti</b>er <b>o</b>r <b>eff</b>ort <b>on</b>ly <b>whe</b>re <b>nee</b>ded.

**Exam traps.** <b>Upgra</b>ding <b>t</b>he <b>mod</b>el <b>ti</b>er <b>t</b>o <b>f</b>ix <b>late</b>ncy <b>i</b>s <b>backw</b>ards. <b>Fix</b>ing <b>accu</b>racy <b>b</b>y <b>stuf</b>fing <b>mo</b>re <b>chu</b>nks <b>in</b>to <b>cont</b>ext <b>c</b>an <b>low</b>er <b>accu</b>racy (<b>noi</b>se) **and** <b>rai</b>se <b>late</b>ncy; <b>reran</b>king <b>t</b>o <b>few</b>er, <b>bet</b>ter <b>chu</b>nks <b>i</b>s <b>oft</b>en <b>t</b>he <b>bet</b>ter <b>f</b>ix.

## 3.4 Instrumentation and monitoring gaps

`[also: CCDV-P, DOP]`

**What it is.** A <b>fail</b>ure <b>happ</b>ened <b>a</b>t <b>sca</b>le <b>a</b>nd **nobody noticed**. <b>Fi</b>nd <b>wh</b>at <b>wa</b>sn'<b>t</b> <b>meas</b>ured.

| <b>Undet</b>ected <b>fail</b>ure | <b>Miss</b>ing <b>sig</b>nal | <b>Wh</b>at <b>wou</b>ld <b>ha</b>ve <b>cau</b>ght <b>i</b>t |
|---|---|---|
| <b>Answ</b>ers <b>bec</b>ame <b>wro</b>ng <b>aft</b>er <b>a</b> <b>pro</b>mpt <b>cha</b>nge, <b>b</b>ut <b>n</b>o <b>err</b>ors <b>we</b>re <b>thr</b>own | <b>Qual</b>ity <b>metr</b>ics (<b>on</b>ly HTTP <b>err</b>ors <b>monit</b>ored) | <b>Samp</b>led <b>onl</b>ine <b>eva</b>ls / LLM-<b>jud</b>ge <b>sco</b>res <b>wi</b>th <b>aler</b>ting |
| <b>Cos</b>ts <b>spi</b>ked <b>overn</b>ight | <b>Tok</b>en <b>a</b>nd <b>co</b>st <b>p</b>er <b>ten</b>ant <b>o</b>r <b>rou</b>te | <b>P</b>er-<b>ten</b>ant <b>tok</b>en <b>metr</b>ics + <b>bud</b>get <b>ale</b>rts |
| <b>Age</b>nt <b>loo</b>ped <b>ma</b>ny <b>tim</b>es <b>p</b>er <b>ta</b>sk | <b>Ste</b>ps <b>o</b>r <b>to</b>ol <b>cal</b>ls <b>p</b>er <b>ta</b>sk | <b>Tra</b>ce-<b>lev</b>el <b>metr</b>ics (<b>tur</b>ns <b>p</b>er <b>sess</b>ion, <b>to</b>ol <b>cal</b>ls <b>p</b>er <b>ta</b>sk) + <b>ca</b>ps |
| <b>Retri</b>eval <b>sile</b>ntly <b>retu</b>rned <b>noth</b>ing <b>f</b>or <b>a</b> <b>docu</b>ment <b>ty</b>pe | <b>Retri</b>eval <b>h</b>it <b>ra</b>te <b>o</b>r <b>emp</b>ty-<b>res</b>ult <b>ra</b>te | <b>Retri</b>eval <b>metr</b>ics <b>b</b>y <b>sou</b>rce <b>a</b>nd <b>ty</b>pe |
| <b>Refu</b>sals <b>ro</b>se <b>aft</b>er <b>a</b> <b>mod</b>el <b>upd</b>ate | `stop_reason` <b>distri</b>bution | <b>Dashb</b>oard <b>o</b>f <b>st</b>op <b>reas</b>ons <b>ov</b>er <b>ti</b>me |
| <b>Cac</b>he <b>stop</b>ped <b>work</b>ing | <b>Cac</b>he <b>re</b>ad <b>v</b>s <b>wri</b>te <b>tok</b>ens | <b>Cac</b>he <b>h</b>it-<b>ra</b>te <b>monit</b>oring |
| <b>O</b>ne <b>suba</b>gent <b>fai</b>led <b>sile</b>ntly | <b>P</b>er-<b>h</b>op <b>tra</b>ces | <b>Distri</b>buted <b>trac</b>ing <b>wi</b>th <b>p</b>er-<b>suba</b>gent <b>spa</b>ns |

**Rule.** <b>Moni</b>tor **outcomes** (<b>qual</b>ity, <b>ta</b>sk <b>succ</b>ess) <b>a</b>s <b>we</b>ll <b>a</b>s **infrastructure** (<b>err</b>ors, <b>late</b>ncy). <b>Gener</b>ative <b>syst</b>ems <b>fa</b>il "<b>succes</b>sfully": HTTP 200 <b>wi</b>th <b>a</b> <b>wro</b>ng <b>ans</b>wer.

### From the prep courses

#### CCDV-P Observability: Closing the loop on metrics (Stage 6: Maintain)

<b>Tradit</b>ional <b>mainte</b>nance <b>i</b>s <b>reac</b>tive (3 <b>a</b>.m. <b>ale</b>rts <b>mis</b>sed, <b>tick</b>ets <b>wa</b>it, <b>po</b>st-<b>mor</b>tem <b>acti</b>ons <b>lo</b>st). AI-<b>nat</b>ive: <b>a</b> **trigger** (<b>cont</b>rol-<b>ba</b>nd <b>bre</b>ach, <b>tic</b>ket, <b>chan</b>nel <b>mess</b>age, <b>sche</b>dule) <b>invo</b>kes <b>Cla</b>ude **with no person in the path**; <b>Cla</b>ude <b>diagn</b>oses, <b>ac</b>ts <b>on</b>ly <b>thro</b>ugh **gated routes**, <b>a</b>nd <b>wri</b>tes **intent.md** <b>th</b>at <b>flo</b>ws <b>thro</b>ugh <b>pl</b>an → <b>bui</b>ld → <b>te</b>st → <b>rev</b>iew. <b>Peo</b>ple <b>tri</b>age <b>a</b>nd <b>rev</b>iew <b>rat</b>her <b>th</b>an <b>sta</b>rt <b>wo</b>rk. <b>Ru</b>ns **headless**, <b>wi</b>th <b>a</b>n <b>indepe</b>ndent **confidence gate** (<b>determi</b>nistic <b>che</b>ck <b>o</b>r <b>advers</b>arial <b>revi</b>ewer <b>age</b>nt) <b>betw</b>een <b>sta</b>ges.

**Control bands:** <b>me</b>an <b>o</b>f <b>t</b>he <b>la</b>st **30 days of hourly readings** ± <b>multi</b>ples <b>o</b>f **σ**. <b>F</b>or <b>a</b> <b>be</b>ll <b>cur</b>ve: ~1 <b>i</b>n 6 <b>abo</b>ve 1σ, 1 <b>i</b>n 44 <b>abo</b>ve 2σ, 1 <b>i</b>n 740 <b>abo</b>ve 3σ → <b>a</b>t 720 <b>read</b>ings/<b>mon</b>th, ~4/<b>d</b>ay <b>abo</b>ve 1σ, ~16/<b>mon</b>th <b>abo</b>ve 2σ, ~1/<b>mon</b>th <b>abo</b>ve 3σ <b>b</b>y <b>cha</b>nce. <b>Hen</b>ce **1σ only logs** <b>a</b>nd <b>ev</b>en 3σ <b>i</b>s <b>he</b>ld <b>t</b>o <b>gat</b>ed <b>rou</b>tes. **Western Electric rules** (1956) <b>cat</b>ch <b>sl</b>ow <b>dri</b>ft: **4 of last 5 above 1σ**, <b>o</b>r **8 in a row above the mean** (<b>coun</b>ted <b>a</b>s 2σ).

- **Prereqs:** <b>int</b>ent.<b>m</b>d <b>for</b>mat, <b>Cla</b>ude-<b>accele</b>rated PR <b>rev</b>iew, <b>hoo</b>ks <b>a</b>s <b>a</b>n <b>act</b>ion <b>boun</b>dary, <b>a</b> CI/CD <b>roll</b>back <b>pa</b>th. **Infra:** <b>query</b>able <b>metr</b>ics <b>sto</b>re (<b>Prome</b>theus, CI API), <b>re</b>po <b>re</b>ad <b>acc</b>ess, <b>n</b>on-<b>intera</b>ctive <b>Cla</b>ude <b>Co</b>de <b>i</b>n CI <b>o</b>r **Agent SDK** <b>serv</b>ice <b>f</b>or <b>webh</b>ooks.
- **Steps:** <b>pi</b>ck <b>o</b>ne <b>met</b>ric <b>wi</b>th <b>a</b> <b>sta</b>ble <b>base</b>line (CI <b>fail</b>ure <b>ra</b>te, <b>po</b>st-<b>dep</b>loy 5xx, PR <b>cyc</b>le <b>ti</b>me) → <b>wri</b>te <b>a</b> **deterministic, version-controlled, unit-tested** <b>detec</b>tion <b>scr</b>ipt (**no model in detection**) → <b>tie</b>rs <b>i</b>n <b>con</b>fig → <b>trig</b>ger (<b>sched</b>uled <b>work</b>flow, <b>monit</b>oring <b>webh</b>ook, <b>cr</b>on) <b>ru</b>ns <b>Cla</b>ude **stateless** → <b>age</b>nt <b>wri</b>tes <b>int</b>ent.<b>m</b>d (<b>anom</b>aly + <b>evid</b>ence, <b>prop</b>osed <b>outc</b>ome, <b>affe</b>cted <b>syst</b>ems, <b>op</b>en <b>quest</b>ions) → <b>own</b>er <b>tria</b>ges (<b>f</b>ix <b>n</b>ow / <b>sche</b>dule / <b>dism</b>iss; <b>dismi</b>ssals <b>tu</b>ne <b>ban</b>ds) → <b>wh</b>en <b>fix</b>ed, **add an eval** <b>f</b>or <b>t</b>he <b>inci</b>dent.

```yaml
metric: ci_test_failure_rate
baseline: rolling_30d
rules: western_electric
tiers:
  1sigma: { action: log }
  2sigma: { action: diagnose, tools: "Read,Grep,Bash(gh run view *)" }   # read-only
  3sigma: { action: propose, routes: [pull_request, runbook:rollback-deploy] }
```

- <b>Detec</b>tion <b>scr</b>ipt (33 <b>lin</b>es, <b>std</b>lib): <b>base</b>line = <b>a</b>ll <b>b</b>ut <b>new</b>est <b>read</b>ing (<b>ne</b>ed ≥ 24), `MIN_SIGMA` <b>flo</b>or <b>s</b>o <b>a</b> <b>fl</b>at <b>base</b>line <b>doe</b>sn'<b>t</b> <b>ma</b>ke <b>eve</b>ry <b>bl</b>ip <b>a</b> <b>bre</b>ach, <b>rul</b>es <b>chec</b>ked <b>wor</b>st-<b>fir</b>st, <b>pri</b>nts `{"tier", "rule", "reading", "mean", "sigma"}`. <b>T</b>he <b>hou</b>rly <b>j</b>ob <b>ma</b>ps <b>t</b>he <b>ti</b>er <b>t</b>o <b>too</b>ls/<b>rou</b>tes (<b>prop</b>ose = <b>allow</b>list <b>o</b>f `gh pr create` + <b>t</b>he <b>runb</b>ook <b>comm</b>and).
- <b>Wor</b>ked <b>inci</b>dent: <b>rele</b>ase <b>se</b>ts <b>a</b> <b>sta</b>tus <b>pan</b>el'<b>s</b> <b>cac</b>he <b>fr</b>om 60 <b>s</b> <b>t</b>o 0 → <b>leg</b>acy `claims-core` (50 <b>r</b>eq/<b>s</b> <b>lim</b>it) <b>refu</b>ses → 5xx 1.9% <b>v</b>s <b>me</b>an 0.2% → 3σ → <b>age</b>nt <b>ru</b>ns <b>t</b>he **pre-approved rollback runbook**, <b>wri</b>tes <b>int</b>ent.<b>m</b>d (<b>prob</b>lem, <b>prop</b>osed <b>outc</b>ome, <b>syst</b>ems, <b>constr</b>aints <b>in</b>cl. <b>sp</b>ec R4 "<b>sta</b>tus <b>m</b>ay <b>b</b>e 60 <b>s</b> <b>o</b>ld", <b>act</b>ion <b>tak</b>en, <b>op</b>en <b>quest</b>ions).
- <b>Inci</b>dent <b>ev</b>al <b>le</b>ft <b>beh</b>ind: `from` = <b>com</b>mit <b>bef</b>ore <b>t</b>he <b>b</b>ad <b>o</b>ne, `prompt` <b>reprod</b>ucing <b>t</b>he <b>requ</b>est, `may_change` <b>fold</b>ers, `checks` (<b>tes</b>ts <b>pa</b>ss, <b>li</b>nt <b>cle</b>an, `grep` <b>th</b>at <b>t</b>he <b>pan</b>el <b>sti</b>ll <b>cac</b>hes).
- **Governance:** <b>tie</b>rs <b>enfo</b>rced <b>fr</b>om <b>vers</b>ion-<b>contr</b>olled <b>con</b>fig; <b>permis</b>sions/<b>mana</b>ged <b>sett</b>ings <b>de</b>ny <b>pr</b>od <b>acc</b>ess; <b>invoca</b>tions, <b>find</b>ings <b>a</b>nd <b>tri</b>age <b>log</b>ged <b>wi</b>th <b>times</b>tamps; <b>chan</b>ges <b>g</b>o <b>thro</b>ugh <b>nor</b>mal PR <b>rev</b>iew; <b>runb</b>ooks <b>p</b>re-<b>appr</b>oved.
- **Measure:** <b>lead</b>ing = <b>bre</b>ach → <b>int</b>ent.<b>m</b>d <b>i</b>n <b>que</b>ue (<b>v</b>s <b>o</b>ld <b>inci</b>dent → <b>po</b>st-<b>mor</b>tem <b>act</b>ion); <b>lagg</b>ing = <b>sha</b>re <b>o</b>f <b>find</b>ings <b>th</b>at <b>bec</b>ome <b>mer</b>ged <b>fix</b>es, <b>a</b>nd **repeat incidents of the same class** (<b>sho</b>uld <b>fa</b>ll <b>a</b>s <b>eva</b>ls <b>accum</b>ulate).
- <b>Exam</b>ples: CI <b>fail</b>ure 3σ → <b>quara</b>ntine <b>fla</b>ky <b>te</b>st <b>o</b>r <b>rev</b>ert PR; <b>po</b>st-<b>dep</b>loy 5xx 3σ <b>wi</b>th <b>a</b> <b>dep</b>loy <b>i</b>n <b>win</b>dow → <b>trig</b>ger <b>roll</b>back; PR <b>cyc</b>le-<b>ti</b>me <b>dri</b>ft → <b>rep</b>ort <b>f</b>or <b>leade</b>rship.
- **Claude Tag** (<b>pub</b>lic <b>be</b>ta, <b>Sla</b>ck): <b>Cla</b>ude <b>joi</b>ns <b>inci</b>dent <b>chan</b>nels **under its own identity** <b>a</b>s <b>fir</b>st <b>respo</b>nder; <b>any</b>one <b>c</b>an <b>ste</b>er; <b>veri</b>fies <b>reco</b>very <b>v</b>ia MCP; <b>wri</b>tes <b>t</b>he <b>po</b>st-<b>mor</b>tem <b>t</b>o <b>a</b> <b>vers</b>ion-<b>contr</b>olled <b>less</b>ons <b>fi</b>le. <b>Sma</b>ll <b>fix</b>es → PR <b>thro</b>ugh <b>t</b>he <b>ga</b>te; <b>lar</b>ger <b>wo</b>rk → <b>int</b>ent.md.


## 3.5 Retrieval architecture selection

`[also: AIP]`

**Three options.**

| <b>Opt</b>ion | <b>H</b>ow <b>i</b>t <b>wor</b>ks | <b>Cho</b>ose <b>wh</b>en | <b>Weak</b>ness |
|---|---|---|---|
| **Full-corpus context** | <b>P</b>ut <b>t</b>he <b>who</b>le <b>cor</b>pus <b>i</b>n <b>t</b>he <b>pro</b>mpt (<b>cac</b>he <b>i</b>t) | <b>Sma</b>ll, <b>sta</b>ble <b>cor</b>pus; <b>high</b>est <b>rec</b>all <b>nee</b>ded | <b>Doe</b>sn'<b>t</b> <b>sca</b>le; <b>co</b>st <b>p</b>er <b>ca</b>ll |
| **Pre-built RAG** | <b>Chu</b>nk → <b>emb</b>ed → <b>vec</b>tor <b>ind</b>ex; <b>retr</b>ieve <b>t</b>op-<b>k</b>; <b>opti</b>onal <b>rer</b>ank | <b>Lar</b>ge <b>cor</b>pus; <b>hi</b>gh <b>que</b>ry <b>vol</b>ume; <b>l</b>ow <b>late</b>ncy | <b>Chun</b>king <b>o</b>r <b>embed</b>ding <b>mis</b>ses; <b>sta</b>le <b>ind</b>ex |
| **Agentic search with tools** | <b>Cla</b>ude <b>sear</b>ches <b>iterat</b>ively (<b>gr</b>ep, <b>fi</b>le <b>rea</b>ds, <b>sea</b>rch APIs, SQL) | <b>Co</b>de <b>o</b>r <b>struc</b>tured <b>da</b>ta; <b>mul</b>ti-<b>h</b>op <b>quest</b>ions; <b>fresh</b>ness; <b>late</b>ncy <b>tole</b>rant | <b>Slo</b>wer; <b>mo</b>re <b>tok</b>ens; <b>nee</b>ds <b>go</b>od <b>too</b>ls |

**If you choose indexing, specify:**
- **Contextual retrieval**: <b>prep</b>end <b>a</b> <b>sho</b>rt, <b>chu</b>nk-<b>spec</b>ific <b>cont</b>ext <b>t</b>o <b>ea</b>ch <b>chu</b>nk <b>bef</b>ore <b>embed</b>ding ("<b>Th</b>is <b>chu</b>nk <b>i</b>s <b>fr</b>om <b>t</b>he 2025 Q3 <b>rep</b>ort, <b>reve</b>nue <b>sect</b>ion…"), <b>a</b>nd <b>u</b>se **hybrid search** (<b>embed</b>dings + BM25 <b>keyw</b>ord <b>sea</b>rch). <b>Optio</b>nally <b>a</b>dd <b>a</b> **reranker**.
- **Fallback settings**: <b>wh</b>at <b>happ</b>ens <b>wh</b>en <b>retri</b>eval <b>confi</b>dence <b>i</b>s <b>l</b>ow <b>o</b>r <b>resu</b>lts <b>a</b>re <b>emp</b>ty: <b>fa</b>ll <b>ba</b>ck <b>t</b>o <b>keyw</b>ord <b>sea</b>rch, <b>wid</b>en <b>t</b>he <b>que</b>ry, <b>esca</b>late <b>t</b>o <b>agen</b>tic <b>sea</b>rch, <b>o</b>r <b>ans</b>wer "<b>n</b>ot <b>fou</b>nd" <b>inst</b>ead <b>o</b>f <b>gues</b>sing.
- **Freshness**: <b>r</b>e-<b>inde</b>xing <b>sche</b>dule <b>o</b>r <b>increm</b>ental <b>upda</b>tes.

**Exam traps.**
- <b>Exa</b>ct <b>identi</b>fiers (<b>pa</b>rt <b>numb</b>ers, <b>err</b>or <b>cod</b>es) <b>fa</b>il <b>wi</b>th <b>embed</b>dings <b>alo</b>ne → <b>hyb</b>rid <b>wi</b>th <b>keyw</b>ord <b>sea</b>rch.
- "<b>Answ</b>ers <b>ci</b>te <b>t</b>he <b>wro</b>ng <b>sect</b>ion" → <b>chu</b>nks <b>lo</b>st <b>cont</b>ext → <b>conte</b>xtual <b>retri</b>eval.
- <b>Sma</b>ll <b>cor</b>pus + <b>hi</b>gh <b>accu</b>racy <b>requir</b>ement → <b>fu</b>ll <b>cont</b>ext <b>wi</b>th <b>cach</b>ing <b>c</b>an <b>be</b>at RAG.

### From the prep courses

#### CCDV-P Production Integration: Web search: answers from the sites you trust

<b>Ca</b>se: <b>a</b>n <b>engine</b>ering <b>consul</b>tancy (<b>Meri</b>dian) <b>mu</b>st <b>ver</b>ify <b>fo</b>ur <b>Cana</b>dian <b>stand</b>ards <b>cit</b>ed <b>b</b>y <b>cla</b>use, <b>beca</b>use <b>i</b>t <b>carr</b>ies <b>liabi</b>lity <b>f</b>or <b>wro</b>ng <b>refer</b>ences.

- <b>W</b>eb <b>sea</b>rch <b>i</b>s <b>a</b> **server tool**: <b>o</b>ne <b>ent</b>ry <b>i</b>n `tools`, <b>n</b>o <b>hand</b>ler, <b>n</b>o `tool_result` <b>t</b>o <b>se</b>nd. `type` <b>pic</b>ks <b>t</b>he <b>vers</b>ion (<b>e</b>.g. `web_search_20260209`; <b>co</b>py <b>curr</b>ent <b>val</b>ues <b>fr</b>om <b>t</b>he <b>to</b>ol <b>refer</b>ence); `name` <b>i</b>s <b>alw</b>ays `web_search`.
- **Dynamic filtering:** <b>o</b>n <b>Cla</b>ude 4.6+ <b>wi</b>th `web_search_20260209`+, <b>o</b>n <b>b</b>y <b>defa</b>ult. <b>Cla</b>ude <b>ru</b>ns <b>co</b>de <b>t</b>o <b>fil</b>ter <b>resu</b>lts <b>s</b>o <b>on</b>ly <b>rele</b>vant <b>cont</b>ent <b>reac</b>hes <b>t</b>he <b>cont</b>ext <b>win</b>dow (<b>few</b>er <b>tok</b>ens).
- <b>Usua</b>lly <b>a</b>ll <b>searc</b>hing <b>happ</b>ens <b>i</b>n **one request**. <b>I</b>f <b>t</b>he API <b>retu</b>rns **`stop_reason: "pause_turn"`**, <b>se</b>nd <b>t</b>he <b>resp</b>onse <b>cont</b>ent <b>ba</b>ck <b>a</b>s <b>a</b>n <b>assis</b>tant <b>mess</b>age **with the same tools** <b>a</b>nd <b>Cla</b>ude <b>conti</b>nues.
- <b>Ea</b>ch <b>sea</b>rch <b>i</b>s **billed on top of tokens**. **Not every cloud platform offers web search** (<b>rela</b>ted: <b>Cla</b>ude <b>Co</b>de'<b>s</b> WebSearch <b>to</b>ol <b>i</b>s <b>unavai</b>lable <b>o</b>n <b>Bedr</b>ock, <b>see Deployment Architecture in 1.6).
- **`allowed_domains`**: <b>li</b>st <b>o</b>f **bare domains** (<b>n</b>o `https://`), **subdomains included**; <b>restr</b>icts <b>resu</b>lts <b>t</b>o <b>sour</b>ces <b>y</b>ou <b>c</b>an <b>sta</b>nd <b>beh</b>ind (<b>he</b>re <b>csag</b>roup.org, <b>cwbg</b>roup.org, <b>onta</b>rio.ca, <b>can</b>ada.ca).
- <b>Read</b>ing <b>out</b>put: <b>t</b>he <b>ans</b>wer <b>m</b>ay <b>sp</b>an **several text blocks** <b>wi</b>th <b>sear</b>ches <b>betw</b>een → <b>jo</b>in <b>a</b>ll `text` <b>blo</b>cks. <b>Ea</b>ch <b>sea</b>rch <b>ad</b>ds <b>a</b> **`web_search_tool_result`** <b>blo</b>ck <b>who</b>se <b>resu</b>lts <b>ha</b>ve `title` <b>a</b>nd `url`.

```python
TOOLS = [{"type": "web_search_20260209", "name": "web_search",
          "allowed_domains": ["csagroup.org", "cwbgroup.org", "ontario.ca", "canada.ca"]}]
answer = "".join(b.text for b in resp.content if b.type == "text")
```

<b>Res</b>ult <b>i</b>n <b>t</b>he <b>de</b>mo: 2 <b>refer</b>ences <b>corr</b>ect, 1 <b>corr</b>ect <b>exc</b>ept <b>a</b> <b>subcl</b>ause <b>num</b>ber, 1 <b>wro</b>ng.


## 3.6 Connection mechanism selection

| <b>Mecha</b>nism | <b>Stren</b>gths | <b>Weakn</b>esses | <b>Cho</b>ose <b>wh</b>en |
|---|---|---|---|
| **MCP** | <b>Stan</b>dard, <b>reus</b>able <b>acr</b>oss <b>clie</b>nts; <b>disco</b>very <b>o</b>f <b>too</b>ls <b>a</b>nd <b>resou</b>rces; <b>cent</b>ral <b>gover</b>nance <b>o</b>f <b>serv</b>ers | <b>To</b>ol <b>defini</b>tions <b>co</b>st <b>cont</b>ext; <b>anot</b>her <b>h</b>op; <b>a</b> <b>ser</b>ver <b>i</b>s <b>a</b> <b>tru</b>st <b>boun</b>dary | <b>T</b>he <b>sa</b>me <b>capab</b>ility <b>i</b>s <b>reu</b>sed <b>b</b>y <b>ma</b>ny <b>age</b>nts <b>o</b>r <b>clie</b>nts |
| **Direct API / CLI call** (<b>a</b> <b>to</b>ol <b>th</b>at <b>wra</b>ps <b>a</b>n API, <b>o</b>r <b>Cla</b>ude <b>runn</b>ing <b>a</b> CLI) | <b>Low</b>est <b>late</b>ncy; <b>mini</b>mal <b>cont</b>ext; <b>sim</b>ple | <b>Besp</b>oke <b>p</b>er <b>a</b>pp; <b>le</b>ss <b>reu</b>se | <b>O</b>ne <b>a</b>pp, <b>a</b> <b>nar</b>row <b>capab</b>ility, <b>late</b>ncy-<b>sensi</b>tive |
| **Agent-to-agent handoff** | <b>Deleg</b>ates <b>a</b> <b>who</b>le <b>s</b>ub-<b>ta</b>sk <b>t</b>o <b>a</b> <b>specia</b>lized <b>age</b>nt <b>wi</b>th <b>i</b>ts <b>o</b>wn <b>cont</b>ext <b>a</b>nd <b>permis</b>sions | <b>Statef</b>ulness <b>a</b>nd <b>tru</b>st <b>betw</b>een <b>age</b>nts; <b>har</b>der <b>trac</b>ing | <b>T</b>he <b>s</b>ub-<b>ta</b>sk <b>nee</b>ds <b>i</b>ts <b>o</b>wn <b>reaso</b>ning, <b>too</b>ls <b>o</b>r <b>secu</b>rity <b>boun</b>dary |

**Constraints to weigh.** **Latency** (<b>dir</b>ect <b>i</b>s <b>fast</b>est), **security** (<b>ea</b>ch <b>ser</b>ver <b>o</b>r <b>age</b>nt <b>i</b>s <b>a</b> <b>tru</b>st <b>boun</b>dary; <b>lea</b>st <b>privi</b>lege <b>p</b>er <b>h</b>op), **statefulness** (<b>do</b>es <b>t</b>he <b>conne</b>ction <b>ne</b>ed <b>sess</b>ion <b>sta</b>te? <b>state</b>less <b>dir</b>ect <b>cal</b>ls <b>a</b>re <b>simp</b>lest; <b>age</b>nt <b>hand</b>offs <b>ne</b>ed <b>a</b> <b>sta</b>te <b>cont</b>ract).

### Going deeper: how MCP works in production

- **Shape:** <b>t</b>he <b>ho</b>st <b>a</b>pp (<b>Cla</b>ude <b>Co</b>de, <b>Cla</b>ude <b>Desk</b>top, <b>yo</b>ur <b>age</b>nt) <b>ru</b>ns <b>o</b>ne MCP **client** <b>p</b>er **server**. <b>A</b> <b>ser</b>ver <b>off</b>ers **tools** (<b>acti</b>ons), **resources** (<b>da</b>ta <b>t</b>o <b>re</b>ad) <b>a</b>nd **prompts** (<b>reus</b>able <b>templ</b>ates).
- **Transports:** **stdio** <b>f</b>or <b>a</b> <b>loc</b>al <b>ser</b>ver <b>star</b>ted <b>a</b>s <b>a</b> <b>subpr</b>ocess; **Streamable HTTP** <b>f</b>or <b>rem</b>ote <b>serv</b>ers (<b>t</b>he <b>recomm</b>ended <b>cho</b>ice); <b>t</b>he <b>old</b>er <b>t</b>wo-<b>endp</b>oint **HTTP+SSE** <b>trans</b>port <b>i</b>s <b>depre</b>cated. <b>Tr</b>ap: <b>pick</b>ing HTTP+SSE <b>f</b>or <b>a</b> <b>n</b>ew <b>deplo</b>yment.
- **Auth:** <b>rem</b>ote <b>serv</b>ers <b>u</b>se **OAuth 2.1**. <b>A</b> <b>ser</b>ver <b>sha</b>red <b>b</b>y <b>ma</b>ny <b>use</b>rs <b>mu</b>st <b>a</b>ct <b>o</b>n **each user's** <b>iden</b>tity <b>p</b>er <b>requ</b>est, <b>n</b>ot <b>o</b>ne <b>sha</b>red <b>serv</b>ice <b>acco</b>unt. <b>Other</b>wise <b>eve</b>ry <b>us</b>er <b>ge</b>ts <b>t</b>he <b>uni</b>on <b>o</b>f <b>ever</b>yone'<b>s</b> <b>acc</b>ess.
- **At scale:** <b>cac</b>he <b>t</b>he <b>to</b>ol <b>li</b>st <b>i</b>n <b>t</b>he <b>cli</b>ent <b>inst</b>ead <b>o</b>f <b>fetc</b>hing <b>i</b>t <b>p</b>er <b>requ</b>est; <b>s</b>et <b>a</b> <b>time</b>out <b>p</b>er <b>to</b>ol <b>a</b>nd <b>ret</b>urn <b>time</b>outs <b>a</b>s <b>to</b>ol <b>err</b>ors; <b>vers</b>ion <b>serv</b>ers <b>a</b>nd <b>exp</b>ose <b>t</b>he <b>vers</b>ion; <b>l</b>og <b>eve</b>ry <b>ca</b>ll (<b>w</b>ho, <b>whi</b>ch <b>to</b>ol, <b>argum</b>ents, <b>res</b>ult).
- **MCP connector:** <b>t</b>he <b>Mess</b>ages API <b>c</b>an <b>ca</b>ll <b>a</b> <b>rem</b>ote MCP <b>ser</b>ver <b>f</b>or <b>y</b>ou, <b>ser</b>ver-<b>si</b>de, <b>s</b>o <b>y</b>ou <b>d</b>on'<b>t</b> <b>r</b>un <b>a</b> <b>cli</b>ent <b>your</b>self.

### From the prep courses

#### Claude Platform 101: Built-in tools

**Server tools** (<b>decl</b>ared <b>b</b>y <b>y</b>ou, **run by Anthropic**; <b>n</b>o <b>age</b>nt <b>lo</b>op <b>nee</b>ded, <b>res</b>ult <b>arri</b>ves <b>i</b>n <b>t</b>he <b>sa</b>me <b>resp</b>onse):
- <b>W</b>eb <b>sea</b>rch (<b>wi</b>th <b>citat</b>ions), <b>co</b>de <b>execu</b>tion (<b>Pyt</b>hon <b>sand</b>box), <b>w</b>eb <b>fet</b>ch (<b>fu</b>ll URL <b>cont</b>ent).
- <b>Decl</b>ared <b>wi</b>th <b>a</b> <b>versi</b>oned `type`, <b>e</b>.g. `{"type": "web_search_20260209", "name": "web_search"}`, `{"type": "code_execution_20260120", "name": "code_execution"}`.
- <b>N</b>ew <b>blo</b>ck <b>typ</b>es: `server_tool_use`, <b>a</b>nd <b>res</b>ult <b>blo</b>cks <b>su</b>ch <b>a</b>s `bash_code_execution_tool_result`.

**Client tools** (<b>sch</b>ema <b>bui</b>lt <b>in</b>to/<b>trai</b>ned <b>in</b>to <b>Cla</b>ude, <b>b</b>ut **your code runs them**):
- <b>Mem</b>ory (<b>re</b>ad/<b>wri</b>te <b>acr</b>oss <b>sess</b>ions; <b>fo</b>ur SDKs <b>sh</b>ip <b>a</b> <b>hel</b>per <b>ov</b>er <b>stor</b>age <b>y</b>ou <b>prov</b>ide), <b>Ba</b>sh (<b>persi</b>stent <b>she</b>ll <b>yo</b>ur <b>a</b>pp <b>ru</b>ns).

<b>U</b>se: <b>fa</b>ct-<b>che</b>ck <b>endp</b>oint <b>verif</b>ying <b>nume</b>ric/<b>regul</b>atory <b>cla</b>ims <b>v</b>ia <b>w</b>eb <b>sea</b>rch. <b>Sti</b>ll <b>dou</b>ble-<b>che</b>ck; "<b>o</b>n <b>t</b>he <b>inte</b>rnet" ≠ <b>tr</b>ue.

#### Claude Platform 101: MCP (Model Context Protocol) via the API

- <b>W</b>hy MCP: <b>cus</b>tom <b>too</b>ls <b>f</b>or <b>Asa</b>na + <b>Cale</b>ndar + <b>Sla</b>ck = <b>thr</b>ee <b>integr</b>ations **you maintain** <b>fore</b>ver. <b>Wi</b>th MCP <b>t</b>he **service provider publishes and maintains the server** (<b>too</b>ls, <b>descri</b>ptions, <b>sche</b>mas, <b>au</b>th); <b>the</b>ir API <b>chan</b>ges, <b>y</b>ou <b>cha</b>nge <b>noth</b>ing.

| <b>Feat</b>ure | <b>F</b>or | <b>W</b>ho <b>maint</b>ains |
|---|---|---|
| <b>Too</b>ls | <b>Yo</b>ur <b>inte</b>rnal <b>syst</b>ems (DB, <b>trac</b>ker, <b>propri</b>etary APIs) | <b>Y</b>ou |
| <b>Ski</b>lls | <b>Yo</b>ur <b>proce</b>dures (<b>templ</b>ates, <b>check</b>lists) | <b>Y</b>ou (<b>instru</b>ctions) |
| MCP | <b>Thi</b>rd-<b>par</b>ty <b>serv</b>ices | <b>T</b>he <b>prov</b>ider |

<b>Sho</b>rt <b>vers</b>ion: **tools for your stuff, Skills for your processes, MCP for everyone else's stuff.**

- API <b>usa</b>ge (MCP <b>conne</b>ctor, **beta**, <b>hea</b>der `mcp-client-2025-11-20`): `mcp_servers=[{"type": "url", "url": ..., "name": "linear", "authorization_token": ...}]` + `tools=[{"type": "mcp_toolset", "mcp_server_name": "linear"}]`. <b>N</b>o <b>sche</b>mas <b>writ</b>ten: <b>Cla</b>ude **introspects** <b>t</b>he <b>ser</b>ver.
- **Least privilege:** `"default_config": {"enabled": False}` <b>th</b>en <b>ena</b>ble <b>spec</b>ific <b>too</b>ls <b>i</b>n `configs` (<b>e</b>.g. <b>on</b>ly `list_issues`, `get_issue` → <b>re</b>ad-<b>on</b>ly). <b>U</b>se <b>a</b> <b>re</b>ad-<b>on</b>ly API <b>k</b>ey <b>t</b>oo.
- <b>Got</b>cha: <b>Cla</b>ude <b>m</b>ay <b>disp</b>lay <b>too</b>ls <b>pref</b>ixed <b>wi</b>th <b>t</b>he <b>ser</b>ver <b>na</b>me (`linear_list_issues`); **leave the prefix out of `configs`**. <b>Unkn</b>own <b>nam</b>es <b>a</b>re <b>igno</b>red <b>sile</b>ntly, <b>s</b>o <b>a</b> <b>pref</b>ixed <b>na</b>me <b>lea</b>ves <b>t</b>he <b>to</b>ol <b>disa</b>bled.

#### Introduction to MCP: What MCP is and why it exists

- MCP = <b>a</b> **communication layer** <b>th</b>at <b>giv</b>es <b>Cla</b>ude <b>cont</b>ext <b>a</b>nd <b>too</b>ls <b>with</b>out <b>y</b>ou <b>writ</b>ing <b>lo</b>ts <b>o</b>f <b>integr</b>ation <b>co</b>de.
- <b>T</b>wo <b>maj</b>or <b>elem</b>ents: **client** <b>a</b>nd **server**. A <b>ser</b>ver <b>hol</b>ds **tools, resources and prompts**.
- <b>Prob</b>lem: <b>a</b> <b>fu</b>ll GitHub <b>chat</b>bot <b>nee</b>ds <b>a</b> <b>hu</b>ge <b>num</b>ber <b>o</b>f <b>too</b>ls (<b>rep</b>os, PRs, <b>iss</b>ues, <b>proj</b>ects…) <b>who</b>se <b>sche</b>mas <b>a</b>nd <b>funct</b>ions <b>y</b>ou'<b>d</b> <b>wri</b>te, <b>te</b>st <b>a</b>nd <b>main</b>tain.
- MCP **moves defining and running tools from your server to an MCP server**, <b>a</b>n <b>inter</b>face <b>t</b>o <b>a</b>n <b>outs</b>ide <b>serv</b>ice (<b>e</b>.g. <b>a</b> GitHub MCP <b>ser</b>ver <b>wrap</b>ping GitHub <b>functio</b>nality <b>a</b>s <b>too</b>ls).
- FAQ:
  - *<b>W</b>ho <b>wri</b>tes MCP <b>serv</b>ers?* <b>Any</b>one; <b>oft</b>en <b>t</b>he <b>serv</b>ice <b>prov</b>ider <b>shi</b>ps <b>a</b>n <b>offi</b>cial <b>o</b>ne (<b>e</b>.g. AWS).
  - *<b>H</b>ow <b>i</b>s <b>i</b>t <b>diffe</b>rent <b>fr</b>om <b>call</b>ing <b>t</b>he API <b>dire</b>ctly?* <b>Call</b>ing <b>dire</b>ctly <b>mea</b>ns <b>y</b>ou <b>aut</b>hor <b>t</b>he <b>to</b>ol <b>sch</b>ema <b>a</b>nd <b>func</b>tion <b>your</b>self; MCP <b>sav</b>es <b>y</b>ou <b>th</b>at <b>wo</b>rk.
  - *"MCP <b>i</b>s <b>ju</b>st <b>to</b>ol <b>u</b>se."* <b>N</b>o: <b>th</b>ey'<b>r</b>e **complementary**. MCP <b>i</b>s <b>abo</b>ut **who does the work** <b>o</b>f <b>autho</b>ring <b>a</b>nd <b>runn</b>ing <b>too</b>ls.

#### Introduction to MCP: MCP clients and the message flow

- <b>T</b>he <b>cli</b>ent <b>i</b>s <b>yo</b>ur <b>co</b>de'<b>s</b> <b>acc</b>ess <b>poi</b>nt <b>t</b>o <b>a</b>n MCP <b>ser</b>ver'<b>s</b> <b>capabi</b>lities.
- MCP <b>i</b>s **transport-agnostic**: <b>comm</b>only **stdio** (<b>cli</b>ent <b>a</b>nd <b>ser</b>ver <b>o</b>n <b>t</b>he <b>sa</b>me <b>mach</b>ine), <b>al</b>so HTTP, WebSockets, <b>e</b>tc.
- <b>Mess</b>ages <b>a</b>re <b>defi</b>ned <b>b</b>y <b>t</b>he MCP <b>sp</b>ec. <b>K</b>ey <b>pai</b>rs: **ListToolsRequest / ListToolsResult**, **CallToolRequest / CallToolResult**.

<b>Fu</b>ll <b>fl</b>ow (<b>us</b>er → <b>yo</b>ur <b>ser</b>ver → MCP <b>cli</b>ent → MCP <b>ser</b>ver → GitHub → <b>Cla</b>ude):
1. <b>Us</b>er <b>as</b>ks "<b>wh</b>at <b>reposi</b>tories <b>d</b>o I <b>ha</b>ve?".
2. <b>Yo</b>ur <b>ser</b>ver <b>nee</b>ds <b>t</b>he <b>to</b>ol <b>li</b>st → <b>as</b>ks MCP <b>cli</b>ent → `ListToolsRequest` → `ListToolsResult`.
3. <b>Yo</b>ur <b>ser</b>ver <b>sen</b>ds <b>que</b>ry + <b>too</b>ls <b>t</b>o <b>Cla</b>ude.
4. <b>Cla</b>ude <b>repl</b>ies <b>wi</b>th <b>a</b> **tool_use** <b>pa</b>rt.
5. <b>Yo</b>ur <b>ser</b>ver <b>as</b>ks <b>t</b>he MCP <b>cli</b>ent <b>t</b>o <b>r</b>un <b>i</b>t → `CallToolRequest` → MCP <b>ser</b>ver <b>cal</b>ls GitHub → `CallToolResult` <b>ba</b>ck.
6. <b>Yo</b>ur <b>ser</b>ver <b>sen</b>ds <b>a</b> **tool_result** <b>i</b>n <b>a</b> <b>us</b>er <b>mess</b>age <b>t</b>o <b>Cla</b>ude.
7. <b>Cla</b>ude <b>wri</b>tes <b>t</b>he <b>fin</b>al <b>ans</b>wer → <b>us</b>er.

#### Introduction to MCP: Project: CLI chatbot over documents

- <b>Bui</b>ld <b>a</b> CLI <b>chat</b>bot <b>th</b>at <b>wor</b>ks <b>wi</b>th <b>fa</b>ke <b>i</b>n-<b>mem</b>ory <b>docum</b>ents; <b>a</b> <b>cus</b>tom MCP <b>ser</b>ver <b>initi</b>ally <b>expo</b>ses <b>t</b>wo <b>too</b>ls: **read a document** <b>a</b>nd **edit a document**.
- <b>Re</b>al <b>proj</b>ects <b>usua</b>lly <b>bui</b>ld **either** <b>a</b> <b>cli</b>ent (<b>t</b>o <b>cons</b>ume <b>oth</b>ers' <b>serv</b>ers) **or** <b>a</b> <b>ser</b>ver (<b>t</b>o <b>publ</b>ish <b>a</b> <b>serv</b>ice). <b>Th</b>is <b>cou</b>rse <b>bui</b>lds <b>bo</b>th <b>on</b>ly <b>t</b>o <b>sh</b>ow <b>bo</b>th <b>sid</b>es.
- <b>Star</b>ter <b>co</b>de: `CLIproject.zip`; API <b>k</b>ey <b>i</b>n `.env`; <b>inst</b>all <b>wi</b>th <b>o</b>r <b>with</b>out `uv`; <b>r</b>un `uv run main.py` (<b>o</b>r `python main.py`).

#### Introduction to MCP: Defining tools (server)

- <b>Us</b>es <b>t</b>he **official MCP Python SDK**: <b>o</b>ne <b>li</b>ne <b>crea</b>tes <b>t</b>he <b>ser</b>ver; <b>too</b>ls <b>a</b>re <b>decl</b>ared <b>wi</b>th <b>a</b> <b>decor</b>ator <b>a</b>nd <b>t</b>he SDK **generates the JSON schema** <b>f</b>or <b>y</b>ou.
- <b>Patt</b>ern:

```python
@mcp.tool(name="read_contents", description="Read the contents of a document and return it as a string.")
def read_document(doc_id: str = Field(description="Id of the document to read")):
    if doc_id not in docs:
        raise ValueError(f"Doc with id {doc_id} not found")
    return docs[doc_id]
```

- `Field` <b>com</b>es <b>fr</b>om `pydantic`. <b>Sec</b>ond <b>to</b>ol `edit_document(doc_id, old_string, new_string)` <b>do</b>es <b>a</b> <b>fi</b>nd-<b>a</b>nd-<b>repl</b>ace (<b>o</b>ld <b>str</b>ing <b>mu</b>st <b>mat</b>ch <b>exac</b>tly, <b>inclu</b>ding <b>white</b>space).
- <b>I</b>n <b>re</b>al <b>wo</b>rk <b>wri</b>te <b>a</b> <b>ful</b>ler <b>descri</b>ption <b>s</b>o <b>Cla</b>ude <b>kno</b>ws <b>exac</b>tly <b>wh</b>en <b>t</b>o <b>u</b>se <b>t</b>he <b>to</b>ol.

#### Introduction to MCP: The MCP Inspector

- <b>T</b>he <b>Pyt</b>hon SDK <b>giv</b>es <b>a</b>n **in-browser debugger**: <b>acti</b>vate <b>yo</b>ur <b>e</b>nv, <b>r</b>un `mcp dev mcp_server.py`, <b>op</b>en <b>t</b>he <b>prin</b>ted <b>addr</b>ess (<b>ser</b>ver <b>o</b>n <b>po</b>rt 6277).
- **Connect** <b>sta</b>rts <b>t</b>he <b>ser</b>ver. <b>Me</b>nu: <b>Resou</b>rces, <b>Prom</b>pts, <b>Too</b>ls… → **List Tools** → <b>sel</b>ect <b>a</b> <b>to</b>ol → <b>fi</b>ll <b>inp</b>uts → **Run Tool**.
- <b>Le</b>ts <b>y</b>ou <b>te</b>st <b>a</b> <b>ser</b>ver <b>li</b>ve <b>with</b>out <b>wir</b>ing <b>i</b>t <b>in</b>to <b>a</b>n <b>a</b>pp. UI <b>i</b>s <b>und</b>er <b>act</b>ive <b>develo</b>pment <b>a</b>nd <b>m</b>ay <b>lo</b>ok <b>diffe</b>rent.

#### Introduction to MCP: Implementing the client

- `mcp_client.py` <b>hol</b>ds <b>a</b>n `MCPClient` <b>cla</b>ss <b>wrap</b>ping <b>a</b> **`ClientSession`** (<b>t</b>he SDK'<b>s</b> <b>act</b>ual <b>conne</b>ction <b>t</b>o <b>t</b>he <b>ser</b>ver). <b>T</b>he <b>wrap</b>per <b>exi</b>sts <b>mai</b>nly <b>f</b>or **resource cleanup** (<b>conn</b>ect, <b>clea</b>nup, <b>asy</b>nc <b>ent</b>er/<b>ex</b>it); <b>wrap</b>ping <b>t</b>he <b>sess</b>ion <b>i</b>s <b>com</b>mon <b>prac</b>tice.
- <b>T</b>he <b>cli</b>ent <b>expo</b>ses <b>ser</b>ver <b>functio</b>nality <b>t</b>o <b>t</b>he <b>re</b>st <b>o</b>f <b>yo</b>ur <b>co</b>de (<b>li</b>st <b>too</b>ls, <b>ca</b>ll <b>to</b>ol, <b>li</b>st <b>prom</b>pts, <b>g</b>et <b>pro</b>mpt…).

```python
async def list_tools(self):
    result = await self.session.list_tools()
    return result.tools

async def call_tool(self, tool_name, tool_input):
    return await self.session.call_tool(tool_name, tool_input)
```

- <b>Te</b>st <b>harn</b>ess <b>a</b>t <b>t</b>he <b>bot</b>tom <b>o</b>f <b>t</b>he <b>fi</b>le <b>sta</b>rts <b>t</b>he <b>ser</b>ver <b>a</b>nd <b>pri</b>nts <b>t</b>he <b>to</b>ol <b>li</b>st (<b>ea</b>ch <b>wi</b>th <b>descri</b>ption + <b>inp</b>ut <b>sch</b>ema = <b>wh</b>at <b>ge</b>ts <b>pas</b>sed <b>t</b>o <b>Cla</b>ude). <b>Th</b>en <b>t</b>he CLI <b>c</b>an <b>ans</b>wer "<b>wh</b>at'<b>s</b> <b>i</b>n <b>rep</b>ort.pdf?" <b>b</b>y <b>call</b>ing <b>t</b>he <b>to</b>ol.

#### Introduction to MCP: Resources

- <b>Feat</b>ure: <b>typ</b>ing `@` <b>sho</b>ws <b>a</b>n <b>autoco</b>mplete <b>o</b>f <b>docum</b>ents; <b>send</b>ing <b>a</b> <b>mess</b>age <b>wi</b>th `@doc` **fetches the doc and inserts it into the prompt**, <b>s</b>o <b>Cla</b>ude <b>doe</b>sn'<b>t</b> <b>ne</b>ed <b>a</b> <b>to</b>ol <b>ca</b>ll.
- **Resources expose data from the server to the client.** <b>Typic</b>ally **one resource per distinct read operation** (<b>he</b>re: <b>li</b>st <b>d</b>oc IDs; <b>re</b>ad <b>o</b>ne <b>d</b>oc).
- <b>Fl</b>ow: <b>cli</b>ent <b>sen</b>ds **ReadResourceRequest** <b>wi</b>th <b>a</b> **URI** → <b>ser</b>ver <b>ru</b>ns <b>t</b>he <b>matc</b>hing <b>func</b>tion → **ReadResourceResult**.
- <b>T</b>wo <b>kin</b>ds:
  - **Direct (static)**: <b>fix</b>ed URI, <b>e</b>.g. `docs://documents`.
  - **Templated**: URI <b>wi</b>th <b>param</b>eters, <b>e</b>.g. `docs://documents/{doc_id}`; <b>t</b>he SDK <b>par</b>ses <b>t</b>he <b>param</b>eter <b>a</b>nd <b>pas</b>ses <b>i</b>t <b>a</b>s <b>a</b> **keyword argument of the same name**.
- <b>S</b>et <b>a</b> **MIME type** <b>a</b>s <b>a</b> <b>hi</b>nt: `application/json` (<b>cli</b>ent <b>mu</b>st <b>deseri</b>alize) <b>o</b>r `text/plain`. <b>Resou</b>rces <b>c</b>an <b>ret</b>urn <b>a</b>ny <b>da</b>ta (<b>te</b>xt, JSON, <b>bin</b>ary). <b>T</b>he SDK <b>seria</b>lizes <b>ret</b>urn <b>val</b>ues <b>f</b>or <b>y</b>ou.

```python
@mcp.resource("docs://documents", mime_type="application/json")
def list_docs() -> list[str]:
    return list(docs.keys())

@mcp.resource("docs://documents/{doc_id}", mime_type="text/plain")
def fetch_doc(doc_id: str) -> str: ...
```

- <b>Inspe</b>ctor <b>lis</b>ts **static resources** <b>a</b>nd **resource templates** <b>separ</b>ately.

#### Introduction to MCP: Accessing resources from the client

```python
async def read_resource(self, uri: str):
    result = await self.session.read_resource(AnyUrl(uri))
    resource = result.contents[0]
    if isinstance(resource, types.TextResourceContents) and resource.mimeType == "application/json":
        return json.loads(resource.text)
    return resource.text
```

- <b>U</b>se <b>t</b>he MIME <b>ty</b>pe <b>t</b>o <b>dec</b>ide <b>whet</b>her <b>t</b>o <b>par</b>se JSON. <b>Wi</b>th <b>th</b>is <b>i</b>n <b>pla</b>ce, `@report.pdf` <b>i</b>n <b>t</b>he CLI <b>inje</b>cts <b>t</b>he <b>docu</b>ment <b>a</b>nd <b>Cla</b>ude <b>answ</b>ers **without using a tool**.

#### Introduction to MCP: Prompts

- <b>Feat</b>ure: <b>sla</b>sh <b>comm</b>and `/format <doc_id>` → <b>Cla</b>ude <b>rewr</b>ites <b>t</b>he <b>docu</b>ment <b>i</b>n <b>Mark</b>down (<b>rea</b>ds <b>i</b>t <b>v</b>ia <b>to</b>ol, <b>rewr</b>ites, <b>sav</b>es <b>v</b>ia <b>ed</b>it <b>to</b>ol).
- <b>Use</b>rs <b>cou</b>ld <b>ju</b>st <b>ty</b>pe "<b>refo</b>rmat <b>th</b>is <b>i</b>n <b>Mark</b>down", <b>b</b>ut <b>a</b> **pre-written, tested, evaluated prompt** <b>fr</b>om <b>t</b>he <b>ser</b>ver <b>aut</b>hor <b>giv</b>es <b>bet</b>ter <b>resu</b>lts.
- **Prompts = high-quality, specialized prompt templates the server exposes** <b>f</b>or <b>a</b>ny <b>cli</b>ent <b>t</b>o <b>u</b>se (<b>rat</b>her <b>th</b>an <b>eve</b>ry <b>cli</b>ent <b>writ</b>ing <b>i</b>ts <b>o</b>wn).
- <b>Defi</b>ned <b>wi</b>th <b>a</b> <b>decor</b>ator (<b>na</b>me, <b>opti</b>onal <b>descri</b>ption); <b>ret</b>urn <b>a</b> **list of messages** (<b>us</b>er/<b>assis</b>tant) <b>th</b>at <b>c</b>an <b>b</b>e <b>se</b>nt <b>stra</b>ight <b>t</b>o <b>Cla</b>ude:

```python
from mcp.server.fastmcp.prompts import base

@mcp.prompt(name="format", description="Rewrites the contents of the document in Markdown format.")
def format_document(doc_id: str = Field(description="Id of the document to format")) -> list[base.Message]:
    prompt = f"... {doc_id} ..."  # read doc, rewrite in Markdown, save with edit tool
    return [base.UserMessage(prompt)]
```

- <b>Inspe</b>ctor: <b>Prom</b>pts → <b>Li</b>st → <b>pi</b>ck → <b>ent</b>er <b>ar</b>gs → **Get Prompt** <b>sho</b>ws <b>t</b>he <b>interp</b>olated <b>mess</b>ages.

#### Introduction to MCP: Tools vs resources vs prompts

| <b>Primi</b>tive | <b>Purp</b>ose | <b>W</b>ho <b>trig</b>gers <b>i</b>t (<b>a</b>s <b>tau</b>ght) |
|---|---|---|
| <b>Too</b>ls | <b>Acti</b>ons/<b>funct</b>ions <b>Cla</b>ude <b>c</b>an <b>ca</b>ll | <b>Cla</b>ude <b>deci</b>des (tool_use) |
| <b>Resou</b>rces | <b>Exp</b>ose <b>da</b>ta <b>t</b>o <b>t</b>he <b>cli</b>ent <b>b</b>y URI | <b>Yo</b>ur <b>a</b>pp/<b>cli</b>ent (<b>e</b>.g. `@mention` <b>injec</b>tion) |
| <b>Prom</b>pts | <b>Reus</b>able, <b>tes</b>ted <b>pro</b>mpt <b>templ</b>ates | <b>T</b>he <b>us</b>er (<b>e</b>.g. <b>sla</b>sh <b>comm</b>and) |


## 3.7 Progressive discovery vs monolithic context loading

**What it is.** **Monolithic loading** <b>pu</b>ts <b>eve</b>ry <b>to</b>ol <b>defin</b>ition, <b>docu</b>ment <b>a</b>nd <b>instru</b>ction <b>in</b>to <b>cont</b>ext <b>u</b>p <b>fro</b>nt. **Progressive discovery** <b>loa</b>ds <b>a</b> <b>sho</b>rt <b>ind</b>ex <b>fir</b>st <b>a</b>nd <b>pul</b>ls <b>deta</b>ils <b>on</b>ly <b>wh</b>en <b>nee</b>ded (<b>Ski</b>lls, <b>to</b>ol <b>sea</b>rch, <b>o</b>n-<b>dem</b>and MCP, <b>retri</b>eval).

| <b>Fac</b>tor | <b>Monol</b>ithic | <b>Progre</b>ssive |
|---|---|---|
| <b>Sma</b>ll, <b>alw</b>ays-<b>us</b>ed <b>tool</b>set | ✅ <b>Sim</b>ple, <b>cache</b>able | <b>Over</b>kill |
| <b>Lar</b>ge <b>to</b>ol <b>cata</b>log (<b>doz</b>ens <b>t</b>o <b>hund</b>reds <b>o</b>f <b>too</b>ls) | ❌ <b>Cont</b>ext <b>blo</b>at, <b>wor</b>se <b>to</b>ol <b>selec</b>tion | ✅ |
| <b>Late</b>ncy-<b>sensi</b>tive <b>sin</b>gle <b>tu</b>rn | ✅ <b>N</b>o <b>ext</b>ra <b>disco</b>very <b>rou</b>nd <b>tri</b>ps | <b>Ext</b>ra <b>ho</b>ps |
| <b>Lo</b>ng <b>age</b>nt <b>ru</b>ns <b>wi</b>th <b>ma</b>ny <b>poss</b>ible <b>capabi</b>lities | ❌ | ✅ |

**Exam traps.** A <b>lar</b>ge MCP <b>to</b>ol <b>cata</b>log <b>loa</b>ded <b>in</b>to <b>eve</b>ry <b>requ</b>est → <b>to</b>ol <b>sea</b>rch <b>o</b>r <b>o</b>n-<b>dem</b>and <b>load</b>ing. <b>B</b>ut <b>f</b>or <b>a</b> <b>sho</b>rt, <b>late</b>ncy-<b>crit</b>ical <b>intera</b>ction <b>wi</b>th <b>thr</b>ee <b>too</b>ls, <b>progre</b>ssive <b>disco</b>very <b>ad</b>ds <b>rou</b>nd <b>tri</b>ps <b>f</b>or <b>n</b>o <b>bene</b>fit.

### From the prep courses

#### Claude Platform 101: Skills (API)

- A <b>Ski</b>ll = <b>fol</b>der <b>wi</b>th **`SKILL.md`** (+ <b>scri</b>pts, <b>resou</b>rces) <b>teac</b>hing <b>Cla</b>ude <b>a</b> <b>proce</b>dure.
- **Tools = what Claude can do; Skills = how you want it done.**
- **Progressive loading:** <b>on</b>ly <b>na</b>me + <b>descri</b>ption <b>lo</b>ad <b>a</b>t <b>sta</b>rt; <b>fu</b>ll <b>Ski</b>ll <b>loa</b>ds <b>wh</b>en <b>jud</b>ged <b>rele</b>vant. <b>Kee</b>ps <b>cont</b>ext <b>le</b>an.
- SKILL.<b>m</b>d <b>h</b>as YAML <b>fro</b>nt <b>mat</b>ter (`name`, `description` <b>say</b>ing <b>wh</b>en <b>t</b>o <b>u</b>se <b>i</b>t) <b>th</b>en <b>instru</b>ctions.
- <b>Upl</b>oad <b>on</b>ce: `client.skills.create(display_name=..., files=files_from_dir("folder"))` → `skill.id`.
- <b>Att</b>ach: `container={"skills": [{"type": "custom", "skill_id": id, "version": "latest"}]}` <b>o</b>n <b>stan</b>dard `messages.create` (GA; <b>t</b>he `skills-2025-10-02` <b>be</b>ta <b>hea</b>der <b>i</b>s <b>n</b>o <b>lon</b>ger <b>nee</b>ded <b>b</b>ut <b>sti</b>ll <b>acce</b>pted). <b>I</b>t'<b>s</b> <b>a</b> <b>li</b>st → <b>lay</b>er <b>seve</b>ral <b>Ski</b>lls.
- **Code execution tool is required**: <b>o</b>n <b>t</b>he API, <b>Ski</b>lls <b>r</b>un <b>ins</b>ide <b>i</b>ts <b>conta</b>iner.
- <b>U</b>se <b>t</b>o <b>standa</b>rdize <b>out</b>put <b>acr</b>oss <b>a</b> <b>te</b>am (<b>eve</b>ry PM <b>ge</b>ts <b>t</b>he <b>sa</b>me <b>sta</b>tus <b>rep</b>ort <b>sha</b>pe).


## 3.8 Production reliability controls

`[also: CCDV-P, DOP]`

**Read the failure pattern first.**

| <b>Tra</b>ce <b>o</b>r <b>da</b>ta <b>sho</b>ws… | <b>Patt</b>ern | <b>Cont</b>rol |
|---|---|---|
| HTTP 429 <b>bur</b>sts <b>a</b>t <b>pe</b>ak | <b>Ra</b>te <b>limi</b>ting | <b>Cli</b>ent-<b>si</b>de <b>ra</b>te <b>limi</b>ter, <b>que</b>ue, <b>expone</b>ntial <b>back</b>off <b>wi</b>th <b>jit</b>ter, <b>resp</b>ect `retry-after`; <b>spr</b>ead <b>lo</b>ad; <b>bat</b>ch <b>n</b>on-<b>urg</b>ent <b>wo</b>rk |
| 529 / 5<b>x</b>x <b>overl</b>oaded <b>err</b>ors | <b>Prov</b>ider <b>capa</b>city | <b>Back</b>off + <b>ret</b>ry; **fallback routing** <b>t</b>o <b>anot</b>her <b>mod</b>el, <b>reg</b>ion <b>o</b>r <b>surf</b>ace |
| <b>Dupli</b>cated <b>si</b>de <b>effe</b>cts <b>aft</b>er <b>time</b>outs | <b>Retr</b>ies <b>repla</b>ying <b>compl</b>eted <b>acti</b>ons | **Idempotency keys** <b>o</b>n <b>si</b>de-<b>effec</b>ting <b>too</b>ls |
| <b>Ret</b>ry <b>sto</b>rms <b>ampl</b>ify <b>a</b>n <b>out</b>age | <b>N</b>o <b>back</b>off <b>o</b>r <b>ret</b>ry <b>bud</b>get | <b>Expone</b>ntial <b>back</b>off + <b>jit</b>ter + <b>ret</b>ry <b>ca</b>ps + <b>circ</b>uit <b>brea</b>ker |
| `stop_reason: refusal` <b>spi</b>kes | <b>Cont</b>ent <b>o</b>r <b>pol</b>icy <b>refu</b>sal, <b>n</b>ot <b>capa</b>city | <b>D</b>on'<b>t</b> <b>ret</b>ry <b>blin</b>dly; <b>insp</b>ect `stop_details`; <b>fall</b>back <b>mod</b>el <b>o</b>r <b>hum</b>an <b>rev</b>iew |
| `max_tokens` <b>trunc</b>ation | <b>Out</b>put <b>c</b>ap <b>t</b>oo <b>l</b>ow | <b>Rai</b>se <b>t</b>he <b>c</b>ap <b>o</b>r <b>cont</b>inue; <b>vali</b>date <b>comple</b>teness |

**Idempotency, from the official sample.** <b>A</b>n <b>age</b>nt <b>fil</b>es <b>expe</b>nse <b>reimbur</b>sements <b>thro</b>ugh <b>a</b> <b>paym</b>ents <b>to</b>ol. <b>Dur</b>ing <b>a</b> <b>ra</b>te-<b>lim</b>it <b>sur</b>ge, <b>t</b>he <b>cli</b>ent <b>retr</b>ies <b>wi</b>th <b>back</b>off, <b>a</b>nd <b>so</b>me <b>paym</b>ents <b>a</b>re <b>dupli</b>cated <b>beca</b>use <b>requ</b>ests <b>tim</b>ed <b>o</b>ut **after** <b>t</b>he <b>to</b>ol <b>h</b>ad <b>alre</b>ady <b>exec</b>uted. **Fix: attach an idempotency key to each payment call** <b>s</b>o <b>a</b> <b>rep</b>eat <b>retu</b>rns <b>t</b>he <b>orig</b>inal <b>res</b>ult. <b>W</b>hy <b>t</b>he <b>altern</b>atives <b>fa</b>il: <b>tun</b>ing <b>time</b>outs <b>a</b>nd <b>ret</b>ry <b>cou</b>nts <b>mak</b>es <b>i</b>t <b>rar</b>er <b>b</b>ut <b>kee</b>ps <b>t</b>he <b>mecha</b>nism; <b>batc</b>hing <b>doe</b>sn'<b>t</b> <b>su</b>it <b>synchr</b>onous <b>si</b>de-<b>effec</b>ting <b>acti</b>ons; <b>a</b> <b>pro</b>mpt <b>instru</b>ction <b>i</b>sn'<b>t</b> <b>enforc</b>eable, <b>a</b>nd <b>t</b>he <b>ret</b>ry <b>happ</b>ens <b>i</b>n <b>cli</b>ent <b>co</b>de <b>t</b>he <b>mod</b>el <b>nev</b>er <b>se</b>es.

**Fallback routing without duplicates.** <b>Bef</b>ore <b>fail</b>ing <b>ov</b>er <b>t</b>o <b>anot</b>her <b>mod</b>el <b>o</b>r <b>reg</b>ion, <b>ma</b>ke <b>su</b>re <b>t</b>he <b>si</b>de-<b>effec</b>ting <b>st</b>ep <b>eit</b>her <b>ha</b>dn'<b>t</b> <b>r</b>un <b>o</b>r <b>i</b>s <b>idemp</b>otent.

### Going deeper: throughput and latency levers

- **Rate limits** <b>a</b>re <b>s</b>et <b>p</b>er <b>mod</b>el <b>a</b>s <b>requ</b>ests <b>p</b>er <b>min</b>ute <b>a</b>nd <b>tok</b>ens <b>p</b>er <b>min</b>ute (<b>inp</b>ut <b>a</b>nd <b>out</b>put <b>separ</b>ately). <b>Re</b>ad <b>t</b>he <b>ra</b>te-<b>lim</b>it <b>a</b>nd `retry-after` <b>head</b>ers <b>inst</b>ead <b>o</b>f <b>gues</b>sing; **429** <b>mea</b>ns <b>y</b>ou <b>h</b>it <b>yo</b>ur <b>lim</b>it, **529** <b>mea</b>ns <b>t</b>he <b>serv</b>ice <b>i</b>s <b>overl</b>oaded.
- **Concurrency:** <b>c</b>ap <b>i</b>n-<b>fli</b>ght <b>requ</b>ests <b>bel</b>ow <b>yo</b>ur <b>lim</b>it <b>wi</b>th <b>a</b> <b>limi</b>ter <b>o</b>r <b>que</b>ue, <b>rat</b>her <b>th</b>an <b>fir</b>ing <b>every</b>thing <b>a</b>nd <b>back</b>ing <b>o</b>ff.
- **Connection reuse:** <b>ke</b>ep-<b>ali</b>ve <b>a</b>nd <b>conne</b>ction <b>pool</b>ing <b>avo</b>id <b>a</b> <b>n</b>ew <b>conne</b>ction <b>set</b>up <b>o</b>n <b>eve</b>ry <b>ca</b>ll.
- **Streaming** <b>shor</b>tens <b>ti</b>me <b>t</b>o <b>t</b>he <b>fir</b>st <b>tok</b>en. <b>Tot</b>al <b>ti</b>me <b>sta</b>ys <b>t</b>he <b>sa</b>me; <b>i</b>t <b>mak</b>es <b>t</b>he <b>wa</b>it **feel** <b>shor</b>ter.
- **Smaller requests and nearer regions** <b>c</b>ut <b>late</b>ncy; <b>s</b>o <b>do</b>es <b>trim</b>ming <b>cont</b>ext <b>a</b>nd <b>lowe</b>ring <b>eff</b>ort <b>o</b>n <b>rout</b>ine <b>ste</b>ps.

### From the prep courses

#### CCDV-P Production Integration: CI/CD integration and deployment

**Shift:** <b>tradit</b>ional <b>pipel</b>ines <b>r</b>un <b>determi</b>nistic <b>scri</b>pts <b>a</b>nd <b>wa</b>it <b>f</b>or <b>hum</b>ans <b>o</b>n <b>judg</b>ment <b>ste</b>ps (<b>fla</b>ky <b>tes</b>ts, <b>chang</b>elogs, <b>w</b>hy <b>t</b>he <b>bui</b>ld <b>bro</b>ke). AI-<b>nat</b>ive: <b>Cla</b>ude <b>ru</b>ns **non-interactively** <b>f</b>or <b>judg</b>ment <b>ste</b>ps, **sandboxed with scoped credentials**; <b>deplo</b>yment <b>expo</b>sed <b>v</b>ia **MCP**, <b>ins</b>ide <b>p</b>er-<b>enviro</b>nment <b>gat</b>es.

**Prerequisites:** AI <b>i</b>n <b>t</b>he PR <b>rev</b>iew <b>lo</b>op <b>a</b>nd **hooks as approval gates** <b>fir</b>st (<b>gat</b>es <b>mu</b>st <b>exi</b>st <b>bef</b>ore <b>autom</b>ation <b>accele</b>rates <b>thro</b>ugh <b>th</b>em).
**Infrastructure:** CI <b>wi</b>th **`claude-code-action`** <b>o</b>r <b>a</b>ny <b>run</b>ner <b>call</b>ing **`claude -p`**; <b>mod</b>el <b>v</b>ia API <b>o</b>r <b>Bedr</b>ock/<b>Foun</b>dry/<b>Ver</b>tex (<b>i</b>f <b>traf</b>fic <b>mu</b>st <b>st</b>ay <b>o</b>n <b>t</b>he <b>clo</b>ud <b>agree</b>ment); MCP <b>serv</b>ers <b>f</b>or <b>dep</b>loy <b>targ</b>ets; <b>a</b> <b>sand</b>box <b>prof</b>ile <b>wi</b>th **no standing production credentials**.

**Execution steps:**
1. <b>Sta</b>rt <b>wi</b>th **read-only** <b>judg</b>ment <b>ste</b>ps (`claude -p` <b>t</b>o <b>tri</b>age <b>a</b> <b>fai</b>led <b>bui</b>ld, <b>summa</b>rize <b>a</b> <b>fla</b>ky <b>te</b>st, <b>dra</b>ft <b>a</b> <b>chang</b>elog).
2. <b>A</b>dd **write steps behind existing gates** (<b>li</b>nt <b>fix</b>es, <b>gener</b>ated <b>do</b>cs, <b>rev</b>iew <b>comm</b>ents <b>v</b>ia `@claude` <b>ment</b>ions). <b>Every</b>thing <b>arri</b>ves <b>a</b>s <b>a</b> **PR through branch protection**; <b>n</b>o <b>rou</b>te <b>t</b>o <b>pu</b>sh <b>t</b>o <b>ma</b>in.
3. **Sandbox**: <b>conta</b>iners, <b>netw</b>ork <b>pol</b>icy, <b>sho</b>rt-<b>liv</b>ed <b>sco</b>ped <b>tok</b>ens, <b>n</b>o <b>pr</b>od <b>cre</b>ds <b>b</b>y <b>defa</b>ult.
4. **Deployment via MCP**: <b>dep</b>loy/<b>sta</b>tus/<b>roll</b>back <b>a</b>s <b>too</b>ls <b>sco</b>ped <b>p</b>er <b>enviro</b>nment = <b>a</b>n **allowlist**, <b>n</b>ot <b>a</b> <b>she</b>ll <b>scr</b>ipt <b>wi</b>th <b>creden</b>tials.
5. **Tier autonomy by environment**: <b>d</b>ev <b>depl</b>oys <b>fre</b>ely; <b>stag</b>ing <b>i</b>n <b>betw</b>een; <b>pr</b>od = <b>age</b>nt <b>prep</b>ares, **release manager authorizes**, <b>enfo</b>rced <b>b</b>y <b>a</b> <b>ho</b>ok.
6. **Rollback** = <b>t</b>he <b>mo</b>st <b>rehea</b>rsed <b>pa</b>th: <b>o</b>ne <b>comm</b>and <b>t</b>he <b>age</b>nt <b>c</b>an <b>r</b>un, <b>exerc</b>ised <b>regul</b>arly <b>i</b>n <b>stag</b>ing (<b>us</b>ed <b>b</b>y <b>t</b>he "<b>clos</b>ing <b>t</b>he <b>lo</b>op" <b>pl</b>ay <b>wh</b>en <b>a</b> <b>cont</b>rol <b>ba</b>nd <b>i</b>s <b>brea</b>ched).

```yaml
- name: Triage failed build
  if: failure()
  run: claude -p "Read out/build.log. Identify the likely cause, flaky or real, three-line summary." >> triage.md
```

**Per-environment MCP servers** (`.mcp.json`: `deploy-dev`, `deploy-staging`, `deploy-prod`, <b>ea</b>ch `type: http` <b>wi</b>th <b>i</b>ts <b>o</b>wn <b>bea</b>rer <b>tok</b>en <b>e</b>nv <b>v</b>ar). <b>W</b>hy <b>sepa</b>rate <b>serv</b>ers: **an MCP allow rule names server + tool, not arguments**, <b>s</b>o <b>on</b>ly <b>sepa</b>rate <b>serv</b>ers <b>l</b>et <b>a</b>n <b>allow</b>list <b>te</b>ll <b>stag</b>ing <b>fr</b>om <b>pr</b>od. <b>Too</b>ls: `release` (<b>vers</b>ion, + <b>tic</b>ket <b>i</b>n <b>pr</b>od), `status` (5xx <b>ra</b>te <b>p</b>er <b>endp</b>oint, 5 <b>m</b>in <b>aft</b>er <b>la</b>st <b>rele</b>ase), `rollback`.

```yaml
- name: Release to staging, roll back if unhealthy
  env:
    DEPLOY_STAGING_TOKEN: ${{ secrets.DEPLOY_STAGING_TOKEN }}   # no other env's token
  run: >
    claude -p "Release ${{ github.sha }} to staging, call status, roll back if any 5xx > 1%, write 3 release-note lines."
    --allowedTools "mcp__deploy-staging__release,mcp__deploy-staging__status,mcp__deploy-staging__rollback"
    --permission-mode dontAsk >> release-notes.md
```

- **`dontAsk` mode** <b>den</b>ies <b>a</b>ny <b>ca</b>ll <b>th</b>at <b>wou</b>ld <b>other</b>wise <b>pro</b>mpt → <b>o</b>ff-<b>li</b>st <b>too</b>ls <b>refu</b>sed, <b>j</b>ob <b>nev</b>er <b>han</b>gs.
- <b>To</b>ol <b>nam</b>ing <b>i</b>n <b>all</b>ow <b>rul</b>es: `mcp__<server>__<tool>`.
- **PreToolUse hook on release tools**:

| <b>E</b>nv | <b>Allow</b>list | <b>Rele</b>ase | <b>Appr</b>over |
|---|---|---|---|
| <b>D</b>ev | <b>rele</b>ase, <b>sta</b>tus, <b>roll</b>back | <b>Ho</b>ok <b>all</b>ows | <b>Nob</b>ody |
| <b>Stag</b>ing | <b>rele</b>ase, <b>sta</b>tus, <b>roll</b>back | <b>Ho</b>ok <b>as</b>ks, <b>o</b>r <b>all</b>ows <b>fr</b>om <b>pipe</b>line <b>o</b>n <b>ma</b>in | <b>Engi</b>neer <b>o</b>r <b>appr</b>oved <b>mer</b>ge |
| <b>Pr</b>od | <b>sta</b>tus, <b>roll</b>back | **Denied unless the hook allows** | <b>Rele</b>ase <b>mana</b>ger <b>v</b>ia <b>cha</b>nge <b>tic</b>ket |

- <b>I</b>n `dontAsk`, <b>a</b> <b>ca</b>ll <b>a</b> PreToolUse <b>ho</b>ok **approves** <b>sti</b>ll <b>ru</b>ns; <b>wi</b>th `release` <b>o</b>ff <b>t</b>he <b>pr</b>od <b>allow</b>list, <b>t</b>he <b>ho</b>ok'<b>s</b> <b>all</b>ow <b>i</b>s <b>t</b>he <b>on</b>ly <b>w</b>ay <b>thro</b>ugh → **fails closed** <b>i</b>f <b>t</b>he <b>ho</b>ok <b>doe</b>sn'<b>t</b> <b>r</b>un. `rollback` <b>sta</b>ys <b>allo</b>wed (<b>p</b>re-<b>appr</b>oved <b>runb</b>ook).
- <b>Wi</b>th <b>mana</b>ged <b>sett</b>ings **`allowManagedHooksOnly`**, <b>t</b>he <b>ho</b>ok <b>mu</b>st <b>li</b>ve <b>i</b>n <b>mana</b>ged <b>sett</b>ings; <b>wi</b>th **`allowManagedMcpServersOnly`**, <b>serv</b>ers <b>mu</b>st <b>b</b>e <b>o</b>n <b>t</b>he <b>mana</b>ged <b>allow</b>list.

**Governance:** <b>age</b>nt <b>m</b>ay <b>a</b>ct **up to the production gate, never past it**. <b>Bra</b>nch <b>prote</b>ction (<b>a</b>ll <b>wri</b>tes <b>bec</b>ome PRs); <b>pr</b>od <b>dep</b>loy <b>ho</b>ok <b>nee</b>ds <b>a</b> <b>nam</b>ed <b>rele</b>ase <b>mana</b>ger; <b>ea</b>ch <b>n</b>on-<b>intera</b>ctive <b>r</b>un <b>ac</b>ts <b>und</b>er <b>t</b>he **agent's own identity** (<b>lo</b>gs <b>sepa</b>rate <b>age</b>nt <b>fr</b>om <b>trigg</b>ering <b>engi</b>neer); <b>p</b>er-<b>enviro</b>nment <b>permi</b>ssion <b>tie</b>rs.

**Measure:** <b>lead</b>ing = <b>sha</b>re <b>o</b>f <b>pipe</b>line <b>fail</b>ures <b>tria</b>ged <b>with</b>out <b>pag</b>ing <b>a</b> <b>hum</b>an (CI <b>lo</b>gs); <b>lagg</b>ing = **DORA** <b>metr</b>ics.


---

## Gotchas and exam traps

| <b>I</b>f <b>t</b>he <b>scen</b>ario <b>sa</b>ys… | <b>Ans</b>wer <b>direc</b>tion |
|---|---|
| <b>Suba</b>gent <b>h</b>as <b>too</b>ls <b>i</b>t <b>nev</b>er <b>us</b>es | <b>Rem</b>ove; <b>lea</b>st <b>privi</b>lege + <b>le</b>ss <b>cont</b>ext |
| <b>Gene</b>ric `bash`/`run_sql` <b>f</b>or <b>a</b> <b>nar</b>row <b>j</b>ob | <b>Repl</b>ace <b>wi</b>th <b>a</b> <b>nar</b>row, <b>spec</b>ific <b>to</b>ol |
| API <b>k</b>ey <b>i</b>n <b>sys</b>tem <b>pro</b>mpt <b>o</b>r <b>to</b>ol <b>out</b>put | <b>Mo</b>ve <b>t</b>o <b>t</b>he <b>to</b>ol <b>lay</b>er / <b>secr</b>ets <b>mana</b>ger; <b>sho</b>rt-<b>liv</b>ed <b>sco</b>ped <b>tok</b>ens |
| <b>Age</b>nt <b>rea</b>ds <b>da</b>ta <b>t</b>he <b>us</b>er <b>i</b>sn'<b>t</b> <b>allo</b>wed <b>t</b>o <b>s</b>ee | <b>P</b>er-<b>requ</b>est <b>authori</b>zation <b>o</b>n <b>t</b>he <b>e</b>nd <b>us</b>er'<b>s</b> <b>iden</b>tity (<b>deleg</b>ated <b>au</b>th) |
| <b>Late</b>ncy <b>bind</b>ing, <b>accu</b>racy <b>fi</b>ne | <b>Cach</b>ing, <b>para</b>llel <b>cal</b>ls, <b>strea</b>ming, <b>low</b>er <b>eff</b>ort |
| <b>Accu</b>racy <b>bind</b>ing, <b>late</b>ncy <b>head</b>room | <b>Bet</b>ter <b>retri</b>eval (<b>rer</b>ank, <b>conte</b>xtual), <b>hig</b>her <b>ti</b>er/<b>eff</b>ort <b>whe</b>re <b>nee</b>ded |
| <b>Wro</b>ng <b>answ</b>ers <b>we</b>nt <b>unnot</b>iced <b>f</b>or <b>wee</b>ks | <b>Qual</b>ity <b>monit</b>oring (<b>samp</b>led <b>eva</b>ls), <b>n</b>ot <b>ju</b>st <b>err</b>or <b>rat</b>es |
| <b>Exa</b>ct <b>cod</b>es <b>o</b>r IDs <b>n</b>ot <b>fou</b>nd <b>b</b>y RAG | <b>Hyb</b>rid <b>sea</b>rch (BM25 + <b>embed</b>dings) |
| <b>Chu</b>nks <b>lo</b>se <b>the</b>ir <b>mean</b>ing | <b>Conte</b>xtual <b>retri</b>eval |
| <b>Sma</b>ll, <b>sta</b>ble <b>cor</b>pus, <b>m</b>ax <b>rec</b>all | <b>Fu</b>ll <b>cont</b>ext + <b>cach</b>ing |
| <b>Capab</b>ility <b>reu</b>sed <b>b</b>y <b>ma</b>ny <b>age</b>nts | MCP |
| <b>O</b>ne <b>a</b>pp, <b>late</b>ncy-<b>crit</b>ical, <b>nar</b>row | <b>Dir</b>ect API <b>ca</b>ll |
| <b>Hund</b>reds <b>o</b>f <b>too</b>ls | <b>Progre</b>ssive <b>disco</b>very / <b>to</b>ol <b>sea</b>rch |
| <b>Dupli</b>cate <b>paym</b>ents <b>aft</b>er <b>retr</b>ies | <b>Idempo</b>tency <b>ke</b>ys |
| 429<b>s</b> <b>a</b>t <b>pe</b>ak | <b>Ra</b>te <b>limi</b>ter, <b>que</b>ue, <b>back</b>off + <b>jit</b>ter |
| <b>Refu</b>sals <b>ris</b>ing | <b>N</b>ot <b>a</b> <b>capa</b>city <b>prob</b>lem; <b>invest</b>igate, <b>fall</b>back <b>o</b>r <b>hum</b>an |
| <b>Mod</b>el <b>kee</b>ps <b>pick</b>ing <b>t</b>he <b>wro</b>ng <b>to</b>ol <b>amo</b>ng <b>doz</b>ens | <b>To</b>ol <b>spr</b>awl: <b>pru</b>ne, <b>mer</b>ge, <b>o</b>r <b>lo</b>ad <b>too</b>ls <b>o</b>n <b>dem</b>and |
| <b>Cla</b>ude <b>gues</b>ses <b>aft</b>er <b>a</b> <b>to</b>ol <b>fail</b>ure | <b>Ret</b>urn `is_error: true` <b>wi</b>th <b>a</b> <b>use</b>ful <b>mess</b>age |
| <b>N</b>ew <b>rem</b>ote MCP <b>ser</b>ver, <b>whi</b>ch <b>trans</b>port? | <b>Strea</b>mable HTTP (HTTP+SSE <b>i</b>s <b>depre</b>cated; <b>std</b>io <b>i</b>s <b>loc</b>al <b>on</b>ly) |
| <b>Sha</b>red MCP <b>ser</b>ver, <b>o</b>ne <b>serv</b>ice <b>acco</b>unt | <b>P</b>er-<b>us</b>er <b>OAu</b>th <b>iden</b>tity <b>o</b>n <b>eve</b>ry <b>ca</b>ll |
| <b>Seve</b>ral <b>to</b>ol <b>cal</b>ls <b>i</b>n <b>o</b>ne <b>tu</b>rn, <b>resu</b>lts <b>miss</b>ing | <b>Ret</b>urn <b>a</b>ll <b>to</b>ol <b>resu</b>lts <b>toge</b>ther <b>i</b>n <b>t</b>he <b>ne</b>xt <b>mess</b>age |

## Quick-recall summary

- <b>Lea</b>st <b>privi</b>lege + <b>mini</b>mal <b>footp</b>rint <b>p</b>er <b>age</b>nt <b>a</b>nd <b>suba</b>gent; <b>nar</b>row <b>too</b>ls <b>be</b>at <b>gene</b>ric <b>on</b>es.
- <b>Secr</b>ets <b>nev</b>er <b>i</b>n <b>cont</b>ext; <b>autho</b>rize <b>p</b>er <b>requ</b>est <b>agai</b>nst <b>t</b>he <b>e</b>nd <b>us</b>er; <b>red</b>act <b>telem</b>etry.
- <b>F</b>ix <b>t</b>he **binding** <b>const</b>raint <b>wi</b>th <b>t</b>he <b>lev</b>er <b>th</b>at <b>cos</b>ts <b>t</b>he <b>oth</b>er <b>lea</b>st.
- <b>Moni</b>tor <b>outc</b>omes, <b>n</b>ot <b>ju</b>st <b>err</b>ors: <b>qual</b>ity, <b>tok</b>ens, <b>st</b>op <b>reas</b>ons, <b>ste</b>ps <b>p</b>er <b>ta</b>sk, <b>cac</b>he <b>h</b>it <b>ra</b>te.
- <b>Retri</b>eval: <b>fu</b>ll <b>cont</b>ext (<b>sma</b>ll) / RAG <b>wi</b>th <b>conte</b>xtual <b>retri</b>eval + <b>hyb</b>rid + <b>rer</b>ank + <b>fall</b>back (<b>lar</b>ge) / <b>agen</b>tic <b>sea</b>rch (<b>mul</b>ti-<b>h</b>op, <b>co</b>de, <b>fre</b>sh).
- MCP <b>f</b>or <b>reu</b>se, <b>dir</b>ect <b>cal</b>ls <b>f</b>or <b>spe</b>ed, <b>age</b>nt <b>hand</b>off <b>f</b>or <b>sepa</b>rate <b>reaso</b>ning <b>o</b>r <b>secu</b>rity <b>bound</b>aries.
- <b>Reliab</b>ility: <b>back</b>off + <b>jit</b>ter, <b>ra</b>te <b>limi</b>ting, <b>circ</b>uit <b>brea</b>kers, <b>fall</b>back <b>rout</b>ing, <b>a</b>nd **idempotency for side effects**.
