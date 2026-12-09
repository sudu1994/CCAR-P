# Domain 6: Stakeholder Communication and Lifecycle Management (7%)

> **Reading note.** <b>Th</b>is <b>fi</b>le <b>i</b>s <b>se</b>lf-<b>conta</b>ined. <b>Abbrevi</b>ations <b>a</b>re <b>spel</b>led <b>o</b>ut <b>o</b>n <b>fir</b>st <b>u</b>se <b>a</b>nd <b>lis</b>ted <b>i</b>n <b>t</b>he [<b>glos</b>sary](00-abbreviations-glossary.md).

> **About 4 of the 60 scored items.** <b>Do</b>wn <b>fr</b>om 14% <b>bef</b>ore <b>Dece</b>mber 7, 2026.
>
> <b>Tes</b>ts <b>whet</b>her <b>y</b>ou <b>c</b>an <b>sp</b>ot <b>prom</b>ises <b>a</b>n <b>archit</b>ecture <b>c</b>an'<b>t</b> <b>ke</b>ep, <b>wri</b>te <b>hon</b>est <b>deci</b>sion <b>reco</b>rds, <b>a</b>nd <b>ha</b>nd <b>a</b> <b>sys</b>tem <b>ov</b>er <b>t</b>o <b>opera</b>tions <b>with</b>out <b>miss</b>ing <b>pie</b>ces.

## Table of contents

- [<b>Ex</b>am <b>ski</b>lls](#exam-skills)
- [6.1 <b>Unsuppo</b>rtable <b>commit</b>ments <b>i</b>n <b>requir</b>ements <b>a</b>nd SLAs](#61-unsupportable-commitments-in-requirements-and-slas)
- [6.2 <b>Archit</b>ecture <b>deci</b>sion <b>reco</b>rds](#62-architecture-decision-records)
- [6.3 <b>Operat</b>ional <b>hand</b>off <b>comple</b>teness](#63-operational-handoff-completeness)
- [<b>Gotc</b>has <b>a</b>nd <b>ex</b>am <b>tra</b>ps](#gotchas-and-exam-traps)
- [<b>Qui</b>ck-<b>rec</b>all <b>summ</b>ary](#quick-recall-summary)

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
