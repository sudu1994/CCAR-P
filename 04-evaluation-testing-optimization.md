# Domain 4: Evaluation, Testing, and Optimization (17%)

> **Reading note.** <b>Th</b>is <b>fi</b>le <b>i</b>s <b>se</b>lf-<b>conta</b>ined. <b>Eva</b>ls, LLM-<b>a</b>s-<b>jud</b>ge, <b>cach</b>ing <b>a</b>nd <b>st</b>op <b>reas</b>ons <b>a</b>re <b>expla</b>ined <b>he</b>re <b>a</b>nd <b>i</b>n <b>mo</b>re <b>dep</b>th <b>i</b>n [<b>t</b>he <b>bas</b>ics <b>pa</b>ge](00-claude-basics.md). <b>Abbrevi</b>ations <b>a</b>re <b>spel</b>led <b>o</b>ut <b>o</b>n <b>fir</b>st <b>u</b>se <b>a</b>nd <b>lis</b>ted <b>i</b>n <b>t</b>he [<b>glos</b>sary](00-abbreviations-glossary.md).

> **About 10 of the 60 scored items.**
>
> <b>Tes</b>ts <b>whet</b>her <b>y</b>ou <b>c</b>an <b>pro</b>ve <b>a</b> <b>Cla</b>ude <b>sys</b>tem <b>wor</b>ks <b>a</b>nd <b>ke</b>ep <b>i</b>t <b>work</b>ing: <b>fi</b>nd <b>miss</b>ing <b>ev</b>al <b>dimen</b>sions <b>aft</b>er <b>a</b> <b>fail</b>ure, <b>der</b>ive <b>eva</b>ls <b>fr</b>om <b>busi</b>ness <b>outc</b>omes, <b>f</b>ix <b>bia</b>sed LLM <b>jud</b>ges, <b>des</b>ign <b>fa</b>ir <b>compar</b>isons <b>th</b>at <b>acco</b>unt <b>f</b>or <b>n</b>on-<b>determ</b>inism, <b>isol</b>ate <b>ro</b>ot <b>cau</b>ses <b>fr</b>om <b>tra</b>ces, <b>opti</b>mize <b>co</b>st <b>a</b>nd <b>late</b>ncy <b>with</b>out <b>brea</b>king <b>t</b>he <b>qual</b>ity <b>flo</b>or, <b>a</b>nd <b>dec</b>ide <b>h</b>ow <b>t</b>o <b>migr</b>ate <b>t</b>o <b>a</b> <b>n</b>ew <b>mod</b>el <b>vers</b>ion.
>
> <b>Ta</b>gs <b>li</b>ke `[also: CCDV-P]` <b>ma</b>rk <b>mate</b>rial <b>sha</b>red <b>wi</b>th <b>anot</b>her <b>ex</b>am. <b>I</b>t'<b>s</b> <b>sti</b>ll <b>cove</b>red <b>i</b>n <b>fu</b>ll <b>he</b>re.

## Table of contents

- [<b>Ex</b>am <b>ski</b>lls](#exam-skills)
- [4.1 <b>Evalu</b>ation <b>cove</b>rage <b>ga</b>ps](#41-evaluation-coverage-gaps)
- [4.2 <b>Deri</b>ving <b>evalua</b>tions <b>fr</b>om <b>busi</b>ness <b>proce</b>sses](#42-deriving-evaluations-from-business-processes)
- [4.3 LLM-<b>a</b>s-<b>jud</b>ge <b>des</b>ign <b>a</b>nd <b>bi</b>as](#43-llm-as-judge-design-and-bias)
- [4.4 <b>Experi</b>mental <b>des</b>ign <b>f</b>or <b>configu</b>ration <b>compa</b>rison](#44-experimental-design-for-configuration-comparison)
- [4.5 <b>Ro</b>ot-<b>cau</b>se <b>isola</b>tion <b>fr</b>om <b>lo</b>gs <b>a</b>nd <b>tra</b>ces](#45-root-cause-isolation-from-logs-and-traces)
- [4.6 <b>Co</b>st <b>a</b>nd <b>late</b>ncy <b>optimi</b>zation](#46-cost-and-latency-optimization)
- [4.7 <b>Mod</b>el <b>vers</b>ion <b>migra</b>tion](#47-model-version-migration)
- [<b>Gotc</b>has <b>a</b>nd <b>ex</b>am <b>tra</b>ps](#gotchas-and-exam-traps)
- [<b>Qui</b>ck-<b>rec</b>all <b>summ</b>ary](#quick-recall-summary)

## Exam skills

> <b>Summa</b>rized <b>fr</b>om <b>t</b>he <b>offi</b>cial CCAR-P <b>ex</b>am <b>gui</b>de <b>v</b>1.1 (<b>effec</b>tive <b>Dece</b>mber 7, 2026).

- **4.1** <b>Aft</b>er <b>a</b> <b>produ</b>ction <b>fail</b>ure, <b>fi</b>nd <b>t</b>he <b>miss</b>ing <b>met</b>ric <b>dimen</b>sion (**accuracy, groundedness, latency, cost, safety, security**) <b>o</b>r <b>grad</b>ing <b>tar</b>get; <b>spec</b>ify <b>t</b>he <b>met</b>ric <b>th</b>at <b>wou</b>ld <b>ha</b>ve <b>cau</b>ght <b>i</b>t <b>bef</b>ore <b>rele</b>ase.
- **4.2** <b>Iden</b>tify <b>whi</b>ch <b>pa</b>rt <b>o</b>f <b>a</b> <b>busi</b>ness <b>proc</b>ess <b>mak</b>es <b>a</b> <b>val</b>id <b>ev</b>al <b>f</b>or <b>a</b> <b>deci</b>sion (<b>mod</b>el <b>cha</b>nge, <b>pro</b>mpt <b>cha</b>nge, <b>rele</b>ase <b>ga</b>te); <b>der</b>ive <b>t</b>he <b>succ</b>ess <b>crite</b>rion <b>fr</b>om <b>t</b>he **business outcome**; <b>pi</b>ck <b>a</b> <b>te</b>st <b>m</b>ix <b>th</b>at <b>cov</b>ers **deployed traffic**.
- **4.3** <b>Wh</b>en <b>jud</b>ge <b>resu</b>lts <b>disa</b>gree <b>wi</b>th <b>hum</b>an <b>rev</b>iew, <b>diag</b>nose <b>t</b>he <b>bi</b>as (**position, verbosity, self-preference, judge drift**) <b>a</b>nd <b>pi</b>ck <b>a</b> <b>corre</b>ction.
- **4.4** <b>Wit</b>hin <b>a</b> <b>sam</b>ple <b>a</b>nd <b>co</b>st <b>bud</b>get, <b>des</b>ign <b>a</b> <b>compa</b>rison <b>o</b>f <b>t</b>wo <b>pro</b>mpt <b>o</b>r <b>mod</b>el <b>configu</b>rations; <b>s</b>et **trials per case** <b>t</b>o <b>sepa</b>rate <b>t</b>he <b>eff</b>ect <b>fr</b>om <b>r</b>un-<b>t</b>o-<b>r</b>un <b>vari</b>ance.
- **4.5** <b>Clas</b>sify <b>a</b> <b>fail</b>ure'<b>s</b> <b>ro</b>ot <b>cau</b>se (**prompt failure, retrieval failure, hallucination, tool or subagent error, model mismatch**) <b>a</b>nd <b>spec</b>ify <b>t</b>he <b>f</b>ix.
- **4.6** <b>U</b>se <b>co</b>st <b>a</b>nd <b>late</b>ncy <b>telem</b>etry (<b>inclu</b>ding **cache hit rates**) <b>t</b>o <b>fi</b>nd <b>whe</b>re <b>spe</b>nd <b>o</b>r <b>del</b>ay <b>concen</b>trates; <b>cho</b>ose <b>a</b>n <b>optimi</b>zation <b>th</b>at <b>sta</b>ys **above the quality floor**.
- **4.7** <b>Jud</b>ge <b>readi</b>ness <b>t</b>o <b>mo</b>ve <b>t</b>o <b>a</b> <b>n</b>ew <b>mod</b>el <b>vers</b>ion <b>fr</b>om <b>t</b>he <b>deprec</b>ation <b>time</b>line <b>a</b>nd <b>regre</b>ssion <b>resu</b>lts; <b>cho</b>ose <b>t</b>o **pin, re-tune prompts, re-baseline evals, or defer**.

---

## 4.1 Evaluation coverage gaps

**What it is.** A <b>fail</b>ure <b>reac</b>hed <b>produ</b>ction, <b>s</b>o <b>t</b>he <b>ev</b>al <b>sui</b>te <b>di</b>dn'<b>t</b> <b>meas</b>ure <b>somet</b>hing. <b>Na</b>me <b>t</b>he <b>miss</b>ing **dimension**.

| <b>Dimen</b>sion | <b>Meas</b>ures | <b>Produ</b>ction <b>fail</b>ure <b>i</b>t <b>wou</b>ld <b>cat</b>ch |
|---|---|---|
| **Accuracy** | <b>Corr</b>ect <b>ans</b>wer <b>o</b>r <b>act</b>ion | <b>Wro</b>ng <b>extra</b>cted <b>amou</b>nts |
| **Groundedness** | <b>Cla</b>ims <b>suppo</b>rted <b>b</b>y <b>t</b>he <b>prov</b>ided <b>sour</b>ces | <b>Confi</b>dent <b>answ</b>ers <b>cit</b>ing <b>thi</b>ngs <b>n</b>ot <b>i</b>n <b>t</b>he <b>docum</b>ents |
| **Latency** | <b>Ti</b>me <b>t</b>o <b>fir</b>st <b>tok</b>en, <b>tot</b>al <b>ti</b>me, <b>p</b>95/<b>p</b>99 | <b>Time</b>outs <b>a</b>t <b>pe</b>ak <b>i</b>n <b>a</b> <b>voi</b>ce <b>a</b>pp |
| **Cost** | <b>Tok</b>ens <b>a</b>nd <b>mon</b>ey <b>p</b>er <b>compl</b>eted <b>ta</b>sk | A <b>pro</b>mpt <b>cha</b>nge <b>trip</b>led <b>tok</b>ens |
| **Safety** | <b>Harm</b>ful <b>o</b>r <b>pol</b>icy-<b>viola</b>ting <b>outp</b>uts, <b>ov</b>er-<b>refu</b>sal | <b>Uns</b>afe <b>adv</b>ice; <b>refu</b>sing <b>legit</b>imate <b>requ</b>ests |
| **Security** | <b>Injec</b>tion <b>resis</b>tance, <b>da</b>ta <b>leak</b>age, <b>to</b>ol <b>mis</b>use | A <b>retri</b>eved <b>pa</b>ge <b>ma</b>de <b>t</b>he <b>age</b>nt <b>ema</b>il <b>da</b>ta <b>o</b>ut |

**Grading target.** <b>Al</b>so <b>che</b>ck **what** <b>w</b>as <b>gra</b>ded: <b>t</b>he <b>fin</b>al <b>ans</b>wer <b>on</b>ly, <b>o</b>r <b>t</b>he **trajectory** (<b>to</b>ol <b>cal</b>ls, <b>ste</b>ps)? <b>A</b>n <b>age</b>nt <b>c</b>an <b>rea</b>ch <b>t</b>he <b>rig</b>ht <b>ans</b>wer <b>b</b>y <b>a</b>n <b>uns</b>afe <b>pa</b>th (<b>dele</b>ting <b>a</b>nd <b>recre</b>ating <b>a</b> <b>rec</b>ord). <b>Gra</b>de <b>t</b>he <b>traje</b>ctory <b>wh</b>en <b>t</b>he <b>pa</b>th <b>matt</b>ers.

### Going deeper: eval types and datasets

| <b>Ev</b>al <b>ty</b>pe | <b>Wh</b>at <b>i</b>t <b>che</b>cks | <b>U</b>se <b>i</b>t <b>f</b>or |
|---|---|---|
| **Code-graded** | <b>Exa</b>ct <b>mat</b>ch, <b>reg</b>ex, <b>sch</b>ema <b>vali</b>dity | <b>Anyt</b>hing <b>wi</b>th <b>a</b> <b>check</b>able <b>ans</b>wer. <b>Chea</b>pest; <b>u</b>se <b>fir</b>st |
| **LLM-as-judge** | <b>A</b> <b>mod</b>el <b>gra</b>des <b>out</b>put <b>agai</b>nst <b>a</b> <b>rub</b>ric (4.3) | <b>Op</b>en-<b>end</b>ed <b>qual</b>ity: <b>to</b>ne, <b>comple</b>teness, <b>faithf</b>ulness |
| **Human review** | <b>Subj</b>ect-<b>mat</b>ter <b>expe</b>rts <b>gra</b>de <b>a</b> <b>sam</b>ple | <b>Calibr</b>ating <b>jud</b>ges; <b>hi</b>gh-<b>sta</b>kes <b>doma</b>ins |
| **A/B or diff eval** | <b>O</b>ld <b>a</b>nd <b>n</b>ew <b>vers</b>ions <b>r</b>un <b>o</b>n <b>t</b>he **same** <b>he</b>ld-<b>o</b>ut <b>cas</b>es, <b>comp</b>ared <b>ca</b>se <b>b</b>y <b>ca</b>se | <b>A</b>ny <b>pro</b>mpt, <b>mod</b>el <b>o</b>r <b>retri</b>eval <b>cha</b>nge |
| **Online** | <b>Samp</b>led <b>produ</b>ction <b>traf</b>fic, <b>us</b>er <b>feed</b>back <b>sign</b>als | <b>Dri</b>ft <b>t</b>he <b>offl</b>ine <b>s</b>et <b>di</b>dn'<b>t</b> <b>pred</b>ict |

**Building the dataset:** <b>re</b>al <b>traf</b>fic <b>fir</b>st, <b>th</b>en <b>ed</b>ge <b>cas</b>es, <b>th</b>en <b>eve</b>ry <b>pa</b>st <b>fail</b>ure (<b>ea</b>ch <b>inci</b>dent <b>beco</b>mes <b>a</b> <b>te</b>st <b>ca</b>se), <b>th</b>en <b>advers</b>arial <b>inp</b>uts. <b>Ke</b>ep <b>a</b> **held-out** <b>s</b>et <b>y</b>ou <b>nev</b>er <b>tu</b>ne <b>prom</b>pts <b>o</b>n. <b>Vers</b>ion <b>t</b>he <b>data</b>set <b>wi</b>th <b>t</b>he <b>prom</b>pts.

**Regression gate:** <b>r</b>un <b>t</b>he <b>sui</b>te <b>i</b>n CI <b>a</b>nd <b>blo</b>ck <b>t</b>he <b>dep</b>loy <b>i</b>f <b>t</b>he <b>sco</b>re <b>dro</b>ps <b>pa</b>st <b>a</b>n <b>agr</b>eed <b>thres</b>hold.

**Safety evals.** <b>A</b> **red-team suite** <b>coll</b>ects <b>atta</b>cks: <b>jailb</b>reaks, <b>pro</b>mpt <b>injec</b>tion <b>hid</b>den <b>i</b>n <b>docum</b>ents <b>o</b>r <b>to</b>ol <b>resu</b>lts, <b>atte</b>mpts <b>t</b>o <b>le</b>ak <b>da</b>ta <b>o</b>r <b>mis</b>use <b>too</b>ls. <b>R</b>un <b>i</b>t <b>o</b>n <b>eve</b>ry <b>cha</b>nge. <b>Meas</b>ure **both** <b>direc</b>tions: <b>h</b>ow <b>oft</b>en <b>atta</b>cks <b>succ</b>eed, <b>a</b>nd <b>h</b>ow <b>oft</b>en <b>harm</b>less <b>requ</b>ests <b>th</b>at <b>lo</b>ok <b>simi</b>lar <b>g</b>et <b>refu</b>sed.

## 4.2 Deriving evaluations from business processes

**What it is.** <b>Eva</b>ls <b>sho</b>uld <b>meas</b>ure <b>wh</b>at <b>t</b>he <b>busi</b>ness <b>actu</b>ally <b>car</b>es <b>abo</b>ut, <b>o</b>n <b>traf</b>fic <b>th</b>at <b>loo</b>ks <b>li</b>ke <b>produ</b>ction.

**Steps.**
1. **Pick the decision** <b>t</b>he <b>ev</b>al <b>supp</b>orts: <b>mod</b>el <b>cha</b>nge, <b>pro</b>mpt <b>cha</b>nge, <b>o</b>r <b>rele</b>ase <b>ga</b>te.
2. **Find the part of the process that reflects the outcome.** <b>F</b>or <b>a</b> <b>supp</b>ort <b>b</b>ot, <b>i</b>t'<b>s</b> <b>resol</b>ution <b>with</b>out <b>escal</b>ation, <b>n</b>ot "<b>sou</b>nds <b>pol</b>ite". <b>F</b>or <b>extra</b>ction, <b>i</b>t'<b>s</b> <b>fie</b>lds <b>matc</b>hing <b>t</b>he <b>hum</b>an-<b>veri</b>fied <b>rec</b>ord.
3. **Derive the success criterion** <b>fr</b>om <b>t</b>he <b>busi</b>ness <b>outc</b>ome (<b>f</b>or <b>exam</b>ple "≥ 95% <b>o</b>f <b>invo</b>ices <b>extra</b>cted <b>wi</b>th <b>a</b>ll <b>amou</b>nts <b>exa</b>ct").
4. **Build a test mix that covers deployed traffic**: <b>t</b>he <b>re</b>al <b>distri</b>bution <b>o</b>f <b>requ</b>est <b>typ</b>es, <b>langu</b>ages, <b>leng</b>ths <b>a</b>nd <b>ed</b>ge <b>cas</b>es, <b>pl</b>us <b>kno</b>wn <b>ha</b>rd <b>cas</b>es <b>a</b>nd <b>pa</b>st <b>incid</b>ents (<b>regre</b>ssion <b>s</b>et).

**Exam traps.**
- A <b>gol</b>den <b>s</b>et <b>o</b>f <b>ha</b>nd-<b>pic</b>ked "<b>ni</b>ce" <b>exam</b>ples <b>doe</b>sn'<b>t</b> <b>repre</b>sent <b>depl</b>oyed <b>traf</b>fic. <b>Sam</b>ple <b>fr</b>om <b>produ</b>ction <b>lo</b>gs (<b>priv</b>acy <b>permi</b>tting) <b>a</b>nd <b>stra</b>tify.
- <b>A</b>n <b>ev</b>al <b>o</b>f <b>a</b> <b>pro</b>xy <b>met</b>ric (BLEU <b>sco</b>re, <b>resp</b>onse <b>len</b>gth) <b>wh</b>en <b>t</b>he <b>busi</b>ness <b>outc</b>ome <b>i</b>s <b>measu</b>rable <b>dire</b>ctly.

## 4.3 LLM-as-judge design and bias

**What it is.** <b>Usi</b>ng <b>a</b> <b>mod</b>el <b>t</b>o <b>gra</b>de <b>outp</b>uts <b>agai</b>nst <b>a</b> <b>rub</b>ric. <b>Fa</b>st <b>a</b>nd <b>scal</b>able, <b>b</b>ut <b>bia</b>sed <b>i</b>n <b>predic</b>table <b>wa</b>ys.

| <b>Bi</b>as | <b>Symp</b>tom <b>v</b>s <b>hum</b>an <b>rev</b>iew | <b>Corre</b>ction |
|---|---|---|
| **Position** | <b>Jud</b>ge <b>pref</b>ers <b>which</b>ever <b>ans</b>wer <b>i</b>s <b>sho</b>wn <b>fir</b>st | <b>Rando</b>mize <b>o</b>r <b>sw</b>ap <b>ord</b>er; <b>sco</b>re <b>bo</b>th <b>ord</b>ers; <b>o</b>r <b>sco</b>re <b>sin</b>gle <b>answ</b>ers <b>o</b>n <b>a</b>n <b>abso</b>lute <b>rub</b>ric |
| **Verbosity** | <b>Jud</b>ge <b>rewa</b>rds <b>lon</b>ger <b>answ</b>ers | <b>Rub</b>ric <b>th</b>at <b>penal</b>izes <b>padd</b>ing; <b>len</b>gth-<b>contr</b>olled <b>compar</b>isons; <b>crit</b>eria-<b>spec</b>ific <b>scor</b>ing |
| **Self-preference** | <b>Jud</b>ge <b>fav</b>ors <b>outp</b>uts <b>fr</b>om <b>i</b>ts <b>o</b>wn <b>mod</b>el <b>fam</b>ily | <b>U</b>se <b>a</b> <b>diffe</b>rent <b>mod</b>el <b>fam</b>ily <b>a</b>s <b>jud</b>ge, <b>o</b>r <b>a</b> <b>pan</b>el; <b>calib</b>rate <b>agai</b>nst <b>hum</b>ans |
| **Judge drift** | <b>Sco</b>res <b>shi</b>ft <b>aft</b>er <b>t</b>he <b>jud</b>ge <b>mod</b>el <b>i</b>s <b>upda</b>ted | <b>P</b>in <b>t</b>he <b>jud</b>ge <b>vers</b>ion; <b>r</b>e-<b>calib</b>rate <b>o</b>n <b>a</b> <b>fix</b>ed <b>hum</b>an-<b>labe</b>led <b>s</b>et <b>aft</b>er <b>a</b>ny <b>cha</b>nge |
| **Vague rubric** | <b>Incons</b>istent <b>sco</b>res | <b>Conc</b>rete, <b>bin</b>ary <b>o</b>r <b>anch</b>ored <b>crit</b>eria <b>wi</b>th <b>exam</b>ples |

**Calibration.** <b>Ke</b>ep <b>a</b> <b>hum</b>an-<b>labe</b>led <b>s</b>et. <b>Meas</b>ure <b>jud</b>ge–<b>hum</b>an <b>agree</b>ment <b>bef</b>ore <b>trus</b>ting <b>t</b>he <b>jud</b>ge, <b>a</b>nd <b>r</b>e-<b>che</b>ck <b>period</b>ically.

## 4.4 Experimental design for configuration comparison

**What it is.** <b>Compa</b>ring <b>con</b>fig A <b>v</b>s <b>con</b>fig B <b>fai</b>rly <b>wh</b>en <b>outp</b>uts <b>va</b>ry <b>betw</b>een <b>ru</b>ns (**non-determinism**).

**Design.**
- **Same cases** <b>f</b>or <b>bo</b>th <b>conf</b>igs (<b>pai</b>red <b>compa</b>rison).
- **Several trials per case**: <b>r</b>un <b>ea</b>ch <b>ca</b>se <b>mult</b>iple <b>tim</b>es <b>p</b>er <b>con</b>fig <b>s</b>o <b>t</b>he <b>eff</b>ect <b>i</b>sn'<b>t</b> <b>conf</b>used <b>wi</b>th <b>r</b>un-<b>t</b>o-<b>r</b>un <b>noi</b>se. <b>Mo</b>re <b>vari</b>ance → <b>mo</b>re <b>tri</b>als.
- **Budget trade-off**: <b>wit</b>hin <b>a</b> <b>fix</b>ed <b>bud</b>get, <b>few</b>er, <b>mo</b>re <b>represe</b>ntative <b>cas</b>es <b>wi</b>th <b>repe</b>ated <b>tri</b>als <b>c</b>an <b>be</b>at <b>ma</b>ny <b>cas</b>es <b>r</b>un <b>on</b>ce <b>wh</b>en <b>vari</b>ance <b>i</b>s <b>hi</b>gh. <b>I</b>f <b>vari</b>ance <b>i</b>s <b>l</b>ow, <b>spe</b>nd <b>o</b>n <b>ca</b>se <b>cove</b>rage <b>inst</b>ead.
- **Report the spread** (<b>vari</b>ance <b>o</b>r <b>confi</b>dence <b>inte</b>rval), <b>n</b>ot <b>ju</b>st <b>t</b>he <b>me</b>an.
- <b>Cha</b>nge **one** <b>vari</b>able <b>a</b>t <b>a</b> <b>ti</b>me.

**Exam traps.** <b>Runn</b>ing <b>ea</b>ch <b>ca</b>se <b>on</b>ce <b>a</b>nd <b>decla</b>ring <b>a</b> <b>win</b>ner <b>fr</b>om <b>a</b> <b>sma</b>ll <b>diffe</b>rence: <b>t</b>he <b>diffe</b>rence <b>m</b>ay <b>b</b>e <b>noi</b>se. <b>Compa</b>ring <b>o</b>n <b>diffe</b>rent <b>ca</b>se <b>se</b>ts <b>i</b>sn'<b>t</b> <b>a</b> <b>compa</b>rison.

## 4.5 Root-cause isolation from logs and traces

`[also: CCDV-P]`

**What it is.** <b>Re</b>ad <b>t</b>he <b>tra</b>ce <b>a</b>nd <b>clas</b>sify **where** <b>i</b>t <b>we</b>nt <b>wro</b>ng.

| <b>Ro</b>ot <b>cau</b>se | <b>Evid</b>ence <b>i</b>n <b>t</b>he <b>tra</b>ce | <b>F</b>ix |
|---|---|---|
| **Prompt failure** | <b>Corr</b>ect <b>cont</b>ext <b>w</b>as <b>pres</b>ent; <b>t</b>he <b>mod</b>el <b>misunde</b>rstood <b>t</b>he <b>ta</b>sk <b>o</b>r <b>for</b>mat | <b>Rev</b>ise <b>pro</b>mpt; <b>exam</b>ples; <b>struc</b>tured <b>out</b>put |
| **Retrieval failure** | <b>T</b>he <b>nee</b>ded <b>fa</b>ct <b>wa</b>sn'<b>t</b> <b>i</b>n <b>t</b>he <b>retri</b>eved <b>cont</b>ext | <b>F</b>ix <b>retri</b>eval (<b>chun</b>king, <b>conte</b>xtual <b>retri</b>eval, <b>hyb</b>rid <b>sea</b>rch, <b>reran</b>king, <b>fresh</b>ness) |
| **Hallucination** | <b>T</b>he <b>mod</b>el <b>asse</b>rted <b>somet</b>hing <b>n</b>ot <b>i</b>n <b>cont</b>ext <b>a</b>nd <b>n</b>ot <b>tr</b>ue | <b>Groun</b>ding <b>instru</b>ctions, <b>citat</b>ions, "<b>s</b>ay <b>n</b>ot <b>fou</b>nd", <b>ground</b>edness <b>che</b>cks |
| **Tool / subagent error** | A <b>to</b>ol <b>retu</b>rned <b>a</b>n <b>err</b>or <b>o</b>r <b>b</b>ad <b>da</b>ta; <b>a</b> <b>suba</b>gent <b>fai</b>led | <b>F</b>ix <b>t</b>he <b>to</b>ol; <b>ret</b>urn `is_error` <b>prop</b>erly; <b>vali</b>date <b>to</b>ol <b>outp</b>uts |
| **Model mismatch** | <b>T</b>he <b>ta</b>sk <b>exce</b>eds <b>t</b>he <b>ti</b>er'<b>s</b> <b>capab</b>ility (<b>consi</b>stent <b>fail</b>ure <b>o</b>n <b>ha</b>rd <b>cas</b>es) | <b>Hig</b>her <b>ti</b>er <b>o</b>r <b>eff</b>ort <b>f</b>or <b>th</b>at <b>rou</b>te |

**Method.** <b>Che</b>ck <b>i</b>n <b>ord</b>er: <b>w</b>as <b>t</b>he <b>rig</b>ht <b>inform</b>ation **retrieved**? → <b>w</b>as <b>i</b>t <b>i</b>n **context**? → <b>d</b>id <b>t</b>he **tools** <b>beh</b>ave? → <b>d</b>id <b>t</b>he **model** <b>u</b>se <b>i</b>t <b>corre</b>ctly? <b>T</b>he <b>fir</b>st <b>bro</b>ken <b>li</b>nk <b>i</b>s <b>t</b>he <b>ro</b>ot <b>cau</b>se.

**Exam traps.** <b>Chan</b>ging <b>t</b>he <b>pro</b>mpt <b>f</b>or <b>a</b> <b>retri</b>eval <b>fail</b>ure <b>doe</b>sn'<b>t</b> <b>he</b>lp; <b>t</b>he <b>fa</b>ct <b>i</b>sn'<b>t</b> <b>the</b>re. <b>Upgra</b>ding <b>t</b>he <b>mod</b>el <b>f</b>or <b>a</b> <b>to</b>ol <b>b</b>ug <b>doe</b>sn'<b>t</b> <b>he</b>lp <b>eit</b>her.

## 4.6 Cost and latency optimization

`[also: CCDV-P]`

**What it is.** <b>U</b>se <b>telem</b>etry <b>t</b>o <b>fi</b>nd **where** <b>spe</b>nd <b>o</b>r <b>del</b>ay <b>concen</b>trates, <b>th</b>en <b>opti</b>mize <b>the</b>re <b>with</b>out <b>drop</b>ping <b>bel</b>ow <b>t</b>he <b>qual</b>ity <b>flo</b>or.

| <b>Telem</b>etry <b>sho</b>ws… | <b>Optimi</b>zation |
|---|---|
| <b>Lar</b>ge <b>repe</b>ated <b>pre</b>fix, <b>l</b>ow <b>cac</b>he <b>h</b>it <b>ra</b>te | <b>Restru</b>cture <b>f</b>or <b>cach</b>ing (<b>sta</b>ble <b>fir</b>st); <b>a</b>dd <b>breakp</b>oints |
| <b>Mo</b>st <b>spe</b>nd <b>o</b>n <b>ea</b>sy <b>requ</b>ests <b>wi</b>th <b>a</b> <b>b</b>ig <b>mod</b>el | <b>Rou</b>te <b>ea</b>sy <b>traf</b>fic <b>t</b>o <b>a</b> <b>smal</b>ler <b>ti</b>er (<b>ev</b>al-<b>gat</b>ed) |
| <b>To</b>ol <b>outp</b>uts <b>domi</b>nate <b>tok</b>ens | <b>Ret</b>urn <b>on</b>ly <b>nee</b>ded <b>fie</b>lds; <b>cle</b>ar <b>sta</b>le <b>resu</b>lts |
| <b>Lo</b>ng <b>seque</b>ntial <b>ca</b>ll <b>cha</b>ins | <b>Parall</b>elize <b>indepe</b>ndent <b>cal</b>ls |
| <b>Sl</b>ow <b>perce</b>ived <b>resp</b>onse | <b>Strea</b>ming |
| <b>N</b>on-<b>urg</b>ent <b>bu</b>lk <b>jo</b>bs <b>a</b>t <b>re</b>al-<b>ti</b>me <b>pri</b>ces | <b>Mess</b>age <b>Batc</b>hes |
| <b>Hi</b>gh <b>eff</b>ort <b>o</b>n <b>rout</b>ine <b>ste</b>ps | <b>Low</b>er <b>eff</b>ort <b>o</b>n <b>tho</b>se <b>ste</b>ps |

**Quality floor.** <b>Eve</b>ry <b>optimi</b>zation <b>mu</b>st <b>r</b>e-<b>r</b>un <b>t</b>he <b>ev</b>al <b>sui</b>te. A 40% <b>co</b>st <b>c</b>ut <b>th</b>at <b>dro</b>ps <b>accu</b>racy <b>bel</b>ow <b>t</b>he <b>flo</b>or <b>i</b>s <b>a</b> <b>fai</b>led <b>optimi</b>zation.

### Going deeper: cost observability and a cost audit

**Log per request:** <b>mod</b>el <b>a</b>nd <b>vers</b>ion, <b>inp</b>ut, <b>out</b>put, <b>thin</b>king, <b>cac</b>he-<b>wri</b>te <b>a</b>nd <b>cac</b>he-<b>re</b>ad <b>tok</b>ens, <b>late</b>ncy, <b>st</b>op <b>rea</b>son. **Per run:** <b>tot</b>al <b>co</b>st, <b>to</b>ol <b>cal</b>ls, <b>itera</b>tions, <b>fin</b>al <b>sta</b>tus. **Per cohort:** <b>co</b>st <b>p</b>er <b>ten</b>ant <b>o</b>r <b>feat</b>ure, <b>qual</b>ity <b>tre</b>nd, <b>err</b>or <b>ra</b>te, <b>p</b>50/<b>p</b>95/<b>p</b>99 <b>late</b>ncy.

**Quality attribution:** <b>t</b>ag <b>eve</b>ry <b>tra</b>ce <b>wi</b>th <b>t</b>he <b>pro</b>mpt <b>vers</b>ion, <b>mod</b>el <b>vers</b>ion <b>a</b>nd <b>retri</b>eval <b>con</b>fig. <b>Wh</b>en <b>qual</b>ity <b>mov</b>es, <b>y</b>ou <b>c</b>an <b>t</b>ie <b>i</b>t <b>t</b>o <b>a</b> <b>cha</b>nge <b>inst</b>ead <b>o</b>f <b>gues</b>sing.

**Cost audit checklist:**

1. <b>Cac</b>he <b>h</b>it <b>ra</b>te: <b>i</b>s <b>t</b>he <b>sta</b>tic <b>pre</b>fix <b>actu</b>ally <b>bei</b>ng <b>reu</b>sed?
2. <b>Thin</b>king <b>sha</b>re: <b>h</b>ow <b>mu</b>ch <b>out</b>put <b>i</b>s <b>reaso</b>ning, <b>a</b>nd <b>do</b>es <b>i</b>t <b>impr</b>ove <b>resu</b>lts?
3. <b>To</b>ol <b>cal</b>ls <b>a</b>nd <b>itera</b>tions <b>p</b>er <b>ta</b>sk: <b>i</b>s <b>t</b>he <b>age</b>nt <b>wande</b>ring?
4. <b>Mod</b>el <b>m</b>ix: <b>a</b>re <b>ea</b>sy <b>requ</b>ests <b>reac</b>hing <b>t</b>he <b>t</b>op <b>ti</b>er?
5. <b>Bat</b>ch <b>sha</b>re: <b>wh</b>at <b>wo</b>rk <b>i</b>sn'<b>t</b> <b>us</b>er-<b>fac</b>ing <b>a</b>nd <b>cou</b>ld <b>b</b>e <b>batc</b>hed <b>a</b>t <b>ha</b>lf <b>pri</b>ce?
6. <b>Cont</b>ext <b>si</b>ze: <b>wh</b>at <b>i</b>s <b>loa</b>ded <b>o</b>n <b>eve</b>ry <b>ca</b>ll <b>th</b>at <b>i</b>sn'<b>t</b> <b>nee</b>ded?

**Batch API facts:** **50%** <b>o</b>ff <b>inp</b>ut <b>a</b>nd <b>out</b>put; <b>u</b>p <b>t</b>o 100,000 <b>requ</b>ests <b>o</b>r 256 MB <b>p</b>er <b>bat</b>ch; <b>mo</b>st <b>fin</b>ish <b>wit</b>hin <b>a</b>n <b>ho</b>ur, <b>a</b>nd <b>anyt</b>hing <b>n</b>ot <b>do</b>ne <b>i</b>n **24 hours** <b>expi</b>res; <b>go</b>od <b>f</b>or <b>backf</b>ills, <b>nigh</b>tly <b>eva</b>ls <b>a</b>nd <b>offl</b>ine <b>enric</b>hment; <b>wro</b>ng <b>f</b>or <b>anyt</b>hing <b>a</b> <b>us</b>er <b>i</b>s <b>wait</b>ing <b>o</b>n <b>o</b>r <b>anyt</b>hing <b>wi</b>th <b>a</b> <b>sho</b>rt <b>dead</b>line.

## 4.7 Model version migration

**What it is.** <b>Deci</b>ding <b>wh</b>en <b>a</b>nd <b>h</b>ow <b>t</b>o <b>mo</b>ve <b>t</b>o <b>a</b> <b>n</b>ew <b>mod</b>el <b>vers</b>ion, <b>giv</b>en <b>t</b>he **deprecation timeline** <b>o</b>f <b>t</b>he <b>curr</b>ent <b>o</b>ne <b>a</b>nd **regression results** <b>o</b>n <b>t</b>he <b>n</b>ew <b>o</b>ne.

| <b>Situa</b>tion | <b>Cho</b>ice |
|---|---|
| <b>N</b>ew <b>mod</b>el <b>regre</b>sses <b>o</b>n <b>k</b>ey <b>eva</b>ls; <b>o</b>ld <b>mod</b>el <b>n</b>ot <b>ne</b>ar <b>retir</b>ement | **Pin** <b>t</b>he <b>curr</b>ent <b>vers</b>ion; **defer** |
| <b>N</b>ew <b>mod</b>el <b>mos</b>tly <b>bet</b>ter <b>b</b>ut <b>regre</b>sses <b>o</b>n <b>so</b>me <b>prom</b>pts | **Re-tune prompts** <b>f</b>or <b>t</b>he <b>n</b>ew <b>mod</b>el, <b>r</b>e-<b>r</b>un <b>eva</b>ls |
| <b>Ev</b>al <b>basel</b>ines <b>we</b>re <b>bui</b>lt <b>o</b>n <b>t</b>he <b>o</b>ld <b>mod</b>el (<b>f</b>or <b>exam</b>ple <b>jud</b>ge <b>thres</b>holds) | **Re-baseline** <b>evalua</b>tions <b>bef</b>ore <b>compa</b>ring |
| <b>O</b>ld <b>mod</b>el <b>retir</b>ement <b>da</b>te <b>approa</b>ching | <b>Pl</b>an <b>migra</b>tion <b>wi</b>th <b>buf</b>fer: <b>r</b>e-<b>tu</b>ne, <b>r</b>e-<b>base</b>line, <b>progre</b>ssive <b>roll</b>out, <b>roll</b>back <b>pl</b>an |
| <b>Eva</b>ls <b>pa</b>ss, <b>monit</b>oring <b>i</b>n <b>pla</b>ce | <b>Migr</b>ate <b>wi</b>th <b>can</b>ary / <b>progre</b>ssive <b>roll</b>out |

**Exam traps.**
- <b>Usi</b>ng <b>unpi</b>nned <b>mod</b>el <b>alia</b>ses <b>i</b>n <b>produ</b>ction <b>mea</b>ns <b>sil</b>ent <b>mod</b>el <b>chan</b>ges. <b>P</b>in <b>vers</b>ions; <b>migr</b>ate <b>delibe</b>rately.
- <b>Migra</b>ting <b>with</b>out <b>r</b>e-<b>runn</b>ing <b>regre</b>ssion <b>eva</b>ls, <b>o</b>r <b>wi</b>th <b>jud</b>ge <b>thres</b>holds <b>calib</b>rated <b>o</b>n <b>t</b>he <b>o</b>ld <b>mod</b>el'<b>s</b> <b>outp</b>uts.
- <b>Defer</b>ring <b>pa</b>st <b>t</b>he <b>deprec</b>ation <b>da</b>te <b>i</b>sn'<b>t</b> <b>a</b>n <b>opt</b>ion; <b>sta</b>rt <b>ear</b>ly.

---

## Gotchas and exam traps

| <b>I</b>f <b>t</b>he <b>scen</b>ario <b>sa</b>ys… | <b>Ans</b>wer <b>direc</b>tion |
|---|---|
| <b>Wro</b>ng-<b>b</b>ut-<b>confi</b>dent <b>answ</b>ers <b>reac</b>hed <b>use</b>rs | <b>Ground</b>edness <b>met</b>ric <b>w</b>as <b>miss</b>ing |
| <b>Cos</b>ts <b>expl</b>oded <b>aft</b>er <b>a</b> <b>rele</b>ase | <b>Co</b>st-<b>p</b>er-<b>ta</b>sk <b>met</b>ric <b>i</b>n <b>t</b>he <b>rele</b>ase <b>ga</b>te |
| <b>Age</b>nt <b>us</b>ed <b>a</b>n <b>uns</b>afe <b>pa</b>th <b>t</b>o <b>a</b> <b>corr</b>ect <b>ans</b>wer | <b>Gra</b>de <b>traje</b>ctory, <b>n</b>ot <b>ju</b>st <b>fin</b>al <b>out</b>put |
| <b>Ev</b>al <b>s</b>et <b>doe</b>sn'<b>t</b> <b>lo</b>ok <b>li</b>ke <b>produ</b>ction | <b>Sam</b>ple <b>a</b>nd <b>stra</b>tify <b>fr</b>om <b>depl</b>oyed <b>traf</b>fic |
| <b>Jud</b>ge <b>pref</b>ers <b>t</b>he <b>fir</b>st <b>opt</b>ion | <b>Posi</b>tion <b>bi</b>as → <b>sw</b>ap / <b>rando</b>mize <b>ord</b>er |
| <b>Jud</b>ge <b>pref</b>ers <b>lon</b>ger <b>answ</b>ers | <b>Verbo</b>sity <b>bi</b>as → <b>anch</b>ored <b>rub</b>ric, <b>len</b>gth <b>cont</b>rol |
| <b>Jud</b>ge <b>sco</b>res <b>chan</b>ged <b>aft</b>er <b>i</b>ts <b>mod</b>el <b>upda</b>ted | <b>Jud</b>ge <b>dri</b>ft → <b>p</b>in <b>jud</b>ge; <b>recali</b>brate <b>v</b>s <b>hum</b>an <b>lab</b>els |
| <b>Sma</b>ll <b>diffe</b>rence, <b>o</b>ne <b>r</b>un <b>p</b>er <b>ca</b>se | <b>N</b>ot <b>signif</b>icant; <b>mult</b>iple <b>tri</b>als <b>p</b>er <b>ca</b>se |
| <b>Nee</b>ded <b>fa</b>ct <b>wa</b>sn'<b>t</b> <b>retri</b>eved | <b>Retri</b>eval <b>fail</b>ure, <b>n</b>ot <b>a</b> <b>pro</b>mpt <b>prob</b>lem |
| <b>L</b>ow <b>cac</b>he <b>h</b>it <b>ra</b>te <b>domin</b>ates <b>spe</b>nd | <b>Restru</b>cture <b>pre</b>fix <b>f</b>or <b>cach</b>ing |
| <b>N</b>ew <b>mod</b>el <b>regre</b>sses, <b>o</b>ld <b>n</b>ot <b>reti</b>ring | <b>P</b>in <b>a</b>nd <b>def</b>er |
| <b>O</b>ld <b>mod</b>el <b>reti</b>ring <b>so</b>on | <b>R</b>e-<b>tu</b>ne, <b>r</b>e-<b>base</b>line, <b>progre</b>ssive <b>roll</b>out |
| <b>Pro</b>mpt <b>cha</b>nge <b>ship</b>ped, <b>qual</b>ity <b>drop</b>ped <b>unnot</b>iced | <b>Di</b>ff <b>ev</b>al <b>o</b>n <b>a</b> <b>he</b>ld-<b>o</b>ut <b>s</b>et + CI <b>regre</b>ssion <b>ga</b>te |
| <b>R</b>ed-<b>te</b>am <b>sui</b>te <b>on</b>ly <b>meas</b>ures <b>att</b>ack <b>succ</b>ess | <b>Al</b>so <b>meas</b>ure <b>fal</b>se <b>refu</b>sals <b>o</b>n <b>harm</b>less <b>lo</b>ok-<b>ali</b>kes |
| <b>C</b>an'<b>t</b> <b>te</b>ll <b>w</b>hy <b>qual</b>ity <b>chan</b>ged | <b>T</b>ag <b>tra</b>ces <b>wi</b>th <b>pro</b>mpt, <b>mod</b>el <b>a</b>nd <b>retri</b>eval <b>vers</b>ions |
| <b>Nigh</b>tly <b>bu</b>lk <b>j</b>ob <b>a</b>t <b>re</b>al-<b>ti</b>me <b>pri</b>ces | <b>Bat</b>ch API |

## Quick-recall summary

- <b>S</b>ix <b>ev</b>al <b>dimen</b>sions: <b>accu</b>racy, <b>ground</b>edness, <b>late</b>ncy, <b>co</b>st, <b>saf</b>ety, <b>secu</b>rity. <b>Gra</b>de <b>trajec</b>tories <b>wh</b>en <b>t</b>he <b>pa</b>th <b>matt</b>ers.
- <b>Der</b>ive <b>succ</b>ess <b>crit</b>eria <b>fr</b>om <b>busi</b>ness <b>outc</b>omes; <b>te</b>st <b>m</b>ix <b>mirr</b>ors <b>depl</b>oyed <b>traf</b>fic <b>pl</b>us <b>regre</b>ssion <b>cas</b>es.
- <b>Jud</b>ge <b>bia</b>ses: <b>posi</b>tion, <b>verbo</b>sity, <b>se</b>lf-<b>prefe</b>rence, <b>dri</b>ft. <b>Calib</b>rate <b>agai</b>nst <b>hum</b>ans.
- <b>N</b>on-<b>determ</b>inism → <b>pai</b>red <b>cas</b>es, <b>seve</b>ral <b>tri</b>als <b>p</b>er <b>ca</b>se, <b>rep</b>ort <b>vari</b>ance.
- <b>Ro</b>ot <b>cau</b>se <b>ord</b>er: <b>retri</b>eved? → <b>i</b>n <b>cont</b>ext? → <b>too</b>ls OK? → <b>mod</b>el <b>us</b>ed <b>i</b>t?
- <b>Opti</b>mize <b>whe</b>re <b>telem</b>etry <b>sho</b>ws <b>concent</b>ration; <b>nev</b>er <b>bel</b>ow <b>t</b>he <b>qual</b>ity <b>flo</b>or.
- <b>Migra</b>tion: <b>p</b>in, <b>r</b>e-<b>tu</b>ne, <b>r</b>e-<b>base</b>line, <b>o</b>r <b>def</b>er, <b>deci</b>ded <b>b</b>y <b>deprec</b>ation <b>da</b>te + <b>regre</b>ssion <b>resu</b>lts.
