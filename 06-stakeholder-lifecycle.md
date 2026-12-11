# Domain 6: Stakeholder Communication and Lifecycle Management (7%)

> **Reading note.** <b>Th</b>is <b>fi</b>le <b>i</b>s <b>se</b>lf-<b>conta</b>ined. <b>Abbrevi</b>ations <b>a</b>re <b>spel</b>led <b>o</b>ut <b>o</b>n <b>fir</b>st <b>u</b>se <b>a</b>nd <b>lis</b>ted <b>i</b>n <b>t</b>he [<b>glos</b>sary](00-abbreviations-glossary.md).

> **About 4 of the 60 scored items.** <b>Do</b>wn <b>fr</b>om 14% <b>bef</b>ore <b>Dece</b>mber 7, 2026.
>
> <b>Tes</b>ts <b>whet</b>her <b>y</b>ou <b>c</b>an <b>sp</b>ot <b>prom</b>ises <b>a</b>n <b>archit</b>ecture <b>c</b>an'<b>t</b> <b>ke</b>ep, <b>wri</b>te <b>hon</b>est <b>deci</b>sion <b>reco</b>rds, <b>a</b>nd <b>ha</b>nd <b>a</b> <b>sys</b>tem <b>ov</b>er <b>t</b>o <b>opera</b>tions <b>with</b>out <b>miss</b>ing <b>pie</b>ces.

## Table of contents

- [<b>Ex</b>am <b>ski</b>lls](06-stakeholder-lifecycle.md#exam-skills)
- [6.1 <b>Unsuppo</b>rtable <b>commit</b>ments <b>i</b>n <b>requir</b>ements <b>a</b>nd SLAs](06-stakeholder-lifecycle.md#61-unsupportable-commitments-in-requirements-and-slas)
- [6.2 <b>Archit</b>ecture <b>deci</b>sion <b>reco</b>rds](06-stakeholder-lifecycle.md#62-architecture-decision-records)
- [6.3 <b>Operat</b>ional <b>hand</b>off <b>comple</b>teness](06-stakeholder-lifecycle.md#63-operational-handoff-completeness)
- [<b>Gotc</b>has <b>a</b>nd <b>ex</b>am <b>tra</b>ps](06-stakeholder-lifecycle.md#gotchas-and-exam-traps)
- [<b>Qui</b>ck-<b>rec</b>all <b>summ</b>ary](06-stakeholder-lifecycle.md#quick-recall-summary)

## Exam skills

> <b>Summa</b>rized <b>fr</b>om <b>t</b>he <b>offi</b>cial CCAR-P <b>ex</b>am <b>gui</b>de <b>v</b>1.1 (<b>effec</b>tive <b>Dece</b>mber 7, 2026).

- **6.1** <b>Fi</b>nd <b>commit</b>ments <b>i</b>n <b>disco</b>very <b>not</b>es <b>o</b>r <b>dra</b>ft <b>Serv</b>ice <b>Lev</b>el <b>Agree</b>ments (SLAs) <b>th</b>at <b>t</b>he <b>prop</b>osed <b>archit</b>ecture **can't meet**; <b>spec</b>ify <b>t</b>he <b>clarifi</b>cation <b>o</b>r <b>archite</b>ctural <b>cha</b>nge.
- **6.2** <b>Rev</b>iew <b>a</b> <b>dra</b>ft <b>Archit</b>ecture <b>Deci</b>sion <b>Rec</b>ord (ADR) <b>f</b>or <b>a</b>n **ignored stakeholder constraint**; <b>rev</b>ise <b>i</b>t <b>t</b>o <b>sta</b>te <b>t</b>he <b>tra</b>de-<b>o</b>ff <b>a</b>nd <b>resi</b>dual <b>ri</b>sk **without overstating certainty about model behavior**.
- **6.3** <b>Fi</b>nd <b>t</b>he <b>miss</b>ing **assumption, dependency or runbook item** <b>i</b>n <b>a</b> <b>hand</b>off <b>pack</b>age <b>th</b>at <b>wou</b>ld <b>blo</b>ck <b>opera</b>tions; <b>spec</b>ify <b>t</b>he <b>documen</b>tation <b>th</b>at <b>fil</b>ls <b>i</b>t.

---

## 6.1 Unsupportable commitments in requirements and SLAs

**What it is.** <b>Disco</b>very <b>not</b>es <b>a</b>nd <b>dra</b>ft SLAs <b>oft</b>en <b>prom</b>ise <b>thi</b>ngs <b>a</b> <b>probabi</b>listic <b>sys</b>tem <b>o</b>r <b>a</b> <b>giv</b>en <b>archit</b>ecture <b>c</b>an'<b>t</b> <b>guara</b>ntee. <b>Sp</b>ot <b>th</b>em <b>bef</b>ore <b>th</b>ey'<b>r</b>e <b>sig</b>ned.

| <b>Unsuppo</b>rtable <b>commi</b>tment | <b>W</b>hy | <b>F</b>ix |
|---|---|---|
| "100% <b>accu</b>rate <b>answ</b>ers" | <b>Mod</b>el <b>outp</b>uts <b>a</b>re <b>probabi</b>listic | <b>Com</b>mit <b>t</b>o <b>a</b> <b>meas</b>ured <b>accu</b>racy <b>o</b>n <b>a</b> <b>defi</b>ned <b>ev</b>al <b>s</b>et + <b>hum</b>an <b>rev</b>iew <b>f</b>or <b>hi</b>gh-<b>sta</b>kes <b>cas</b>es |
| "<b>Nev</b>er <b>halluc</b>inates" | <b>C</b>an'<b>t</b> <b>b</b>e <b>guara</b>nteed | <b>Ground</b>edness <b>targ</b>ets, <b>citat</b>ions, "<b>n</b>ot <b>fou</b>nd" <b>beha</b>vior, <b>monit</b>oring |
| "<b>Ident</b>ical <b>out</b>put <b>eve</b>ry <b>ti</b>me" | <b>N</b>on-<b>determi</b>nistic <b>gener</b>ation | <b>Struc</b>tured <b>out</b>put <b>f</b>or <b>sha</b>pe; <b>toler</b>ance <b>f</b>or <b>word</b>ing |
| "<b>S</b>ub-<b>sec</b>ond <b>respo</b>nses" <b>wi</b>th <b>a</b> <b>lar</b>ge <b>mod</b>el + <b>de</b>ep <b>retri</b>eval + <b>mul</b>ti-<b>st</b>ep <b>age</b>nt | <b>Archit</b>ecture <b>c</b>an'<b>t</b> <b>me</b>et <b>i</b>t | <b>Smal</b>ler <b>ti</b>er, <b>cach</b>ing, <b>strea</b>ming, <b>few</b>er <b>ste</b>ps, <b>o</b>r <b>rel</b>ax <b>t</b>he SLA |
| "99.99% <b>availa</b>bility" <b>o</b>n <b>a</b> <b>sin</b>gle <b>prov</b>ider/<b>reg</b>ion | <b>Sin</b>gle <b>depen</b>dency | <b>Fall</b>back <b>rout</b>ing <b>acr</b>oss <b>mod</b>els, <b>regi</b>ons <b>o</b>r <b>surf</b>aces, <b>o</b>r <b>a</b> <b>low</b>er SLA |
| "<b>Us</b>es <b>t</b>he <b>new</b>est <b>mod</b>el <b>feat</b>ures <b>o</b>n <b>d</b>ay <b>o</b>ne" + <b>da</b>ta <b>mu</b>st <b>st</b>ay <b>i</b>n <b>o</b>ur <b>clo</b>ud | <b>Market</b>place <b>surf</b>aces <b>l</b>ag | <b>Clar</b>ify <b>whi</b>ch <b>const</b>raint <b>wi</b>ns |
| "<b>N</b>o <b>da</b>ta <b>ev</b>er <b>sto</b>red <b>anyw</b>here" + <b>hos</b>ted <b>stat</b>eful <b>sess</b>ions | <b>Sess</b>ions <b>pers</b>ist <b>ser</b>ver-<b>si</b>de | <b>Diffe</b>rent <b>runt</b>ime, <b>o</b>r <b>clar</b>ify <b>t</b>he <b>requir</b>ement |

**Action.** <b>Eit</b>her **clarify** (<b>tu</b>rn <b>a</b>n <b>abso</b>lute <b>in</b>to <b>a</b> <b>measu</b>rable <b>tar</b>get) <b>o</b>r **change the architecture** <b>t</b>o <b>me</b>et <b>i</b>t. <b>Nev</b>er <b>si</b>gn <b>wh</b>at <b>y</b>ou <b>c</b>an'<b>t</b> <b>meas</b>ure <b>o</b>r <b>me</b>et.

### Going deeper: talking to executives and clients

- **Altitude rule:** <b>mat</b>ch <b>t</b>he <b>det</b>ail <b>t</b>o <b>t</b>he <b>audi</b>ence. <b>Execu</b>tives <b>g</b>et <b>outc</b>ome, <b>ri</b>sk, <b>co</b>st <b>p</b>er <b>outc</b>ome <b>a</b>nd <b>time</b>line; <b>engin</b>eers <b>g</b>et <b>t</b>he <b>archit</b>ecture.
- **State uncertainty with evidence:** "94% correct on 500 real tickets from last quarter", <b>n</b>ot "it's accurate". <b>Gi</b>ve <b>ran</b>ges, <b>n</b>ot <b>prom</b>ises.
- **Cost and ROI:** <b>co</b>st <b>p</b>er <b>reso</b>lved <b>ca</b>se <b>comp</b>ared <b>wi</b>th <b>tod</b>ay'<b>s</b> <b>co</b>st, <b>inclu</b>ding <b>ev</b>al, <b>opera</b>tions <b>a</b>nd <b>peo</b>ple, <b>n</b>ot <b>on</b>ly <b>tok</b>ens.
- **Rollout ladder:** <b>inte</b>rnal → <b>pil</b>ot <b>gro</b>up → <b>limi</b>ted <b>rele</b>ase → <b>gene</b>ral <b>availa</b>bility. <b>Ea</b>ch <b>st</b>ep <b>h</b>as <b>a</b> **go/no-go gate** <b>agr</b>eed <b>i</b>n <b>adva</b>nce: <b>qual</b>ity, <b>saf</b>ety <b>a</b>nd <b>co</b>st <b>thres</b>holds <b>meas</b>ured <b>o</b>n <b>a</b> <b>he</b>ld-<b>o</b>ut <b>s</b>et.

| <b>Objec</b>tion | <b>Hon</b>est <b>ans</b>wer |
|---|---|
| "Can you guarantee it's always right?" | <b>N</b>o. <b>He</b>re <b>i</b>s <b>t</b>he <b>meas</b>ured <b>err</b>or <b>ra</b>te, <b>a</b>nd <b>t</b>he <b>gat</b>es <b>a</b>nd <b>hum</b>an <b>rev</b>iew <b>th</b>at <b>bou</b>nd <b>i</b>t |
| "What about hallucinations?" | <b>Groun</b>ding <b>wi</b>th <b>citat</b>ions, <b>eva</b>ls <b>th</b>at <b>meas</b>ure <b>faithf</b>ulness, <b>escal</b>ation <b>wh</b>en <b>uns</b>ure |
| "Will our data train the model?" | <b>Comme</b>rcial <b>ter</b>ms, <b>pl</b>us ZDR <b>whe</b>re <b>elig</b>ible |
| "What if costs explode?" | <b>Budg</b>ets <b>p</b>er <b>r</b>un <b>a</b>nd <b>ten</b>ant, <b>cach</b>ing, <b>rout</b>ing, <b>co</b>st <b>monit</b>oring <b>wi</b>th <b>ale</b>rts |

## 6.2 Architecture decision records

**What it is.** <b>A</b>n **ADR** <b>i</b>s <b>a</b> <b>sho</b>rt <b>docu</b>ment <b>recor</b>ding <b>o</b>ne <b>signif</b>icant <b>deci</b>sion: <b>cont</b>ext, <b>opti</b>ons <b>consi</b>dered, <b>t</b>he <b>deci</b>sion, <b>conseq</b>uences. <b>F</b>or <b>Cla</b>ude <b>syst</b>ems <b>a</b> <b>go</b>od ADR:

- <b>Sta</b>tes <b>t</b>he **stakeholder constraints** <b>i</b>t <b>resp</b>ects (<b>leg</b>al <b>resid</b>ency, <b>bud</b>get, <b>late</b>ncy SLA, <b>accessi</b>bility). <b>T</b>he <b>ex</b>am'<b>s</b> ADRs <b>usua</b>lly **ignore** <b>o</b>ne <b>o</b>f <b>the</b>se.
- <b>Sta</b>tes <b>t</b>he **trade-off** <b>ma</b>de <b>a</b>nd <b>t</b>he **residual risk** <b>acce</b>pted ("<b>w</b>e <b>acc</b>ept <b>feat</b>ure <b>l</b>ag <b>o</b>n <b>t</b>he <b>market</b>place <b>surf</b>ace").
- <b>Descr</b>ibes <b>mod</b>el <b>beha</b>vior <b>wi</b>th **calibrated language**: "<b>achi</b>eved 94% <b>o</b>n <b>o</b>ur 500-<b>ca</b>se <b>ev</b>al; <b>fail</b>ure <b>mod</b>es <b>incl</b>ude…", <b>n</b>ot "<b>t</b>he <b>mod</b>el <b>wi</b>ll <b>alw</b>ays…".
- <b>Nam</b>es <b>h</b>ow <b>t</b>he <b>deci</b>sion <b>wi</b>ll <b>b</b>e **re-evaluated** (<b>ev</b>al <b>thres</b>holds, <b>rev</b>iew <b>da</b>te, <b>mod</b>el <b>deprec</b>ation).

**Exam traps.** <b>A</b>n ADR <b>clai</b>ming <b>certa</b>inty <b>abo</b>ut <b>mod</b>el <b>beha</b>vior ("<b>Cla</b>ude <b>wi</b>ll <b>nev</b>er <b>miscla</b>ssify") <b>mu</b>st <b>b</b>e <b>revi</b>sed <b>t</b>o <b>evid</b>ence-<b>bas</b>ed, <b>boun</b>ded <b>state</b>ments. <b>A</b>n ADR <b>th</b>at <b>omi</b>ts <b>a</b> <b>const</b>raint <b>rai</b>sed <b>b</b>y <b>leg</b>al <b>o</b>r <b>fina</b>nce <b>mu</b>st <b>b</b>e <b>revi</b>sed <b>t</b>o <b>addr</b>ess <b>i</b>t <b>expli</b>citly.

## 6.3 Operational handoff completeness

**What it is.** <b>T</b>he <b>pack</b>age <b>th</b>at <b>le</b>ts <b>a</b>n <b>opera</b>tions <b>te</b>am <b>r</b>un <b>t</b>he <b>sys</b>tem <b>with</b>out <b>t</b>he <b>buil</b>ders. <b>Miss</b>ing <b>pie</b>ces <b>blo</b>ck <b>opera</b>tions.

**Handoff checklist.**

| <b>It</b>em | <b>Exam</b>ple <b>o</b>f <b>wh</b>at'<b>s</b> <b>miss</b>ing |
|---|---|
| **Assumptions** | <b>Expe</b>cted <b>traf</b>fic <b>sha</b>pe; <b>whi</b>ch <b>mod</b>el <b>vers</b>ion <b>i</b>s <b>pin</b>ned <b>a</b>nd <b>w</b>hy; <b>ev</b>al <b>thres</b>holds |
| **Dependencies** | <b>Prov</b>ider, <b>surf</b>ace <b>a</b>nd <b>reg</b>ion; MCP <b>serv</b>ers <b>a</b>nd <b>the</b>ir <b>own</b>ers; <b>retri</b>eval <b>ind</b>ex <b>rebu</b>ild <b>j</b>ob; <b>secr</b>ets <b>a</b>nd <b>the</b>ir <b>rota</b>tion |
| **Runbooks** | <b>Wh</b>at <b>t</b>o <b>d</b>o <b>o</b>n 429 <b>sto</b>rms, <b>refu</b>sal <b>spi</b>kes, <b>qual</b>ity <b>dr</b>op <b>ale</b>rts, <b>co</b>st <b>spi</b>kes, <b>a</b> <b>mod</b>el <b>deprec</b>ation <b>not</b>ice, <b>a</b>n <b>injec</b>tion <b>inci</b>dent |
| **Monitoring** | <b>Dashb</b>oards, <b>ale</b>rts, <b>thres</b>holds, <b>w</b>ho <b>i</b>s <b>pag</b>ed |
| **Evaluation** | <b>H</b>ow <b>t</b>o <b>r</b>un <b>t</b>he <b>regre</b>ssion <b>sui</b>te; <b>rele</b>ase <b>ga</b>te <b>crit</b>eria |
| **Rollback** | <b>H</b>ow <b>t</b>o <b>rev</b>ert <b>a</b> <b>pro</b>mpt, <b>mod</b>el <b>vers</b>ion <b>o</b>r <b>ind</b>ex |
| **Ownership** | <b>W</b>ho <b>ow</b>ns <b>prom</b>pts, <b>Ski</b>lls, MCP <b>serv</b>ers, <b>bud</b>get |
| **Limits** | <b>Quo</b>tas, <b>budg</b>ets, <b>ra</b>te <b>lim</b>its <b>p</b>er <b>ten</b>ant |

**Exam trap.** A <b>hand</b>off <b>wi</b>th <b>archit</b>ecture <b>diag</b>rams <b>a</b>nd <b>co</b>de <b>b</b>ut <b>n</b>o <b>runb</b>ook <b>f</b>or <b>mod</b>el <b>deprec</b>ation <b>o</b>r <b>qual</b>ity <b>regre</b>ssion. <b>T</b>he <b>miss</b>ing <b>it</b>em <b>i</b>s <b>what</b>ever <b>wou</b>ld <b>lea</b>ve <b>o</b>n-<b>ca</b>ll <b>sta</b>ff <b>una</b>ble <b>t</b>o <b>a</b>ct.

### Going deeper: after launch

- **Post-launch reviews** <b>o</b>n <b>a</b> <b>sche</b>dule: <b>qual</b>ity <b>tre</b>nd, <b>co</b>st, <b>incid</b>ents, <b>us</b>er <b>feed</b>back, <b>a</b>nd <b>wh</b>at <b>t</b>o <b>cha</b>nge <b>ne</b>xt.
- **Announce model changes** <b>t</b>o <b>use</b>rs <b>a</b>nd <b>stakeh</b>olders <b>bef</b>ore <b>th</b>ey <b>hap</b>pen, <b>wi</b>th <b>t</b>he <b>ev</b>al <b>compa</b>rison <b>beh</b>ind <b>t</b>he <b>deci</b>sion.
- **Handoff artifacts checklist:** <b>archit</b>ecture <b>deci</b>sion <b>reco</b>rds, <b>da</b>ta-<b>fl</b>ow <b>diag</b>ram, <b>runb</b>ooks <b>a</b>nd <b>o</b>n-<b>ca</b>ll <b>proce</b>dure, <b>ev</b>al <b>rep</b>ort, <b>r</b>ed-<b>te</b>am <b>resu</b>lts, <b>trai</b>ning <b>mate</b>rial <b>f</b>or <b>use</b>rs <b>a</b>nd <b>supp</b>ort.

### From the prep courses

#### Delivery Methodology: Phased rollout and the adoption curve

| <b>Sta</b>ge | <b>Wh</b>at <b>happ</b>ens |
|---|---|
| <b>We</b>ek 1: <b>super</b>vised | <b>Man</b>ual <b>appr</b>oval <b>o</b>f <b>eve</b>ry <b>act</b>ion; <b>velo</b>city <b>oft</b>en **slower**. <b>D</b>on'<b>t</b> <b>inter</b>vene <b>o</b>n <b>velo</b>city |
| <b>Wee</b>ks 2–3: <b>incre</b>asing <b>auto</b>nomy | <b>Lar</b>ger <b>chu</b>nks, <b>mo</b>re <b>pl</b>an <b>mo</b>de, <b>so</b>me <b>au</b>to-<b>acc</b>ept <b>o</b>n <b>l</b>ow-<b>ri</b>sk <b>tas</b>ks; CLAUDE.<b>m</b>d <b>qual</b>ity <b>sta</b>rts <b>t</b>o <b>mat</b>ter |
| <b>Wee</b>ks 3–4: <b>agen</b>tic <b>f</b>or <b>defi</b>ned <b>ta</b>sk <b>clas</b>ses | <b>Reli</b>able <b>ta</b>sk <b>typ</b>es <b>han</b>ded <b>o</b>ff; PR <b>cyc</b>le <b>ti</b>me <b>gai</b>ns <b>app</b>ear |
| <b>D</b>ay 30+: <b>instituti</b>onalized | <b>Rout</b>ine <b>u</b>se, <b>te</b>am <b>nor</b>ms <b>o</b>n <b>wh</b>at <b>t</b>o <b>dele</b>gate. <b>C</b>an'<b>t</b> <b>b</b>e <b>for</b>ced <b>earl</b>ier |

<b>T</b>wo AI-<b>spec</b>ific <b>dyna</b>mics: <b>t</b>he **Week 1 dip** (<b>lear</b>ning <b>a</b> <b>n</b>ew <b>intera</b>ction <b>mod</b>el; <b>n</b>ot <b>a</b> <b>trai</b>ning <b>sig</b>nal) <b>a</b>nd <b>t</b>he **plateau effect** (<b>de</b>vs <b>set</b>tle <b>o</b>n <b>o</b>ne <b>o</b>r <b>t</b>wo <b>patt</b>erns; <b>loo</b>ks <b>li</b>ke <b>adop</b>tion, <b>low</b>er <b>ceil</b>ing; <b>nee</b>ds <b>a</b> <b>cham</b>pion <b>o</b>r <b>a</b> <b>We</b>ek 2/3 **Code 201** <b>sess</b>ion).

**Intervention test:** <b>stu</b>ck <b>o</b>n <b>a</b> **Claude Code problem** (<b>halluci</b>nation, <b>pro</b>mpt <b>fail</b>ure, <b>cont</b>ext) → <b>he</b>lp <b>n</b>ow. <b>Usi</b>ng <b>i</b>t <b>a</b>s <b>fas</b>ter <b>autoco</b>mplete <b>f</b>or <b>t</b>he <b>sa</b>me <b>tas</b>ks → **workflow design problem**; <b>reth</b>ink <b>deleg</b>ation.
- <b>We</b>ek 1: <b>techn</b>ical <b>calibr</b>ation, CLAUDE.<b>m</b>d <b>set</b>up <b>a</b>nd <b>fir</b>st <b>com</b>mit. <b>We</b>ek 2: <b>deleg</b>ation <b>rev</b>iew, <b>pl</b>an <b>mo</b>de, <b>Co</b>de 201. <b>We</b>ek 3: <b>au</b>to-<b>acc</b>ept <b>f</b>or <b>defi</b>ned <b>ta</b>sk <b>clas</b>ses, <b>hoo</b>ks, <b>agen</b>tic <b>ta</b>sk <b>struct</b>uring. <b>We</b>ek 4: <b>docu</b>ment <b>wh</b>at <b>wor</b>ked <b>a</b>nd <b>wh</b>at CLAUDE.<b>m</b>d <b>sho</b>uld <b>s</b>ay.

> <b>Plat</b>eau <b>i</b>s <b>n</b>ot <b>adop</b>tion.

**Scenario (Helios, Day 16):** <b>fl</b>at PR <b>cyc</b>le <b>ti</b>me + <b>ste</b>ady 45 <b>m</b>in/<b>d</b>ay + <b>uncha</b>nged <b>promp</b>ting = **plateau → Code 201**; <b>interv</b>ention = **Code 201 on plan mode and auto-accept for low-risk migration subtasks**; <b>fa</b>st-<b>mov</b>er <b>Pri</b>ya (−40%) → **30-minute peer demo** <b>o</b>f <b>h</b>er CLAUDE.md, <b>deleg</b>ation <b>patt</b>erns, <b>bef</b>ore/<b>aft</b>er PRs.

#### Delivery Methodology: Champion enablement

- **Does:** <b>maint</b>ains/<b>evol</b>ves CLAUDE.md, <b>wee</b>kly <b>off</b>ice <b>hou</b>rs <b>o</b>r <b>te</b>am <b>chan</b>nel, <b>onbo</b>ards <b>n</b>ew <b>de</b>vs, <b>escal</b>ates <b>bloc</b>kers. **Doesn't:** <b>bec</b>ome <b>t</b>he <b>on</b>ly <b>exp</b>ert/<b>he</b>lp <b>de</b>sk (<b>frag</b>ile).
- **Needs:** <b>popul</b>ated CLAUDE.md, **custom command catalogue of 3–5+ commands**, <b>escal</b>ation <b>li</b>ne <b>t</b>o <b>t</b>he <b>consu</b>ltant. <b>Hand</b>off <b>conver</b>sation **before** <b>D</b>ay 30.
- **Good candidate:** <b>sen</b>ior <b>eno</b>ugh <b>t</b>o <b>sha</b>pe <b>nor</b>ms, <b>techn</b>ical <b>eno</b>ugh <b>f</b>or CLAUDE.<b>m</b>d <b>a</b>nd <b>comm</b>ands, **intrinsically motivated** (<b>se</b>lf-<b>ident</b>ifies <b>i</b>n <b>Pha</b>se 2).
- CLAUDE.<b>m</b>d = **institutional memory Claude reads every session**; ~30 <b>m</b>in/<b>we</b>ek <b>o</b>f <b>upk</b>eep <b>compo</b>unds. <b>Hand</b>off <b>mu</b>st <b>incl</b>ude <b>a</b>n **enterprise-level CLAUDE.md**, **≥ 1 repo-specific CLAUDE.md** <b>f</b>or <b>t</b>he <b>pil</b>ot <b>proj</b>ect, <b>a</b>nd <b>t</b>he <b>comm</b>and <b>catal</b>ogue (<b>frontm</b>atter, <b>param</b>eter <b>descri</b>ptions, <b>exam</b>ple <b>invoca</b>tions).

> <b>Deplo</b>yment <b>qual</b>ity 90 <b>da</b>ys <b>aft</b>er <b>y</b>ou <b>lea</b>ve = <b>qual</b>ity <b>o</b>f <b>t</b>he CLAUDE.<b>m</b>d <b>y</b>ou <b>ha</b>nd <b>ov</b>er.

<b>Tr</b>ue/<b>fal</b>se: <b>cham</b>pion <b>sho</b>uld <b>b</b>e <b>t</b>he <b>mo</b>st <b>techni</b>cally <b>adva</b>nced <b>d</b>ev → **False** (<b>influ</b>ence + <b>motiv</b>ation <b>mat</b>ter <b>mo</b>re); CLAUDE.<b>m</b>d <b>sho</b>uld <b>b</b>e <b>final</b>ized <b>bef</b>ore <b>t</b>he <b>engag</b>ement <b>en</b>ds → **False** (<b>liv</b>ing <b>docu</b>ment <b>wi</b>th <b>a</b>n <b>own</b>er); <b>cus</b>tom <b>comm</b>ands <b>opti</b>onal <b>f</b>or <b>sma</b>ll <b>tea</b>ms → **False** (3–5 <b>i</b>s <b>n</b>on-<b>negot</b>iable).

#### Delivery Methodology: Six failure modes

<b>No</b>ne <b>a</b>re <b>techn</b>ical; <b>a</b>ll <b>a</b>re <b>preemp</b>table.

| <b>Fail</b>ure | <b>Preem</b>ption |
|---|---|
| <b>N</b>o <b>base</b>line <b>capt</b>ured | **Baseline sprint the week before kickoff** |
| <b>Cham</b>pion <b>n</b>ot <b>ident</b>ified (<b>adop</b>tion <b>dec</b>ays <b>wit</b>hin <b>a</b> <b>quar</b>ter) | **Name the champion by Day 15**; <b>pr</b>ep <b>hand</b>off <b>i</b>n <b>Pha</b>se 2 |
| <b>U</b>se <b>ca</b>se <b>t</b>oo <b>marg</b>inal (<b>fl</b>at <b>metr</b>ics <b>desp</b>ite <b>hi</b>gh <b>usa</b>ge) | <b>Struc</b>tural <b>v</b>s <b>marg</b>inal <b>qualifi</b>cation <b>fir</b>st |
| <b>Super</b>vised-<b>mo</b>de <b>stagn</b>ation | <b>Wee</b>kly CoE <b>touch</b>point <b>wi</b>th <b>usa</b>ge <b>rev</b>iew; <b>work</b>flow-<b>f</b>it <b>coac</b>hing |
| CLAUDE.<b>m</b>d <b>n</b>ot <b>maint</b>ained (<b>Cla</b>ude <b>reve</b>rts <b>t</b>o <b>gene</b>ric) | <b>Wee</b>kly CLAUDE.<b>m</b>d <b>rev</b>iew <b>a</b>s <b>a</b> <b>nam</b>ed <b>cham</b>pion <b>du</b>ty |
| <b>Read</b>out <b>n</b>ot <b>ti</b>ed <b>t</b>o <b>busi</b>ness <b>outc</b>ome (<b>ta</b>lk <b>mov</b>es <b>t</b>o <b>co</b>st) | <b>Ali</b>gn CIO <b>narra</b>tive <b>wi</b>th <b>spon</b>sor <b>i</b>n <b>we</b>ek <b>o</b>ne |

**Four closing artifacts:** <b>comp</b>lete <b>Deli</b>very <b>Pl</b>an <b>Pa</b>ck; CLAUDE.<b>m</b>d (<b>enter</b>prise + <b>re</b>po) + <b>comm</b>and <b>catal</b>ogue; <b>D</b>ay 30 <b>read</b>out <b>v</b>s <b>succ</b>ess <b>crit</b>eria (<b>t</b>o <b>t</b>he <b>cli</b>ent **48 h before** <b>t</b>he <b>show</b>case); <b>nam</b>ed <b>cham</b>pion <b>wi</b>th <b>escal</b>ation <b>pa</b>th <b>a</b>nd <b>t</b>he 30-<b>d</b>ay <b>po</b>st-<b>engag</b>ement <b>che</b>ck-<b>i</b>n <b>da</b>te.

**Scenario (Day 30 in two days):** <b>ris</b>ks = **no baseline**, **no champion**, **no custom commands**. <b>N</b>ot <b>ris</b>ks: 4/12 <b>sti</b>ll <b>super</b>vised <b>a</b>t <b>D</b>ay 28 (<b>nor</b>mal), PR <b>cyc</b>le <b>ti</b>me −20% (<b>go</b>od), <b>thr</b>ee <b>hi</b>gh-<b>usa</b>ge <b>de</b>vs (<b>cham</b>pion <b>candi</b>dates).

#### Delivery Methodology: The 30-day activation

| <b>Pha</b>se | <b>Wo</b>rk | <b>Ex</b>it <b>condi</b>tion |
|---|---|---|
| <b>P</b>re-<b>kick</b>off <b>disco</b>very | <b>Qual</b>ify, <b>conf</b>irm <b>coh</b>ort, <b>base</b>line <b>fr</b>om <b>vers</b>ion <b>cont</b>rol, <b>dra</b>ft CLAUDE.<b>m</b>d | <b>Base</b>line, CLAUDE.<b>m</b>d <b>dra</b>ft, <b>coh</b>ort, <b>kick</b>off <b>da</b>te |
| <b>We</b>ek 1 <b>onboa</b>rding <b>spr</b>int | <b>Inst</b>all, <b>conn</b>ect <b>t</b>o <b>appr</b>oved <b>deplo</b>yment <b>con</b>fig, <b>super</b>vised <b>fir</b>st <b>tas</b>ks; <b>off</b>ice <b>hou</b>rs <b>D</b>ay 3–4 | <b>Who</b>le <b>coh</b>ort <b>act</b>ive, <b>n</b>o <b>inst</b>all <b>bloc</b>kers |
| <b>Wee</b>ks 2–3 <b>act</b>ive <b>pil</b>ot | CoE <b>touchp</b>oints **Day 8 and Day 15**, <b>usa</b>ge <b>rev</b>iew, <b>coac</b>hing, <b>cham</b>pion <b>candi</b>date <b>i</b>n <b>we</b>ek 3 | ≥ <b>ha</b>lf <b>pa</b>st <b>super</b>vised <b>mo</b>de; <b>cham</b>pion <b>candi</b>date |
| <b>We</b>ek 4 <b>ra</b>mp + <b>show</b>case <b>pr</b>ep | <b>Metr</b>ics <b>v</b>s <b>crit</b>eria, <b>read</b>out + CIO <b>narra</b>tive, <b>cham</b>pion <b>hand</b>off (CLAUDE.md, <b>comm</b>ands, <b>escal</b>ation) | <b>Read</b>out <b>se</b>nt 48 <b>h</b> <b>ear</b>ly, <b>cham</b>pion <b>brie</b>fed, <b>fo</b>ur <b>artif</b>acts <b>do</b>ne |
| <b>D</b>ay 30 <b>show</b>case | <b>Li</b>ve <b>de</b>mo, <b>metr</b>ics, <b>rene</b>wal <b>conver</b>sation; **sponsor in the room or reschedule** | <b>Deci</b>sion <b>f</b>or <b>t</b>he <b>spon</b>sor |

- **CoE touchpoint** (30 <b>m</b>in, <b>consu</b>ltant-<b>l</b>ed, <b>wi</b>th <b>cham</b>pion <b>candi</b>date/<b>e</b>ng <b>le</b>ad): <b>la</b>st <b>we</b>ek'<b>s</b> <b>usa</b>ge, <b>w</b>ho'<b>s</b> <b>stu</b>ck <b>i</b>n <b>super</b>vised <b>mo</b>de, <b>o</b>ne <b>coac</b>hing <b>act</b>ion <b>ea</b>ch, CLAUDE.<b>m</b>d <b>upda</b>tes.
- **Office hours** (60 <b>m</b>in, <b>op</b>en): <b>consu</b>ltant <b>lea</b>ds <b>sess</b>ion 1, <b>cham</b>pion <b>c</b>o-<b>facili</b>tates <b>fr</b>om <b>sess</b>ion 2, <b>ru</b>ns <b>i</b>t <b>b</b>y <b>sess</b>ion 3 (<b>t</b>he <b>re</b>al <b>hand</b>off <b>mecha</b>nism).
- <b>Bo</b>ok <b>bo</b>th **before kickoff**; <b>tre</b>at <b>a</b>s <b>immov</b>able.
- **Showcase (30 min):** 10 <b>m</b>in **live demo** <b>b</b>y 2–3 <b>de</b>vs <b>a</b>t <b>Sta</b>ge 3–4 <b>o</b>n <b>re</b>al <b>co</b>de (<b>n</b>ot <b>scri</b>pted); 10 <b>m</b>in **metrics**, <b>head</b>line <b>fir</b>st, <b>agai</b>nst <b>agr</b>eed <b>crit</b>eria (<b>na</b>me <b>mis</b>ses <b>bef</b>ore <b>bei</b>ng <b>ask</b>ed); 10 <b>m</b>in **renewal** (<b>pha</b>se <b>t</b>wo, <b>cham</b>pion, 90-<b>d</b>ay <b>hea</b>lth <b>che</b>ck, <b>o</b>ne <b>ne</b>xt <b>st</b>ep).


---

## Gotchas and exam traps

| <b>I</b>f <b>t</b>he <b>scen</b>ario <b>sa</b>ys… | <b>Ans</b>wer <b>direc</b>tion |
|---|---|
| SLA <b>prom</b>ises 100% <b>accu</b>racy / <b>n</b>o <b>halluci</b>nations | <b>Repl</b>ace <b>wi</b>th <b>measu</b>rable <b>targ</b>ets + <b>hum</b>an <b>rev</b>iew |
| <b>Late</b>ncy SLA <b>impos</b>sible <b>wi</b>th <b>t</b>he <b>prop</b>osed <b>cha</b>in | <b>Cha</b>nge <b>archit</b>ecture <b>o</b>r <b>renego</b>tiate <b>t</b>he SLA |
| ADR <b>igno</b>res <b>a</b> <b>leg</b>al/<b>fina</b>nce <b>const</b>raint | <b>Rev</b>ise <b>t</b>o <b>addr</b>ess <b>i</b>t; <b>sta</b>te <b>tra</b>de-<b>o</b>ff + <b>resi</b>dual <b>ri</b>sk |
| ADR <b>sa</b>ys <b>t</b>he <b>mod</b>el "<b>wi</b>ll <b>alw</b>ays" <b>d</b>o <b>somet</b>hing | <b>Calib</b>rated, <b>evid</b>ence-<b>bas</b>ed <b>word</b>ing |
| <b>O</b>ps <b>c</b>an'<b>t</b> <b>resp</b>ond <b>t</b>o <b>a</b> <b>qual</b>ity <b>dr</b>op | <b>Miss</b>ing <b>runb</b>ook + <b>aler</b>ting |
| <b>Nob</b>ody <b>kno</b>ws <b>whi</b>ch <b>mod</b>el <b>vers</b>ion <b>i</b>s <b>i</b>n <b>pr</b>od | <b>Miss</b>ing <b>assum</b>ption: <b>pin</b>ned <b>vers</b>ion <b>docum</b>ented |
| <b>Execu</b>tive <b>as</b>ks "is it accurate?" | <b>Meas</b>ured <b>ra</b>te <b>o</b>n <b>re</b>al <b>da</b>ta, <b>n</b>ot <b>a</b> <b>prom</b>ise |
| <b>Wh</b>en <b>d</b>o <b>w</b>e <b>g</b>o <b>t</b>o <b>t</b>he <b>ne</b>xt <b>roll</b>out <b>sta</b>ge? | <b>P</b>re-<b>agr</b>eed <b>g</b>o/<b>n</b>o-<b>g</b>o <b>thres</b>holds <b>o</b>n <b>a</b> <b>he</b>ld-<b>o</b>ut <b>s</b>et |

## Quick-recall summary

- <b>Absol</b>utes <b>abo</b>ut <b>mod</b>el <b>beha</b>vior <b>a</b>re <b>unsuppo</b>rtable; <b>conv</b>ert <b>th</b>em <b>t</b>o <b>meas</b>ured <b>targ</b>ets.
- ADRs: <b>constr</b>aints <b>respe</b>cted, <b>tra</b>de-<b>o</b>ff, <b>resi</b>dual <b>ri</b>sk, <b>calib</b>rated <b>cla</b>ims, <b>r</b>e-<b>evalu</b>ation <b>trig</b>ger.
- <b>Hand</b>offs: <b>assump</b>tions, <b>depend</b>encies, <b>runb</b>ooks, <b>monit</b>oring, <b>eva</b>ls, <b>roll</b>back, <b>owner</b>ship, <b>lim</b>its.
