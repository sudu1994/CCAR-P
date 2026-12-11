# Domain 1: Solution Design and Architecture (18%)

> **Reading note.** <b>Th</b>is <b>fi</b>le <b>i</b>s <b>se</b>lf-<b>conta</b>ined. <b>Plat</b>form <b>ter</b>ms (<b>age</b>nt <b>lo</b>op, <b>Ski</b>lls, <b>Mana</b>ged <b>Age</b>nts, <b>deplo</b>yment <b>surf</b>aces) <b>a</b>re <b>expla</b>ined <b>i</b>n <b>pla</b>in <b>Engl</b>ish <b>he</b>re <b>a</b>nd <b>i</b>n <b>mo</b>re <b>dep</b>th <b>i</b>n [<b>t</b>he <b>bas</b>ics <b>pa</b>ge](00-claude-basics.md). <b>Abbrevi</b>ations <b>a</b>re <b>spel</b>led <b>o</b>ut <b>o</b>n <b>fir</b>st <b>u</b>se <b>a</b>nd <b>lis</b>ted <b>i</b>n <b>t</b>he [<b>glos</b>sary](00-abbreviations-glossary.md).

> **About 11 of the 60 scored items. The second-largest domain.**
>
> <b>Tes</b>ts <b>whet</b>her <b>y</b>ou <b>c</b>an <b>tu</b>rn <b>a</b> <b>busi</b>ness <b>proc</b>ess <b>in</b>to <b>a</b> <b>Cla</b>ude <b>solu</b>tion <b>a</b>n <b>archi</b>tect <b>c</b>an <b>def</b>end: <b>wh</b>at <b>Cla</b>ude <b>do</b>es <b>v</b>s <b>wh</b>at <b>hum</b>ans <b>d</b>o, <b>whet</b>her <b>a</b>n <b>archit</b>ecture <b>hol</b>ds <b>u</b>p <b>und</b>er <b>lo</b>ad <b>a</b>nd <b>tru</b>st <b>condi</b>tions, <b>whi</b>ch <b>patt</b>ern <b>t</b>o <b>u</b>se, <b>h</b>ow <b>t</b>o <b>spl</b>it <b>wo</b>rk <b>betw</b>een <b>a</b>n <b>orches</b>trator <b>a</b>nd <b>subag</b>ents, <b>whi</b>ch <b>opt</b>ion <b>giv</b>es <b>t</b>he <b>be</b>st <b>measu</b>rable <b>outc</b>ome <b>und</b>er <b>a</b> <b>co</b>st <b>o</b>r <b>Serv</b>ice <b>Lev</b>el <b>Agree</b>ment (SLA) <b>ceil</b>ing, <b>a</b>nd <b>whe</b>re <b>t</b>he <b>sys</b>tem <b>ru</b>ns (<b>deplo</b>yment <b>surf</b>ace <b>a</b>nd <b>age</b>nt <b>runt</b>ime).
>
> <b>Ta</b>gs <b>li</b>ke `[also: SAP]` <b>ma</b>rk <b>mate</b>rial <b>y</b>ou <b>m</b>et <b>i</b>n <b>anot</b>her <b>ex</b>am. <b>I</b>t'<b>s</b> <b>sti</b>ll <b>cove</b>red <b>i</b>n <b>fu</b>ll <b>he</b>re.

## Table of contents

- [<b>Ex</b>am <b>ski</b>lls](01-solution-design-architecture.md#exam-skills)
- [1.1 <b>Ta</b>sk <b>deleg</b>ation <b>betw</b>een <b>Cla</b>ude <b>a</b>nd <b>hum</b>ans](01-solution-design-architecture.md#11-task-delegation-between-claude-and-humans)
- [1.2 <b>E</b>nd-<b>t</b>o-<b>e</b>nd <b>archit</b>ecture <b>evalu</b>ation](01-solution-design-architecture.md#12-end-to-end-architecture-evaluation)
- [1.3 <b>Archite</b>ctural <b>patt</b>ern <b>selec</b>tion](01-solution-design-architecture.md#13-architectural-pattern-selection)
- [1.4 <b>Orches</b>trator <b>a</b>nd <b>suba</b>gent <b>decompo</b>sition](01-solution-design-architecture.md#14-orchestrator-and-subagent-decomposition)
- [1.5 <b>Val</b>ue-<b>bas</b>ed <b>archite</b>ctural <b>decis</b>ions](01-solution-design-architecture.md#15-value-based-architectural-decisions)
- [1.6 <b>Deplo</b>yment <b>surf</b>ace <b>a</b>nd <b>age</b>nt <b>runt</b>ime <b>selec</b>tion](01-solution-design-architecture.md#16-deployment-surface-and-agent-runtime-selection)
- [<b>Gotc</b>has <b>a</b>nd <b>ex</b>am <b>tra</b>ps](01-solution-design-architecture.md#gotchas-and-exam-traps)
- [<b>Qui</b>ck-<b>rec</b>all <b>summ</b>ary](01-solution-design-architecture.md#quick-recall-summary)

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

### From the prep courses

#### AI Fluency for Builders: Welcome and the builder brief

- A <b>buil</b>der <b>ow</b>ns <b>t</b>he <b>who</b>le <b>a</b>rc: <b>cust</b>omer <b>prob</b>lem → <b>ship</b>ped <b>solu</b>tion.
- **AI Fluency** = <b>work</b>ing <b>wi</b>th AI <b>effect</b>ively, <b>effici</b>ently, <b>ethic</b>ally <b>a</b>nd <b>saf</b>ely.
- <b>Ru</b>le <b>o</b>f <b>thu</b>mb: <b>deleg</b>ating *<b>impleme</b>ntation* <b>i</b>s <b>usua</b>lly <b>sa</b>fe; <b>deleg</b>ating *<b>judg</b>ment* <b>usua</b>lly <b>i</b>s <b>n</b>ot.
- <b>Mo</b>st AI <b>fail</b>ures <b>tra</b>ce <b>ba</b>ck <b>t</b>o <b>a</b>n <b>earl</b>ier <b>fail</b>ure <b>o</b>f <b>descri</b>ption, <b>discer</b>nment <b>o</b>r <b>dilig</b>ence.
- **Builder brief** (<b>reus</b>able <b>cont</b>ext <b>d</b>oc <b>y</b>ou <b>pas</b>te <b>a</b>t <b>t</b>he <b>sta</b>rt <b>o</b>f AI <b>sess</b>ions): <b>wh</b>at <b>y</b>ou <b>bui</b>ld <b>a</b>nd <b>f</b>or <b>wh</b>om, <b>yo</b>ur <b>ro</b>le <b>a</b>nd <b>wh</b>at <b>y</b>ou <b>o</b>wn, <b>constr</b>aints (<b>te</b>am <b>si</b>ze, <b>sta</b>ck, <b>timel</b>ines, <b>n</b>on-<b>negoti</b>ables), <b>a</b>nd <b>whe</b>re <b>y</b>ou <b>d</b>o / <b>d</b>on'<b>t</b> <b>wa</b>nt AI <b>invo</b>lved.

#### AI Fluency for Builders: The 4D Framework

| <b>Compe</b>tency | <b>Mean</b>ing | <b>Lo</b>op |
|---|---|---|
| <b>Deleg</b>ation | <b>Dec</b>ide <b>wh</b>at AI <b>hand</b>les <b>a</b>nd <b>wh</b>at <b>sta</b>ys <b>wi</b>th <b>y</b>ou | <b>Out</b>er |
| <b>Descri</b>ption | <b>Commun</b>icate <b>clea</b>rly <b>wh</b>at <b>y</b>ou <b>ne</b>ed <b>a</b>nd <b>h</b>ow AI <b>sho</b>uld <b>appr</b>oach <b>i</b>t | <b>Inn</b>er |
| <b>Discer</b>nment | <b>Eval</b>uate <b>wh</b>at AI <b>retu</b>rns <b>bef</b>ore <b>act</b>ing <b>o</b>n <b>i</b>t | <b>Inn</b>er |
| <b>Dilig</b>ence | <b>O</b>wn <b>t</b>he <b>fin</b>al <b>res</b>ult <b>ful</b>ly, <b>what</b>ever AI'<b>s</b> <b>ro</b>le | <b>Out</b>er |

- **Inner loop** (<b>Descri</b>ption + <b>Discer</b>nment) = <b>ever</b>yday <b>intera</b>ctions.
- **Outer loop** (<b>Deleg</b>ation + <b>Dilig</b>ence) = <b>big</b>ger <b>decis</b>ions <b>abo</b>ut <b>wh</b>en <b>a</b>nd <b>h</b>ow <b>t</b>o <b>u</b>se AI.
- <b>T</b>he 4Ds <b>a</b>re <b>dyna</b>mic, <b>n</b>ot <b>a</b> <b>fix</b>ed <b>sequ</b>ence.

#### AI Fluency for Builders: AI capabilities and limitations

- <b>Gener</b>ative AI *<b>crea</b>tes* <b>n</b>ew <b>cont</b>ent; <b>oth</b>er AI <b>mos</b>tly <b>anal</b>yzes <b>exis</b>ting <b>da</b>ta.
- <b>Thr</b>ee <b>enab</b>lers <b>o</b>f <b>mod</b>ern LLMs: **transformer architecture, vast training data, massive compute**.
- <b>T</b>wo <b>trai</b>ning <b>sta</b>ges: **pre-training** (<b>patt</b>erns <b>fr</b>om <b>hu</b>ge <b>da</b>ta) <b>a</b>nd **fine-tuning** (<b>fol</b>low <b>instru</b>ctions <b>helpf</b>ully).
- <b>Stren</b>gths: <b>versat</b>ility, <b>convers</b>ational <b>flue</b>ncy, <b>to</b>ol <b>u</b>se.
- <b>Lim</b>its: <b>knowl</b>edge <b>cut</b>off, <b>halluci</b>nation, <b>unrel</b>iable <b>comp</b>lex <b>reaso</b>ning.
- <b>Be</b>st <b>resu</b>lts <b>pa</b>ir <b>hum</b>an <b>judg</b>ment, <b>creat</b>ivity <b>a</b>nd <b>overs</b>ight <b>wi</b>th AI <b>spe</b>ed <b>a</b>nd <b>sca</b>le.
- <b>Se</b>lf-<b>te</b>st <b>id</b>ea: <b>pro</b>be <b>a</b> <b>dom</b>ain <b>y</b>ou <b>kn</b>ow <b>co</b>ld <b>f</b>or <b>versat</b>ility, <b>halluc</b>inated <b>libra</b>ries/APIs, <b>a</b>nd <b>sta</b>le <b>o</b>r <b>ti</b>me-<b>sensi</b>tive <b>in</b>fo.

#### AI Fluency for Builders: Delegation and the builder's toolkit

<b>Refr</b>ame: <b>n</b>ot "<b>sho</b>uld I <b>u</b>se AI <b>he</b>re?" <b>b</b>ut "<b>h</b>ow <b>d</b>o I <b>decom</b>pose <b>th</b>is <b>cust</b>omer <b>prob</b>lem, <b>a</b>nd <b>wh</b>at <b>ro</b>le <b>do</b>es AI <b>pl</b>ay <b>a</b>t <b>ea</b>ch <b>st</b>ep?"

| <b>St</b>ep | <b>Capab</b>ility | AI <b>stre</b>ngth | <b>No</b>te |
|---|---|---|---|
| 1 | <b>Empa</b>thy | <b>We</b>ak | AI <b>c</b>an <b>surf</b>ace <b>da</b>ta <b>a</b>nd <b>pers</b>onas; <b>i</b>t <b>c</b>an'<b>t</b> <b>fe</b>el <b>t</b>he <b>g</b>ap |
| 2 | <b>Des</b>ign | <b>Mode</b>rate | AI <b>gener</b>ates <b>patt</b>erns <b>fa</b>st; <b>y</b>ou <b>bri</b>ng <b>tas</b>te <b>a</b>nd <b>cont</b>ext |
| 3 | <b>Archit</b>ecture | <b>Mode</b>rate | AI <b>kno</b>ws <b>com</b>mon <b>patt</b>erns; <b>y</b>ou <b>mu</b>st <b>spec</b>ify <b>yo</b>ur <b>constr</b>aints |
| 4 | <b>Impleme</b>ntation | **Strong** | <b>Dele</b>gate <b>fre</b>ely |
| 5 | <b>Judg</b>ment | <b>We</b>ak | AI <b>lis</b>ts <b>opti</b>ons; <b>i</b>t <b>c</b>an'<b>t</b> <b>o</b>wn <b>t</b>he <b>ca</b>ll |
| 6 | <b>Ship</b>ping | <b>Mode</b>rate | AI <b>autom</b>ates <b>ste</b>ps; <b>respons</b>ibility <b>sta</b>ys <b>you</b>rs |

- <b>Thr</b>ee <b>collabo</b>ration <b>mod</b>es: **Automation** (AI <b>do</b>es <b>i</b>t, <b>y</b>ou <b>che</b>ck), **Augmentation** (<b>wo</b>rk <b>i</b>t <b>toge</b>ther), **Agency** (AI <b>ac</b>ts <b>wi</b>th <b>lati</b>tude <b>ins</b>ide <b>bound</b>aries <b>y</b>ou <b>s</b>et).
- <b>Wri</b>te **acceptance tests before code**: <b>a</b> <b>sha</b>red <b>defin</b>ition <b>o</b>f <b>do</b>ne. <b>Go</b>od: "A <b>pati</b>ent <b>wi</b>th <b>a</b> <b>bas</b>ic <b>smart</b>phone <b>fin</b>ds <b>t</b>he <b>curr</b>ent <b>wa</b>it <b>ti</b>me <b>i</b>n <b>und</b>er 30 <b>s</b> <b>with</b>out <b>a</b>n <b>acco</b>unt." <b>B</b>ad: "<b>T</b>he <b>sys</b>tem <b>i</b>s <b>ea</b>sy <b>t</b>o <b>u</b>se."
- <b>A</b>s <b>impleme</b>ntation <b>ge</b>ts <b>che</b>ap, <b>yo</b>ur <b>val</b>ue <b>mov</b>es <b>t</b>o <b>fram</b>ing <b>prob</b>lems <b>a</b>nd <b>rais</b>ing <b>t</b>he <b>b</b>ar.
- <b>Runn</b>ing <b>ca</b>se: <b>cli</b>nic <b>wa</b>it-<b>ti</b>me <b>a</b>pp. <b>Les</b>son 4 <b>delive</b>rables: <b>prob</b>lem <b>bri</b>ef, <b>deleg</b>ation <b>pl</b>an (6-<b>r</b>ow <b>tab</b>le), 5–7 <b>accep</b>tance <b>tes</b>ts. <b>N</b>o <b>co</b>de.

#### AI Fluency for Builders: Description and the Description Chain

**Description Chain:** <b>us</b>er <b>voi</b>ce → <b>requir</b>ement → <b>techn</b>ical <b>sp</b>ec → AI <b>instru</b>ction (→ <b>tes</b>ts).

- <b>Pro</b>mpt <b>engine</b>ering <b>i</b>s <b>on</b>ly <b>o</b>ne <b>li</b>nk. <b>T</b>he <b>buil</b>der <b>trans</b>lates <b>a</b>t <b>eve</b>ry <b>li</b>nk; AI <b>c</b>an'<b>t</b> <b>he</b>ar <b>wh</b>at <b>t</b>he <b>us</b>er <b>di</b>dn'<b>t</b> <b>s</b>ay.
- "<b>Co</b>de <b>wor</b>ks <b>b</b>ut <b>prod</b>uct <b>doe</b>sn'<b>t</b>" = <b>a</b> <b>descri</b>ption <b>fail</b>ure <b>upst</b>ream. <b>Fi</b>nd <b>t</b>he <b>bro</b>ken <b>li</b>nk.
- **Tests are the most precise description.** <b>Pass</b>ing <b>tes</b>ts + <b>unha</b>ppy <b>us</b>er = <b>y</b>ou <b>descr</b>ibed <b>t</b>he <b>wro</b>ng <b>int</b>ent.
- <b>Eve</b>ry <b>adjec</b>tive <b>i</b>n <b>a</b> <b>requir</b>ement <b>i</b>s <b>a</b> <b>defen</b>sible <b>deci</b>sion ("<b>fa</b>st" → <b>h</b>ow <b>fa</b>st).
- <b>A</b>dd <b>ed</b>ge <b>cas</b>es: <b>cli</b>nic <b>clo</b>sed, <b>n</b>o <b>da</b>ta, <b>ze</b>ro <b>wa</b>it.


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

### From the prep courses

#### Introduction to Subagents: What subagents are

- <b>Specia</b>lized <b>help</b>ers <b>Cla</b>ude <b>Co</b>de <b>deleg</b>ates <b>t</b>o. <b>Ea</b>ch <b>ru</b>ns <b>i</b>n **its own context window**, <b>do</b>es <b>t</b>he <b>wo</b>rk, <b>a</b>nd <b>retu</b>rns **only a summary**; <b>fi</b>le <b>rea</b>ds, <b>sear</b>ches <b>a</b>nd <b>to</b>ol <b>cal</b>ls <b>st</b>ay <b>isol</b>ated.
- <b>Star</b>ting <b>cont</b>ext = **custom system prompt** (<b>fr</b>om <b>i</b>ts <b>con</b>fig <b>fi</b>le) + **task description written by the parent agent**.
- <b>T</b>he <b>re</b>st <b>o</b>f <b>t</b>he <b>suba</b>gent'<b>s</b> <b>conver</b>sation <b>i</b>s <b>sav</b>ed <b>i</b>n <b>a</b> **separate transcript file**.
- <b>Tra</b>de-<b>o</b>ff: <b>t</b>he <b>ma</b>in <b>thr</b>ead <b>doe</b>sn'<b>t</b> <b>s</b>ee <b>h</b>ow <b>t</b>he <b>suba</b>gent <b>reac</b>hed <b>i</b>ts <b>concl</b>usion.
- <b>Exam</b>ple: "<b>whi</b>ch <b>serv</b>ice <b>hand</b>les <b>refu</b>nds?" → <b>Expl</b>ore <b>suba</b>gent <b>rea</b>ds 15 <b>fil</b>es; <b>ma</b>in <b>cont</b>ext <b>reco</b>rds <b>on</b>ly <b>ques</b>tion + <b>ans</b>wer.
- **Built-ins:** <b>Gene</b>ral <b>purp</b>ose (<b>expl</b>ore + <b>a</b>ct, <b>mul</b>ti-<b>st</b>ep), **Explore** (<b>fa</b>st <b>code</b>base <b>sea</b>rch/<b>navig</b>ation), **Plan** (<b>rese</b>arch <b>dur</b>ing <b>pl</b>an <b>mo</b>de).
- <b>Bene</b>fits: <b>focu</b>sed <b>pie</b>ces <b>o</b>f <b>wo</b>rk, <b>cle</b>an <b>ma</b>in <b>cont</b>ext, <b>conc</b>ise <b>resu</b>lts.

#### Introduction to Subagents: Creating a subagent

- <b>Mark</b>down <b>fi</b>le <b>wi</b>th **YAML front matter**. <b>Easi</b>est: <b>a</b>sk <b>Cla</b>ude <b>t</b>o <b>wri</b>te <b>i</b>t (<b>t</b>he `/agents` <b>wiz</b>ard <b>w</b>as <b>remo</b>ved <b>i</b>n <b>Cla</b>ude <b>Co</b>de v2.1.198; <b>fi</b>le <b>for</b>mat <b>uncha</b>nged).
- <b>Sco</b>pe: `.claude/agents/` = **project-level**; `~/.claude/agents/` = **user-level** (<b>a</b>ll <b>proj</b>ects).
- <b>To</b>ol <b>categ</b>ories <b>t</b>o <b>cho</b>ose <b>fr</b>om: <b>re</b>ad-<b>on</b>ly, <b>ed</b>it, <b>execu</b>tion, MCP, <b>oth</b>er. A <b>revi</b>ewer <b>doe</b>sn'<b>t</b> <b>ne</b>ed <b>ed</b>it <b>too</b>ls <b>b</b>ut <b>m</b>ay <b>ke</b>ep <b>execu</b>tion (<b>t</b>o <b>s</b>ee <b>pend</b>ing <b>chan</b>ges).
- <b>Mod</b>el: `haiku` (<b>fa</b>st/<b>lig</b>ht), `sonnet` (<b>mid</b>dle), `opus` (<b>comp</b>lex <b>anal</b>ysis), `fable`, <b>a</b> <b>fu</b>ll <b>mod</b>el ID, <b>o</b>r **`inherit`** (<b>ma</b>in <b>conver</b>sation'<b>s</b> <b>mod</b>el). <b>Pl</b>us <b>a</b> UI **color**.

```markdown
---
name: code-quality-reviewer
description: Use this agent when you need to review recently written or modified code for quality, security, and best practice compliance.
tools: Bash, Glob, Grep, Read, WebFetch, WebSearch
model: sonnet
color: purple
---
You are an expert code reviewer ... (system prompt)
```

| <b>Fie</b>ld | <b>Purp</b>ose |
|---|---|
| `name` | <b>Uni</b>que ID; <b>inv</b>oke <b>b</b>y <b>ask</b>ing <b>o</b>r `@agent-<name>` |
| `description` | <b>Cont</b>rols **when** <b>Cla</b>ude <b>us</b>es <b>i</b>t. <b>Mul</b>ti-<b>li</b>ne: `\n` <b>o</b>r `description: \|` <b>wi</b>th <b>spa</b>ce-<b>inde</b>nted <b>lin</b>es (<b>unind</b>ented <b>lin</b>es <b>c</b>an <b>bre</b>ak <b>load</b>ing). <b>C</b>an <b>incl</b>ude <b>exam</b>ple <b>convers</b>ations |
| `tools` | <b>Allo</b>wed <b>too</b>ls <b>b</b>y <b>na</b>me |
| `model` | <b>Ali</b>as, <b>fu</b>ll ID, <b>o</b>r `inherit` |
| `color` | UI <b>identif</b>ication |

- <b>Bo</b>dy <b>bel</b>ow <b>t</b>he <b>fro</b>nt <b>mat</b>ter = **system prompt**; <b>b</b>e <b>spec</b>ific <b>abo</b>ut <b>foc</b>us <b>a</b>nd <b>out</b>put <b>struc</b>ture.
- <b>P</b>ut **"proactively"** <b>i</b>n <b>t</b>he <b>descri</b>ption <b>t</b>o <b>ha</b>ve <b>Cla</b>ude <b>dele</b>gate <b>with</b>out <b>bei</b>ng <b>ask</b>ed; <b>a</b>dd <b>conc</b>rete <b>trig</b>ger <b>exam</b>ples.
- <b>N</b>ew <b>age</b>nts <b>fol</b>der <b>m</b>id-<b>sess</b>ion → <b>rest</b>art. <b>N</b>ot <b>trigg</b>ering? <b>Impr</b>ove <b>t</b>he <b>descri</b>ption.

#### Introduction to Subagents: Designing effective subagents

<b>Poo</b>rly <b>confi</b>gured <b>subag</b>ents <b>wan</b>der, <b>r</b>un <b>t</b>oo <b>lo</b>ng, <b>o</b>r <b>ret</b>urn <b>unus</b>able <b>out</b>put. <b>Fo</b>ur <b>fix</b>es:

1. **Specific descriptions.** <b>Eve</b>ry <b>suba</b>gent'<b>s</b> <b>na</b>me + <b>descri</b>ption <b>i</b>s <b>i</b>n <b>t</b>he <b>ma</b>in <b>age</b>nt'<b>s</b> <b>sys</b>tem <b>pro</b>mpt → <b>deci</b>des **when** <b>t</b>o <b>lau</b>nch. <b>T</b>he <b>ma</b>in <b>age</b>nt <b>al</b>so <b>us</b>es <b>t</b>he <b>descri</b>ption <b>t</b>o **write the subagent's input prompt**. E.g. <b>a</b>dd "<b>y</b>ou <b>mu</b>st <b>te</b>ll <b>t</b>he <b>age</b>nt <b>preci</b>sely <b>whi</b>ch <b>fil</b>es <b>t</b>o <b>rev</b>iew" → <b>ma</b>in <b>age</b>nt <b>lis</b>ts <b>fil</b>es; "<b>ret</b>urn <b>sour</b>ces <b>th</b>at <b>c</b>an <b>b</b>e <b>cit</b>ed" → <b>incl</b>uded <b>i</b>n <b>t</b>he <b>deleg</b>ation.
2. **Structured output format** (<b>t</b>he <b>sin</b>gle <b>mo</b>st <b>impor</b>tant <b>improv</b>ement): <b>crea</b>tes <b>natu</b>ral <b>stop</b>ping <b>poi</b>nts <b>a</b>nd <b>sto</b>ps <b>ov</b>er-<b>lo</b>ng <b>ru</b>ns. <b>Exam</b>ple <b>sect</b>ions <b>f</b>or <b>a</b> <b>revi</b>ewer: <b>Summ</b>ary, <b>Crit</b>ical <b>Iss</b>ues, <b>Maj</b>or <b>Iss</b>ues, <b>Min</b>or <b>Iss</b>ues, <b>Recommen</b>dations, <b>Appr</b>oval <b>Sta</b>tus.
3. **Obstacle reporting:** <b>a</b>dd <b>a</b>n "<b>Obsta</b>cles <b>Encoun</b>tered" <b>sect</b>ion (<b>set</b>up <b>iss</b>ues, <b>enviro</b>nment <b>qui</b>rks, <b>workar</b>ounds, <b>comm</b>ands <b>need</b>ing <b>spec</b>ial <b>fla</b>gs, <b>proble</b>matic <b>depend</b>encies/<b>impo</b>rts) <b>s</b>o <b>t</b>he <b>ma</b>in <b>thr</b>ead <b>doe</b>sn'<b>t</b> <b>redis</b>cover <b>th</b>em.
4. **Limited tool access:** <b>rese</b>arch = <b>Gl</b>ob, <b>Gr</b>ep, <b>Re</b>ad <b>on</b>ly; <b>revi</b>ewer = + <b>Ba</b>sh (<b>f</b>or `git diff`) <b>b</b>ut <b>n</b>o <b>Ed</b>it/<b>Wri</b>te; <b>styl</b>ing/<b>modifi</b>cation <b>age</b>nt = <b>Ed</b>it + <b>Wri</b>te.

#### Introduction to Subagents: When to use (and avoid) subagents

**Decision rule: does the intermediate work matter?** <b>N</b>o → <b>dele</b>gate. <b>Y</b>es → <b>ke</b>ep <b>i</b>t <b>i</b>n <b>t</b>he <b>ma</b>in <b>thr</b>ead.

<b>U</b>se <b>f</b>or:
- **Research/exploration** (<b>e</b>.g. "JWT <b>valid</b>ation <b>i</b>s <b>i</b>n `middleware/auth.js` <b>li</b>ne 42, <b>cal</b>led <b>fr</b>om `route/api.js`").
- **Code review**: <b>Cla</b>ude <b>revi</b>ews <b>bet</b>ter <b>wh</b>en <b>co</b>de <b>loo</b>ks <b>auth</b>ored <b>b</b>y <b>some</b>one <b>el</b>se; <b>a</b> <b>fre</b>sh <b>cont</b>ext <b>avo</b>ids <b>se</b>lf-<b>rev</b>iew <b>bi</b>as <b>a</b>nd <b>c</b>an <b>enc</b>ode <b>te</b>am <b>rev</b>iew <b>stand</b>ards.
- **Custom system prompts** <b>t</b>he <b>defa</b>ult (<b>conc</b>ise, <b>co</b>de-<b>focu</b>sed) <b>pro</b>mpt <b>doe</b>sn'<b>t</b> <b>su</b>it: <b>copywr</b>iting (<b>to</b>ne, <b>audi</b>ence), <b>styl</b>ing (<b>re</b>ad <b>des</b>ign <b>sys</b>tem <b>fil</b>es <b>fir</b>st).

<b>Avo</b>id:
- **"Expert" personas** ("<b>y</b>ou <b>a</b>re <b>a</b> <b>Pyt</b>hon <b>exp</b>ert"): <b>a</b>dd <b>noth</b>ing <b>Cla</b>ude <b>doe</b>sn'<b>t</b> <b>alre</b>ady <b>kn</b>ow.
- **Sequential pipelines** <b>whe</b>re <b>ea</b>ch <b>st</b>ep <b>depe</b>nds <b>o</b>n <b>t</b>he <b>la</b>st (<b>repro</b>duce → <b>deb</b>ug → <b>f</b>ix): <b>inform</b>ation <b>i</b>s <b>lo</b>st <b>i</b>n <b>hand</b>offs.
- **Test runners**: <b>hi</b>de <b>t</b>he <b>fu</b>ll <b>fail</b>ure <b>out</b>put <b>y</b>ou <b>ne</b>ed; <b>i</b>n <b>test</b>ing <b>th</b>is <b>patt</b>ern <b>perfo</b>rmed **worst** <b>o</b>f <b>a</b>ll <b>configu</b>rations.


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

### From the prep courses

#### Delivery Methodology: Use case qualification

| <b>Marg</b>inal <b>ga</b>in | <b>Struc</b>tural <b>ga</b>in |
|---|---|
| <b>Sa</b>me <b>wo</b>rk, <b>fas</b>ter (<b>autoco</b>mplete, <b>boiler</b>plate, <b>inl</b>ine <b>do</b>cs). <b>Re</b>al <b>b</b>ut <b>diff</b>use, <b>ha</b>rd <b>t</b>o <b>isol</b>ate <b>i</b>n 30 <b>da</b>ys. <b>Go</b>od <b>f</b>or <b>adop</b>tion <b>mome</b>ntum | **Changes what work is possible**: <b>t</b>he <b>un</b>it <b>o</b>f <b>wo</b>rk <b>shi</b>fts (4 <b>peo</b>ple <b>×</b> 6 <b>wee</b>ks → 2 <b>de</b>vs <b>×</b> 2 <b>wee</b>ks). <b>Measu</b>rable <b>bef</b>ore <b>D</b>ay 30; <b>anch</b>ors <b>rene</b>wal |

**Engagement modes:** <b>Mo</b>de 1 = **2-day training activation** (<b>Co</b>de 101 + <b>adm</b>in <b>set</b>up; <b>adop</b>tion <b>sign</b>als, **no ROI data**). <b>Mo</b>de 2 = **30–45 day program** (<b>p</b>re-<b>kick</b>off <b>set</b>up, <b>u</b>se <b>ca</b>se <b>defin</b>ition, <b>midp</b>oint <b>che</b>ck <b>D</b>ay 20–25, <b>clos</b>eout <b>read</b>out <b>prese</b>nted <b>b</b>y <b>champ</b>ions; ROI <b>da</b>ta <b>beca</b>use <b>measur</b>ement <b>exis</b>ted <b>bef</b>ore <b>D</b>ay 1).

**Three patterns that produce structural gains:** **code modernization** (<b>leg</b>acy <b>sta</b>cks, <b>lang</b>uage <b>transl</b>ation, <b>depen</b>dency <b>upgr</b>ades; <b>met</b>ric: <b>Cla</b>ude-<b>assi</b>sted <b>comm</b>its / <b>tot</b>al), **new feature build** (<b>fu</b>ll <b>lo</b>op; <b>met</b>ric: PR <b>cyc</b>le <b>ti</b>me; <b>nee</b>ds <b>cle</b>ar <b>sco</b>pe <b>a</b>nd <b>a</b> <b>we</b>ll-<b>inve</b>sted CLAUDE.md), **code migration** (<b>frame</b>works, <b>clo</b>uds, <b>archite</b>ctures; <b>hi</b>gh <b>vol</b>ume, <b>l</b>ow <b>ambig</b>uity; <b>velo</b>city <b>visi</b>ble <b>i</b>n 2 <b>wee</b>ks).

**Four qualification criteria:** **Volume** (<b>rec</b>urs <b>eno</b>ugh <b>f</b>or 30 <b>da</b>ys <b>o</b>f <b>da</b>ta), **Complexity** (<b>re</b>al <b>leve</b>rage, <b>n</b>ot <b>ju</b>st <b>spe</b>ed), **Measurability** (<b>base</b>line <b>captu</b>rable **before Day 1**, <b>n</b>on-<b>negot</b>iable), **Developer readiness** (<b>will</b>ing <b>t</b>o <b>cha</b>nge <b>work</b>flow, <b>n</b>ot <b>ju</b>st <b>t</b>ry <b>a</b> <b>to</b>ol).

> <b>Hi</b>gh <b>compl</b>exity <b>b</b>ut <b>n</b>ot <b>measu</b>rable = <b>n</b>ot <b>a</b> <b>pil</b>ot <b>candi</b>date; <b>i</b>t'<b>s</b> <b>a</b> <b>ri</b>sk.

**Scenario (Arvana, 60 devs):** <b>Ja</b>va→<b>Spr</b>ing <b>Bo</b>ot <b>migra</b>tion (<b>n</b>ot <b>un</b>it <b>tes</b>ts <b>a</b>t 82% <b>cove</b>rage; <b>n</b>ot <b>bo</b>th) → <b>base</b>line **PR cycle time ticket-to-merge** (<b>n</b>ot <b>se</b>lf-<b>repo</b>rted <b>hou</b>rs; <b>n</b>ot <b>lin</b>es <b>o</b>f <b>co</b>de) → <b>coh</b>ort **8–10 devs who own the migration backlog**.

#### Delivery Methodology: Pilot design

- **Cohort = use case owners**, <b>n</b>ot <b>will</b>ing <b>enthus</b>iasts (<b>the</b>ir <b>da</b>ta <b>doe</b>sn'<b>t</b> <b>extrap</b>olate <b>o</b>r <b>surv</b>ive <b>a</b> CIO <b>read</b>out).
- <b>Scop</b>ing <b>ste</b>ps: <b>def</b>ine <b>t</b>he <b>u</b>se <b>ca</b>se <b>preci</b>sely ("<b>Ja</b>va→<b>Spr</b>ing <b>Bo</b>ot <b>migra</b>tion <b>o</b>f <b>t</b>he <b>au</b>th <b>serv</b>ice <b>mod</b>ule"); <b>pi</b>ck <b>coh</b>ort <b>b</b>y **ownership, not availability**; <b>s</b>et <b>dura</b>tion <b>f</b>or **≥ 2 full task cycles per developer** (25–30 <b>da</b>ys <b>f</b>or <b>mo</b>st <b>migra</b>tion <b>wo</b>rk); **lock scope before Day 1** (<b>n</b>ew <b>ide</b>as → <b>Pha</b>se 2).
- **Success criteria before Day 1:** <b>base</b>line <b>met</b>ric, **target threshold** ("25% <b>reduc</b>tion <b>i</b>n PR <b>cyc</b>le <b>ti</b>me" <b>i</b>s <b>a</b> <b>cla</b>im; "<b>impr</b>oved" <b>i</b>sn'<b>t</b>), <b>measur</b>ement <b>met</b>hod (<b>exis</b>ting <b>tool</b>ing > <b>se</b>lf-<b>rep</b>ort), <b>tar</b>get <b>da</b>te.
- <b>For</b>mat: "[<b>Met</b>ric] <b>wi</b>ll [<b>impr</b>ove/<b>decr</b>ease] <b>b</b>y [<b>thres</b>hold] <b>comp</b>ared <b>t</b>o <b>t</b>he <b>D</b>ay 1 <b>base</b>line <b>b</b>y [<b>da</b>te]."

> A <b>crite</b>rion <b>y</b>ou <b>c</b>an'<b>t</b> <b>meas</b>ure <b>bef</b>ore <b>D</b>ay 1 <b>i</b>s <b>a</b> <b>hypot</b>hesis, <b>n</b>ot <b>a</b> <b>commi</b>tment.

**Scenario (Kellner, C++→Rust):** <b>t</b>he **8 migration owners**; **PR cycle time with Day 1 baseline**; <b>m</b>id-<b>pil</b>ot <b>d</b>oc <b>proj</b>ect → **log for Phase 2, protect scope**.

#### Delivery Methodology: ROI measurement

- <b>T</b>he ROI <b>sto</b>ry <b>i</b>s <b>writ</b>ten <b>bef</b>ore <b>D</b>ay 1. <b>Reconst</b>ructed <b>basel</b>ines <b>a</b>re <b>conte</b>sted ("<b>a</b>n <b>estim</b>ated <b>base</b>line <b>i</b>s <b>a</b> <b>negoti</b>ation").
- <b>Usua</b>lly 2–3 <b>base</b>line <b>poi</b>nts: **PR cycle time** (<b>objec</b>tive), **self-reported hours on the task category** (<b>objec</b>tive-<b>i</b>sh), **developer NPS/satisfaction** (<b>direct</b>ional). <b>Capt</b>ure <b>a</b>ll <b>bef</b>ore <b>kick</b>off.

| <b>Cate</b>gory | <b>Exam</b>ples | <b>Sou</b>rce |
|---|---|---|
| <b>Devel</b>oper <b>produc</b>tivity | <b>Feat</b>ure <b>d</b>ev <b>ti</b>me, <b>protot</b>yping <b>velo</b>city, <b>sugge</b>stion <b>accep</b>tance <b>ra</b>te | PR <b>analy</b>tics, JIRA, <b>spri</b>nts |
| <b>Co</b>de <b>qual</b>ity | <b>Fir</b>st-<b>pa</b>ss <b>rev</b>iew <b>succ</b>ess, <b>secu</b>rity <b>f</b>ix <b>velo</b>city, <b>cove</b>rage <b>cha</b>nge | PR <b>revi</b>ews, <b>sta</b>tic <b>anal</b>ysis |
| <b>Usa</b>ge <b>a</b>nd <b>adop</b>tion | DAU/WAU, % <b>sti</b>ll <b>usi</b>ng <b>a</b>t 30 <b>da</b>ys, <b>hou</b>rs <b>i</b>n <b>to</b>ol | <b>Cla</b>ude <b>usa</b>ge <b>analy</b>tics |
| <b>Senti</b>ment <b>a</b>nd <b>cult</b>ure | <b>D</b>ev NPS, <b>qualit</b>ative <b>feed</b>back, <b>oth</b>er-<b>te</b>am <b>inte</b>rest | 3–5 <b>ques</b>tion <b>surv</b>eys |

**Closing the loop:** <b>lo</b>ck **one headline metric** (<b>migra</b>tion → PR <b>cyc</b>le <b>ti</b>me; <b>feat</b>ure <b>bui</b>ld → <b>sp</b>ec-<b>t</b>o-<b>work</b>ing-<b>co</b>de <b>ti</b>me) → <b>a</b>dd **one business translation** → <b>bui</b>ld <b>a</b> <b>o</b>ne-<b>pa</b>ge **Day 30 Scorecard** (<b>u</b>se <b>ca</b>se <b>sto</b>ry, <b>head</b>line <b>bef</b>ore/<b>aft</b>er, <b>suppo</b>rting <b>metr</b>ics, <b>cham</b>pion <b>anecd</b>otes, <b>prop</b>osed <b>D</b>ay 60 <b>go</b>al).

**Scenario (Voxfield):** <b>le</b>ad <b>wi</b>th **PR cycle time 8.2 → 5.4 days (−34%)** (<b>n</b>ot <b>satisf</b>action, <b>n</b>ot +55% <b>lin</b>es); <b>trans</b>late <b>a</b>s **"features in 5.4 days that took 8.2, ~35% roadmap acceleration for this use case"** (<b>n</b>ot "34% <b>mo</b>re <b>produ</b>ctive", <b>n</b>ot "<b>transf</b>orming <b>cult</b>ure"); <b>ne</b>xt 30 <b>da</b>ys → **expand same use case to 20 devs + one new use case with its own baseline**.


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

### From the prep courses

#### Claude Platform 101: What managed agents are

**Claude Managed Agents** = APIs <b>t</b>o <b>bui</b>ld <b>a</b>nd <b>dep</b>loy <b>age</b>nts <b>a</b>t <b>sca</b>le; <b>t</b>he <b>age</b>nt <b>lo</b>op **hosted by Anthropic** <b>i</b>n <b>a</b>n <b>isol</b>ated <b>conta</b>iner (<b>fi</b>le <b>sys</b>tem, <b>ba</b>sh, <b>w</b>eb <b>sea</b>rch). <b>H</b>as <b>i</b>ts <b>o</b>wn <b>Cons</b>ole <b>sect</b>ion.

<b>Buil</b>ding <b>blo</b>cks: **Agents** (<b>too</b>ls, <b>pers</b>ona, <b>capabi</b>lities), **Sessions** (<b>ru</b>ns <b>fir</b>ed <b>fr</b>om <b>yo</b>ur <b>a</b>pp), **Environments** (<b>sand</b>box <b>pack</b>ages + <b>netw</b>ork <b>cont</b>rols), **Tools** (<b>in</b>cl. <b>cus</b>tom <b>too</b>ls <b>r</b>un <b>b</b>y <b>yo</b>ur <b>ba</b>ck <b>e</b>nd), **MCP**, **Memory** <b>sto</b>re, **Outcomes** (<b>rubr</b>ics + <b>grad</b>ers), **Multi-agent coordination**.

<b>Exam</b>ples:
1. *<b>Kan</b>ban <b>boa</b>rd:* <b>mov</b>ing <b>a</b> <b>tic</b>ket <b>sta</b>rts <b>a</b> <b>sess</b>ion; <b>enviro</b>nment <b>h</b>as <b>Light</b>house/<b>Puppe</b>teer; <b>re</b>po <b>moun</b>ted; <b>rub</b>ric (<b>Light</b>house > 90, <b>n</b>o <b>ren</b>der-<b>bloc</b>king, <b>la</b>zy <b>ima</b>ges). A **separate grader in its own context window** <b>che</b>cks <b>out</b>put; <b>Cla</b>ude <b>fix</b>es <b>a</b>nd <b>resub</b>mits (<b>sco</b>re → 96). <b>Para</b>llel <b>tick</b>ets = <b>para</b>llel <b>sess</b>ions/<b>conta</b>iners. <b>To</b>ol <b>cal</b>ls <b>str</b>eam <b>li</b>ve <b>v</b>ia <b>t</b>he **event stream**.
2. *<b>Recur</b>ring <b>rese</b>arch <b>age</b>nt:* <b>w</b>eb <b>sea</b>rch <b>f</b>or SaaS <b>pric</b>ing, <b>Pyt</b>hon <b>co</b>st <b>anal</b>ysis <b>i</b>n <b>sand</b>box, <b>Exc</b>el <b>Ski</b>ll, <b>Sla</b>ck + <b>Asa</b>na <b>v</b>ia MCP, **memory store** <b>re</b>ad <b>bef</b>ore / <b>writ</b>ten <b>aft</b>er <b>s</b>o <b>repo</b>rts <b>sh</b>ow <b>del</b>tas.
3. *<b>Inci</b>dent <b>resp</b>onse:* <b>ale</b>rt <b>payl</b>oad → <b>sess</b>ion; <b>cus</b>tom <b>to</b>ol <b>cal</b>ls <b>r</b>un <b>b</b>y <b>yo</b>ur <b>ba</b>ck <b>e</b>nd; **coordinator** <b>deleg</b>ates <b>t</b>o <b>thr</b>ee <b>specia</b>lists (<b>o</b>wn <b>cont</b>ext <b>wind</b>ows, <b>sha</b>red <b>fi</b>le <b>sys</b>tem), <b>synthe</b>sizes; **permission policy** <b>hol</b>ds <b>t</b>he <b>Sla</b>ck <b>po</b>st <b>f</b>or <b>hum</b>an <b>appr</b>oval; <b>mem</b>ory <b>spo</b>ts <b>rep</b>eat <b>incid</b>ents.

#### Claude Platform 101: Building your first managed agent

<b>U</b>se <b>wh</b>en <b>t</b>he <b>lo</b>op <b>wou</b>ld <b>r</b>un <b>ve</b>ry <b>lo</b>ng (<b>minu</b>tes/<b>hou</b>rs), <b>acr</b>oss <b>ma</b>ny <b>too</b>ls, <b>wi</b>th <b>sta</b>te, <b>fil</b>es <b>a</b>nd <b>res</b>ume-<b>aft</b>er-<b>fail</b>ure. <b>Enab</b>led <b>b</b>y <b>defa</b>ult <b>f</b>or <b>eve</b>ry API <b>acco</b>unt.

<b>Fo</b>ur <b>primi</b>tives, <b>i</b>n <b>ord</b>er:
1. **Agent** – <b>mod</b>el, <b>sys</b>tem <b>pro</b>mpt, <b>tool</b>set (<b>reus</b>able). <b>Bund</b>led <b>tool</b>set: `{"type": "agent_toolset_20260401", "default_config": {"enabled": True}}` (<b>fi</b>le, <b>ba</b>sh, <b>w</b>eb).
2. **Environment** – <b>clo</b>ud <b>o</b>r <b>se</b>lf-<b>hos</b>ted; <b>netwo</b>rking `limited` (<b>on</b>ly `allowed_hosts`) <b>o</b>r `unrestricted` (<b>on</b>ly <b>i</b>f <b>hos</b>ts <b>c</b>an'<b>t</b> <b>b</b>e <b>lis</b>ted <b>i</b>n <b>adva</b>nce). <b>Ea</b>ch <b>sess</b>ion <b>ge</b>ts <b>i</b>ts <b>o</b>wn <b>sand</b>box.
3. **Session** – <b>o</b>ne <b>r</b>un <b>o</b>f <b>a</b>n <b>age</b>nt <b>i</b>n <b>a</b>n <b>enviro</b>nment; <b>t</b>he <b>un</b>it <b>o</b>f <b>wo</b>rk.
4. **Events** – <b>every</b>thing <b>i</b>n <b>a</b>nd <b>o</b>ut.

```python
agent = client.beta.agents.create(name=..., model=..., system=..., tools=[toolset])
env = client.beta.environments.create(name=..., config={"type": "cloud", "networking": {"type": "limited"}})
session = client.beta.sessions.create(agent=agent.id, environment_id=env.id, title=...)
with client.beta.sessions.events.stream(session_id=session.id) as stream:   # open FIRST
    client.beta.sessions.events.send(session_id=session.id, events=[{"type": "user.message", "content": [...]}])
    for event in stream: ...  # agent.message, agent.tool_use, session.status_idle
```

- **Open the stream before sending the kickoff**; <b>i</b>t <b>on</b>ly <b>deli</b>vers <b>eve</b>nts <b>aft</b>er <b>i</b>t <b>ope</b>ns.
- `session.status_idle` = <b>stop</b>ped, <b>wait</b>ing. <b>Che</b>ck `event.stop_reason.type`: `end_turn` (<b>fini</b>shed <b>o</b>r <b>interr</b>upted) <b>v</b>s `requires_action` (<b>a</b> <b>to</b>ol <b>ca</b>ll <b>nee</b>ds <b>yo</b>ur <b>ans</b>wer).
- <b>Eve</b>nt <b>hist</b>ory <b>i</b>s <b>sto</b>red <b>ser</b>ver-<b>si</b>de: <b>o</b>n <b>disco</b>nnect, <b>op</b>en <b>a</b> <b>n</b>ew <b>str</b>eam, <b>li</b>st <b>pa</b>st <b>eve</b>nts, <b>sk</b>ip <b>dupli</b>cates.
- <b>Tra</b>de: <b>y</b>ou <b>dele</b>gate <b>lo</b>op, <b>sand</b>box <b>a</b>nd <b>resuma</b>bility; <b>y</b>ou <b>cons</b>ume <b>eve</b>nts. <b>Man</b>ual <b>lo</b>op = <b>fu</b>ll <b>cont</b>rol.
- <b>Exam</b>ple: <b>fi</b>le-<b>sha</b>re <b>clea</b>nup (<b>so</b>rt <b>thous</b>ands <b>o</b>f <b>fil</b>es, <b>arch</b>ive <b>dup</b>es/<b>ze</b>ro-<b>by</b>te, <b>fl</b>ag <b>uncer</b>tain <b>on</b>es).

#### Product Foundations: Platform options: seven deployment paths

<b>Pat</b>hs: **Claude.ai Teams, Claude.ai Enterprise, Amazon Bedrock, Google Cloud Vertex AI, Microsoft Azure AI Foundry, Anthropic API, Anthropic Console.**

| <b>Cate</b>gory | <b>Wh</b>at <b>y</b>ou <b>g</b>et | <b>Cho</b>ose <b>wh</b>en |
|---|---|---|
| <b>Cla</b>ude-<b>mana</b>ged (<b>Tea</b>ms, <b>Enter</b>prise) | <b>Fu</b>ll <b>feat</b>ures <b>in</b>cl. <b>w</b>eb + <b>mob</b>ile, <b>cent</b>ral <b>bill</b>ing, <b>n</b>o <b>inf</b>ra | **Default** <b>unl</b>ess <b>somet</b>hing <b>rul</b>es <b>i</b>t <b>o</b>ut; <b>fast</b>est <b>val</b>ue |
| <b>Clo</b>ud-<b>nat</b>ive (<b>Bedr</b>ock, <b>Ver</b>tex, <b>Foun</b>dry) | <b>Thro</b>ugh <b>cli</b>ent'<b>s</b> <b>clo</b>ud: IAM, <b>regi</b>onal <b>da</b>ta <b>cont</b>rols, <b>clo</b>ud <b>bill</b>ing. **No Claude.ai web surface, no managed settings, no Compliance API** | <b>Exis</b>ting <b>clo</b>ud <b>commi</b>tment <b>o</b>r <b>resid</b>ency <b>ru</b>le <b>requi</b>ring <b>a</b> <b>reg</b>ion <b>th</b>ey <b>cont</b>rol. <b>Fl</b>ag <b>t</b>he <b>gover</b>nance <b>g</b>ap |
| API / <b>Cons</b>ole | API <b>k</b>ey, <b>p</b>ay-<b>a</b>s-<b>y</b>ou-<b>g</b>o, <b>n</b>o <b>enter</b>prise <b>cont</b>rols | <b>Sin</b>gle <b>d</b>ev <b>o</b>r <b>proto</b>type <b>on</b>ly; <b>na</b>me <b>i</b>t <b>t</b>o <b>ru</b>le <b>i</b>t <b>o</b>ut <b>f</b>or <b>gove</b>rned <b>roll</b>outs |

**Picker order:** <b>clo</b>ud <b>post</b>ure (<b>mu</b>st <b>proce</b>ssing <b>st</b>ay <b>i</b>n <b>a</b> <b>reg</b>ion <b>th</b>ey <b>cont</b>rol? AWS/GCP/<b>Azu</b>re/<b>n</b>o) → <b>gover</b>nance (SSO, <b>aud</b>it <b>lo</b>gs, <b>mana</b>ged <b>sett</b>ings, <b>Compl</b>iance API?) → <b>sco</b>pe (<b>te</b>am/<b>o</b>rg <b>v</b>s <b>sin</b>gle <b>d</b>ev).

**Teams vs Enterprise:** <b>Enter</b>prise <b>i</b>s <b>t</b>he **controls tier**, <b>n</b>ot "<b>mo</b>re <b>sea</b>ts". <b>Tea</b>ms = <b>usa</b>ge + <b>p</b>er-<b>se</b>at <b>f</b>ee, <b>te</b>am <b>manag</b>ement, <b>bas</b>ic SSO (<b>star</b>ter). <b>Enter</b>prise = **SSO with domain capture, SCIM, RBAC, Compliance API, managed policy settings**. <b>Ask</b>ed <b>abo</b>ut <b>aud</b>it <b>lo</b>gs/<b>mana</b>ged <b>sett</b>ings → <b>Enter</b>prise. <b>Mo</b>st GSI <b>activa</b>tions → <b>Enter</b>prise.

**LLM Gateway:** <b>middl</b>eware <b>rout</b>ing <b>mod</b>el <b>cal</b>ls <b>thro</b>ugh <b>corpo</b>rate <b>netw</b>ork <b>cont</b>rols (<b>logg</b>ing, <b>filte</b>ring, <b>pol</b>icy, <b>cent</b>ral <b>au</b>th, <b>usa</b>ge <b>trac</b>king, <b>ra</b>te <b>limi</b>ting); <b>c</b>an <b>s</b>it <b>betw</b>een <b>Cla</b>ude <b>Co</b>de <b>a</b>nd <b>a</b>ny <b>clo</b>ud <b>prov</b>ider.

> <b>Clo</b>ud-<b>nat</b>ive <b>rout</b>ing <b>satis</b>fies <b>a</b>n **existing commitment**, <b>n</b>ot <b>a</b> <b>secu</b>rity <b>requir</b>ement. <b>T</b>he <b>gover</b>nance <b>g</b>ap <b>v</b>s <b>Enter</b>prise <b>i</b>s <b>re</b>al; <b>fl</b>ag <b>i</b>t.

**Seat types (usage-based model):**
- **Standard** = <b>ch</b>at <b>on</b>ly, **no Claude Code** (<b>mo</b>st <b>com</b>mon <b>mism</b>atch: "<b>w</b>e <b>ha</b>ve <b>Cla</b>ude" ≠ <b>de</b>vs <b>c</b>an <b>r</b>un <b>Cla</b>ude <b>Co</b>de).
- **Chat + Code** = <b>mini</b>mum <b>f</b>or <b>Cla</b>ude <b>Co</b>de.
- **Claude Enterprise** = <b>Cla</b>ude <b>Co</b>de + <b>a</b>ll <b>cont</b>rols + <b>Compl</b>iance API.
- <b>Conf</b>irm <b>se</b>at <b>ty</b>pe <b>bef</b>ore <b>kick</b>off (<b>misma</b>tches <b>del</b>ay <b>activa</b>tions). <b>Leg</b>acy <b>se</b>at-<b>bas</b>ed <b>pla</b>ns <b>u</b>se **Standard / Premium** <b>nam</b>es <b>inst</b>ead.

**Scenario:** AWS-<b>hea</b>vy <b>finan</b>cial <b>fi</b>rm, <b>proce</b>ssing <b>mu</b>st <b>st</b>ay <b>i</b>n <b>appr</b>oved AWS <b>regi</b>ons, <b>devi</b>ces <b>mana</b>ged <b>b</b>y <b>Int</b>une, 200 <b>de</b>vs → **Amazon Bedrock + LLM Gateway** (B). <b>Enter</b>prise (SaaS) <b>c</b>an'<b>t</b> <b>guara</b>ntee <b>t</b>he <b>cli</b>ent <b>cont</b>rols <b>t</b>he <b>proce</b>ssing <b>reg</b>ion; <b>sta</b>te <b>t</b>he <b>tra</b>de-<b>o</b>ff (<b>n</b>o <b>w</b>eb <b>surf</b>ace, <b>n</b>o <b>Enter</b>prise <b>adm</b>in <b>feat</b>ures). **Intune is about distributing to endpoints, not the deployment-architecture decision.**

#### Deployment Architecture: Deployment decision framework

**Why it's hard to reverse:** <b>t</b>he <b>pa</b>th <b>deci</b>des <b>bill</b>ing, <b>au</b>th, <b>whe</b>re <b>usa</b>ge <b>da</b>ta <b>lan</b>ds <b>a</b>nd <b>whi</b>ch <b>feat</b>ures <b>exi</b>st. <b>Procur</b>ement <b>sig</b>ns <b>agai</b>nst <b>t</b>he <b>bill</b>ing <b>rou</b>te, <b>secu</b>rity <b>revi</b>ews <b>t</b>he <b>au</b>th <b>mod</b>el, <b>fina</b>nce <b>bui</b>lds <b>charg</b>eback <b>o</b>n <b>t</b>he <b>co</b>st <b>surf</b>ace. <b>Rever</b>sing <b>mea</b>ns <b>redo</b>ing <b>a</b>ll <b>thr</b>ee, <b>s</b>o <b>dec</b>ide <b>i</b>n **pre-kickoff (Day −14 to Day 0)** <b>wi</b>th <b>t</b>he <b>secu</b>rity <b>questio</b>nnaire. <b>Tre</b>at <b>i</b>t <b>a</b>s <b>a</b> <b>o</b>ne-<b>w</b>ay <b>do</b>or.

> <b>Work</b>ing <b>ru</b>le: <b>t</b>he <b>cli</b>ent'<b>s</b> **cloud commitments and compliance posture** <b>pi</b>ck <b>t</b>he <b>pa</b>th. <b>Surf</b>ace <b>th</b>em <b>bef</b>ore <b>t</b>he <b>cli</b>ent <b>pic</b>ks <b>b</b>y <b>defa</b>ult.

| <b>Pa</b>th | <b>Bill</b>ing | <b>Au</b>th / <b>aud</b>it / <b>co</b>st | <b>Not</b>es |
|---|---|---|---|
| **Claude for Enterprise (direct)** — <b>recomm</b>ended <b>defa</b>ult | <b>Se</b>at-<b>bas</b>ed <b>cont</b>ract | <b>Cla</b>ude.<b>a</b>i SSO + <b>dom</b>ain <b>capt</b>ure, RBAC, <b>mana</b>ged <b>pol</b>icy <b>sett</b>ings, <b>Compl</b>iance API; <b>usa</b>ge <b>dashb</b>oard | **Only** <b>pa</b>th <b>bund</b>ling <b>Cla</b>ude <b>o</b>n <b>t</b>he <b>w</b>eb; **only** <b>pa</b>th <b>elig</b>ible <b>f</b>or **ZDR** |
| **Amazon Bedrock** | PAYG <b>v</b>ia AWS (<b>bur</b>ns <b>do</b>wn <b>commit</b>ments) | IAM <b>o</b>r <b>Bedr</b>ock API <b>ke</b>ys; CloudTrail; <b>Co</b>st <b>Expl</b>orer; <b>Bedr</b>ock <b>Guard</b>rails <b>f</b>or <b>filte</b>ring | <b>Traf</b>fic <b>sta</b>ys <b>i</b>n <b>cli</b>ent'<b>s</b> AWS <b>acco</b>unt; <b>cli</b>ent <b>enab</b>les <b>mod</b>els <b>p</b>er <b>acco</b>unt <b>a</b>nd <b>reg</b>ion |
| **Google Vertex AI** | <b>V</b>ia GCP | GCP <b>creden</b>tials / ADC, IAM, <b>Clo</b>ud <b>Aud</b>it <b>Lo</b>gs | <b>Mod</b>el <b>Gar</b>den <b>acc</b>ess <b>p</b>er <b>proj</b>ect, **24–48 h approval**; <b>glo</b>bal, <b>mul</b>ti-<b>reg</b>ion <b>a</b>nd <b>regi</b>onal <b>endpo</b>ints |
| **Microsoft Foundry** | <b>V</b>ia <b>Azu</b>re | API <b>k</b>ey <b>o</b>r <b>Ent</b>ra ID, RBAC, <b>Azu</b>re <b>Moni</b>tor | <b>Cli</b>ent <b>provi</b>sions <b>mod</b>el <b>deploy</b>ments <b>i</b>n <b>t</b>he <b>por</b>tal; **requests route to Anthropic-operated infrastructure** (<b>unl</b>ike <b>Bedr</b>ock/<b>Ver</b>tex) |

**Four decision drivers, in order:**
1. **Cloud commitments**: AWS EDP, GCP CUD, <b>Azu</b>re MACC = <b>stron</b>gest <b>pu</b>ll <b>t</b>o <b>th</b>at <b>clo</b>ud (<b>a</b>sk <b>procur</b>ement, <b>n</b>ot <b>ju</b>st IT).
2. **Buying route**: <b>n</b>ew <b>Anthr</b>opic <b>se</b>at <b>cont</b>ract <b>v</b>s PAYG <b>thro</b>ugh <b>a</b>n <b>exis</b>ting <b>market</b>place <b>ven</b>dor (<b>da</b>ys <b>v</b>s <b>mon</b>ths).
3. **Compliance posture**: ZDR → <b>Enter</b>prise <b>dir</b>ect <b>on</b>ly; <b>traf</b>fic <b>mu</b>st <b>st</b>ay <b>i</b>n <b>o</b>wn <b>tena</b>ncy/<b>regi</b>ons → <b>Bedr</b>ock <b>o</b>r <b>Ver</b>tex.
4. **Who manages users and budgets**: <b>Enter</b>prise <b>h</b>as <b>se</b>at <b>manag</b>ement, <b>mana</b>ged <b>sett</b>ings <b>a</b>nd <b>a</b> <b>dashb</b>oard <b>bui</b>lt <b>i</b>n; <b>clo</b>ud <b>pat</b>hs <b>bui</b>ld <b>i</b>t <b>fr</b>om IAM + <b>co</b>st <b>tool</b>ing <b>o</b>r <b>a</b>n LLM <b>gate</b>way.

**Name the trade-off.** <b>Clo</b>ud <b>pat</b>hs: <b>yo</b>ur <b>perim</b>eter <b>a</b>nd <b>tool</b>ing, <b>b</b>ut <b>n</b>o <b>w</b>eb <b>surf</b>ace, <b>n</b>o ZDR, <b>so</b>me <b>capab</b>ility <b>ga</b>ps, <b>a</b>nd <b>y</b>ou <b>mu</b>st **pin model versions** (<b>unpi</b>nned <b>alia</b>ses <b>c</b>an <b>l</b>ag <b>o</b>r <b>poi</b>nt <b>a</b>t <b>mod</b>els <b>n</b>ot <b>enab</b>led) <b>a</b>nd **build the usage dashboard** (<b>Co</b>st <b>Expl</b>orer, GCP <b>Bill</b>ing, <b>Azu</b>re <b>Co</b>st <b>Manag</b>ement, <b>o</b>r <b>a</b> <b>gate</b>way). <b>Enter</b>prise: <b>t</b>he <b>fu</b>ll <b>surf</b>ace, <b>b</b>ut <b>a</b> <b>n</b>ew <b>ven</b>dor, <b>se</b>at <b>pric</b>ing, <b>a</b>nd <b>traf</b>fic <b>t</b>o <b>Anthr</b>opic'<b>s</b> <b>plat</b>form.

**Pre-kickoff blockers by path:**
- <b>Enter</b>prise: SSO + <b>dom</b>ain <b>capt</b>ure <b>wi</b>th <b>t</b>he IdP <b>te</b>am, <b>se</b>at <b>li</b>st <b>a</b>nd <b>rol</b>es, <b>mana</b>ged <b>sett</b>ings, ZDR <b>requ</b>est <b>t</b>o <b>t</b>he <b>acco</b>unt <b>te</b>am (<b>confi</b>rmed <b>p</b>er <b>o</b>rg).
- <b>Bedr</b>ock: <b>u</b>se-<b>ca</b>se <b>fo</b>rm <b>p</b>er AWS <b>acco</b>unt (<b>acc</b>ess <b>immed</b>iate), IAM <b>pol</b>icy <b>f</b>or <b>invoc</b>ation <b>a</b>nd <b>infer</b>ence <b>prof</b>iles, <b>ena</b>ble <b>mod</b>els <b>i</b>n <b>tar</b>get <b>regi</b>ons, <b>p</b>in <b>mod</b>el IDs.
- <b>Ver</b>tex: <b>ena</b>ble <b>Ver</b>tex AI API, <b>requ</b>est <b>Mod</b>el <b>Gar</b>den <b>acc</b>ess **on Day 1** (24–48 <b>h</b>), <b>conf</b>irm <b>regi</b>onal <b>quo</b>ta, <b>p</b>in <b>mod</b>el IDs.
- <b>Foun</b>dry: <b>provi</b>sion <b>reso</b>urce, <b>cre</b>ate <b>deploy</b>ments <b>wi</b>th **fixed versions** (<b>n</b>ot <b>au</b>to-<b>upd</b>ate), <b>agr</b>ee <b>Ent</b>ra <b>rol</b>es <b>o</b>r <b>k</b>ey <b>hand</b>ling, <b>p</b>in <b>deplo</b>yment <b>nam</b>es.

**Scenario (Meridian Capital, 800 devs), my picks:** <b>disco</b>very = **cloud commitments and buying route** <b>fir</b>st; <b>wi</b>th <b>a</b>n <b>unbu</b>rned 3-<b>ye</b>ar AWS EDP → **Bedrock, conditional on the security review**; "ZDR <b>o</b>n <b>Bedr</b>ock?" → **No: ZDR is Enterprise-direct; on Bedrock retention follows AWS policies they control**; "<b>wh</b>at <b>d</b>o <b>w</b>e <b>gi</b>ve <b>u</b>p?" → **name the parity gaps** (<b>n</b>o <b>w</b>eb <b>surf</b>ace, <b>n</b>o <b>Anthr</b>opic ZDR, <b>n</b>o WebSearch, <b>cli</b>ent <b>ow</b>ns <b>vers</b>ion <b>pinn</b>ing) <b>a</b>nd <b>off</b>er <b>a</b> <b>g</b>ap <b>me</b>mo.

**Course artifact:** <b>a</b> *<b>Deplo</b>yment <b>Deci</b>sion <b>D</b>oc* <b>bui</b>lt <b>acr</b>oss <b>t</b>he <b>fi</b>ve <b>less</b>ons (<b>cli</b>ent <b>prof</b>ile + <b>pa</b>th, <b>g</b>ap <b>me</b>mo, <b>netw</b>ork <b>post</b>ure, <b>gate</b>way <b>des</b>ign, <b>compl</b>iance <b>post</b>ure).

#### Deployment Architecture: Feature parity gaps

<b>Eve</b>ry <b>g</b>ap <b>ge</b>ts <b>disco</b>vered; <b>t</b>he <b>ques</b>tion <b>i</b>s <b>b</b>y <b>wh</b>om <b>a</b>nd <b>wh</b>en. <b>Typi</b>cal 30-<b>d</b>ay <b>patt</b>ern: <b>we</b>ek 1 <b>a</b> <b>cham</b>pion <b>as</b>ks <b>whe</b>re <b>a</b> <b>feat</b>ure <b>we</b>nt; <b>we</b>ek 2 <b>t</b>he CoE <b>as</b>ks <b>w</b>hy <b>t</b>he <b>dashb</b>oard <b>i</b>s <b>emp</b>ty; <b>D</b>ay 30 <b>t</b>he <b>ga</b>ps <b>rep</b>ort <b>eit</b>her <b>hol</b>ds <b>kno</b>wn <b>ite</b>ms <b>o</b>r <b>surpr</b>ises <b>wi</b>th <b>yo</b>ur <b>na</b>me <b>o</b>n <b>th</b>em.

> A <b>g</b>ap <b>flag</b>ged <b>a</b>t <b>cont</b>ract <b>ti</b>me <b>i</b>s <b>consu</b>lting. <b>T</b>he <b>sa</b>me <b>g</b>ap <b>fou</b>nd <b>i</b>n <b>we</b>ek <b>thr</b>ee <b>i</b>s <b>a</b> <b>def</b>ect <b>wi</b>th <b>yo</b>ur <b>na</b>me <b>o</b>n <b>i</b>t.

| <b>G</b>ap | <b>Pa</b>th |
|---|---|
| **WebSearch unavailable** → <b>sco</b>pe <b>a</b>n <b>appr</b>oved MCP <b>altern</b>ative <b>i</b>n <b>p</b>re-<b>kick</b>off | <b>Bedr</b>ock |
| **No bundled Claude on the web** (<b>on</b>ly <b>Tea</b>ms/<b>Enter</b>prise <b>dir</b>ect <b>ha</b>ve <b>i</b>t) | <b>A</b>ll <b>clo</b>ud <b>pat</b>hs |
| **Anthropic ZDR doesn't apply**; <b>reten</b>tion <b>foll</b>ows <b>prov</b>ider <b>pol</b>icy ("<b>diffe</b>rent <b>cont</b>rol, <b>n</b>ot <b>abs</b>ent <b>cont</b>rol") | <b>A</b>ll <b>clo</b>ud <b>pat</b>hs |
| **Model versions are the client's job**: <b>alia</b>ses <b>li</b>ke `sonnet` <b>m</b>ay <b>l</b>ag <b>o</b>r <b>poi</b>nt <b>a</b>t <b>unena</b>bled <b>mod</b>els; <b>backg</b>round <b>tas</b>ks <b>defa</b>ult <b>t</b>o <b>t</b>he <b>prim</b>ary <b>mod</b>el, <b>n</b>ot <b>a</b> <b>chea</b>per <b>Hai</b>ku-<b>cla</b>ss <b>o</b>ne | <b>A</b>ll <b>clo</b>ud <b>pat</b>hs |
| **Telemetry off by default**: <b>Anthr</b>opic <b>metr</b>ics, <b>err</b>or <b>repor</b>ting <b>a</b>nd `/feedback` <b>disa</b>bled (<b>feed</b>back <b>wri</b>tes <b>a</b> <b>loc</b>al <b>bun</b>dle); <b>adop</b>tion <b>metr</b>ics <b>ne</b>ed OTel <b>o</b>r <b>a</b> <b>gate</b>way | <b>A</b>ll <b>clo</b>ud <b>pat</b>hs |
| **Vertex specifics**: 24–48 <b>h</b> <b>Mod</b>el <b>Gar</b>den <b>appr</b>oval; **MCP tool search off by default** (<b>ena</b>ble <b>i</b>t <b>o</b>r <b>lar</b>ge <b>to</b>ol <b>cata</b>logs <b>lo</b>ad <b>upfr</b>ont); <b>pro</b>mpt <b>cach</b>ing <b>availa</b>bility <b>var</b>ies <b>b</b>y <b>reg</b>ion (<b>Ver</b>tex <b>a</b>nd <b>Bedr</b>ock) — <b>ze</b>ro <b>cac</b>he <b>cou</b>nts → <b>che</b>ck <b>reg</b>ion | <b>Ver</b>tex |

**Gap memo:** <b>o</b>ne <b>pa</b>ge, <b>n</b>ot <b>a</b> <b>ri</b>sk <b>regi</b>ster. <b>Ea</b>ch <b>li</b>ne: **name the gap → place the moment** (<b>whi</b>ch <b>we</b>ek/<b>per</b>son/<b>meet</b>ing) **→ lead with the mitigation**.

**Scenario (Northgate, Bedrock), my picks:** CTO <b>wan</b>ts <b>t</b>o <b>tr</b>im <b>t</b>he <b>me</b>mo → **keep every line, reframed as mitigations, offer to walk security through it**; "WebSearch <b>bro</b>ken?" → **reply with the memo line and the approved MCP alternative** (<b>n</b>ot <b>a</b> <b>supp</b>ort <b>tic</b>ket; <b>n</b>ot <b>pers</b>onal <b>cla</b>ude.<b>a</b>i <b>acco</b>unts); "<b>whe</b>re'<b>s</b> <b>o</b>ur <b>usa</b>ge <b>da</b>ta?" → **explain telemetry is off by default; data lives in their stack (OTel, Cost Explorer, or the gateway).**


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
