# Course 3: Claude Platform and Model Foundations (~60 min)

> <b>Sou</b>rce: <b>Skil</b>ljar <b>pa</b>th "<b>Cla</b>ude <b>Archi</b>tect", <b>cou</b>rse *<b>Cla</b>ude <b>Plat</b>form & <b>Mod</b>el <b>Founda</b>tions* (<b>Assoc</b>iate <b>Mod</b>ule 1, SCORM). <b>Not</b>es <b>a</b>re <b>paraph</b>rased. <b>Prod</b>uct <b>behav</b>iour <b>i</b>s "<b>a</b>s <b>o</b>f <b>Ju</b>ne 2026" <b>p</b>er <b>t</b>he <b>cou</b>rse; <b>ver</b>ify <b>i</b>n <b>curr</b>ent <b>do</b>cs.

**Core claim:** <b>fo</b>ur <b>decis</b>ions <b>ma</b>de *<b>bef</b>ore* <b>t</b>he <b>pro</b>mpt <b>s</b>et <b>t</b>he <b>qual</b>ity <b>ceil</b>ing: **entry point, capability layer, model, context management.**

## Table of contents

- [<b>Fi</b>ve <b>behav</b>iour <b>prope</b>rties](#five-behaviour-properties)
- [<b>Ent</b>ry <b>poi</b>nts](#entry-points)
- [<b>Capab</b>ility <b>lay</b>er](#capability-layer)
- [<b>Choo</b>sing <b>mod</b>els](#choosing-models)
- [<b>Cont</b>ext <b>manag</b>ement](#context-management)
- [<b>Exer</b>cise: <b>mat</b>ch <b>scen</b>ario <b>t</b>o <b>configu</b>ration](#exercise-match-scenario-to-configuration)
- [<b>Mod</b>ule <b>qu</b>iz (<b>wi</b>th <b>answ</b>ers)](#module-quiz-with-answers)
- [<b>Qui</b>ck-<b>rec</b>all <b>summ</b>ary](#quick-recall-summary)

## Five behaviour properties

1. **Responses vary** (<b>probabi</b>listic, <b>n</b>ot <b>retri</b>eved). <b>Bui</b>ld <b>rev</b>iew <b>in</b>to <b>workf</b>lows <b>need</b>ing <b>consis</b>tency.
2. **Confident tone ≠ accuracy.**
3. **Context is a budget.** <b>Ne</b>ar <b>t</b>he <b>lim</b>it, <b>cla</b>ude.<b>a</b>i <b>au</b>to-<b>summa</b>rizes <b>earl</b>ier <b>mess</b>ages (<b>pa</b>id <b>pla</b>ns <b>wi</b>th <b>Co</b>de <b>Execu</b>tion <b>o</b>n); <b>det</b>ail <b>compr</b>esses, <b>s</b>o <b>ear</b>ly <b>instru</b>ctions <b>lo</b>se <b>for</b>ce.
4. **Knowledge has a training cutoff.** <b>Conn</b>ect <b>a</b> <b>sou</b>rce, <b>u</b>se <b>w</b>eb <b>sea</b>rch <b>o</b>r <b>Rese</b>arch <b>f</b>or <b>curr</b>ent <b>in</b>fo.
5. **Configured procedures (Skills) still vary.** <b>Th</b>ey <b>red</b>uce <b>vari</b>ance, <b>nev</b>er <b>rem</b>ove <b>i</b>t; <b>rev</b>iew <b>sta</b>ys.

## Entry points

| <b>Ent</b>ry <b>poi</b>nt | <b>Wh</b>at <b>i</b>t <b>i</b>s | <b>U</b>se <b>wh</b>en |
|---|---|---|
| <b>Ch</b>at | <b>Defa</b>ult <b>unstru</b>ctured <b>conver</b>sation; <b>sav</b>ed <b>t</b>o <b>hist</b>ory; <b>Mem</b>ory <b>a</b>nd <b>pa</b>st-<b>ch</b>at <b>sea</b>rch <b>c</b>an <b>car</b>ry <b>cont</b>ext | <b>O</b>ne-<b>o</b>ff <b>quest</b>ions, <b>qui</b>ck <b>dra</b>fts, <b>explor</b>ation |
| <b>Proj</b>ect | <b>Persi</b>stent <b>works</b>pace: **standing instructions + knowledge base + its own conversation list** (<b>cha</b>ts <b>sha</b>re <b>instru</b>ctions/KB, <b>n</b>ot <b>ea</b>ch <b>oth</b>er'<b>s</b> <b>cont</b>ext) | <b>Recur</b>ring <b>wo</b>rk <b>wi</b>th <b>sta</b>ble <b>cont</b>ext |
| <b>Arti</b>fact | <b>Sepa</b>rate <b>edit</b>able <b>blo</b>ck <b>bes</b>ide <b>t</b>he <b>ch</b>at | <b>Out</b>put <b>i</b>s <b>a</b> <b>delive</b>rable (<b>do</b>cs, <b>tab</b>les, <b>repo</b>rts, <b>co</b>de) |
| <b>Rese</b>arch | <b>Mul</b>ti-<b>st</b>ep, <b>mul</b>ti-<b>sou</b>rce <b>sea</b>rch + <b>synth</b>esis (<b>pa</b>id <b>pla</b>ns) | <b>De</b>ep <b>investi</b>gation / <b>curr</b>ent <b>mul</b>ti-<b>sou</b>rce <b>synth</b>esis |

- <b>W</b>eb <b>sea</b>rch <b>i</b>s <b>a</b> <b>p</b>er-<b>ch</b>at <b>tog</b>gle <b>o</b>n <b>a</b>ll <b>pla</b>ns; <b>o</b>n <b>Te</b>am/<b>Enter</b>prise <b>a</b>n <b>Own</b>er/<b>Prim</b>ary <b>Own</b>er <b>mu</b>st <b>ena</b>ble <b>i</b>t <b>f</b>or <b>t</b>he <b>o</b>rg <b>fir</b>st. <b>Qui</b>ck <b>look</b>ups = <b>w</b>eb <b>sea</b>rch <b>i</b>n <b>Ch</b>at; <b>de</b>ep <b>synth</b>esis = <b>Rese</b>arch.
- <b>Sme</b>ll: <b>past</b>ing <b>t</b>he <b>sa</b>me <b>backg</b>round <b>parag</b>raph <b>eve</b>ry <b>we</b>ek → <b>outg</b>rown <b>Ch</b>at.
- **Project test:** <b>rec</b>urs? <b>sta</b>ble <b>cont</b>ext? <b>consi</b>stent <b>out</b>put <b>for</b>mat? **2+ yes → build a Project** (<b>set</b>up <b>recov</b>ered <b>i</b>n 2–3 <b>sess</b>ions). <b>Wor</b>ked <b>exam</b>ple: <b>wee</b>kly <b>sta</b>tus <b>rep</b>ort 40 <b>m</b>in (12 <b>m</b>in <b>cont</b>ext <b>load</b>ing) → 25 <b>m</b>in <b>i</b>n <b>a</b> <b>Proj</b>ect, <b>sa</b>me <b>qual</b>ity.

## Capability layer

| <b>Lay</b>er | <b>Sol</b>ves |
|---|---|
| <b>Proj</b>ects | <b>Car</b>ry <b>cont</b>ext (<b>backg</b>round + <b>stan</b>ding <b>instru</b>ctions) |
| <b>Ski</b>lls | <b>Def</b>ine <b>repea</b>table <b>proce</b>dures |
| <b>Co</b>de <b>Execu</b>tion | <b>Ver</b>ify <b>comput</b>ations (<b>corr</b>ect, <b>n</b>ot <b>ju</b>st <b>plaus</b>ible) |
| <b>Mem</b>ory | <b>Pers</b>ist <b>conti</b>nuity <b>acr</b>oss <b>sess</b>ions |

<b>Lay</b>ers <b>a</b>re <b>indepe</b>ndent; <b>comb</b>ine <b>a</b>s <b>nee</b>ded.

**Skills**
- <b>Bui</b>lt-<b>i</b>n: <b>Exc</b>el, <b>Wo</b>rd, PowerPoint, PDF <b>cre</b>ate/<b>ed</b>it/<b>anal</b>yze. <b>Cus</b>tom <b>Ski</b>lls <b>add</b>ed <b>i</b>n <b>sett</b>ings.
- <b>Li</b>ve <b>a</b>t **account level**, <b>n</b>ot <b>ins</b>ide <b>a</b> <b>Proj</b>ect; <b>Cla</b>ude <b>invo</b>kes <b>th</b>em <b>automat</b>ically <b>wh</b>en <b>rele</b>vant, <b>anyw</b>here.
- <b>Red</b>uce <b>vari</b>ance, <b>d</b>on'<b>t</b> <b>elimi</b>nate <b>i</b>t.
- <b>Ne</b>ed <b>a</b> **trust evaluation**: <b>a</b> <b>Ski</b>ll <b>ge</b>ts <b>what</b>ever <b>acc</b>ess <b>y</b>ou <b>gi</b>ve <b>Cla</b>ude. <b>Rev</b>iew <b>sou</b>rce <b>a</b>nd <b>permis</b>sions; <b>pre</b>fer <b>Anthr</b>opic-<b>prov</b>ided <b>o</b>r <b>o</b>rg-<b>appr</b>oved.

**Code Execution** (<b>sand</b>box; <b>Cla</b>ude <b>wri</b>tes <b>a</b>nd <b>ru</b>ns <b>co</b>de). <b>U</b>se <b>i</b>t <b>when</b>ever: <b>numb</b>ers <b>wi</b>ll <b>b</b>e <b>us</b>ed/<b>repo</b>rted; <b>da</b>ta <b>i</b>s <b>transf</b>ormed/<b>clea</b>ned; <b>y</b>ou <b>ne</b>ed <b>a</b> <b>cha</b>rt; <b>y</b>ou <b>ne</b>ed <b>a</b> <b>re</b>al <b>fi</b>le (.xlsx, .pptx, .docx, .pdf).

**Memory**
- <b>Sto</b>res <b>recur</b>ring <b>ro</b>le <b>cont</b>ext, <b>for</b>mat <b>prefer</b>ences, <b>collab</b>orator <b>nam</b>es, <b>stan</b>ding <b>constr</b>aints.
- <b>Cur</b>ate: <b>rev</b>iew <b>a</b>t <b>lea</b>st <b>mont</b>hly <b>f</b>or <b>act</b>ive <b>use</b>rs; <b>del</b>ete/<b>upd</b>ate <b>sta</b>le <b>entr</b>ies; <b>sta</b>le <b>mem</b>ory <b>misl</b>eads.
- **Project-scoped Memory** <b>kee</b>ps <b>ea</b>ch <b>Proj</b>ect'<b>s</b> <b>mem</b>ory <b>sepa</b>rate (<b>cli</b>ent A <b>nev</b>er <b>lea</b>ks <b>in</b>to <b>cli</b>ent B).
- **Incognito** <b>kee</b>ps <b>a</b> <b>stand</b>alone <b>ch</b>at <b>o</b>ut <b>o</b>f <b>Mem</b>ory <b>a</b>nd <b>hist</b>ory; <b>doe</b>sn'<b>t</b> <b>over</b>ride <b>o</b>rg <b>da</b>ta <b>reten</b>tion.
- <b>Mem</b>ory <b>imp</b>ort <b>fr</b>om <b>oth</b>er AI <b>platf</b>orms: <b>experi</b>mental (<b>Ju</b>ne 2026); <b>Fr</b>ee, <b>P</b>ro, <b>M</b>ax, <b>Te</b>am (<b>n</b>ot <b>Enter</b>prise). <b>Fall</b>back: <b>a</b>dd <b>fac</b>ts <b>manu</b>ally <b>i</b>n <b>mem</b>ory <b>sett</b>ings, <b>n</b>ot <b>in</b>to <b>a</b> <b>Proj</b>ect KB.

**Scenario:** <b>mont</b>hly <b>regul</b>atory <b>rep</b>ort <b>mov</b>ed <b>fr</b>om <b>Ch</b>at <b>t</b>o <b>Proj</b>ect + KB + <b>Ski</b>ll + <b>Co</b>de <b>Execu</b>tion: 65 → 30 <b>m</b>in, <b>verifi</b>cation <b>ke</b>pt, <b>ze</b>ro <b>err</b>ors <b>mon</b>ths 3–8. <b>Quest</b>ions <b>th</b>at <b>m</b>ap <b>t</b>o <b>lay</b>ers:

| <b>Ques</b>tion | <b>Lay</b>er |
|---|---|
| <b>Wh</b>at'<b>s</b> <b>t</b>he <b>sa</b>me <b>eve</b>ry <b>ti</b>me? | <b>Stan</b>ding <b>instru</b>ctions + <b>Ski</b>ll |
| <b>Wh</b>at <b>refer</b>ence <b>mate</b>rial <b>rec</b>urs? | <b>Knowl</b>edge <b>ba</b>se |
| <b>Wh</b>at <b>mu</b>st <b>b</b>e <b>comp</b>uted <b>corre</b>ctly? | <b>Co</b>de <b>Execu</b>tion |
| <b>Wh</b>at <b>cont</b>ext <b>sho</b>uld <b>car</b>ry <b>acr</b>oss <b>sess</b>ions? | <b>Mem</b>ory |

**Checkpoint (contract review).** <b>T</b>he <b>pa</b>ge <b>doe</b>sn'<b>t</b> <b>sh</b>ow <b>t</b>he <b>ans</b>wer <b>k</b>ey; <b>m</b>y <b>place</b>ment: <b>fl</b>ag-<b>a</b>nd-<b>expl</b>ain <b>instru</b>ction → <b>stan</b>ding <b>instru</b>ctions; <b>extr</b>act-<b>a</b>nd-<b>for</b>mat <b>proce</b>dure → <b>Ski</b>ll; <b>cont</b>ract <b>play</b>book → <b>knowl</b>edge <b>ba</b>se; <b>pena</b>lty-<b>expo</b>sure <b>calcul</b>ation → <b>Co</b>de <b>Execu</b>tion. <b>T</b>he <b>fif</b>th <b>ca</b>rd (<b>th</b>is <b>cyc</b>le'<b>s</b> <b>contr</b>acts, <b>uplo</b>aded <b>ea</b>ch <b>sess</b>ion) <b>mu</b>st <b>sha</b>re <b>a</b> <b>buc</b>ket; <b>i</b>t <b>i</b>s <b>p</b>er-<b>sess</b>ion <b>inp</b>ut <b>rat</b>her <b>th</b>an <b>sta</b>ble <b>refer</b>ence, <b>s</b>o <b>conf</b>irm <b>t</b>he <b>inte</b>nded <b>ans</b>wer <b>i</b>n <b>t</b>he <b>cou</b>rse.

## Choosing models

| <b>Ti</b>er | <b>Stre</b>ngth | <b>Typi</b>cal <b>tas</b>ks |
|---|---|---|
| <b>Hai</b>ku | <b>Fast</b>est, <b>mo</b>st <b>effic</b>ient | <b>Classif</b>ication, <b>extra</b>ction, <b>forma</b>tting, <b>sim</b>ple <b>summa</b>ries, <b>hi</b>gh <b>vol</b>ume, <b>l</b>ow <b>co</b>st-<b>o</b>f-<b>err</b>or |
| <b>Son</b>net | <b>Bala</b>nced; **default starting point** | <b>Draf</b>ting, <b>synth</b>esis, <b>anal</b>ysis, <b>rese</b>arch <b>he</b>lp, <b>docu</b>ment <b>rev</b>iew |
| <b>Op</b>us | <b>High</b>est <b>capab</b>ility; <b>slo</b>wer | <b>Nuan</b>ced <b>judg</b>ment, <b>comp</b>lex <b>mul</b>ti-<b>st</b>ep <b>reaso</b>ning, <b>ambig</b>uous <b>inp</b>uts, <b>hi</b>gh-<b>sta</b>kes / <b>cli</b>ent-<b>fac</b>ing |

- <b>Son</b>net <b>fal</b>ls <b>sho</b>rt <b>o</b>n <b>a</b> <b>comp</b>lex <b>ta</b>sk → <b>upgr</b>ade <b>t</b>o <b>Op</b>us. <b>Vol</b>ume + <b>struc</b>ture → <b>Hai</b>ku.
- <b>O</b>n <b>mete</b>red/API <b>pla</b>ns <b>t</b>he <b>spe</b>ed/<b>capab</b>ility <b>tra</b>de-<b>o</b>ff <b>i</b>s <b>al</b>so <b>a</b> **per-call cost** <b>tra</b>de-<b>o</b>ff (<b>Op</b>us <b>us</b>es <b>mo</b>re <b>p</b>er <b>ca</b>ll).
- <b>Pic</b>ker <b>lin</b>eup, <b>defa</b>ult <b>mod</b>el <b>a</b>nd <b>au</b>to-<b>switc</b>hing <b>va</b>ry <b>b</b>y <b>pl</b>an. <b>T</b>he <b>cou</b>rse <b>not</b>es <b>a</b> <b>fou</b>rth <b>ti</b>er <b>abo</b>ve <b>Op</b>us <b>exi</b>sts (<b>Cla</b>ude <b>Fab</b>le 5, GA 2026-06-09) <b>b</b>ut <b>t</b>he <b>ce</b>rt <b>pi</b>ns <b>t</b>he **three-tier Haiku/Sonnet/Opus frame** (<b>n</b>ot <b>ex</b>am-<b>rele</b>vant).

## Context management

<b>Sig</b>ns <b>a</b> <b>sess</b>ion <b>nee</b>ds <b>he</b>lp: <b>Cla</b>ude <b>sto</b>ps <b>follo</b>wing <b>earl</b>ier <b>instru</b>ctions; <b>repl</b>ies <b>on</b>ly <b>tra</b>ck <b>t</b>he <b>lat</b>est <b>tu</b>rn; <b>accu</b>racy <b>dro</b>ps <b>i</b>n <b>wa</b>ys <b>consi</b>stent <b>wi</b>th <b>miss</b>ing <b>ear</b>ly <b>cont</b>ext.

| <b>Resp</b>onse | <b>Wh</b>en |
|---|---|
| **Restart** | <b>Drif</b>ted <b>bey</b>ond <b>reco</b>very, <b>o</b>r <b>n</b>ew <b>ta</b>sk <b>i</b>n <b>sa</b>me <b>works</b>tream (<b>Proj</b>ect <b>instru</b>ctions/KB <b>car</b>ry <b>ov</b>er; <b>thr</b>ead <b>doe</b>sn'<b>t</b>) |
| **Summarize** | <b>A</b>sk <b>f</b>or <b>sta</b>te <b>summ</b>ary (<b>decis</b>ions, WIP, <b>op</b>en <b>quest</b>ions), <b>pas</b>te <b>in</b>to <b>a</b> <b>n</b>ew <b>ch</b>at |
| **Persist** | <b>In</b>fo <b>nee</b>ded <b>i</b>n <b>a</b>ll <b>fut</b>ure <b>sess</b>ions → <b>Mem</b>ory <b>o</b>r <b>Proj</b>ect KB |

<b>Usa</b>ge <b>lim</b>its: <b>sho</b>rt <b>roll</b>ing <b>sess</b>ion <b>win</b>dow + <b>wee</b>kly <b>lim</b>its <b>o</b>n <b>pa</b>id <b>pla</b>ns (<b>sepa</b>rate <b>wee</b>kly <b>po</b>ol <b>f</b>or <b>t</b>op <b>ti</b>er); <b>va</b>ry <b>b</b>y <b>pl</b>an. <b>F</b>or <b>hea</b>vy <b>wo</b>rk: <b>segm</b>ent <b>tas</b>ks, <b>sa</b>ve <b>inte</b>rim <b>prog</b>ress <b>t</b>o KB, <b>rest</b>art <b>fr</b>om <b>summa</b>ries.

## Exercise: match scenario to configuration

| <b>Ca</b>rd | <b>Configu</b>ration | <b>Fi</b>ts |
|---|---|---|
| A | <b>Proj</b>ect + <b>Ski</b>ll · <b>Son</b>net | <b>Recur</b>ring <b>struc</b>tured <b>ta</b>sk, <b>fix</b>ed <b>for</b>mat |
| B | <b>Rese</b>arch · <b>Son</b>net | <b>Curr</b>ent <b>in</b>fo <b>bey</b>ond <b>trai</b>ning <b>cut</b>off |
| C | <b>Co</b>de <b>Execu</b>tion · <b>Hai</b>ku/<b>Son</b>net | <b>Accu</b>rate <b>calcul</b>ation <b>o</b>n <b>a</b> <b>data</b>set |
| D | <b>Proj</b>ect (KB) + <b>Arti</b>fact · <b>Op</b>us | <b>Nuan</b>ced <b>mul</b>ti-<b>sou</b>rce, <b>hi</b>gh-<b>sta</b>kes <b>delive</b>rable |
| E | <b>Ch</b>at + <b>Arti</b>fact · <b>Son</b>net | <b>O</b>ne-<b>o</b>ff <b>draf</b>ting |
| F | <b>Proj</b>ect + <b>Co</b>de <b>Execu</b>tion + <b>Ski</b>ll · <b>Son</b>net | <b>Recur</b>ring, <b>nume</b>ric, <b>consi</b>stent <b>for</b>mat |

<b>Scena</b>rios (<b>m</b>y <b>answ</b>ers): S1 <b>compe</b>titor <b>laun</b>ches <b>la</b>st 90 <b>da</b>ys → **B**; S2 <b>wee</b>kly <b>meet</b>ing <b>not</b>es, <b>fix</b>ed <b>temp</b>late → **A**; S3 15-<b>pa</b>ge <b>boa</b>rd <b>anal</b>ysis <b>fr</b>om 4 <b>repo</b>rts → **D**; S4 800 <b>sur</b>vey <b>respo</b>nses, <b>rat</b>es <b>b</b>y <b>de</b>pt → **C**; S5 <b>mont</b>hly <b>vari</b>ance <b>anal</b>ysis → **F**; S6 <b>o</b>ne-<b>o</b>ff <b>ven</b>dor <b>rep</b>ly → **E**.
S3 <b>justifi</b>cation: <b>Op</b>us <b>bu</b>ys <b>nuan</b>ced <b>interpr</b>etation <b>o</b>f <b>ambig</b>uous <b>sign</b>als; <b>cos</b>ts <b>spe</b>ed/<b>usa</b>ge.

## Module quiz (with answers)

1. <b>Wee</b>kly <b>inven</b>tory <b>reconci</b>liation, <b>sta</b>ble <b>thres</b>hold <b>d</b>oc, <b>forma</b>tted <b>rep</b>ort → **Project + KB + standing instructions + Code Execution.**
2. <b>Comp</b>ound <b>inte</b>rest, <b>fi</b>ve <b>varia</b>bles → **Code Execution** (<b>veri</b>fied, <b>n</b>ot <b>plaus</b>ible).
3. 500 <b>ven</b>dor <b>agree</b>ments, <b>cle</b>ar <b>rub</b>ric, <b>o</b>ne <b>sess</b>ion → **Haiku** (<b>Op</b>us <b>on</b>ly <b>i</b>f <b>judg</b>ment <b>i</b>s <b>nuan</b>ced).
4. <b>T</b>wo-<b>ho</b>ur <b>sess</b>ion <b>drif</b>ting <b>fr</b>om <b>t</b>he <b>frame</b>work → **new conversation from a summary** (<b>n</b>ot <b>repea</b>ting <b>instru</b>ctions, <b>n</b>ot <b>upgra</b>ding <b>mod</b>el).
5. <b>Ke</b>ep <b>cli</b>ent A <b>cont</b>ext <b>o</b>ut <b>o</b>f <b>cli</b>ent B → **separate Projects + Project-scoped Memory** (<b>n</b>ot <b>Incog</b>nito, <b>n</b>ot <b>man</b>ual <b>clea</b>ring).

## Quick-recall summary

- <b>Dec</b>ide <b>ent</b>ry <b>poi</b>nt <b>bef</b>ore <b>pro</b>mpt: <b>Ch</b>at / <b>Proj</b>ect / <b>Arti</b>fact / <b>Rese</b>arch.
- <b>Lay</b>ers: <b>Proj</b>ects = <b>cont</b>ext, <b>Ski</b>lls = <b>proce</b>dure, <b>Co</b>de <b>Execu</b>tion = <b>veri</b>fied <b>numb</b>ers, <b>Mem</b>ory = <b>conti</b>nuity.
- <b>Proj</b>ect <b>i</b>f 2 <b>o</b>f 3: <b>rec</b>urs, <b>sta</b>ble <b>cont</b>ext, <b>consi</b>stent <b>for</b>mat.
- <b>Hai</b>ku = <b>vol</b>ume/<b>struc</b>ture, <b>Son</b>net = <b>defa</b>ult, <b>Op</b>us = <b>judg</b>ment/<b>hi</b>gh <b>sta</b>kes.
- <b>Cont</b>ext <b>degra</b>ding → <b>rest</b>art, <b>summa</b>rize, <b>pers</b>ist. <b>Varia</b>tion <b>i</b>s <b>inhe</b>rent; <b>rev</b>iew <b>i</b>s <b>struc</b>tural.
