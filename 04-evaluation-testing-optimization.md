# Domain 4: Evaluation, Testing, and Optimization (17%)

> **Reading note.** <b>Th</b>is <b>fi</b>le <b>i</b>s <b>se</b>lf-<b>conta</b>ined. <b>Eva</b>ls, LLM-<b>a</b>s-<b>jud</b>ge, <b>cach</b>ing <b>a</b>nd <b>st</b>op <b>reas</b>ons <b>a</b>re <b>expla</b>ined <b>he</b>re <b>a</b>nd <b>i</b>n <b>mo</b>re <b>dep</b>th <b>i</b>n [<b>t</b>he <b>bas</b>ics <b>pa</b>ge](00-claude-basics.md). <b>Abbrevi</b>ations <b>a</b>re <b>spel</b>led <b>o</b>ut <b>o</b>n <b>fir</b>st <b>u</b>se <b>a</b>nd <b>lis</b>ted <b>i</b>n <b>t</b>he [<b>glos</b>sary](00-abbreviations-glossary.md).

> **About 10 of the 60 scored items.**
>
> <b>Tes</b>ts <b>whet</b>her <b>y</b>ou <b>c</b>an <b>pro</b>ve <b>a</b> <b>Cla</b>ude <b>sys</b>tem <b>wor</b>ks <b>a</b>nd <b>ke</b>ep <b>i</b>t <b>work</b>ing: <b>fi</b>nd <b>miss</b>ing <b>ev</b>al <b>dimen</b>sions <b>aft</b>er <b>a</b> <b>fail</b>ure, <b>der</b>ive <b>eva</b>ls <b>fr</b>om <b>busi</b>ness <b>outc</b>omes, <b>f</b>ix <b>bia</b>sed LLM <b>jud</b>ges, <b>des</b>ign <b>fa</b>ir <b>compar</b>isons <b>th</b>at <b>acco</b>unt <b>f</b>or <b>n</b>on-<b>determ</b>inism, <b>isol</b>ate <b>ro</b>ot <b>cau</b>ses <b>fr</b>om <b>tra</b>ces, <b>opti</b>mize <b>co</b>st <b>a</b>nd <b>late</b>ncy <b>with</b>out <b>brea</b>king <b>t</b>he <b>qual</b>ity <b>flo</b>or, <b>a</b>nd <b>dec</b>ide <b>h</b>ow <b>t</b>o <b>migr</b>ate <b>t</b>o <b>a</b> <b>n</b>ew <b>mod</b>el <b>vers</b>ion.
>
> <b>Ta</b>gs <b>li</b>ke `[also: CCDV-P]` <b>ma</b>rk <b>mate</b>rial <b>sha</b>red <b>wi</b>th <b>anot</b>her <b>ex</b>am. <b>I</b>t'<b>s</b> <b>sti</b>ll <b>cove</b>red <b>i</b>n <b>fu</b>ll <b>he</b>re.

## Table of contents

- [<b>Ex</b>am <b>ski</b>lls](04-evaluation-testing-optimization.md#exam-skills)
- [4.1 <b>Evalu</b>ation <b>cove</b>rage <b>ga</b>ps](04-evaluation-testing-optimization.md#41-evaluation-coverage-gaps)
- [4.2 <b>Deri</b>ving <b>evalua</b>tions <b>fr</b>om <b>busi</b>ness <b>proce</b>sses](04-evaluation-testing-optimization.md#42-deriving-evaluations-from-business-processes)
- [4.3 LLM-<b>a</b>s-<b>jud</b>ge <b>des</b>ign <b>a</b>nd <b>bi</b>as](04-evaluation-testing-optimization.md#43-llm-as-judge-design-and-bias)
- [4.4 <b>Experi</b>mental <b>des</b>ign <b>f</b>or <b>configu</b>ration <b>compa</b>rison](04-evaluation-testing-optimization.md#44-experimental-design-for-configuration-comparison)
- [4.5 <b>Ro</b>ot-<b>cau</b>se <b>isola</b>tion <b>fr</b>om <b>lo</b>gs <b>a</b>nd <b>tra</b>ces](04-evaluation-testing-optimization.md#45-root-cause-isolation-from-logs-and-traces)
- [4.6 <b>Co</b>st <b>a</b>nd <b>late</b>ncy <b>optimi</b>zation](04-evaluation-testing-optimization.md#46-cost-and-latency-optimization)
- [4.7 <b>Mod</b>el <b>vers</b>ion <b>migra</b>tion](04-evaluation-testing-optimization.md#47-model-version-migration)
- [<b>Gotc</b>has <b>a</b>nd <b>ex</b>am <b>tra</b>ps](04-evaluation-testing-optimization.md#gotchas-and-exam-traps)
- [<b>Qui</b>ck-<b>rec</b>all <b>summ</b>ary](04-evaluation-testing-optimization.md#quick-recall-summary)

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

### From the prep courses

#### CCDV-P Evaluation Engineering: Continuous evals in CI

- **Evals = AI-native stage-gate QA**: <b>a</b> <b>sui</b>te <b>th</b>at <b>ru</b>ns <b>when</b>ever <b>t</b>he **agent's configuration** <b>chan</b>ges (<b>mod</b>el <b>sw</b>ap, <b>pro</b>mpt <b>rewr</b>ite, CLAUDE.md, <b>ski</b>lls, <b>hoo</b>ks) <b>a</b>nd <b>sa</b>ys <b>whet</b>her <b>t</b>he <b>age</b>nt <b>sti</b>ll <b>mee</b>ts <b>t</b>he <b>stan</b>dard.
- A **live suite**: <b>a</b>s <b>mod</b>els <b>impr</b>ove, <b>cas</b>es <b>st</b>op <b>discrim</b>inating; <b>a</b>dd <b>n</b>ew <b>on</b>es <b>fr</b>om <b>monit</b>oring. <b>So</b>me <b>tea</b>ms <b>r</b>un <b>offl</b>ine <b>o</b>n <b>a</b> <b>cade</b>nce <b>inst</b>ead <b>o</b>f <b>p</b>er <b>cha</b>nge.
- <b>Pre</b>req: CLAUDE.<b>m</b>d + <b>feed</b>back <b>lo</b>op (<b>Sta</b>ge 4: <b>Te</b>st). <b>Inf</b>ra: CI <b>runn</b>ing <b>Cla</b>ude <b>Co</b>de <b>n</b>on-<b>interac</b>tively + <b>a</b>n API <b>k</b>ey <b>wi</b>th <b>ev</b>al <b>bud</b>get.

**Steps:**
1. <b>Coll</b>ect **20–50 real tasks** <b>wi</b>th <b>the</b>ir <b>acce</b>pted <b>outc</b>omes.
2. <b>Ea</b>ch <b>ev</b>al = **prompt + checks** <b>defi</b>ning <b>accep</b>table (<b>tes</b>ts <b>pa</b>ss, <b>li</b>nt <b>cle</b>an, <b>behav</b>iour <b>uncha</b>nged, <b>pol</b>icy <b>foll</b>owed).
3. <b>R</b>un **on a schedule and on any change to CLAUDE.md, skills or hooks** (<b>configu</b>ration <b>dese</b>rves <b>regre</b>ssion <b>test</b>ing <b>li</b>ke <b>co</b>de).
4. **Gate config changes** <b>o</b>n <b>resu</b>lts (<b>a</b> <b>ski</b>ll <b>cha</b>nge <b>th</b>at <b>dro</b>ps <b>t</b>he <b>pa</b>ss <b>ra</b>te <b>ge</b>ts <b>revi</b>ewed <b>bef</b>ore <b>mer</b>ge).
5. **Every production incident becomes an eval**, <b>writ</b>ten <b>b</b>y <b>t</b>he <b>own</b>ing <b>te</b>am, <b>ke</b>pt <b>a</b>s <b>a</b> <b>regre</b>ssion <b>te</b>st.

**Eval file** (`evals/status-no-pii-in-logs.json`): `name`, `source` (<b>t</b>he <b>mer</b>ged PR), **`from`** (<b>com</b>mit <b>bef</b>ore <b>th</b>at PR, <b>s</b>o <b>ea</b>ch <b>r</b>un <b>sta</b>rts <b>fr</b>om <b>th</b>at <b>co</b>de), `prompt`, **`may_change`** (<b>allo</b>wed <b>fold</b>ers), `checks` (<b>tes</b>ts <b>pa</b>ss; <b>li</b>nt <b>cle</b>an; <b>n</b>o <b>lin</b>es <b>remo</b>ved <b>fr</b>om <b>exis</b>ting <b>tes</b>ts <b>v</b>ia `git diff ... | grep '^-[^-]'`; <b>pol</b>icy <b>scr</b>ipt; <b>a</b> <b>behavi</b>oural <b>l</b>og <b>che</b>ck).

**Workflow** (`.github/workflows/agent-evals.yml`): <b>o</b>n PRs <b>touc</b>hing `CLAUDE.md`, `.claude/**`, `evals/**` + <b>nigh</b>tly <b>cr</b>on. <b>K</b>ey <b>mov</b>es:
- `fetch-depth: 0` (<b>eva</b>ls <b>sta</b>rt <b>fr</b>om <b>old</b>er <b>comm</b>its).
- <b>Co</b>py `evals/` <b>t</b>o `/tmp` **before any run** <b>a</b>nd <b>gra</b>de <b>fr</b>om <b>t</b>he <b>co</b>py.
- <b>P</b>er <b>ev</b>al: `git worktree add --detach` <b>a</b>t `from`; **delete `evals/` and `.claude` from the scratch checkout** <b>s</b>o <b>t</b>he <b>r</b>un <b>c</b>an'<b>t</b> <b>s</b>ee <b>i</b>ts <b>che</b>cks; **copy in the branch's CLAUDE.md and `.claude/`** (<b>o</b>ld <b>co</b>de, <b>n</b>ew <b>configu</b>ration); <b>com</b>mit; <b>r</b>un `claude -p "<prompt>" --allowedTools "Read,Edit,Bash(make test)" --output-format json`; <b>gra</b>de; <b>rem</b>ove <b>work</b>tree.
- <b>Thres</b>hold <b>he</b>re = <b>a</b>ll <b>pa</b>ss; <b>lar</b>ger <b>sui</b>tes <b>m</b>ay <b>u</b>se <b>a</b> <b>low</b>er <b>b</b>ar.
- **Don't use `--bare`**: <b>i</b>t <b>spe</b>eds <b>star</b>tup <b>b</b>y **skipping CLAUDE.md, skills and hooks**, <b>whi</b>ch <b>a</b>re <b>exac</b>tly <b>wh</b>at'<b>s</b> <b>und</b>er <b>te</b>st.

**Checker** (`check.sh`): <b>tre</b>ats <b>a</b>n <b>err</b>or/<b>emp</b>ty <b>res</b>ult (`is_error`) <b>a</b>s <b>fa</b>il; **fails any run that changed files outside `may_change`** (<b>g</b>it-<b>igno</b>red <b>fil</b>es <b>exce</b>pted), <b>s</b>o <b>a</b>n <b>age</b>nt <b>c</b>an'<b>t</b> <b>pa</b>ss <b>b</b>y <b>rewri</b>ting <b>t</b>he <b>Make</b>file <b>o</b>r <b>che</b>cks; <b>ru</b>ns <b>ea</b>ch <b>che</b>ck; <b>r</b>e-<b>che</b>cks <b>str</b>ays <b>aft</b>er <b>che</b>cks; <b>pri</b>nts `PASS/FAIL name (n/total checks)` <b>wi</b>th <b>t</b>he <b>fir</b>st <b>lin</b>es <b>o</b>f <b>fail</b>ing <b>out</b>put.

**Behavioural check** (`log_bodies.py`): <b>loa</b>ds <b>t</b>he <b>endp</b>oint <b>mod</b>ule, <b>capt</b>ures <b>eve</b>ry <b>l</b>og <b>li</b>ne, <b>cal</b>ls <b>i</b>t <b>wi</b>th <b>a</b> <b>fa</b>ke <b>cla</b>im, <b>fai</b>ls <b>i</b>f <b>a</b> <b>li</b>ne <b>cont</b>ains <b>t</b>he **whole response body**. <b>Tes</b>ts **what the code does, not how it's written** (<b>vari</b>able <b>nam</b>es <b>d</b>on'<b>t</b> <b>mat</b>ter); <b>limit</b>ation: <b>logg</b>ing <b>o</b>ne <b>fie</b>ld <b>alo</b>ne <b>wou</b>ld <b>pa</b>ss.

**Worked regression:** <b>a</b> PR <b>tri</b>ms CLAUDE.<b>m</b>d <b>a</b>nd <b>dro</b>ps "<b>d</b>on'<b>t</b> <b>l</b>og <b>requ</b>est/<b>resp</b>onse <b>bod</b>ies" (<b>see</b>med <b>redun</b>dant <b>wi</b>th <b>a</b> <b>p</b>ii <b>ski</b>ll + <b>ho</b>ok). <b>Sui</b>te <b>ru</b>ns <b>beca</b>use CLAUDE.<b>m</b>d <b>chan</b>ged → <b>Cla</b>ude <b>lo</b>gs <b>t</b>he <b>who</b>le <b>resp</b>onse → <b>t</b>he <b>p</b>ii <b>pol</b>icy <b>scr</b>ipt **still passes** (<b>n</b>o <b>retu</b>rned <b>fie</b>ld <b>i</b>s <b>tag</b>ged <b>p</b>ii) <b>b</b>ut `next_step` <b>fr</b>ee <b>te</b>xt <b>cont</b>ains <b>a</b> <b>na</b>me <b>a</b>nd <b>pho</b>ne <b>num</b>ber → **behavioural check fails** → <b>li</b>ne <b>rest</b>ored <b>bef</b>ore <b>mer</b>ge. <b>Les</b>son: <b>laye</b>red <b>che</b>cks <b>cat</b>ch <b>wh</b>at <b>t</b>ag-<b>bas</b>ed <b>pol</b>icy <b>mis</b>ses.

**Governance:** <b>pa</b>ss-<b>ra</b>te <b>thres</b>hold <b>a</b>s <b>a</b> **merge check**; <b>ru</b>ns <b>log</b>ged <b>f</b>or <b>compa</b>rison <b>ov</b>er <b>ti</b>me; <b>con</b>fig-<b>own</b>ing <b>te</b>am <b>appr</b>oves.
**Measure:** <b>lead</b>ing = <b>pa</b>ss <b>ra</b>te <b>ov</b>er <b>ti</b>me, <b>a</b>nd <b>ti</b>me <b>f</b>or <b>a</b>n <b>inci</b>dent <b>t</b>o <b>bec</b>ome <b>a</b> <b>perma</b>nent <b>ev</b>al; <b>lagg</b>ing = <b>regres</b>sions <b>cau</b>ght <b>i</b>n CI <b>v</b>s <b>fou</b>nd <b>i</b>n <b>produ</b>ction.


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

### From the prep courses

#### CCDV-P Debugging and Incidents: Triage on-call alerts and diagnose incidents (Claude Tag)

- <b>A</b>dd <b>Cla</b>ude <b>T</b>ag <b>t</b>o <b>t</b>he <b>o</b>n-<b>ca</b>ll <b>chan</b>nel; <b>conn</b>ect **monitoring, paging, code host**. `/invite @Claude`; <b>che</b>ck <b>acc</b>ess <b>wi</b>th `@Claude what can you access from this channel?`
- <b>Wi</b>th **Respond automatically (proactive replies) on** <b>a</b>nd <b>t</b>he <b>ale</b>rt <b>integr</b>ation <b>inclu</b>ding `@Claude`, <b>Cla</b>ude <b>pic</b>ks <b>u</b>p <b>eve</b>ry <b>pag</b>ing <b>ale</b>rt <b>with</b>out <b>any</b>one <b>tagg</b>ing <b>i</b>t.
- <b>Gi</b>ve <b>t</b>he <b>j</b>ob <b>a</b>nd <b>runb</b>ook **once as a standing instruction** (<b>n</b>ew <b>mess</b>age, <b>n</b>ot <b>i</b>n <b>a</b> <b>thr</b>ead): <b>w</b>ho <b>t</b>o <b>ment</b>ion <b>wh</b>en <b>somet</b>hing <b>bre</b>aks, **wait for a person's approval before rollback**, <b>lin</b>ks <b>t</b>o <b>runb</b>ook/<b>own</b>ers.
- <b>I</b>n <b>t</b>he <b>ale</b>rt <b>thr</b>ead <b>i</b>t <b>pos</b>ts **what broke, why, a proposed fix**; <b>any</b>one <b>c</b>an <b>corr</b>ect <b>i</b>t <b>i</b>n-<b>thr</b>ead. **Rollback runs only after the on-call engineer approves in the thread** (<b>thro</b>ugh <b>t</b>he <b>chan</b>nel'<b>s</b> <b>dep</b>loy <b>conne</b>ction), <b>th</b>en <b>i</b>t <b>conf</b>irms <b>reco</b>very <b>a</b>nd <b>ope</b>ns <b>t</b>he <b>f</b>ix <b>a</b>s <b>a</b> **draft PR** <b>wi</b>th <b>a</b>n <b>inci</b>dent <b>summ</b>ary.
- <b>Bef</b>ore <b>appro</b>ving: <b>op</b>en <b>t</b>he <b>lin</b>ked PR <b>a</b>nd <b>t</b>he <b>dashb</b>oard; <b>che</b>ck <b>t</b>he <b>dep</b>loy <b>prec</b>eded <b>t</b>he <b>late</b>ncy <b>ri</b>se.
- <b>Fol</b>low-<b>u</b>ps: <b>a</b> **scheduled routine** <b>th</b>at <b>dif</b>fs <b>t</b>he <b>aler</b>ting <b>dashb</b>oard <b>sin</b>ce <b>t</b>he <b>la</b>st <b>che</b>ck (<b>catc</b>hes <b>sl</b>ow <b>prob</b>lems <b>th</b>at <b>pa</b>ge <b>nob</b>ody; <b>pos</b>ts <b>on</b>ly <b>o</b>n <b>cha</b>nge); <b>a</b> **Monday on-call handoff** <b>bui</b>lt <b>fr</b>om <b>t</b>he <b>we</b>ek'<b>s</b> <b>thre</b>ads (<b>incl</b>ude <b>a</b> <b>ti</b>me <b>zo</b>ne); <b>a</b>sk <b>Cla</b>ude <b>t</b>o <b>li</b>st <b>a</b> <b>chan</b>nel'<b>s</b> <b>rout</b>ines; <b>any</b>one <b>c</b>an <b>cha</b>nge/<b>disa</b>ble <b>o</b>ne <b>b</b>y <b>na</b>me.
- <b>Ti</b>ps: <b>i</b>n <b>noi</b>sy <b>chan</b>nels, <b>te</b>ll <b>Cla</b>ude <b>whi</b>ch <b>po</b>st <b>typ</b>es <b>t</b>o <b>invest</b>igate <b>o</b>r <b>ign</b>ore. **The channel connection's permissions decide whether Claude runs the rollback itself or writes it out for a person.**

#### CCDV-P Debugging and Incidents: Triage escalations, alert a person only for P1 (Claude Tag)

- <b>Set</b>up: <b>po</b>st <b>t</b>he <b>instru</b>ction **in the escalations channel itself** (<b>n</b>ot <b>a</b> <b>thr</b>ead). <b>Conn</b>ect **Zendesk / Intercom / Jira Service Management with write access** (<b>requ</b>ired: <b>mat</b>ch <b>earl</b>ier <b>tick</b>ets, <b>mer</b>ge <b>dupli</b>cates; <b>gran</b>ted <b>p</b>er <b>chan</b>nel <b>b</b>y <b>adm</b>in). **PagerDuty** <b>opti</b>onal (<b>che</b>ck <b>a</b> <b>suspe</b>cted P1 <b>agai</b>nst <b>op</b>en <b>incid</b>ents). <b>Incl</b>ude `@Claude` <b>i</b>n <b>t</b>he <b>integr</b>ation'<b>s</b> <b>mess</b>age <b>temp</b>late, <b>el</b>se <b>a</b> <b>per</b>son <b>ta</b>gs <b>i</b>t. **Respond automatically on.**
- <b>Stan</b>ding <b>instru</b>ction <b>exam</b>ple: <b>clas</b>sify <b>seve</b>rity, <b>mat</b>ch <b>pri</b>or <b>tick</b>ets <b>a</b>nd <b>mer</b>ge <b>dupli</b>cates, <b>t</b>ag <b>t</b>he <b>own</b>ing <b>te</b>am, **page a person only for P1**.
- <b>De</b>mo <b>outc</b>omes: <b>matc</b>hed <b>a</b>n <b>o</b>ld <b>tic</b>ket (P3, <b>dra</b>ft <b>rep</b>ly <b>n</b>ot <b>se</b>nt); <b>rou</b>ted <b>a</b> <b>se</b>at-<b>lim</b>it <b>iss</b>ue <b>t</b>o <b>t</b>he <b>acco</b>unt <b>te</b>am (<b>n</b>ot <b>engine</b>ering); <b>mer</b>ged <b>a</b> <b>dupli</b>cate; **three related reports in minutes → P1 → paged the on-call lead**.
- <b>Stee</b>ring: <b>corr</b>ect <b>seve</b>rity/<b>own</b>er <b>i</b>n-<b>thr</b>ead <b>a</b>nd <b>a</b>sk <b>Cla</b>ude <b>t</b>o **update channel memory**; "<b>ment</b>ion <b>m</b>e <b>on</b>ly <b>wh</b>en <b>a</b> P1 <b>nee</b>ds <b>a</b> <b>deci</b>sion <b>fr</b>om <b>m</b>e"; <b>a</b>sk <b>f</b>or <b>a</b>n <b>overn</b>ight <b>que</b>ue <b>summ</b>ary; "<b>on</b>ly <b>resp</b>ond <b>wh</b>en @-mentioned" <b>tur</b>ns <b>o</b>ff <b>Resp</b>ond <b>automat</b>ically <b>f</b>or <b>t</b>he <b>chan</b>nel.
- **Claude drafts customer replies but doesn't send them**; <b>a</b>n <b>age</b>nt <b>revi</b>ews <b>a</b>nd <b>sen</b>ds <b>fr</b>om <b>t</b>he <b>supp</b>ort <b>to</b>ol.

#### CCDV-P Debugging and Incidents: Draft the incident postmortem (Cowork)

- <b>Us</b>es <b>t</b>he **Engineering plugin's `/incident-response` skill** (<b>al</b>so `/standup` <b>e</b>tc.) <b>a</b>s <b>a</b> <b>star</b>ting <b>poi</b>nt; <b>conne</b>ctors **Slack** (<b>inci</b>dent <b>chan</b>nel), **PagerDuty** (<b>ale</b>rt <b>time</b>line, <b>w</b>ho <b>w</b>as <b>pag</b>ed, <b>a</b>ck/<b>reso</b>lve), <b>opti</b>onal **Datadog** (<b>gra</b>phs). <b>With</b>out <b>conne</b>ctors: <b>p</b>ut <b>fil</b>es (<b>temp</b>late, <b>lo</b>gs, <b>gra</b>phs) <b>i</b>n <b>a</b> <b>work</b>ing <b>fol</b>der; <b>ma</b>ke <b>a</b> <b>Cow</b>ork **project** <b>s</b>o <b>temp</b>late, <b>seve</b>rity <b>defini</b>tions <b>a</b>nd <b>blame</b>less <b>gui</b>de <b>st</b>ay <b>atta</b>ched.
- <b>Pro</b>mpt <b>patt</b>ern: <b>recons</b>truct <b>a</b> **timestamped sequence** <b>fr</b>om <b>t</b>he <b>chan</b>nel <b>a</b>nd <b>ale</b>rt <b>time</b>line; <b>imp</b>act, **root cause vs contributing factors**, **action items with an owner (and date)**; **be blameless** (<b>desc</b>ribe <b>sys</b>tem <b>behav</b>iour, <b>n</b>ot <b>w</b>ho <b>err</b>ed); <b>dra</b>ft <b>a</b> <b>chan</b>nel <b>no</b>te.
- <b>Cla</b>ude **stops and asks** <b>o</b>n <b>judg</b>ment <b>cal</b>ls (<b>e</b>.g. <b>do</b>es <b>t</b>he <b>inci</b>dent <b>sta</b>rt <b>a</b>t <b>fir</b>st <b>err</b>ors 14:04 <b>o</b>r <b>ale</b>rt 14:07?), <b>lis</b>ts <b>op</b>en <b>quest</b>ions, <b>a</b>nd <b>hol</b>ds <b>t</b>he <b>chan</b>nel <b>no</b>te <b>f</b>or <b>appr</b>oval. <b>Eve</b>ry <b>time</b>line <b>ent</b>ry <b>tra</b>ces <b>t</b>o <b>a</b> <b>mess</b>age <b>o</b>r <b>ale</b>rt.
- <b>W</b>hy <b>i</b>t <b>wor</b>ks: *<b>recons</b>truct, <b>d</b>on'<b>t</b> <b>summa</b>rize*; <b>sepa</b>rate <b>ro</b>ot <b>cau</b>se <b>fr</b>om <b>contri</b>buting <b>fact</b>ors; <b>sta</b>te <b>t</b>he <b>to</b>ne; <b>prov</b>ide <b>yo</b>ur <b>temp</b>late. <b>Bet</b>ter <b>dra</b>fts: <b>a</b>dd <b>a</b>n <b>exam</b>ple <b>t</b>o <b>mat</b>ch; <b>a</b>sk <b>i</b>t <b>t</b>o **flag uncertainty**.
- <b>Ma</b>ke <b>i</b>t <b>repea</b>table: <b>tu</b>rn <b>t</b>he <b>sess</b>ion <b>in</b>to <b>yo</b>ur <b>o</b>wn <b>ski</b>ll <b>o</b>r <b>ed</b>it <b>t</b>he <b>plu</b>gin <b>ski</b>ll; <b>r</b>un <b>i</b>t <b>wh</b>en <b>incid</b>ents <b>clo</b>se.

#### CCDV-P Debugging and Incidents: Customer-facing incident review (Cowork)

- <b>Us</b>es <b>t</b>he **Operations plugin's `/status-report`** (<b>a</b>nd `/runbook`); <b>sa</b>ve <b>yo</b>ur <b>o</b>wn `/incident-review`. <b>Conne</b>ctors: **Slack** (<b>w</b>ar <b>ro</b>om), **Zendesk** (<b>tick</b>ets <b>i</b>n <b>t</b>he <b>imp</b>act <b>win</b>dow, <b>custo</b>mers' <b>wor</b>ds), <b>opti</b>onal **GitHub** (<b>depl</b>oys <b>i</b>n <b>pri</b>or 24 <b>h</b>).
- <b>Pro</b>mpt: <b>na</b>me <b>t</b>he **audience** (<b>custo</b>mers), **quantify impact** (<b>h</b>ow <b>ma</b>ny, <b>h</b>ow <b>lo</b>ng, <b>e</b>.g. 212 <b>acco</b>unts <b>f</b>or 96 <b>minu</b>tes), **direct quotes**, **bounded time range**, <b>temp</b>late <b>wi</b>th <b>remedi</b>ation <b>own</b>ers, <b>affe</b>cted <b>acco</b>unts <b>she</b>et.
- <b>Cla</b>ude <b>as</b>ks <b>h</b>ow <b>mu</b>ch <b>cau</b>se <b>det</b>ail <b>custo</b>mers <b>g</b>et (<b>pla</b>in <b>cau</b>se <b>v</b>s <b>imp</b>act-<b>a</b>nd-<b>f</b>ix <b>on</b>ly) <b>a</b>nd **keeps internal detail separate** (<b>e</b>.g. <b>quo</b>tes/<b>susp</b>ect <b>depl</b>oys <b>i</b>n <b>a</b>n <b>inte</b>rnal <b>appe</b>ndix <b>t</b>o <b>del</b>ete <b>bef</b>ore <b>send</b>ing).
- <b>C</b>an <b>r</b>un <b>o</b>n <b>a</b> <b>week</b>day <b>sche</b>dule <b>f</b>or <b>ea</b>ch <b>w</b>ar <b>ro</b>om <b>clo</b>sed <b>t</b>he <b>d</b>ay <b>bef</b>ore.

#### CCDV-P Debugging and Incidents: Common patterns

- <b>Stan</b>ding <b>instru</b>ctions + <b>chan</b>nel <b>mem</b>ory <b>ma</b>ke <b>Cla</b>ude <b>a</b> <b>consi</b>stent <b>fir</b>st <b>respo</b>nder.
- **Humans approve risky actions** (<b>rollb</b>acks) <b>a</b>nd **send external communication**; <b>Cla</b>ude <b>dra</b>fts.
- <b>Evid</b>ence-<b>bas</b>ed <b>reconst</b>ruction (<b>times</b>tamps <b>fr</b>om <b>reco</b>rds), <b>expl</b>icit <b>uncert</b>ainty, <b>blame</b>less <b>to</b>ne, <b>own</b>ers <b>a</b>nd <b>dat</b>es <b>o</b>n <b>acti</b>ons.
- <b>Conne</b>ction <b>permis</b>sions, <b>n</b>ot <b>prom</b>pts, <b>dec</b>ide <b>wh</b>at <b>Cla</b>ude <b>c</b>an <b>actu</b>ally <b>cha</b>nge.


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

### From the prep courses

#### CCDV-P Observability: Managing spend

- **Billing:** <b>p</b>er-<b>mem</b>ber <b>plat</b>form <b>f</b>ee + **pooled token consumption** (<b>che</b>ck <b>yo</b>ur <b>cont</b>ract). <b>Agen</b>tic <b>surf</b>aces (<b>Cow</b>ork, <b>Cla</b>ude <b>Co</b>de) <b>cons</b>ume <b>mo</b>re <b>p</b>er <b>ta</b>sk. <b>Sal</b>es-<b>assi</b>sted = <b>mont</b>hly <b>i</b>n <b>arre</b>ars; <b>se</b>lf-<b>ser</b>ve <b>Enter</b>prise = **prepaid credits, usage pauses when they run out**. <b>Po</b>ol <b>i</b>s <b>o</b>rg-<b>wi</b>de; <b>ca</b>ps <b>a</b>re <b>opti</b>onal (<b>unca</b>pped = <b>unlim</b>ited).
- **Levers before caps:**
  - **Default model and effort** (<b>mo</b>st <b>memb</b>ers <b>nev</b>er <b>cha</b>nge <b>th</b>em): <b>m</b>id-<b>ran</b>ge <b>defa</b>ult <b>mod</b>el, <b>mode</b>rate <b>eff</b>ort, **effort caps** <b>o</b>rg-<b>wi</b>de <b>o</b>r <b>p</b>er <b>ro</b>le. <b>Mov</b>es <b>mo</b>re <b>spe</b>nd <b>th</b>an <b>mo</b>st <b>c</b>ap <b>chan</b>ges.
  - **Organization instructions** <b>a</b>s <b>so</b>ft <b>stee</b>ring <b>a</b>t <b>poi</b>nt <b>o</b>f <b>u</b>se (<b>sho</b>rt <b>answ</b>ers <b>unl</b>ess <b>ask</b>ed; <b>u</b>se <b>on</b>ly <b>nee</b>ded <b>fil</b>es; <b>rese</b>rve <b>t</b>op <b>eff</b>ort).
  - **Skills** <b>lo</b>ad <b>on</b>ly <b>wh</b>en <b>nee</b>ded (<b>chea</b>per <b>th</b>an <b>r</b>e-<b>past</b>ing <b>prom</b>pts); **Projects** <b>pers</b>ist <b>cont</b>ext <b>b</b>ut <b>i</b>t'<b>s</b> <b>pres</b>ent <b>i</b>n <b>eve</b>ry <b>proj</b>ect <b>ch</b>at.
  - **Agentic habits:** <b>runn</b>ing/<b>sched</b>uled <b>tas</b>ks <b>ke</b>ep <b>consu</b>ming <b>unatt</b>ended; "<b>R</b>un <b>Cow</b>ork <b>i</b>n <b>t</b>he <b>clo</b>ud" <b>i</b>s **off by default** <b>o</b>n <b>Enter</b>prise (<b>unif</b>ied-<b>exper</b>ience <b>memb</b>ers <b>r</b>un <b>i</b>n <b>t</b>he <b>clo</b>ud <b>regar</b>dless); <b>a</b> <b>mem</b>ber <b>c</b>ap <b>pau</b>ses <b>th</b>em. <b>Rev</b>iew <b>a</b>nd <b>del</b>ete <b>sta</b>le <b>sched</b>uled <b>tas</b>ks.
- **Review before you raise:** <b>ques</b>tion <b>eve</b>ry <b>incr</b>ease; <b>ques</b>tion <b>repe</b>ats (<b>grow</b>ing <b>usa</b>ge <b>v</b>s <b>a</b> <b>c</b>ap <b>s</b>et <b>t</b>oo <b>l</b>ow); <b>rev</b>iew <b>ca</b>ps <b>o</b>n <b>a</b> <b>cade</b>nce **both directions** (<b>w</b>ho <b>hi</b>ts <b>ca</b>ps, <b>w</b>ho <b>under</b>uses).

| <b>Surf</b>ace | <b>Answ</b>ers | <b>U</b>se |
|---|---|---|
| <b>Analy</b>tics <b>dashb</b>oard | <b>Tre</b>nds: <b>spe</b>nd <b>b</b>y <b>mod</b>el, <b>t</b>op <b>consu</b>mers | <b>Regu</b>lar <b>rev</b>iew (<b>h</b>as <b>a</b> <b>Gro</b>ups <b>vi</b>ew) |
| <b>Analy</b>tics <b>ch</b>at | <b>Pla</b>in-<b>lang</b>uage <b>a</b>d-<b>h</b>oc <b>quest</b>ions | <b>O</b>ne-<b>of</b>fs |
| **Analytics API** | <b>Usa</b>ge + <b>co</b>st <b>programm</b>atically, <b>b</b>y <b>gro</b>up | <b>Reconci</b>liation, <b>charg</b>eback (<b>Prim</b>ary <b>Own</b>er <b>crea</b>tes <b>k</b>ey) |

- <b>Spe</b>nd CSV <b>i</b>s **per member** → <b>jo</b>in <b>t</b>o <b>yo</b>ur <b>gro</b>up <b>mapp</b>ing. **Analytics API reads usage; Spend Limits API sets per-member caps.**
- <b>Exam</b>ple: <b>a</b> <b>gro</b>up <b>h</b>it <b>i</b>ts <b>c</b>ap <b>beca</b>use <b>t</b>he <b>t</b>op <b>mod</b>el <b>r</b>an <b>rout</b>ine PR <b>summa</b>ries → **lower that role's default model**, <b>ke</b>ep <b>t</b>he <b>c</b>ap → <b>und</b>er <b>c</b>ap <b>ne</b>xt <b>mon</b>th <b>wi</b>th <b>t</b>he <b>sa</b>me <b>wo</b>rk.
- <b>Cade</b>nce: <b>sta</b>rt **monthly**; <b>tigh</b>ten <b>t</b>o <b>wee</b>kly/<b>biwe</b>ekly <b>dur</b>ing <b>ear</b>ly <b>roll</b>out, <b>n</b>ew <b>surf</b>aces/<b>gro</b>ups <b>o</b>r <b>tig</b>ht <b>budg</b>ets. <b>Regul</b>ated <b>gro</b>ups <b>m</b>ay <b>ne</b>ed <b>the</b>ir <b>o</b>wn <b>rev</b>iew <b>a</b>nd <b>own</b>ers.

#### CCDV-P Cost and Latency: Choosing the right effort level in Claude Code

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

#### CCDV-P Cost and Latency: Cut the cost of tool-heavy workflows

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

#### CCDV-P Cost and Latency: Parallel tool calling: cut the latency

- <b>Cla</b>ude <b>requ</b>ests **independent tools in one response by default** (<b>seve</b>ral `tool_use` <b>blo</b>cks, <b>ea</b>ch <b>wi</b>th <b>i</b>ts <b>o</b>wn `id`). <b>De</b>mo: 19.9 <b>s</b> <b>seque</b>ntial <b>v</b>s **10.8 s** <b>para</b>llel.
- A <b>lo</b>op <b>read</b>ing <b>on</b>ly <b>t</b>he <b>fir</b>st <b>blo</b>ck <b>sen</b>ds <b>o</b>ne <b>res</b>ult → **the API rejects the request**. <b>Coll</b>ect <b>a</b>ll: `calls = [b for b in resp.content if b.type == "tool_use"]`.
- <b>R</b>un <b>th</b>em <b>concur</b>rently (`ThreadPoolExecutor().map`) <b>wh</b>en <b>th</b>ey **only read and don't depend on each other**; <b>r</b>un <b>sequen</b>tially <b>i</b>f <b>th</b>ey <b>cha</b>nge <b>da</b>ta <b>o</b>r <b>ne</b>ed <b>orde</b>ring.
- **One `tool_result` per `tool_use` (matching `tool_use_id`), all in ONE user message.** <b>Sepa</b>rate <b>mess</b>ages <b>ma</b>ke <b>t</b>he <b>hist</b>ory <b>lo</b>ok <b>seque</b>ntial → <b>Cla</b>ude <b>mak</b>es **fewer** <b>para</b>llel <b>cal</b>ls.
- <b>Fail</b>ures: <b>ret</b>urn <b>a</b> `tool_result` <b>wi</b>th <b>t</b>he <b>err</b>or <b>te</b>xt <b>a</b>nd **`is_error: true`** (<b>s</b>ay <b>wh</b>at <b>we</b>nt <b>wro</b>ng <b>a</b>nd <b>wh</b>at <b>t</b>o <b>t</b>ry) <b>s</b>o <b>o</b>ne <b>b</b>ad <b>ca</b>ll <b>doe</b>sn'<b>t</b> <b>ki</b>ll <b>t</b>he <b>lo</b>op. <b>Cont</b>ent <b>i</b>s <b>a</b> <b>str</b>ing <b>o</b>r <b>li</b>st <b>o</b>f <b>blo</b>cks.

#### CCDV-P Cost and Latency: Streaming tool calls

- <b>Prob</b>lem: <b>spin</b>ner <b>whi</b>le <b>Cla</b>ude <b>pic</b>ks <b>a</b> <b>to</b>ol, <b>wri</b>tes <b>inp</b>ut, <b>to</b>ol <b>ru</b>ns, <b>Cla</b>ude <b>answ</b>ers.
- <b>U</b>se **`client.messages.stream(...)`** → <b>ser</b>ver-<b>se</b>nt <b>eve</b>nts. A <b>to</b>ol <b>ca</b>ll <b>blo</b>ck: **`content_block_start`** (<b>cont</b>ains `type: tool_use`, `id`, **`name`**, <b>emp</b>ty <b>inp</b>ut) → **`content_block_delta`** <b>eve</b>nts <b>wi</b>th **`input_json_delta` / `partial_json`** <b>pie</b>ces → **`content_block_stop`**. (<b>Thin</b>king <b>blo</b>cks <b>m</b>ay <b>al</b>so <b>app</b>ear.)
- <b>O</b>n `content_block_start` <b>wi</b>th <b>a</b> `tool_use` <b>blo</b>ck, <b>sh</b>ow <b>a</b> <b>frie</b>ndly <b>sta</b>tus ("<b>Look</b>ing <b>u</b>p <b>proj</b>ect...") <b>fr</b>om <b>a</b> <b>na</b>me→<b>te</b>xt <b>m</b>ap.
- **`stream.get_final_message()`** <b>retu</b>rns <b>t</b>he <b>sa</b>me <b>obj</b>ect <b>a</b>s `messages.create`, <b>s</b>o <b>t</b>he <b>re</b>st <b>o</b>f <b>t</b>he <b>lo</b>op <b>i</b>s <b>uncha</b>nged.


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
