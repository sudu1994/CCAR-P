# Domain 1: Solution Design and Architecture (18%)

> **Reading note.** <b>Th</b>is <b>fi</b>le <b>i</b>s <b>se</b>lf-<b>conta</b>ined. <b>Plat</b>form <b>ter</b>ms (<b>age</b>nt <b>lo</b>op, <b>Ski</b>lls, <b>Mana</b>ged <b>Age</b>nts, <b>deplo</b>yment <b>surf</b>aces) <b>a</b>re <b>expla</b>ined <b>i</b>n <b>pla</b>in <b>Engl</b>ish <b>he</b>re <b>a</b>nd <b>i</b>n <b>mo</b>re <b>dep</b>th <b>i</b>n [<b>t</b>he <b>bas</b>ics <b>pa</b>ge](00-claude-basics.md). <b>Abbrevi</b>ations <b>a</b>re <b>spel</b>led <b>o</b>ut <b>o</b>n <b>fir</b>st <b>u</b>se <b>a</b>nd <b>lis</b>ted <b>i</b>n <b>t</b>he [<b>glos</b>sary](00-abbreviations-glossary.md).

> **About 11 of the 60 scored items. The second-largest domain.**
>
> <b>Tes</b>ts <b>whet</b>her <b>y</b>ou <b>c</b>an <b>tu</b>rn <b>a</b> <b>busi</b>ness <b>proc</b>ess <b>in</b>to <b>a</b> <b>Cla</b>ude <b>solu</b>tion <b>a</b>n <b>archi</b>tect <b>c</b>an <b>def</b>end: <b>wh</b>at <b>Cla</b>ude <b>do</b>es <b>v</b>s <b>wh</b>at <b>hum</b>ans <b>d</b>o, <b>whet</b>her <b>a</b>n <b>archit</b>ecture <b>hol</b>ds <b>u</b>p <b>und</b>er <b>lo</b>ad <b>a</b>nd <b>tru</b>st <b>condi</b>tions, <b>whi</b>ch <b>patt</b>ern <b>t</b>o <b>u</b>se, <b>h</b>ow <b>t</b>o <b>spl</b>it <b>wo</b>rk <b>betw</b>een <b>a</b>n <b>orches</b>trator <b>a</b>nd <b>subag</b>ents, <b>whi</b>ch <b>opt</b>ion <b>giv</b>es <b>t</b>he <b>be</b>st <b>measu</b>rable <b>outc</b>ome <b>und</b>er <b>a</b> <b>co</b>st <b>o</b>r <b>Serv</b>ice <b>Lev</b>el <b>Agree</b>ment (SLA) <b>ceil</b>ing, <b>a</b>nd <b>whe</b>re <b>t</b>he <b>sys</b>tem <b>ru</b>ns (<b>deplo</b>yment <b>surf</b>ace <b>a</b>nd <b>age</b>nt <b>runt</b>ime).
>
> <b>Ta</b>gs <b>li</b>ke `[also: SAP]` <b>ma</b>rk <b>mate</b>rial <b>y</b>ou <b>m</b>et <b>i</b>n <b>anot</b>her <b>ex</b>am. <b>I</b>t'<b>s</b> <b>sti</b>ll <b>cove</b>red <b>i</b>n <b>fu</b>ll <b>he</b>re.

## Table of contents

- [<b>Ex</b>am <b>ski</b>lls](#exam-skills)
- [1.1 <b>Ta</b>sk <b>deleg</b>ation <b>betw</b>een <b>Cla</b>ude <b>a</b>nd <b>hum</b>ans](#11-task-delegation-between-claude-and-humans)
- [1.2 <b>E</b>nd-<b>t</b>o-<b>e</b>nd <b>archit</b>ecture <b>evalu</b>ation](#12-end-to-end-architecture-evaluation)
- [1.3 <b>Archite</b>ctural <b>patt</b>ern <b>selec</b>tion](#13-architectural-pattern-selection)
- [1.4 <b>Orches</b>trator <b>a</b>nd <b>suba</b>gent <b>decompo</b>sition](#14-orchestrator-and-subagent-decomposition)
- [1.5 <b>Val</b>ue-<b>bas</b>ed <b>archite</b>ctural <b>decis</b>ions](#15-value-based-architectural-decisions)
- [1.6 <b>Deplo</b>yment <b>surf</b>ace <b>a</b>nd <b>age</b>nt <b>runt</b>ime <b>selec</b>tion](#16-deployment-surface-and-agent-runtime-selection)
- [<b>Gotc</b>has <b>a</b>nd <b>ex</b>am <b>tra</b>ps](#gotchas-and-exam-traps)
- [<b>Qui</b>ck-<b>rec</b>all <b>summ</b>ary](#quick-recall-summary)

## Exam skills

> <b>Summa</b>rized <b>fr</b>om <b>t</b>he <b>offi</b>cial CCAR-P <b>ex</b>am <b>gui</b>de <b>v</b>1.1 (<b>effec</b>tive <b>Dece</b>mber 7, 2026). <b>T</b>he <b>gui</b>de <b>doe</b>sn'<b>t</b> <b>num</b>ber <b>ski</b>lls; <b>t</b>he <b>numb</b>ers <b>he</b>re <b>a</b>re <b>f</b>or <b>refer</b>ence.

- **1.1** <b>Dec</b>ide <b>whi</b>ch <b>par</b>ts <b>o</b>f <b>a</b> <b>busi</b>ness <b>proc</b>ess <b>g</b>o <b>t</b>o <b>Cla</b>ude, <b>st</b>ay <b>wi</b>th <b>hum</b>ans, <b>o</b>r <b>a</b>re <b>sha</b>red. <b>Just</b>ify <b>b</b>y **reversibility, stakes and accountability**.
- **1.2** <b>Jud</b>ge <b>whet</b>her <b>a</b>n <b>archit</b>ecture (<b>inp</b>ut → <b>proce</b>ssing → <b>out</b>put → <b>feed</b>back) <b>mee</b>ts <b>scalab</b>ility, <b>maintain</b>ability <b>a</b>nd <b>acc</b>ess-<b>cont</b>rol <b>requir</b>ements; <b>fi</b>nd <b>t</b>he **component that fails first** <b>und</b>er <b>a</b> <b>giv</b>en <b>lo</b>ad <b>o</b>r <b>tru</b>st <b>condi</b>tion.
- **1.3** <b>Cho</b>ose <b>work</b>flow, <b>agen</b>tic, <b>augme</b>nted-LLM <b>o</b>r <b>Ski</b>lls-<b>bas</b>ed <b>patt</b>erns <b>und</b>er <b>reu</b>se, <b>gover</b>nance <b>a</b>nd <b>ri</b>sk <b>constr</b>aints; <b>just</b>ify <b>t</b>he **delegation boundary** <b>t</b>he <b>patt</b>ern <b>crea</b>tes.
- **1.4** <b>Eval</b>uate <b>a</b>n <b>orches</b>trator/<b>suba</b>gent <b>des</b>ign <b>agai</b>nst <b>observa</b>bility <b>a</b>nd <b>err</b>or-<b>reco</b>very <b>requir</b>ements; <b>fi</b>nd <b>whe</b>re <b>ta</b>sk <b>bound</b>aries, <b>cont</b>rol <b>fl</b>ow <b>o</b>r <b>res</b>ult <b>synth</b>esis <b>wi</b>ll <b>fa</b>il.
- **1.5** <b>Cho</b>ose <b>t</b>he <b>opt</b>ion <b>th</b>at <b>maxim</b>izes <b>a</b> **measurable business outcome** <b>und</b>er <b>a</b> <b>co</b>st <b>o</b>r SLA <b>ceil</b>ing, <b>weig</b>hing <b>effic</b>iency, <b>transfo</b>rmation, <b>produc</b>tivity, <b>solu</b>tion <b>co</b>st <b>a</b>nd <b>perfor</b>mance SLAs.
- **1.6** <b>Cho</b>ose <b>a</b> **deployment surface** (<b>Anthr</b>opic API, <b>Ama</b>zon <b>Bedr</b>ock, <b>Goo</b>gle <b>Ver</b>tex AI, <b>Micro</b>soft <b>Foun</b>dry) <b>a</b>nd <b>a</b>n **agent runtime** (<b>Mess</b>ages API <b>lo</b>op, <b>se</b>lf-<b>hos</b>ted <b>Age</b>nt SDK <b>o</b>r <b>head</b>less <b>Cla</b>ude <b>Co</b>de, <b>Cla</b>ude <b>Mana</b>ged <b>Age</b>nts), <b>accou</b>nting <b>f</b>or <b>resid</b>ency, <b>compl</b>iance, <b>mod</b>el <b>availa</b>bility <b>a</b>nd <b>operat</b>ional <b>owner</b>ship.

---

## 1.1 Task delegation between Claude and humans

**What it is.** <b>Eve</b>ry <b>busi</b>ness <b>proc</b>ess <b>h</b>as <b>ste</b>ps. <b>F</b>or <b>ea</b>ch <b>o</b>ne, <b>dec</b>ide: **Claude does it**, **a human does it**, <b>o</b>r **Claude drafts and a human decides** (<b>collabo</b>rative). <b>Thi</b>nk <b>o</b>f <b>a</b> <b>hosp</b>ital: <b>a</b> <b>sched</b>uling <b>assis</b>tant <b>c</b>an <b>bo</b>ok <b>appoin</b>tments <b>o</b>n <b>i</b>ts <b>o</b>wn, <b>a</b> <b>nur</b>se <b>c</b>an <b>tri</b>age <b>wi</b>th <b>soft</b>ware <b>sugges</b>tions, <b>b</b>ut <b>on</b>ly <b>a</b> <b>doc</b>tor <b>sig</b>ns <b>a</b> <b>prescr</b>iption.

**The three tests.**

| <b>Te</b>st | <b>Ques</b>tion | <b>Pus</b>hes <b>tow</b>ard… |
|---|---|---|
| **Reversibility** | <b>C</b>an <b>a</b> <b>wro</b>ng <b>act</b>ion <b>b</b>e <b>und</b>one <b>chea</b>ply? | <b>Irreve</b>rsible → <b>hum</b>an <b>deci</b>sion <b>o</b>r <b>a</b> <b>hum</b>an <b>ga</b>te <b>bef</b>ore <b>execu</b>tion |
| **Stakes** | <b>Wh</b>at <b>do</b>es <b>a</b> <b>mist</b>ake <b>co</b>st (<b>mon</b>ey, <b>saf</b>ety, <b>leg</b>al, <b>reput</b>ation)? | <b>Hi</b>gh <b>sta</b>kes → <b>hum</b>an <b>i</b>n <b>t</b>he <b>lo</b>op |
| **Accountability** | <b>W</b>ho <b>mu</b>st <b>ans</b>wer <b>f</b>or <b>t</b>he <b>outc</b>ome <b>b</b>y <b>l</b>aw, <b>cont</b>ract <b>o</b>r <b>pol</b>icy? | A <b>nam</b>ed <b>accoun</b>table <b>ro</b>le → <b>th</b>at <b>hum</b>an <b>sig</b>ns <b>o</b>ff |

**Typical split.**

| <b>St</b>ep <b>ty</b>pe | <b>Exam</b>ple | <b>Deleg</b>ation |
|---|---|---|
| <b>Re</b>ad-<b>on</b>ly, <b>l</b>ow <b>sta</b>kes | <b>Summa</b>rize <b>a</b> <b>tic</b>ket, <b>sea</b>rch <b>a</b> <b>knowl</b>edge <b>ba</b>se | <b>Cla</b>ude, <b>auton</b>omous |
| <b>Rever</b>sible <b>wri</b>te | <b>Upd</b>ate <b>a</b> <b>cont</b>act <b>fie</b>ld (<b>wi</b>th <b>aud</b>it <b>l</b>og) | <b>Cla</b>ude, <b>auton</b>omous + <b>aud</b>it |
| <b>Hi</b>gh-<b>sta</b>kes <b>judg</b>ment | <b>Appr</b>ove <b>a</b> <b>lo</b>an, <b>a</b> <b>leg</b>al <b>opin</b>ion, <b>a</b> <b>medi</b>cal <b>deci</b>sion | <b>Cla</b>ude <b>dra</b>fts → <b>hum</b>an <b>deci</b>des |
| <b>Irreve</b>rsible <b>act</b>ion | <b>Cha</b>rge <b>a</b> <b>ca</b>rd, <b>del</b>ete <b>da</b>ta, <b>se</b>nd <b>mon</b>ey | <b>Cla</b>ude <b>prep</b>ares → **deterministic pre-execution gate** (<b>hum</b>an <b>appr</b>oval <b>o</b>r <b>a</b> <b>ha</b>rd <b>ru</b>le) |

**Exam traps.**
- "<b>Ga</b>te <b>eve</b>ry <b>st</b>ep <b>f</b>or <b>saf</b>ety" → <b>wro</b>ng <b>wh</b>en <b>i</b>t <b>sta</b>lls <b>l</b>ow-<b>ri</b>sk <b>wo</b>rk. <b>P</b>ut <b>gat</b>es **only** <b>whe</b>re <b>reversi</b>bility <b>o</b>r <b>sta</b>kes <b>dem</b>and <b>th</b>em.
- "<b>L</b>et <b>t</b>he <b>mod</b>el <b>dec</b>ide <b>wh</b>en <b>t</b>o <b>a</b>sk <b>a</b> <b>hum</b>an <b>bas</b>ed <b>o</b>n <b>i</b>ts <b>confi</b>dence" → <b>n</b>ot <b>reli</b>able <b>f</b>or <b>irreve</b>rsible <b>acti</b>ons. <b>Gat</b>es <b>o</b>n <b>tho</b>se <b>mu</b>st <b>b</b>e **deterministic** (<b>co</b>de), <b>n</b>ot <b>se</b>lf-<b>repo</b>rted.
- <b>Account</b>ability <b>c</b>an'<b>t</b> <b>b</b>e <b>deleg</b>ated <b>t</b>o <b>a</b> <b>mod</b>el. <b>I</b>f <b>a</b> <b>regul</b>ation <b>nam</b>es <b>a</b> <b>ro</b>le, <b>a</b> <b>hum</b>an <b>i</b>n <b>th</b>at <b>ro</b>le <b>deci</b>des.

## 1.2 End-to-end architecture evaluation

**What it is.** <b>Lo</b>ok <b>a</b>t <b>t</b>he <b>who</b>le <b>pipe</b>line (**input → processing → output → feedback loop**) <b>a</b>nd <b>a</b>sk <b>whe</b>re <b>i</b>t <b>bre</b>aks <b>fir</b>st. <b>Li</b>ke <b>a</b> <b>str</b>ess <b>te</b>st <b>o</b>n <b>a</b> <b>bri</b>dge: <b>y</b>ou <b>d</b>on'<b>t</b> <b>a</b>sk <b>whet</b>her <b>t</b>he <b>bri</b>dge <b>i</b>s <b>go</b>od <b>i</b>n <b>gene</b>ral, <b>y</b>ou <b>a</b>sk <b>whi</b>ch <b>be</b>am <b>fai</b>ls <b>fir</b>st <b>und</b>er *<b>th</b>is* <b>lo</b>ad.

**Stages to check.**

| <b>Sta</b>ge | <b>Quest</b>ions | <b>Com</b>mon <b>fir</b>st <b>fail</b>ure |
|---|---|---|
| **Input** | <b>W</b>ho <b>c</b>an <b>se</b>nd <b>wh</b>at? <b>I</b>s <b>t</b>he <b>inp</b>ut <b>trus</b>ted? <b>H</b>ow <b>lar</b>ge? | <b>Untru</b>sted <b>cont</b>ent <b>reac</b>hes <b>a</b> <b>privi</b>leged <b>age</b>nt; <b>overs</b>ized <b>inp</b>uts <b>bl</b>ow <b>t</b>he <b>cont</b>ext |
| **Processing** | <b>Mod</b>el <b>cal</b>ls, <b>too</b>ls, <b>retri</b>eval, <b>sta</b>te | <b>Ra</b>te <b>lim</b>its <b>und</b>er <b>lo</b>ad; <b>o</b>ne <b>sha</b>red <b>age</b>nt <b>wi</b>th <b>eve</b>ry <b>permi</b>ssion; <b>n</b>o <b>ret</b>ry <b>o</b>r <b>idempo</b>tency |
| **Output** | <b>Valid</b>ated? <b>W</b>ho <b>cons</b>umes <b>i</b>t? | <b>Unvali</b>dated JSON <b>bre</b>aks <b>downs</b>tream; <b>outp</b>uts <b>le</b>ak <b>da</b>ta <b>acr</b>oss <b>tena</b>nts |
| **Feedback** | <b>H</b>ow <b>d</b>o <b>fail</b>ures <b>a</b>nd <b>qual</b>ity <b>iss</b>ues <b>co</b>me <b>ba</b>ck? | <b>N</b>o <b>eva</b>ls <b>o</b>r <b>telem</b>etry, <b>s</b>o <b>sil</b>ent <b>qual</b>ity <b>dri</b>ft |

**Non-functional requirements decide.** <b>Scalab</b>ility (<b>throu</b>ghput, <b>ra</b>te <b>lim</b>its, <b>queu</b>eing), <b>maintain</b>ability (<b>pro</b>mpt <b>a</b>nd <b>vers</b>ion <b>manag</b>ement, <b>modul</b>arity), <b>acc</b>ess <b>cont</b>rol (<b>w</b>ho <b>a</b>nd <b>wh</b>at <b>ea</b>ch <b>compo</b>nent <b>c</b>an <b>rea</b>ch). <b>Und</b>er <b>a</b> **load** <b>condi</b>tion <b>t</b>he <b>fir</b>st <b>fail</b>ure <b>i</b>s <b>usua</b>lly <b>ra</b>te <b>lim</b>its <b>o</b>r <b>a</b> <b>synchr</b>onous <b>bottl</b>eneck; <b>und</b>er <b>a</b> **trust** <b>condi</b>tion <b>i</b>t'<b>s</b> <b>usua</b>lly <b>t</b>he <b>compo</b>nent <b>th</b>at <b>mix</b>es <b>untru</b>sted <b>inp</b>ut <b>wi</b>th <b>privi</b>leged <b>too</b>ls.

**Exam traps.**
- "<b>A</b>dd <b>a</b> <b>big</b>ger <b>mod</b>el" <b>doe</b>sn'<b>t</b> <b>f</b>ix <b>a</b> <b>throu</b>ghput <b>bottl</b>eneck. <b>Queu</b>eing, <b>batc</b>hing, <b>cach</b>ing <b>o</b>r <b>ti</b>er <b>rout</b>ing <b>d</b>o.
- A <b>sin</b>gle <b>age</b>nt <b>hold</b>ing <b>re</b>ad <b>acc</b>ess <b>t</b>o <b>untru</b>sted <b>da</b>ta **and** <b>wri</b>te <b>acc</b>ess <b>t</b>o <b>sensi</b>tive <b>syst</b>ems <b>i</b>s <b>t</b>he <b>tru</b>st <b>fail</b>ure <b>poi</b>nt (<b>t</b>he "<b>let</b>hal <b>combin</b>ation"). <b>Spl</b>it <b>privi</b>leges.

### Going deeper: multi-tenant systems

**Multi-tenant** <b>mea</b>ns <b>o</b>ne <b>sys</b>tem <b>ser</b>ves <b>ma</b>ny <b>custo</b>mers (<b>tena</b>nts) <b>who</b>se <b>da</b>ta <b>mu</b>st <b>nev</b>er <b>m</b>ix. <b>Eve</b>ry <b>lay</b>er <b>nee</b>ds <b>i</b>ts <b>o</b>wn <b>ten</b>ant <b>boun</b>dary:

- **Retrieval:** <b>fil</b>ter <b>b</b>y <b>ten</b>ant **before** <b>sea</b>rch <b>ru</b>ns, <b>n</b>ot <b>b</b>y <b>hid</b>ing <b>resu</b>lts <b>after</b>wards. <b>A</b> <b>po</b>st-<b>fil</b>ter <b>sti</b>ll <b>le</b>ts <b>oth</b>er <b>tena</b>nts' <b>te</b>xt <b>in</b>to <b>t</b>he <b>pro</b>mpt.
- **Memory and state:** <b>sepa</b>rate <b>sto</b>res <b>o</b>r <b>sepa</b>rate <b>pat</b>hs <b>p</b>er <b>ten</b>ant; <b>t</b>he <b>age</b>nt <b>nev</b>er <b>ge</b>ts <b>a</b> <b>pa</b>th <b>i</b>t <b>cou</b>ld <b>wa</b>lk <b>o</b>ut <b>o</b>f.
- **Tools and MCP:** <b>ea</b>ch <b>ca</b>ll <b>ru</b>ns <b>o</b>n <b>t</b>he <b>e</b>nd <b>us</b>er'<b>s</b> <b>iden</b>tity, <b>s</b>o <b>t</b>he <b>downs</b>tream <b>sys</b>tem <b>enfo</b>rces <b>i</b>ts <b>o</b>wn <b>permis</b>sions.
- **Limits and cost:** <b>ra</b>te <b>lim</b>its <b>a</b>nd <b>budg</b>ets <b>p</b>er <b>ten</b>ant, <b>s</b>o <b>o</b>ne <b>noi</b>sy <b>ten</b>ant <b>c</b>an'<b>t</b> <b>sta</b>rve <b>t</b>he <b>re</b>st, <b>a</b>nd <b>co</b>st <b>attri</b>buted <b>p</b>er <b>ten</b>ant <b>f</b>or <b>bill</b>ing.
- **Logs:** <b>t</b>ag <b>eve</b>ry <b>tra</b>ce <b>wi</b>th <b>t</b>he <b>ten</b>ant; <b>red</b>act <b>bef</b>ore <b>lo</b>gs <b>lea</b>ve <b>t</b>he <b>ten</b>ant <b>boun</b>dary.

<b>Ex</b>am <b>trig</b>ger: "customer A saw a snippet from customer B's document" → <b>ten</b>ant <b>fil</b>ter <b>appl</b>ied <b>t</b>oo <b>la</b>te, <b>o</b>r <b>a</b> <b>sha</b>red <b>ind</b>ex <b>with</b>out <b>p</b>er-<b>ten</b>ant <b>filte</b>ring.

## 1.3 Architectural pattern selection

**What it is.** <b>Cho</b>ose <b>h</b>ow <b>mu</b>ch <b>cont</b>rol <b>sta</b>ys <b>i</b>n <b>co</b>de <b>v</b>s <b>wi</b>th <b>t</b>he <b>mod</b>el. <b>Fu</b>ll <b>defini</b>tions <b>a</b>re <b>i</b>n [<b>bas</b>ics: <b>work</b>flow <b>v</b>s <b>age</b>nt](00-claude-basics.md#workflow-vs-agent-vs-augmented-llm).

| <b>Patt</b>ern | <b>Deleg</b>ation <b>boun</b>dary | <b>Cho</b>ose <b>wh</b>en | <b>Avo</b>id <b>wh</b>en |
|---|---|---|---|
| **Augmented LLM** | <b>Mod</b>el <b>hand</b>les <b>o</b>ne <b>st</b>ep <b>wi</b>th <b>retri</b>eval <b>o</b>r <b>too</b>ls | <b>Sin</b>gle-<b>st</b>ep <b>ta</b>sk <b>pl</b>us <b>loo</b>kup | <b>Mul</b>ti-<b>st</b>ep <b>orchest</b>ration <b>nee</b>ded |
| **Workflow** (<b>chai</b>ning, <b>rout</b>ing, <b>parallel</b>ization, <b>orches</b>trator-<b>work</b>ers, <b>evalu</b>ator-<b>optim</b>izer) | <b>Co</b>de <b>ow</b>ns <b>cont</b>rol <b>fl</b>ow; <b>t</b>he <b>mod</b>el <b>fil</b>ls <b>ste</b>ps | <b>Ste</b>ps <b>kno</b>wn <b>i</b>n <b>adva</b>nce; <b>aud</b>it <b>a</b>nd <b>predict</b>ability <b>mat</b>ter | <b>Pat</b>hs <b>c</b>an'<b>t</b> <b>b</b>e <b>enume</b>rated |
| **Agent** | <b>T</b>he <b>mod</b>el <b>choo</b>ses <b>ste</b>ps <b>a</b>nd <b>too</b>ls <b>i</b>n <b>a</b> <b>lo</b>op | <b>Op</b>en-<b>end</b>ed, <b>mul</b>ti-<b>st</b>ep; <b>err</b>ors <b>recove</b>rable; <b>val</b>ue <b>justi</b>fies <b>co</b>st | <b>Irreve</b>rsible <b>acti</b>ons <b>with</b>out <b>gat</b>es; <b>str</b>ict <b>co</b>st <b>o</b>r <b>late</b>ncy |
| **Skills-based** | A <b>gene</b>ral <b>age</b>nt <b>loa</b>ds <b>pack</b>aged <b>exper</b>tise <b>o</b>n <b>dem</b>and | <b>Reu</b>se <b>acr</b>oss <b>tea</b>ms; <b>cent</b>ral <b>gover</b>nance <b>o</b>f <b>sha</b>red <b>kn</b>ow-<b>h</b>ow | <b>O</b>ne-<b>o</b>ff <b>ta</b>sk; <b>cont</b>ent <b>c</b>an'<b>t</b> <b>b</b>e <b>revi</b>ewed <b>o</b>r <b>versi</b>oned |

**Workflow sub-patterns at a glance.**

| <b>S</b>ub-<b>patt</b>ern | <b>Sha</b>pe | <b>Exam</b>ple |
|---|---|---|
| <b>Pro</b>mpt <b>chai</b>ning | A → B → C <b>wi</b>th <b>che</b>cks <b>betw</b>een | <b>Extr</b>act → <b>trans</b>late → <b>for</b>mat |
| <b>Rout</b>ing | <b>Clas</b>sify, <b>th</b>en <b>se</b>nd <b>t</b>o <b>a</b> <b>speci</b>alist <b>pro</b>mpt <b>o</b>r <b>mod</b>el | <b>Bill</b>ing <b>v</b>s <b>techn</b>ical <b>v</b>s <b>ref</b>und <b>tick</b>ets |
| <b>Parallel</b>ization | <b>Sa</b>me <b>inp</b>ut, <b>seve</b>ral <b>cal</b>ls (<b>secti</b>oning <b>o</b>r <b>vot</b>ing) | <b>Seve</b>ral <b>revie</b>wers <b>vo</b>te <b>o</b>n <b>a</b> <b>ris</b>ky <b>cha</b>nge |
| <b>Orches</b>trator-<b>work</b>ers | A <b>mod</b>el <b>spl</b>its <b>t</b>he <b>ta</b>sk <b>dynami</b>cally, <b>work</b>ers <b>exec</b>ute | <b>Rese</b>arch <b>acr</b>oss <b>unkn</b>own <b>sour</b>ces |
| <b>Evalu</b>ator-<b>optim</b>izer | <b>Gene</b>rate → <b>crit</b>ique → <b>rev</b>ise <b>lo</b>op | <b>Transl</b>ation <b>wi</b>th <b>a</b> <b>qual</b>ity <b>rub</b>ric |

**Justify the boundary.** <b>Eve</b>ry <b>patt</b>ern <b>dra</b>ws <b>a</b> <b>li</b>ne: "<b>pa</b>st <b>he</b>re, <b>t</b>he <b>mod</b>el <b>deci</b>des". <b>Und</b>er <b>gover</b>nance <b>o</b>r <b>ri</b>sk <b>constr</b>aints, <b>ke</b>ep <b>th</b>at <b>li</b>ne **inside** <b>rever</b>sible, <b>l</b>ow-<b>sta</b>kes <b>terri</b>tory.

**Exam traps.**
- <b>Scen</b>ario <b>sa</b>ys "<b>ste</b>ps <b>a</b>re <b>fix</b>ed <b>a</b>nd <b>audi</b>tors <b>ne</b>ed <b>t</b>o <b>tra</b>ce <b>eve</b>ry <b>deci</b>sion" → **workflow**, <b>n</b>ot <b>age</b>nt.
- <b>Scen</b>ario <b>sa</b>ys "<b>sa</b>me <b>exper</b>tise <b>reu</b>sed <b>b</b>y <b>ma</b>ny <b>tea</b>ms, <b>wi</b>th <b>cent</b>ral <b>rev</b>iew" → **Skills-based**.
- <b>A</b>n "<b>age</b>nt" <b>f</b>or <b>a</b> <b>determi</b>nistic <b>thr</b>ee-<b>st</b>ep <b>j</b>ob <b>i</b>s <b>ov</b>er-<b>engine</b>ering: <b>mo</b>re <b>co</b>st, <b>late</b>ncy <b>a</b>nd <b>fail</b>ure <b>mod</b>es.

### Going deeper: the full pattern ladder

<b>Sta</b>rt <b>a</b>t <b>t</b>he <b>t</b>op <b>a</b>nd <b>mo</b>ve <b>do</b>wn <b>on</b>ly <b>wh</b>en <b>y</b>ou <b>c</b>an <b>na</b>me <b>t</b>he <b>rea</b>son. <b>Mul</b>ti-<b>age</b>nt <b>i</b>s <b>a</b>n <b>optimi</b>zation, <b>n</b>ot <b>a</b> <b>star</b>ting <b>poi</b>nt.

| <b>Patt</b>ern | <b>H</b>ow <b>i</b>t <b>wor</b>ks | <b>Cho</b>ose <b>i</b>t <b>wh</b>en | <b>Wat</b>ch <b>o</b>ut <b>f</b>or |
|---|---|---|---|
| **Single-agent tool loop** | <b>O</b>ne <b>mod</b>el, <b>a</b> <b>s</b>et <b>o</b>f <b>too</b>ls, <b>loo</b>ped <b>unt</b>il <b>a</b> <b>st</b>op <b>condi</b>tion | <b>Defa</b>ult <b>f</b>or <b>mo</b>st <b>agen</b>tic <b>wo</b>rk | <b>T</b>oo <b>ma</b>ny <b>too</b>ls <b>i</b>n <b>o</b>ne <b>age</b>nt (<b>s</b>ee 3.7) |
| **Orchestrator–worker** | <b>A</b> <b>le</b>ad <b>age</b>nt <b>spl</b>its <b>t</b>he <b>j</b>ob, <b>work</b>ers <b>r</b>un <b>t</b>he <b>par</b>ts <b>i</b>n <b>para</b>llel, <b>t</b>he <b>le</b>ad <b>mer</b>ges (<b>s</b>ee 1.4) | <b>T</b>he <b>wo</b>rk <b>spl</b>its <b>in</b>to <b>indepe</b>ndent <b>par</b>ts | <b>Over</b>head <b>wh</b>en <b>o</b>ne <b>lo</b>op <b>wou</b>ld <b>fin</b>ish <b>ju</b>st <b>a</b>s <b>fa</b>st <b>f</b>or <b>le</b>ss |
| **Planner–executor** | <b>A</b> <b>str</b>ong <b>mod</b>el <b>wri</b>tes <b>a</b>n <b>expl</b>icit <b>st</b>ep-<b>b</b>y-<b>st</b>ep <b>pl</b>an (<b>oft</b>en <b>struc</b>tured <b>out</b>put); <b>a</b> <b>chea</b>per <b>mod</b>el <b>ru</b>ns <b>ea</b>ch <b>st</b>ep | <b>Plan</b>ning <b>i</b>s <b>t</b>he <b>ha</b>rd <b>pa</b>rt; <b>ea</b>ch <b>st</b>ep <b>i</b>s <b>che</b>ap <b>a</b>nd <b>check</b>able | <b>Exec</b>utor <b>improv</b>ising <b>pa</b>st <b>a</b> <b>fai</b>led <b>st</b>ep: <b>r</b>e-<b>pl</b>an <b>inst</b>ead |
| **Peer / swarm** | <b>Speci</b>alist <b>age</b>nts <b>ta</b>lk <b>t</b>o <b>ea</b>ch <b>oth</b>er <b>wi</b>th <b>n</b>o <b>le</b>ad | <b>Rar</b>ely, <b>i</b>n <b>produ</b>ction | <b>Coordi</b>nation <b>co</b>st, <b>loo</b>ps, <b>ve</b>ry <b>ha</b>rd <b>trac</b>ing. <b>Pre</b>fer <b>orches</b>trator–<b>wor</b>ker |

**Long-horizon agents** <b>r</b>un <b>f</b>or <b>hou</b>rs. <b>Th</b>ey <b>ne</b>ed **checkpoints** (<b>sav</b>ed <b>sta</b>te, <b>s</b>o <b>a</b> <b>cra</b>sh <b>resu</b>mes <b>inst</b>ead <b>o</b>f <b>resta</b>rting), <b>prog</b>ress <b>not</b>es <b>ke</b>pt **outside** <b>t</b>he <b>cont</b>ext <b>win</b>dow (<b>a</b> <b>mem</b>ory <b>fi</b>le), <b>compa</b>ction <b>a</b>s <b>t</b>he <b>conver</b>sation <b>gro</b>ws, <b>a</b>nd <b>ha</b>rd <b>budg</b>ets.

**Bound every loop.** <b>Ea</b>ch <b>age</b>nt <b>nee</b>ds <b>ha</b>rd <b>sto</b>ps: <b>a</b> <b>maxi</b>mum <b>num</b>ber <b>o</b>f <b>itera</b>tions, <b>a</b> <b>tok</b>en <b>o</b>r <b>co</b>st <b>bud</b>get <b>p</b>er <b>r</b>un, <b>a</b> <b>wa</b>ll-<b>clo</b>ck <b>lim</b>it, <b>a</b>nd <b>a</b> <b>circ</b>uit <b>brea</b>ker <b>th</b>at <b>sto</b>ps <b>aft</b>er <b>repe</b>ated <b>to</b>ol <b>err</b>ors. <b>Ex</b>am <b>trig</b>ger: "the agent ran all night and burned the monthly budget" → <b>n</b>o <b>lo</b>op <b>bou</b>nds.

## 1.4 Orchestrator and subagent decomposition

**What it is.** <b>A</b>n **orchestrator** <b>pla</b>ns <b>a</b>nd <b>deleg</b>ates; **subagents** <b>ea</b>ch <b>r</b>un <b>i</b>n <b>the</b>ir **own context window** <b>o</b>n <b>a</b> <b>s</b>ub-<b>ta</b>sk <b>a</b>nd <b>ret</b>urn <b>a</b> <b>conde</b>nsed <b>res</b>ult; <b>t</b>he <b>orches</b>trator **synthesizes**. <b>Li</b>ke <b>a</b> <b>news</b>room <b>edi</b>tor <b>assig</b>ning <b>stor</b>ies <b>t</b>o <b>repor</b>ters <b>a</b>nd <b>assem</b>bling <b>t</b>he <b>edit</b>ion.

**Why.** <b>Parall</b>elism, <b>cont</b>ext <b>isola</b>tion (<b>ea</b>ch <b>suba</b>gent'<b>s</b> <b>explor</b>ation <b>doe</b>sn'<b>t</b> <b>clut</b>ter <b>t</b>he <b>ma</b>in <b>cont</b>ext), <b>special</b>ization (<b>diffe</b>rent <b>too</b>ls <b>o</b>r <b>prom</b>pts <b>p</b>er <b>suba</b>gent). <b>Co</b>st: <b>mu</b>ch <b>hig</b>her <b>tot</b>al <b>tok</b>en <b>u</b>se, <b>coordi</b>nation <b>over</b>head <b>a</b>nd <b>n</b>ew <b>fail</b>ure <b>poi</b>nts.

**Where it fails.**

| <b>Fail</b>ure <b>poi</b>nt | <b>Symp</b>tom | <b>F</b>ix |
|---|---|---|
| **Task boundaries** | <b>Overla</b>pping <b>o</b>r <b>miss</b>ing <b>cove</b>rage; <b>t</b>wo <b>subag</b>ents <b>dupli</b>cate <b>wo</b>rk | <b>Expl</b>icit, <b>n</b>on-<b>overla</b>pping <b>ta</b>sk <b>spe</b>cs <b>wi</b>th <b>cle</b>ar <b>outp</b>uts |
| **Control flow** | <b>Orches</b>trator <b>loo</b>ps, <b>spa</b>wns <b>endle</b>ssly, <b>o</b>r <b>nev</b>er <b>sto</b>ps | <b>Itera</b>tion <b>a</b>nd <b>bud</b>get <b>lim</b>its; <b>expl</b>icit <b>st</b>op <b>condi</b>tions |
| **Result synthesis** | <b>Contrad</b>ictory <b>suba</b>gent <b>resu</b>lts <b>mer</b>ged <b>blin</b>dly; <b>lo</b>st <b>citat</b>ions | A <b>struc</b>tured <b>res</b>ult <b>for</b>mat (<b>find</b>ings + <b>evid</b>ence + <b>confi</b>dence); <b>conf</b>lict <b>resol</b>ution <b>ru</b>le |
| **Error recovery** | <b>O</b>ne <b>suba</b>gent <b>fai</b>ls <b>a</b>nd <b>t</b>he <b>who</b>le <b>r</b>un <b>fai</b>ls, <b>o</b>r <b>fai</b>ls <b>sile</b>ntly | <b>P</b>er-<b>suba</b>gent <b>ret</b>ry <b>o</b>r <b>sk</b>ip; <b>part</b>ial <b>resu</b>lts <b>flag</b>ged |
| **Observability** | <b>C</b>an'<b>t</b> <b>te</b>ll <b>whi</b>ch <b>suba</b>gent <b>prod</b>uced <b>a</b> <b>b</b>ad <b>cla</b>im | <b>Tra</b>ce IDs <b>p</b>er <b>suba</b>gent; <b>l</b>og <b>inp</b>uts <b>a</b>nd <b>outp</b>uts <b>p</b>er <b>h</b>op |

**Exam traps.**
- <b>Requir</b>ement "<b>w</b>e <b>mu</b>st <b>kn</b>ow <b>whi</b>ch <b>st</b>ep <b>prod</b>uced <b>a</b> <b>wro</b>ng <b>ans</b>wer" → <b>p</b>er-<b>suba</b>gent <b>trac</b>ing <b>a</b>nd <b>struc</b>tured <b>retu</b>rns, <b>n</b>ot <b>o</b>ne <b>b</b>ig <b>trans</b>cript.
- <b>Subag</b>ents <b>pass</b>ing **full** <b>transc</b>ripts <b>ba</b>ck <b>defe</b>ats <b>cont</b>ext <b>isola</b>tion; <b>ret</b>urn <b>summa</b>ries <b>pl</b>us <b>refer</b>ences.
- <b>Seque</b>ntial, <b>depen</b>dent <b>ste</b>ps <b>d</b>on'<b>t</b> <b>bene</b>fit <b>fr</b>om <b>para</b>llel <b>subag</b>ents; <b>u</b>se <b>a</b> <b>work</b>flow <b>cha</b>in.

## 1.5 Value-based architectural decisions

**What it is.** <b>Pi</b>ck <b>t</b>he <b>opt</b>ion <b>th</b>at <b>maxim</b>izes <b>a</b> **measurable** <b>busi</b>ness <b>outc</b>ome **under** <b>a</b> <b>sta</b>ted <b>ceil</b>ing (<b>co</b>st <b>o</b>r SLA). <b>N</b>ot <b>t</b>he <b>mo</b>st <b>impre</b>ssive <b>opt</b>ion: <b>t</b>he <b>o</b>ne <b>th</b>at <b>wi</b>ns <b>o</b>n <b>t</b>he <b>met</b>ric <b>t</b>he <b>busi</b>ness <b>car</b>es <b>abo</b>ut.

**Value pillars** (<b>nam</b>ed <b>i</b>n <b>t</b>he <b>gui</b>de): **efficiency** (<b>ti</b>me <b>o</b>r <b>co</b>st <b>sav</b>ed <b>p</b>er <b>ta</b>sk), **transformation** (<b>n</b>ew <b>capab</b>ility), **productivity** (<b>out</b>put <b>p</b>er <b>per</b>son), **solution cost** (<b>bui</b>ld + <b>r</b>un), **performance SLAs** (<b>late</b>ncy, <b>availa</b>bility, <b>accu</b>racy).

**How to decide.**
1. <b>Iden</b>tify <b>t</b>he **binding constraint** (<b>co</b>st <b>ceil</b>ing, <b>late</b>ncy SLA, <b>accu</b>racy <b>flo</b>or).
2. <b>Elimi</b>nate <b>opti</b>ons <b>th</b>at <b>bre</b>ak <b>i</b>t.
3. <b>Amo</b>ng <b>t</b>he <b>re</b>st, <b>cho</b>ose <b>t</b>he <b>be</b>st **measurable** <b>outc</b>ome (<b>co</b>st <b>p</b>er <b>compl</b>eted <b>ta</b>sk, <b>resol</b>ution <b>ra</b>te, <b>hou</b>rs <b>sav</b>ed).
4. <b>Pre</b>fer <b>t</b>he <b>opt</b>ion <b>th</b>at <b>c</b>an <b>b</b>e <b>meas</b>ured <b>a</b>nd <b>rol</b>led <b>ba</b>ck.

**Exam traps.**
- A <b>feat</b>ure <b>th</b>at <b>impre</b>sses <b>stakeh</b>olders <b>b</b>ut <b>c</b>an'<b>t</b> <b>b</b>e <b>meas</b>ured <b>agai</b>nst <b>a</b> <b>pil</b>lar <b>los</b>es <b>t</b>o <b>a</b> <b>smal</b>ler, <b>measu</b>rable <b>w</b>in.
- "<b>Co</b>st <b>p</b>er <b>requ</b>est" <b>v</b>s "<b>co</b>st <b>p</b>er <b>compl</b>eted <b>ta</b>sk": <b>retr</b>ies, <b>escala</b>tions <b>a</b>nd <b>hum</b>an <b>rev</b>iew <b>cou</b>nt.
- <b>A</b>n SLA <b>ceil</b>ing <b>rul</b>es <b>o</b>ut <b>a</b>n <b>opt</b>ion <b>ev</b>en <b>i</b>f <b>i</b>t <b>wou</b>ld <b>a</b>dd <b>val</b>ue; <b>d</b>on'<b>t</b> <b>pi</b>ck <b>somet</b>hing <b>th</b>at <b>bre</b>aks <b>t</b>he <b>sta</b>ted <b>const</b>raint.

## 1.6 Deployment surface and agent runtime selection

`[also: SAP, AIP]`

**Two separate decisions.**

**A. Deployment surface: where the model is served.**

| <b>Surf</b>ace | <b>Stren</b>gths | <b>Tra</b>de-<b>of</b>fs |
|---|---|---|
| **Anthropic API** (<b>Cla</b>ude <b>Devel</b>oper <b>Plat</b>form) | <b>New</b>est <b>mod</b>els <b>a</b>nd <b>feat</b>ures <b>fir</b>st; <b>Anthr</b>opic-<b>hos</b>ted <b>too</b>ls; <b>Mana</b>ged <b>Age</b>nts | <b>Da</b>ta <b>proce</b>ssed <b>und</b>er <b>Anthr</b>opic'<b>s</b> <b>ter</b>ms, <b>outs</b>ide <b>yo</b>ur <b>o</b>wn <b>clo</b>ud <b>acco</b>unt |
| **Amazon Bedrock / Google Vertex AI / Microsoft Foundry** | <b>Sta</b>ys <b>i</b>n <b>yo</b>ur <b>exis</b>ting <b>clo</b>ud <b>boun</b>dary, <b>iden</b>tity, <b>netw</b>ork <b>cont</b>rols, <b>resid</b>ency <b>attest</b>ations, <b>bill</b>ing | **Feature lag**; <b>so</b>me <b>feat</b>ures <b>o</b>r <b>runt</b>imes <b>unavai</b>lable; <b>y</b>ou <b>o</b>wn <b>mo</b>re <b>o</b>f <b>t</b>he <b>runt</b>ime |

**B. Agent runtime: who runs the loop.**

| <b>Runt</b>ime | <b>Y</b>ou <b>o</b>wn | <b>Cho</b>ose <b>wh</b>en |
|---|---|---|
| **Messages API loop** (<b>yo</b>ur <b>o</b>wn <b>co</b>de) | <b>Every</b>thing: <b>lo</b>op, <b>sta</b>te, <b>too</b>ls, <b>retr</b>ies, <b>sand</b>box | <b>Maxi</b>mum <b>cont</b>rol, <b>sim</b>ple <b>age</b>nts, <b>cus</b>tom <b>infrast</b>ructure |
| **Self-hosted Agent SDK / headless Claude Code** | <b>Host</b>ing, <b>sandb</b>oxing, <b>sess</b>ion <b>sta</b>te, <b>da</b>ta <b>cust</b>ody; <b>t</b>he <b>harn</b>ess <b>i</b>s <b>prov</b>ided | <b>Y</b>ou <b>wa</b>nt <b>a</b> <b>pro</b>ven <b>harn</b>ess <b>b</b>ut <b>mu</b>st <b>ke</b>ep <b>execu</b>tion <b>i</b>n <b>yo</b>ur <b>enviro</b>nment |
| **Claude Managed Agents** | <b>Configu</b>ration (<b>age</b>nt, <b>enviro</b>nment, <b>too</b>ls) | <b>Y</b>ou <b>wa</b>nt <b>Anthr</b>opic <b>t</b>o <b>ho</b>st <b>t</b>he <b>lo</b>op <b>a</b>nd <b>ke</b>ep <b>stat</b>eful <b>sess</b>ions <b>f</b>or <b>lo</b>ng-<b>runn</b>ing, <b>asynch</b>ronous <b>wo</b>rk |

**Factors.** **Residency** (<b>whe</b>re <b>da</b>ta <b>i</b>s <b>proce</b>ssed), **compliance** (<b>attest</b>ations, <b>reten</b>tion <b>ter</b>ms, ZDR <b>eligib</b>ility <b>o</b>f <b>t</b>he <b>spec</b>ific <b>feat</b>ure), **model availability** (<b>i</b>s <b>t</b>he <b>mod</b>el <b>o</b>r <b>feat</b>ure <b>o</b>n <b>th</b>at <b>surf</b>ace?), **operational ownership** (<b>w</b>ho <b>ru</b>ns, <b>patc</b>hes <b>a</b>nd <b>moni</b>tors <b>i</b>t). <b>Al</b>so <b>late</b>ncy, <b>host</b>ing, **session state** (<b>whe</b>re <b>hist</b>ory <b>liv</b>es), **sandboxing** (<b>whe</b>re <b>too</b>ls <b>exec</b>ute) <b>a</b>nd **data custody**.

**The official sample, paraphrased.** A <b>finan</b>cial <b>fi</b>rm'<b>s</b> <b>leg</b>al <b>te</b>am <b>requ</b>ires <b>inp</b>uts <b>t</b>o <b>st</b>ay <b>ins</b>ide <b>i</b>ts <b>exis</b>ting <b>clo</b>ud <b>boun</b>dary; <b>prod</b>uct <b>wan</b>ts <b>n</b>ew <b>feat</b>ures <b>fa</b>st; <b>plat</b>form <b>wan</b>ts <b>Anthr</b>opic <b>t</b>o <b>ho</b>st <b>t</b>he <b>lo</b>op. <b>Resid</b>ency <b>i</b>s <b>t</b>he **binding** <b>const</b>raint → <b>dep</b>loy <b>thro</b>ugh <b>t</b>he <b>fi</b>rm'<b>s</b> <b>clo</b>ud <b>market</b>place <b>surf</b>ace <b>a</b>nd <b>acc</b>ept <b>feat</b>ure <b>l</b>ag <b>a</b>nd <b>own</b>ing <b>t</b>he <b>runt</b>ime <b>a</b>nd <b>sess</b>ion <b>sta</b>te. ZDR <b>doe</b>sn'<b>t</b> <b>sol</b>ve <b>i</b>t (<b>i</b>t'<b>s</b> <b>abo</b>ut <b>reten</b>tion, <b>n</b>ot <b>loca</b>tion). <b>Mirro</b>ring <b>docum</b>ents <b>elsew</b>here <b>sti</b>ll <b>mov</b>es <b>inp</b>uts <b>o</b>ut. "<b>N</b>o <b>tra</b>de-<b>o</b>ff <b>nee</b>ded" <b>i</b>s <b>alw</b>ays <b>wro</b>ng <b>he</b>re.

**Exam traps.**
- <b>Resid</b>ency <b>requir</b>ement + "<b>u</b>se ZDR <b>o</b>n <b>t</b>he <b>Anthr</b>opic API" → <b>wro</b>ng; ZDR ≠ <b>resid</b>ency.
- <b>Mana</b>ged <b>Age</b>nts <b>sto</b>res <b>sess</b>ion <b>sta</b>te <b>ser</b>ver-<b>si</b>de. <b>I</b>f <b>t</b>he <b>st</b>em <b>sa</b>ys "<b>n</b>o <b>conver</b>sation <b>da</b>ta <b>m</b>ay <b>pers</b>ist <b>outs</b>ide <b>o</b>ur <b>enviro</b>nment", <b>i</b>t'<b>s</b> <b>rul</b>ed <b>o</b>ut.
- "<b>Fast</b>est <b>acc</b>ess <b>t</b>o <b>n</b>ew <b>feat</b>ures" <b>alo</b>ne <b>doe</b>sn'<b>t</b> <b>be</b>at <b>a</b> <b>leg</b>al <b>const</b>raint.

### Going deeper: running Claude on a cloud platform

| | **Amazon Bedrock** | **Google Cloud (Vertex AI)** | **Anthropic API (first-party)** |
|---|---|---|---|
| <b>Au</b>th | AWS IAM <b>rol</b>es; <b>n</b>o <b>Anthr</b>opic API <b>k</b>ey | <b>Goo</b>gle <b>serv</b>ice <b>acco</b>unts <b>a</b>nd IAM | <b>Anthr</b>opic API <b>k</b>ey / <b>works</b>pace |
| <b>Priv</b>ate <b>netw</b>ork | **PrivateLink** <b>kee</b>ps <b>traf</b>fic <b>ins</b>ide <b>yo</b>ur VPC | **VPC Service Controls** <b>fen</b>ce <b>o</b>ff <b>t</b>he <b>proj</b>ect <b>agai</b>nst <b>da</b>ta <b>exfilt</b>ration | <b>Pub</b>lic <b>endp</b>oint |
| <b>Aud</b>it | <b>Cloud</b>Trail | <b>Clo</b>ud <b>Aud</b>it <b>Lo</b>gs, <b>Clo</b>ud <b>Logg</b>ing <b>a</b>nd <b>Monit</b>oring | <b>Cons</b>ole <b>usa</b>ge <b>da</b>ta, <b>yo</b>ur <b>o</b>wn <b>lo</b>gs |
| <b>Ext</b>ra <b>lay</b>ers | <b>Bedr</b>ock <b>Guard</b>rails <b>c</b>an <b>s</b>it <b>aro</b>und <b>t</b>he <b>mod</b>el | <b>Nat</b>ive <b>Goo</b>gle <b>Clo</b>ud <b>tool</b>ing | <b>New</b>est <b>feat</b>ures <b>fir</b>st |
| <b>Capa</b>city | **Cross-region inference profiles** <b>spr</b>ead <b>lo</b>ad <b>acr</b>oss <b>regi</b>ons | <b>Regi</b>onal <b>a</b>nd <b>glo</b>bal <b>endpo</b>ints | <b>Anthr</b>opic-<b>mana</b>ged |

- **Model IDs differ** <b>acr</b>oss <b>t</b>he <b>thr</b>ee. <b>Co</b>de <b>th</b>at <b>ha</b>rd-<b>cod</b>es <b>t</b>he <b>fir</b>st-<b>par</b>ty ID <b>bre</b>aks <b>o</b>n <b>Bedr</b>ock <b>o</b>r <b>Ver</b>tex. <b>A</b> <b>freq</b>uent <b>tr</b>ap.
- **Cross-region inference** <b>rai</b>ses <b>capa</b>city, <b>b</b>ut <b>yo</b>ur <b>requ</b>ests <b>m</b>ay <b>b</b>e <b>ser</b>ved <b>i</b>n <b>anot</b>her <b>reg</b>ion. <b>Che</b>ck <b>th</b>at <b>eve</b>ry <b>reg</b>ion <b>i</b>n <b>t</b>he <b>prof</b>ile <b>mee</b>ts <b>t</b>he <b>resid</b>ency <b>requir</b>ement.
- **Feature lag:** <b>n</b>ew <b>feat</b>ures <b>a</b>nd <b>mod</b>els <b>oft</b>en <b>rea</b>ch <b>t</b>he <b>fir</b>st-<b>par</b>ty API <b>fir</b>st. <b>I</b>f <b>t</b>he <b>scen</b>ario <b>nee</b>ds <b>a</b> <b>bra</b>nd-<b>n</b>ew <b>feat</b>ure *<b>a</b>nd* <b>mu</b>st <b>st</b>ay <b>i</b>n-<b>clo</b>ud, <b>t</b>he <b>hon</b>est <b>ans</b>wer <b>m</b>ay <b>b</b>e <b>t</b>o <b>wa</b>it <b>o</b>r <b>acc</b>ept <b>a</b> <b>worka</b>round.
- **Multi-cloud gateway:** <b>o</b>ne <b>inte</b>rnal <b>endp</b>oint <b>th</b>at <b>rou</b>tes <b>t</b>o <b>fir</b>st-<b>par</b>ty, <b>Bedr</b>ock <b>o</b>r <b>Ver</b>tex. <b>I</b>t <b>centra</b>lizes <b>ke</b>ys, <b>logg</b>ing, <b>budg</b>ets <b>a</b>nd <b>fall</b>back. <b>A</b>ny <b>fall</b>back <b>tar</b>get <b>mu</b>st <b>me</b>et <b>t</b>he **same** <b>resid</b>ency <b>a</b>nd <b>reten</b>tion <b>rul</b>es <b>a</b>s <b>t</b>he <b>prim</b>ary.
- **Rolling out a new model version:** <b>availa</b>bility <b>lan</b>ds <b>a</b>t <b>diffe</b>rent <b>tim</b>es <b>p</b>er <b>plat</b>form <b>a</b>nd <b>p</b>er <b>reg</b>ion. <b>Conf</b>irm <b>acc</b>ess <b>i</b>n <b>t</b>he <b>tar</b>get <b>reg</b>ion, <b>p</b>in <b>t</b>he <b>exa</b>ct <b>vers</b>ion, <b>can</b>ary, <b>th</b>en <b>wid</b>en.

---

## Gotchas and exam traps

| <b>I</b>f <b>t</b>he <b>scen</b>ario <b>sa</b>ys… | <b>Ans</b>wer <b>direc</b>tion |
|---|---|
| <b>Irreve</b>rsible <b>act</b>ion (<b>paym</b>ent, <b>dele</b>tion, <b>exte</b>rnal <b>se</b>nd) | <b>Determi</b>nistic <b>p</b>re-<b>execu</b>tion <b>ga</b>te <b>o</b>n **that step only** |
| <b>Gat</b>ing <b>eve</b>ry <b>st</b>ep <b>cau</b>ses <b>hou</b>rs <b>o</b>f <b>del</b>ay | <b>Rem</b>ove <b>gat</b>es <b>fr</b>om <b>re</b>ad-<b>on</b>ly <b>a</b>nd <b>rever</b>sible <b>ste</b>ps; <b>ke</b>ep <b>aud</b>it <b>lo</b>gs |
| <b>Mod</b>el <b>deci</b>des <b>wh</b>en <b>t</b>o <b>esca</b>late <b>bas</b>ed <b>o</b>n <b>confi</b>dence | <b>N</b>ot <b>accep</b>table <b>f</b>or <b>irreve</b>rsible <b>acti</b>ons; <b>u</b>se <b>co</b>de <b>rul</b>es |
| <b>Ste</b>ps <b>a</b>re <b>kno</b>wn <b>a</b>nd <b>mu</b>st <b>b</b>e <b>audit</b>able | <b>Work</b>flow (<b>pro</b>mpt <b>cha</b>in <b>o</b>r <b>rout</b>ing) |
| <b>Exper</b>tise <b>reu</b>sed <b>acr</b>oss <b>ma</b>ny <b>tea</b>ms <b>wi</b>th <b>cent</b>ral <b>gover</b>nance | <b>Ski</b>lls-<b>bas</b>ed <b>patt</b>ern |
| <b>Ne</b>ed <b>t</b>o <b>kn</b>ow <b>whi</b>ch <b>pa</b>rt <b>o</b>f <b>a</b> <b>mul</b>ti-<b>age</b>nt <b>r</b>un <b>fai</b>led | <b>P</b>er-<b>suba</b>gent <b>tra</b>ces, <b>struc</b>tured <b>retu</b>rns |
| <b>Da</b>ta <b>mu</b>st <b>st</b>ay <b>i</b>n <b>t</b>he <b>fi</b>rm'<b>s</b> <b>clo</b>ud <b>boun</b>dary | <b>Clo</b>ud <b>market</b>place <b>surf</b>ace; <b>acc</b>ept <b>feat</b>ure <b>l</b>ag |
| <b>Wa</b>nt <b>Anthr</b>opic <b>t</b>o <b>ho</b>st <b>t</b>he <b>lo</b>op <b>a</b>nd <b>ke</b>ep <b>sess</b>ion <b>sta</b>te | <b>Cla</b>ude <b>Mana</b>ged <b>Age</b>nts (<b>che</b>ck <b>da</b>ta <b>cust</b>ody) |
| <b>Mu</b>st <b>ke</b>ep <b>execu</b>tion <b>i</b>n <b>o</b>ur <b>o</b>wn <b>enviro</b>nment, <b>b</b>ut <b>wa</b>nt <b>a</b> <b>harn</b>ess | <b>Se</b>lf-<b>hos</b>ted <b>Age</b>nt SDK / <b>head</b>less <b>Cla</b>ude <b>Co</b>de |
| <b>Throu</b>ghput <b>colla</b>pses <b>a</b>t <b>pe</b>ak | <b>Queu</b>eing, <b>batc</b>hing, <b>ti</b>er <b>rout</b>ing; <b>n</b>ot <b>a</b> <b>big</b>ger <b>mod</b>el |
| <b>Untru</b>sted <b>inp</b>ut + <b>privi</b>leged <b>too</b>ls <b>i</b>n <b>o</b>ne <b>age</b>nt | <b>Spl</b>it <b>privi</b>leges; <b>th</b>at'<b>s</b> <b>t</b>he <b>fir</b>st <b>fail</b>ure <b>poi</b>nt |
| <b>Chea</b>per <b>mod</b>el, <b>mo</b>re <b>retr</b>ies | <b>Comp</b>are <b>co</b>st <b>p</b>er **completed** <b>ta</b>sk |
| <b>Age</b>nt <b>r</b>an <b>a</b>ll <b>nig</b>ht, <b>hu</b>ge <b>bi</b>ll | <b>Miss</b>ing <b>lo</b>op <b>bou</b>nds: <b>m</b>ax <b>itera</b>tions, <b>bud</b>get, <b>wa</b>ll <b>clo</b>ck, <b>circ</b>uit <b>brea</b>ker |
| <b>Cust</b>omer <b>A</b> <b>s</b>aw <b>cust</b>omer <b>B</b>'<b>s</b> <b>da</b>ta | <b>Ten</b>ant <b>fil</b>ter <b>bef</b>ore <b>retri</b>eval; <b>p</b>er-<b>ten</b>ant <b>sto</b>res <b>a</b>nd <b>iden</b>tity |
| <b>Plan</b>ning <b>i</b>s <b>ha</b>rd, <b>ste</b>ps <b>a</b>re <b>sim</b>ple <b>a</b>nd <b>check</b>able | <b>Plan</b>ner–<b>exec</b>utor |
| <b>Pe</b>er <b>age</b>nts <b>talk</b>ing <b>i</b>n <b>circ</b>les | <b>Repl</b>ace <b>wi</b>th <b>orches</b>trator–<b>wor</b>ker |
| <b>Wor</b>ks <b>o</b>n <b>fir</b>st-<b>par</b>ty, <b>fai</b>ls <b>o</b>n <b>Bedr</b>ock | <b>Mod</b>el <b>I</b>Ds <b>dif</b>fer <b>p</b>er <b>plat</b>form |
| <b>Fall</b>back <b>t</b>o <b>anot</b>her <b>reg</b>ion <b>o</b>r <b>clo</b>ud | <b>Mu</b>st <b>me</b>et <b>t</b>he <b>sa</b>me <b>resid</b>ency <b>a</b>nd <b>reten</b>tion <b>rul</b>es |

## Quick-recall summary

- <b>Deleg</b>ation = **reversibility × stakes × accountability**. <b>Gat</b>es <b>g</b>o <b>whe</b>re <b>acti</b>ons <b>a</b>re <b>irreve</b>rsible <b>o</b>r <b>hi</b>gh-<b>sta</b>kes, <b>nowh</b>ere <b>el</b>se.
- <b>Eval</b>uate <b>archite</b>ctures <b>sta</b>ge <b>b</b>y <b>sta</b>ge (<b>inp</b>ut → <b>proce</b>ssing → <b>out</b>put → <b>feed</b>back); <b>fi</b>nd <b>t</b>he **first** <b>compo</b>nent <b>t</b>o <b>fa</b>il <b>und</b>er <b>t</b>he <b>sta</b>ted <b>lo</b>ad <b>o</b>r <b>tru</b>st <b>condi</b>tion.
- <b>Patt</b>erns: <b>augme</b>nted LLM < <b>work</b>flow < <b>age</b>nt <b>i</b>n <b>auto</b>nomy; <b>Ski</b>lls-<b>bas</b>ed <b>f</b>or <b>gove</b>rned <b>reu</b>se. <b>Just</b>ify <b>t</b>he <b>deleg</b>ation <b>boun</b>dary.
- <b>Orches</b>trator/<b>suba</b>gent <b>desi</b>gns <b>fa</b>il <b>a</b>t <b>bound</b>aries, <b>cont</b>rol <b>fl</b>ow, <b>synth</b>esis, <b>reco</b>very <b>a</b>nd <b>observa</b>bility. <b>F</b>ix <b>ea</b>ch <b>expli</b>citly.
- <b>Val</b>ue <b>decis</b>ions: <b>ob</b>ey <b>t</b>he <b>ceil</b>ing, <b>th</b>en <b>maxi</b>mize <b>a</b> **measurable** <b>pil</b>lar.
- <b>Surf</b>ace (<b>whe</b>re <b>ser</b>ved) <b>a</b>nd <b>runt</b>ime (<b>w</b>ho <b>ru</b>ns <b>t</b>he <b>lo</b>op) <b>a</b>re <b>sepa</b>rate <b>choi</b>ces. <b>Resid</b>ency <b>bea</b>ts <b>feat</b>ures; ZDR ≠ <b>resid</b>ency.
