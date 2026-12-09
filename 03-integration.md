# Domain 3: Integration (21%)

> **Reading note.** <b>Th</b>is <b>fi</b>le <b>i</b>s <b>se</b>lf-<b>conta</b>ined. <b>To</b>ol <b>u</b>se, MCP, <b>retri</b>eval, <b>idempo</b>tency <b>a</b>nd <b>st</b>op <b>reas</b>ons <b>a</b>re <b>expla</b>ined <b>he</b>re <b>a</b>nd <b>i</b>n <b>mo</b>re <b>dep</b>th <b>i</b>n [<b>t</b>he <b>bas</b>ics <b>pa</b>ge](00-claude-basics.md). <b>Abbrevi</b>ations <b>a</b>re <b>spel</b>led <b>o</b>ut <b>o</b>n <b>fir</b>st <b>u</b>se <b>a</b>nd <b>lis</b>ted <b>i</b>n <b>t</b>he [<b>glos</b>sary](00-abbreviations-glossary.md).

> **About 13 of the 60 scored items. The biggest domain.**
>
> <b>Tes</b>ts <b>h</b>ow <b>Cla</b>ude <b>syst</b>ems <b>conn</b>ect <b>t</b>o <b>t</b>he <b>re</b>st <b>o</b>f <b>t</b>he <b>enter</b>prise: <b>to</b>ol <b>permis</b>sions, <b>creden</b>tials, <b>perfor</b>mance <b>tra</b>de-<b>of</b>fs, <b>monit</b>oring, <b>retri</b>eval <b>des</b>ign, <b>conne</b>ction <b>mecha</b>nisms (<b>Mod</b>el <b>Cont</b>ext <b>Prot</b>ocol [MCP], <b>dir</b>ect API, <b>age</b>nt-<b>t</b>o-<b>age</b>nt), <b>h</b>ow <b>mu</b>ch <b>cont</b>ext <b>t</b>o <b>lo</b>ad <b>u</b>p <b>fro</b>nt, <b>a</b>nd <b>produ</b>ction <b>reliab</b>ility (<b>ra</b>te <b>lim</b>its, <b>retr</b>ies, <b>idempo</b>tency, <b>fallb</b>acks).
>
> <b>Ta</b>gs <b>li</b>ke `[also: SCS]` <b>ma</b>rk <b>mate</b>rial <b>y</b>ou <b>m</b>et <b>i</b>n <b>anot</b>her <b>ex</b>am. <b>I</b>t'<b>s</b> <b>sti</b>ll <b>cove</b>red <b>i</b>n <b>fu</b>ll <b>he</b>re.

## Table of contents

- [<b>Ex</b>am <b>ski</b>lls](#exam-skills)
- [3.1 <b>Lea</b>st-<b>privi</b>lege <b>to</b>ol <b>configu</b>ration](#31-least-privilege-tool-configuration)
- [3.2 <b>Authent</b>ication <b>a</b>nd <b>authori</b>zation <b>post</b>ure](#32-authentication-and-authorization-posture)
- [3.3 <b>Relie</b>ving <b>t</b>he <b>bind</b>ing <b>perfor</b>mance <b>const</b>raint](#33-relieving-the-binding-performance-constraint)
- [3.4 <b>Instrume</b>ntation <b>a</b>nd <b>monit</b>oring <b>ga</b>ps](#34-instrumentation-and-monitoring-gaps)
- [3.5 <b>Retri</b>eval <b>archit</b>ecture <b>selec</b>tion](#35-retrieval-architecture-selection)
- [3.6 <b>Conne</b>ction <b>mecha</b>nism <b>selec</b>tion](#36-connection-mechanism-selection)
- [3.7 <b>Progre</b>ssive <b>disco</b>very <b>v</b>s <b>monol</b>ithic <b>cont</b>ext <b>load</b>ing](#37-progressive-discovery-vs-monolithic-context-loading)
- [3.8 <b>Produ</b>ction <b>reliab</b>ility <b>cont</b>rols](#38-production-reliability-controls)
- [<b>Gotc</b>has <b>a</b>nd <b>ex</b>am <b>tra</b>ps](#gotchas-and-exam-traps)
- [<b>Qui</b>ck-<b>rec</b>all <b>summ</b>ary](#quick-recall-summary)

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

## 3.7 Progressive discovery vs monolithic context loading

**What it is.** **Monolithic loading** <b>pu</b>ts <b>eve</b>ry <b>to</b>ol <b>defin</b>ition, <b>docu</b>ment <b>a</b>nd <b>instru</b>ction <b>in</b>to <b>cont</b>ext <b>u</b>p <b>fro</b>nt. **Progressive discovery** <b>loa</b>ds <b>a</b> <b>sho</b>rt <b>ind</b>ex <b>fir</b>st <b>a</b>nd <b>pul</b>ls <b>deta</b>ils <b>on</b>ly <b>wh</b>en <b>nee</b>ded (<b>Ski</b>lls, <b>to</b>ol <b>sea</b>rch, <b>o</b>n-<b>dem</b>and MCP, <b>retri</b>eval).

| <b>Fac</b>tor | <b>Monol</b>ithic | <b>Progre</b>ssive |
|---|---|---|
| <b>Sma</b>ll, <b>alw</b>ays-<b>us</b>ed <b>tool</b>set | ✅ <b>Sim</b>ple, <b>cache</b>able | <b>Over</b>kill |
| <b>Lar</b>ge <b>to</b>ol <b>cata</b>log (<b>doz</b>ens <b>t</b>o <b>hund</b>reds <b>o</b>f <b>too</b>ls) | ❌ <b>Cont</b>ext <b>blo</b>at, <b>wor</b>se <b>to</b>ol <b>selec</b>tion | ✅ |
| <b>Late</b>ncy-<b>sensi</b>tive <b>sin</b>gle <b>tu</b>rn | ✅ <b>N</b>o <b>ext</b>ra <b>disco</b>very <b>rou</b>nd <b>tri</b>ps | <b>Ext</b>ra <b>ho</b>ps |
| <b>Lo</b>ng <b>age</b>nt <b>ru</b>ns <b>wi</b>th <b>ma</b>ny <b>poss</b>ible <b>capabi</b>lities | ❌ | ✅ |

**Exam traps.** A <b>lar</b>ge MCP <b>to</b>ol <b>cata</b>log <b>loa</b>ded <b>in</b>to <b>eve</b>ry <b>requ</b>est → <b>to</b>ol <b>sea</b>rch <b>o</b>r <b>o</b>n-<b>dem</b>and <b>load</b>ing. <b>B</b>ut <b>f</b>or <b>a</b> <b>sho</b>rt, <b>late</b>ncy-<b>crit</b>ical <b>intera</b>ction <b>wi</b>th <b>thr</b>ee <b>too</b>ls, <b>progre</b>ssive <b>disco</b>very <b>ad</b>ds <b>rou</b>nd <b>tri</b>ps <b>f</b>or <b>n</b>o <b>bene</b>fit.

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
