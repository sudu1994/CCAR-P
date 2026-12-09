# Course 11: Delivery Methodology (~40 min, 7 lessons)

> <b>Sou</b>rce: <b>Skil</b>ljar <b>pa</b>th "<b>Cla</b>ude <b>Archi</b>tect", <b>cou</b>rse *<b>Deli</b>very <b>Method</b>ology* (<b>part</b>ner/GSI <b>fram</b>ing). <b>Paraph</b>rased. <b>Scen</b>ario <b>pic</b>ks <b>a</b>re <b>mi</b>ne <b>whe</b>re <b>t</b>he <b>pa</b>ge <b>on</b>ly <b>reve</b>als <b>feed</b>back <b>aft</b>er <b>a</b> <b>cli</b>ck; <b>t</b>he <b>les</b>son 1–4 <b>scena</b>rios <b>sh</b>ow <b>the</b>ir <b>reaso</b>ning <b>inl</b>ine, <b>s</b>o <b>tho</b>se <b>pic</b>ks <b>fol</b>low <b>i</b>t.

## Table of contents

- [1. <b>U</b>se <b>ca</b>se <b>qualifi</b>cation](#1-use-case-qualification)
- [2. <b>Pil</b>ot <b>des</b>ign](#2-pilot-design)
- [3. ROI <b>measur</b>ement](#3-roi-measurement)
- [4. <b>Pha</b>sed <b>roll</b>out <b>a</b>nd <b>t</b>he <b>adop</b>tion <b>cur</b>ve](#4-phased-rollout-and-the-adoption-curve)
- [5. <b>Cham</b>pion <b>enabl</b>ement](#5-champion-enablement)
- [6. <b>S</b>ix <b>fail</b>ure <b>mod</b>es](#6-six-failure-modes)
- [7. <b>T</b>he 30-<b>d</b>ay <b>activ</b>ation](#7-the-30-day-activation)
- [<b>Qui</b>ck-<b>rec</b>all <b>summ</b>ary](#quick-recall-summary)

**Course artifact:** <b>a</b> *<b>Deli</b>very <b>Pl</b>an <b>Pa</b>ck* <b>wi</b>th <b>fo</b>ur <b>sect</b>ions: <b>qualifi</b>cation, <b>pil</b>ot <b>des</b>ign, ROI <b>score</b>card, <b>cham</b>pion <b>pl</b>an.

## 1. Use case qualification

| <b>Marg</b>inal <b>ga</b>in | <b>Struc</b>tural <b>ga</b>in |
|---|---|
| <b>Sa</b>me <b>wo</b>rk, <b>fas</b>ter (<b>autoco</b>mplete, <b>boiler</b>plate, <b>inl</b>ine <b>do</b>cs). <b>Re</b>al <b>b</b>ut <b>diff</b>use, <b>ha</b>rd <b>t</b>o <b>isol</b>ate <b>i</b>n 30 <b>da</b>ys. <b>Go</b>od <b>f</b>or <b>adop</b>tion <b>mome</b>ntum | **Changes what work is possible**: <b>t</b>he <b>un</b>it <b>o</b>f <b>wo</b>rk <b>shi</b>fts (4 <b>peo</b>ple <b>×</b> 6 <b>wee</b>ks → 2 <b>de</b>vs <b>×</b> 2 <b>wee</b>ks). <b>Measu</b>rable <b>bef</b>ore <b>D</b>ay 30; <b>anch</b>ors <b>rene</b>wal |

**Engagement modes:** <b>Mo</b>de 1 = **2-day training activation** (<b>Co</b>de 101 + <b>adm</b>in <b>set</b>up; <b>adop</b>tion <b>sign</b>als, **no ROI data**). <b>Mo</b>de 2 = **30–45 day program** (<b>p</b>re-<b>kick</b>off <b>set</b>up, <b>u</b>se <b>ca</b>se <b>defin</b>ition, <b>midp</b>oint <b>che</b>ck <b>D</b>ay 20–25, <b>clos</b>eout <b>read</b>out <b>prese</b>nted <b>b</b>y <b>champ</b>ions; ROI <b>da</b>ta <b>beca</b>use <b>measur</b>ement <b>exis</b>ted <b>bef</b>ore <b>D</b>ay 1).

**Three patterns that produce structural gains:** **code modernization** (<b>leg</b>acy <b>sta</b>cks, <b>lang</b>uage <b>transl</b>ation, <b>depen</b>dency <b>upgr</b>ades; <b>met</b>ric: <b>Cla</b>ude-<b>assi</b>sted <b>comm</b>its / <b>tot</b>al), **new feature build** (<b>fu</b>ll <b>lo</b>op; <b>met</b>ric: PR <b>cyc</b>le <b>ti</b>me; <b>nee</b>ds <b>cle</b>ar <b>sco</b>pe <b>a</b>nd <b>a</b> <b>we</b>ll-<b>inve</b>sted CLAUDE.md), **code migration** (<b>frame</b>works, <b>clo</b>uds, <b>archite</b>ctures; <b>hi</b>gh <b>vol</b>ume, <b>l</b>ow <b>ambig</b>uity; <b>velo</b>city <b>visi</b>ble <b>i</b>n 2 <b>wee</b>ks).

**Four qualification criteria:** **Volume** (<b>rec</b>urs <b>eno</b>ugh <b>f</b>or 30 <b>da</b>ys <b>o</b>f <b>da</b>ta), **Complexity** (<b>re</b>al <b>leve</b>rage, <b>n</b>ot <b>ju</b>st <b>spe</b>ed), **Measurability** (<b>base</b>line <b>captu</b>rable **before Day 1**, <b>n</b>on-<b>negot</b>iable), **Developer readiness** (<b>will</b>ing <b>t</b>o <b>cha</b>nge <b>work</b>flow, <b>n</b>ot <b>ju</b>st <b>t</b>ry <b>a</b> <b>to</b>ol).

> <b>Hi</b>gh <b>compl</b>exity <b>b</b>ut <b>n</b>ot <b>measu</b>rable = <b>n</b>ot <b>a</b> <b>pil</b>ot <b>candi</b>date; <b>i</b>t'<b>s</b> <b>a</b> <b>ri</b>sk.

**Scenario (Arvana, 60 devs):** <b>Ja</b>va→<b>Spr</b>ing <b>Bo</b>ot <b>migra</b>tion (<b>n</b>ot <b>un</b>it <b>tes</b>ts <b>a</b>t 82% <b>cove</b>rage; <b>n</b>ot <b>bo</b>th) → <b>base</b>line **PR cycle time ticket-to-merge** (<b>n</b>ot <b>se</b>lf-<b>repo</b>rted <b>hou</b>rs; <b>n</b>ot <b>lin</b>es <b>o</b>f <b>co</b>de) → <b>coh</b>ort **8–10 devs who own the migration backlog**.

## 2. Pilot design

- **Cohort = use case owners**, <b>n</b>ot <b>will</b>ing <b>enthus</b>iasts (<b>the</b>ir <b>da</b>ta <b>doe</b>sn'<b>t</b> <b>extrap</b>olate <b>o</b>r <b>surv</b>ive <b>a</b> CIO <b>read</b>out).
- <b>Scop</b>ing <b>ste</b>ps: <b>def</b>ine <b>t</b>he <b>u</b>se <b>ca</b>se <b>preci</b>sely ("<b>Ja</b>va→<b>Spr</b>ing <b>Bo</b>ot <b>migra</b>tion <b>o</b>f <b>t</b>he <b>au</b>th <b>serv</b>ice <b>mod</b>ule"); <b>pi</b>ck <b>coh</b>ort <b>b</b>y **ownership, not availability**; <b>s</b>et <b>dura</b>tion <b>f</b>or **≥ 2 full task cycles per developer** (25–30 <b>da</b>ys <b>f</b>or <b>mo</b>st <b>migra</b>tion <b>wo</b>rk); **lock scope before Day 1** (<b>n</b>ew <b>ide</b>as → <b>Pha</b>se 2).
- **Success criteria before Day 1:** <b>base</b>line <b>met</b>ric, **target threshold** ("25% <b>reduc</b>tion <b>i</b>n PR <b>cyc</b>le <b>ti</b>me" <b>i</b>s <b>a</b> <b>cla</b>im; "<b>impr</b>oved" <b>i</b>sn'<b>t</b>), <b>measur</b>ement <b>met</b>hod (<b>exis</b>ting <b>tool</b>ing > <b>se</b>lf-<b>rep</b>ort), <b>tar</b>get <b>da</b>te.
- <b>For</b>mat: "[<b>Met</b>ric] <b>wi</b>ll [<b>impr</b>ove/<b>decr</b>ease] <b>b</b>y [<b>thres</b>hold] <b>comp</b>ared <b>t</b>o <b>t</b>he <b>D</b>ay 1 <b>base</b>line <b>b</b>y [<b>da</b>te]."

> A <b>crite</b>rion <b>y</b>ou <b>c</b>an'<b>t</b> <b>meas</b>ure <b>bef</b>ore <b>D</b>ay 1 <b>i</b>s <b>a</b> <b>hypot</b>hesis, <b>n</b>ot <b>a</b> <b>commi</b>tment.

**Scenario (Kellner, C++→Rust):** <b>t</b>he **8 migration owners**; **PR cycle time with Day 1 baseline**; <b>m</b>id-<b>pil</b>ot <b>d</b>oc <b>proj</b>ect → **log for Phase 2, protect scope**.

## 3. ROI measurement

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

## 4. Phased rollout and the adoption curve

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

## 5. Champion enablement

- **Does:** <b>maint</b>ains/<b>evol</b>ves CLAUDE.md, <b>wee</b>kly <b>off</b>ice <b>hou</b>rs <b>o</b>r <b>te</b>am <b>chan</b>nel, <b>onbo</b>ards <b>n</b>ew <b>de</b>vs, <b>escal</b>ates <b>bloc</b>kers. **Doesn't:** <b>bec</b>ome <b>t</b>he <b>on</b>ly <b>exp</b>ert/<b>he</b>lp <b>de</b>sk (<b>frag</b>ile).
- **Needs:** <b>popul</b>ated CLAUDE.md, **custom command catalogue of 3–5+ commands**, <b>escal</b>ation <b>li</b>ne <b>t</b>o <b>t</b>he <b>consu</b>ltant. <b>Hand</b>off <b>conver</b>sation **before** <b>D</b>ay 30.
- **Good candidate:** <b>sen</b>ior <b>eno</b>ugh <b>t</b>o <b>sha</b>pe <b>nor</b>ms, <b>techn</b>ical <b>eno</b>ugh <b>f</b>or CLAUDE.<b>m</b>d <b>a</b>nd <b>comm</b>ands, **intrinsically motivated** (<b>se</b>lf-<b>ident</b>ifies <b>i</b>n <b>Pha</b>se 2).
- CLAUDE.<b>m</b>d = **institutional memory Claude reads every session**; ~30 <b>m</b>in/<b>we</b>ek <b>o</b>f <b>upk</b>eep <b>compo</b>unds. <b>Hand</b>off <b>mu</b>st <b>incl</b>ude <b>a</b>n **enterprise-level CLAUDE.md**, **≥ 1 repo-specific CLAUDE.md** <b>f</b>or <b>t</b>he <b>pil</b>ot <b>proj</b>ect, <b>a</b>nd <b>t</b>he <b>comm</b>and <b>catal</b>ogue (<b>frontm</b>atter, <b>param</b>eter <b>descri</b>ptions, <b>exam</b>ple <b>invoca</b>tions).

> <b>Deplo</b>yment <b>qual</b>ity 90 <b>da</b>ys <b>aft</b>er <b>y</b>ou <b>lea</b>ve = <b>qual</b>ity <b>o</b>f <b>t</b>he CLAUDE.<b>m</b>d <b>y</b>ou <b>ha</b>nd <b>ov</b>er.

<b>Tr</b>ue/<b>fal</b>se: <b>cham</b>pion <b>sho</b>uld <b>b</b>e <b>t</b>he <b>mo</b>st <b>techni</b>cally <b>adva</b>nced <b>d</b>ev → **False** (<b>influ</b>ence + <b>motiv</b>ation <b>mat</b>ter <b>mo</b>re); CLAUDE.<b>m</b>d <b>sho</b>uld <b>b</b>e <b>final</b>ized <b>bef</b>ore <b>t</b>he <b>engag</b>ement <b>en</b>ds → **False** (<b>liv</b>ing <b>docu</b>ment <b>wi</b>th <b>a</b>n <b>own</b>er); <b>cus</b>tom <b>comm</b>ands <b>opti</b>onal <b>f</b>or <b>sma</b>ll <b>tea</b>ms → **False** (3–5 <b>i</b>s <b>n</b>on-<b>negot</b>iable).

## 6. Six failure modes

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

## 7. The 30-day activation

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

## Quick-recall summary

- <b>Qual</b>ify: <b>struc</b>tural > <b>marg</b>inal; <b>vol</b>ume, <b>compl</b>exity, **measurability**, <b>readi</b>ness.
- <b>Mo</b>de 2 (30–45 <b>da</b>ys) <b>prod</b>uces ROI <b>da</b>ta; <b>Mo</b>de 1 (2-<b>d</b>ay <b>trai</b>ning) <b>doe</b>sn'<b>t</b>.
- <b>Coh</b>ort = <b>u</b>se <b>ca</b>se <b>own</b>ers; ≥ 2 <b>ta</b>sk <b>cyc</b>les; <b>sco</b>pe <b>loc</b>ked; <b>crit</b>eria <b>wi</b>th <b>thres</b>hold + <b>da</b>te <b>bef</b>ore <b>D</b>ay 1.
- <b>O</b>ne <b>head</b>line <b>met</b>ric + <b>o</b>ne <b>busi</b>ness <b>transl</b>ation; <b>fo</b>ur <b>met</b>ric <b>categ</b>ories.
- <b>Adop</b>tion: <b>We</b>ek 1 <b>d</b>ip, <b>plat</b>eau; <b>Co</b>de 201 <b>bre</b>aks <b>i</b>t; <b>pe</b>er <b>dem</b>os <b>spr</b>ead <b>i</b>t.
- <b>Cham</b>pion <b>b</b>y <b>D</b>ay 15; 3–5 <b>comm</b>ands; CLAUDE.<b>m</b>d <b>i</b>s <b>liv</b>ing.
- <b>Rhy</b>thm: CoE <b>D</b>ay 8/15, <b>off</b>ice <b>hou</b>rs <b>han</b>ded <b>t</b>o <b>cham</b>pion, <b>read</b>out 48 <b>h</b> <b>ear</b>ly, <b>spon</b>sor <b>pres</b>ent.
