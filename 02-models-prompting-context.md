# Domain 2: Claude Models, Prompting, and Context Engineering (13%)

> **Reading note.** <b>Th</b>is <b>fi</b>le <b>i</b>s <b>se</b>lf-<b>conta</b>ined. <b>Tok</b>ens, <b>cach</b>ing, <b>thin</b>king, <b>eff</b>ort <b>a</b>nd <b>cont</b>ext <b>manag</b>ement <b>a</b>re <b>expla</b>ined <b>he</b>re <b>a</b>nd <b>i</b>n <b>mo</b>re <b>dep</b>th <b>i</b>n [<b>t</b>he <b>bas</b>ics <b>pa</b>ge](00-claude-basics.md). <b>Abbrevi</b>ations <b>a</b>re <b>spel</b>led <b>o</b>ut <b>o</b>n <b>fir</b>st <b>u</b>se <b>a</b>nd <b>lis</b>ted <b>i</b>n <b>t</b>he [<b>glos</b>sary](00-abbreviations-glossary.md).

> **About 8 of the 60 scored items.**
>
> <b>Tes</b>ts <b>whet</b>her <b>y</b>ou <b>c</b>an <b>pi</b>ck <b>t</b>he <b>rig</b>ht <b>mod</b>el <b>ti</b>er, <b>f</b>ix <b>a</b> <b>b</b>ad <b>sys</b>tem <b>pro</b>mpt, <b>cho</b>ose <b>t</b>he <b>rig</b>ht <b>promp</b>ting <b>techn</b>ique <b>f</b>or <b>a</b> <b>fail</b>ure, <b>bud</b>get <b>tok</b>ens, <b>pla</b>ce <b>cac</b>he <b>breakp</b>oints, <b>a</b>nd <b>man</b>age <b>cont</b>ext <b>f</b>or <b>lo</b>ng-<b>runn</b>ing <b>age</b>nts.
>
> <b>Ta</b>gs <b>li</b>ke `[also: AIP]` <b>ma</b>rk <b>mate</b>rial <b>y</b>ou <b>m</b>et <b>i</b>n <b>anot</b>her <b>ex</b>am. <b>I</b>t'<b>s</b> <b>sti</b>ll <b>cove</b>red <b>i</b>n <b>fu</b>ll <b>he</b>re.

## Table of contents

- [<b>Ex</b>am <b>ski</b>lls](02-models-prompting-context.md#exam-skills)
- [2.1 <b>Mod</b>el <b>ti</b>er <b>selec</b>tion](02-models-prompting-context.md#21-model-tier-selection)
- [2.2 <b>Sys</b>tem <b>pro</b>mpt <b>diagn</b>osis <b>a</b>nd <b>revi</b>sion](02-models-prompting-context.md#22-system-prompt-diagnosis-and-revision)
- [2.3 <b>Promp</b>ting <b>techn</b>ique <b>selec</b>tion](02-models-prompting-context.md#23-prompting-technique-selection)
- [2.4 <b>Cont</b>ext <b>compos</b>ition <b>a</b>nd <b>tok</b>en <b>econo</b>mics](02-models-prompting-context.md#24-context-composition-and-token-economics)
- [2.5 <b>Cac</b>he <b>breakp</b>oints <b>a</b>nd <b>reus</b>able <b>packa</b>ging](02-models-prompting-context.md#25-cache-breakpoints-and-reusable-packaging)
- [2.6 <b>Reaso</b>ning <b>eff</b>ort <b>a</b>nd <b>cont</b>ext <b>lifec</b>ycle](02-models-prompting-context.md#26-reasoning-effort-and-context-lifecycle)
- [<b>Gotc</b>has <b>a</b>nd <b>ex</b>am <b>tra</b>ps](02-models-prompting-context.md#gotchas-and-exam-traps)
- [<b>Qui</b>ck-<b>rec</b>all <b>summ</b>ary](02-models-prompting-context.md#quick-recall-summary)

## Exam skills

> <b>Summa</b>rized <b>fr</b>om <b>t</b>he <b>offi</b>cial CCAR-P <b>ex</b>am <b>gui</b>de <b>v</b>1.1 (<b>effec</b>tive <b>Dece</b>mber 7, 2026).

- **2.1** <b>Cho</b>ose <b>t</b>he <b>Cla</b>ude <b>ti</b>er <b>th</b>at <b>mee</b>ts **all** <b>bind</b>ing <b>late</b>ncy, <b>co</b>st <b>a</b>nd <b>qual</b>ity <b>constr</b>aints; <b>expl</b>ain <b>w</b>hy <b>ea</b>ch <b>reje</b>cted <b>opt</b>ion <b>fai</b>ls.
- **2.2** <b>Fi</b>nd <b>t</b>he **underspecification** <b>beh</b>ind <b>degr</b>aded <b>o</b>r <b>incons</b>istent <b>out</b>put; <b>rev</b>ise <b>t</b>he <b>sys</b>tem <b>pro</b>mpt <b>t</b>o <b>const</b>rain <b>sco</b>pe, <b>for</b>mat <b>a</b>nd <b>beha</b>vior <b>with</b>out <b>bloc</b>king <b>legit</b>imate <b>varia</b>tion.
- **2.3** <b>Mat</b>ch <b>ze</b>ro-<b>sh</b>ot, <b>f</b>ew-<b>sh</b>ot, <b>prom</b>pted <b>reaso</b>ning <b>v</b>s <b>nat</b>ive <b>thin</b>king, <b>o</b>r <b>struc</b>tured <b>out</b>put <b>t</b>o <b>a</b>n <b>obse</b>rved <b>fail</b>ure, <b>with</b>out <b>need</b>less <b>tok</b>en <b>co</b>st.
- **2.4** <b>Anal</b>yze <b>wh</b>at <b>fil</b>ls <b>t</b>he <b>cont</b>ext <b>agai</b>nst <b>cach</b>ing, <b>a</b> <b>tok</b>en <b>bud</b>get <b>a</b>nd <b>ca</b>ll <b>vol</b>ume; <b>fi</b>nd <b>tok</b>ens <b>t</b>o <b>c</b>ut <b>with</b>out <b>los</b>ing <b>ta</b>sk-<b>rele</b>vant <b>inform</b>ation.
- **2.5** <b>Pla</b>ce <b>cac</b>he <b>breakp</b>oints <b>a</b>nd <b>u</b>se <b>modu</b>lar <b>o</b>r <b>Ski</b>ll-<b>bas</b>ed <b>packa</b>ging <b>f</b>or <b>a</b> <b>repe</b>ated <b>pro</b>mpt <b>sequ</b>ence. **Stable content before dynamic content.**
- **2.6** <b>Allo</b>cate <b>reaso</b>ning <b>eff</b>ort <b>a</b>nd <b>pi</b>ck <b>a</b> <b>cont</b>ext <b>lifec</b>ycle <b>stra</b>tegy (<b>cont</b>ext <b>edit</b>ing, <b>mem</b>ory <b>to</b>ol, <b>compa</b>ction) <b>f</b>or <b>a</b> <b>lo</b>ng-<b>runn</b>ing <b>age</b>nt <b>wi</b>th <b>late</b>ncy <b>a</b>nd <b>accu</b>racy <b>requir</b>ements.

---

## 2.1 Model tier selection

`[also: AIP]`

**What it is.** <b>Choo</b>sing <b>t</b>he <b>smal</b>lest <b>Cla</b>ude <b>ti</b>er <b>th</b>at <b>cle</b>ars **every** <b>const</b>raint. <b>Li</b>ke <b>hir</b>ing: <b>y</b>ou <b>d</b>on'<b>t</b> <b>se</b>nd <b>t</b>he <b>sen</b>ior <b>part</b>ner <b>t</b>o <b>fi</b>le <b>paper</b>work, <b>b</b>ut <b>y</b>ou <b>d</b>on'<b>t</b> <b>se</b>nd <b>t</b>he <b>int</b>ern <b>t</b>o <b>arg</b>ue <b>i</b>n <b>cou</b>rt <b>eit</b>her.

**Decision method.**
1. <b>Li</b>st <b>t</b>he <b>bind</b>ing <b>constr</b>aints: <b>qual</b>ity <b>flo</b>or (<b>fr</b>om <b>eva</b>ls), <b>late</b>ncy (<b>ti</b>me <b>t</b>o <b>fir</b>st <b>tok</b>en <b>o</b>r <b>tot</b>al), <b>co</b>st <b>p</b>er <b>compl</b>eted <b>ta</b>sk, <b>cont</b>ext <b>nee</b>ds, <b>feat</b>ure <b>availa</b>bility <b>o</b>n <b>yo</b>ur <b>surf</b>ace.
2. <b>Elimi</b>nate <b>tie</b>rs <b>th</b>at <b>fa</b>il **any** <b>o</b>ne. <b>S</b>ay **why** <b>ea</b>ch <b>fai</b>ls ("<b>t</b>he <b>lar</b>ge <b>ti</b>er <b>mis</b>ses <b>t</b>he 2-<b>sec</b>ond <b>p</b>95 <b>late</b>ncy SLA"; "<b>t</b>he <b>sma</b>ll <b>ti</b>er <b>mis</b>ses <b>t</b>he 95% <b>extra</b>ction-<b>accu</b>racy <b>flo</b>or").
3. <b>Amo</b>ng <b>t</b>he <b>survi</b>vors, <b>cho</b>ose <b>t</b>he <b>chea</b>pest.
4. <b>Cons</b>ider **routing**: <b>a</b> <b>sma</b>ll <b>ti</b>er <b>f</b>or <b>t</b>he <b>ea</b>sy <b>majo</b>rity, <b>escal</b>ating <b>ha</b>rd <b>cas</b>es <b>t</b>o <b>a</b> <b>lar</b>ger <b>ti</b>er.

| <b>Sig</b>nal <b>i</b>n <b>t</b>he <b>st</b>em | <b>Le</b>an <b>tow</b>ard |
|---|---|
| <b>Hi</b>gh-<b>vol</b>ume <b>classif</b>ication <b>o</b>r <b>extra</b>ction, <b>tig</b>ht <b>late</b>ncy, <b>cle</b>ar <b>rub</b>ric | <b>Smal</b>ler <b>ti</b>er (<b>vali</b>date <b>wi</b>th <b>eva</b>ls) |
| <b>Comp</b>lex <b>mul</b>ti-<b>st</b>ep <b>reaso</b>ning, <b>lo</b>ng <b>agen</b>tic <b>ru</b>ns, <b>cod</b>ing | <b>Lar</b>ger <b>ti</b>er, <b>o</b>r <b>t</b>he <b>lar</b>ge <b>ti</b>er <b>f</b>or <b>plan</b>ning <b>a</b>nd <b>a</b> <b>sma</b>ll <b>ti</b>er <b>f</b>or <b>execu</b>tion |
| <b>Mix</b>ed <b>diffi</b>culty <b>traf</b>fic | <b>Rou</b>ter + <b>tie</b>rs |
| "<b>Qual</b>ity <b>mu</b>st <b>n</b>ot <b>dr</b>op" + <b>co</b>st <b>pres</b>sure | <b>Ev</b>al-<b>gat</b>ed <b>downg</b>rade <b>wi</b>th <b>escal</b>ation <b>pa</b>th |

**Exam traps.** "<b>U</b>se <b>t</b>he <b>bigg</b>est <b>mod</b>el <b>t</b>o <b>b</b>e <b>sa</b>fe" <b>fai</b>ls <b>a</b> <b>co</b>st <b>o</b>r <b>late</b>ncy <b>ceil</b>ing. "<b>U</b>se <b>t</b>he <b>smal</b>lest <b>t</b>o <b>sa</b>ve <b>mon</b>ey" <b>with</b>out <b>ev</b>al <b>evid</b>ence <b>fai</b>ls <b>t</b>he <b>qual</b>ity <b>flo</b>or. <b>T</b>he <b>rig</b>ht <b>ans</b>wer <b>nam</b>es <b>a</b> <b>const</b>raint <b>ea</b>ch <b>reje</b>cted <b>opt</b>ion <b>bre</b>aks.

### Going deeper: model routing

**Routing** <b>sen</b>ds <b>ea</b>ch <b>requ</b>est <b>t</b>o <b>t</b>he <b>chea</b>pest <b>mod</b>el <b>th</b>at <b>c</b>an <b>han</b>dle <b>i</b>t. <b>A</b> <b>com</b>mon <b>sha</b>pe: <b>a</b> <b>sma</b>ll <b>mod</b>el <b>class</b>ifies <b>o</b>r <b>tria</b>ges, <b>a</b> <b>m</b>id-<b>ti</b>er <b>mod</b>el <b>do</b>es <b>mo</b>st <b>o</b>f <b>t</b>he <b>wo</b>rk, <b>a</b>nd <b>t</b>he <b>t</b>op <b>ti</b>er <b>i</b>s <b>cal</b>led <b>on</b>ly <b>wh</b>en <b>t</b>he <b>m</b>id-<b>ti</b>er <b>fla</b>gs <b>l</b>ow <b>confi</b>dence <b>o</b>r <b>t</b>he <b>ta</b>sk <b>i</b>s <b>kno</b>wn <b>t</b>o <b>b</b>e <b>ha</b>rd. <b>T</b>he <b>rou</b>ter <b>its</b>elf <b>mu</b>st <b>b</b>e <b>che</b>ap <b>a</b>nd <b>i</b>s <b>evalu</b>ated <b>li</b>ke <b>a</b>ny <b>oth</b>er <b>compo</b>nent (<b>h</b>ow <b>oft</b>en <b>do</b>es <b>i</b>t <b>se</b>nd <b>ha</b>rd <b>cas</b>es <b>t</b>o <b>t</b>he <b>sma</b>ll <b>mod</b>el?). <b>Jud</b>ge <b>i</b>t <b>b</b>y **cost per correct outcome**, <b>n</b>ot <b>co</b>st <b>p</b>er <b>tok</b>en: <b>a</b> <b>chea</b>per <b>mod</b>el <b>th</b>at <b>fai</b>ls <b>a</b>nd <b>retr</b>ies <b>c</b>an <b>co</b>st <b>mo</b>re.

### From the prep courses

#### Course notes: two model frames

<b>T</b>he <b>cour</b>ses <b>d</b>on'<b>t</b> <b>agr</b>ee <b>o</b>n <b>t</b>he <b>mod</b>el <b>lin</b>eup. <b>the Platform and Model Foundations and Product Foundations courses <b>tea</b>ch <b>t</b>he **three-tier Haiku / Sonnet / Opus** <b>fra</b>me <b>wi</b>th **Sonnet as the default**, <b>a</b>nd <b>the Platform and Model Foundations course says <b>t</b>he <b>certifi</b>cation <b>pi</b>ns <b>th</b>at <b>fra</b>me. <b>the Choosing the Right Claude Model and Claude Platform 101 courses <b>a</b>dd **Fable** <b>abo</b>ve <b>Op</b>us, <b>a</b>nd <b>the Choosing the Right Claude Model tutorial recommends **starting on Opus** <b>i</b>n <b>t</b>he <b>Cla</b>ude <b>ap</b>ps. <b>F</b>or <b>ex</b>am <b>quest</b>ions, <b>u</b>se <b>t</b>he <b>thr</b>ee-<b>ti</b>er <b>fra</b>me.

#### Platform and Model Foundations: Choosing models

| <b>Ti</b>er | <b>Stre</b>ngth | <b>Typi</b>cal <b>tas</b>ks |
|---|---|---|
| <b>Hai</b>ku | <b>Fast</b>est, <b>mo</b>st <b>effic</b>ient | <b>Classif</b>ication, <b>extra</b>ction, <b>forma</b>tting, <b>sim</b>ple <b>summa</b>ries, <b>hi</b>gh <b>vol</b>ume, <b>l</b>ow <b>co</b>st-<b>o</b>f-<b>err</b>or |
| <b>Son</b>net | <b>Bala</b>nced; **default starting point** | <b>Draf</b>ting, <b>synth</b>esis, <b>anal</b>ysis, <b>rese</b>arch <b>he</b>lp, <b>docu</b>ment <b>rev</b>iew |
| <b>Op</b>us | <b>High</b>est <b>capab</b>ility; <b>slo</b>wer | <b>Nuan</b>ced <b>judg</b>ment, <b>comp</b>lex <b>mul</b>ti-<b>st</b>ep <b>reaso</b>ning, <b>ambig</b>uous <b>inp</b>uts, <b>hi</b>gh-<b>sta</b>kes / <b>cli</b>ent-<b>fac</b>ing |

- <b>Son</b>net <b>fal</b>ls <b>sho</b>rt <b>o</b>n <b>a</b> <b>comp</b>lex <b>ta</b>sk → <b>upgr</b>ade <b>t</b>o <b>Op</b>us. <b>Vol</b>ume + <b>struc</b>ture → <b>Hai</b>ku.
- <b>O</b>n <b>mete</b>red/API <b>pla</b>ns <b>t</b>he <b>spe</b>ed/<b>capab</b>ility <b>tra</b>de-<b>o</b>ff <b>i</b>s <b>al</b>so <b>a</b> **per-call cost** <b>tra</b>de-<b>o</b>ff (<b>Op</b>us <b>us</b>es <b>mo</b>re <b>p</b>er <b>ca</b>ll).
- <b>Pic</b>ker <b>lin</b>eup, <b>defa</b>ult <b>mod</b>el <b>a</b>nd <b>au</b>to-<b>switc</b>hing <b>va</b>ry <b>b</b>y <b>pl</b>an. <b>T</b>he <b>cou</b>rse <b>not</b>es <b>a</b> <b>fou</b>rth <b>ti</b>er <b>abo</b>ve <b>Op</b>us <b>exi</b>sts (<b>Cla</b>ude <b>Fab</b>le 5, GA 2026-06-09) <b>b</b>ut <b>t</b>he <b>ce</b>rt <b>pi</b>ns <b>t</b>he **three-tier Haiku/Sonnet/Opus frame** (<b>n</b>ot <b>ex</b>am-<b>rele</b>vant).

#### Choosing the Right Claude Model: The four models (menu order)

> **Exam note:** <b>th</b>is <b>tuto</b>rial <b>teac</b>hes <b>t</b>he <b>fo</b>ur-<b>mod</b>el <b>lin</b>eup (<b>Fab</b>le, <b>Op</b>us, <b>Son</b>net, <b>Hai</b>ku) <b>a</b>nd "<b>sta</b>rt <b>o</b>n <b>Op</b>us". <b>the Platform and Model Foundations course says <b>t</b>he <b>certifi</b>cation <b>pi</b>ns <b>t</b>he **three-tier Haiku/Sonnet/Opus frame** <b>wi</b>th <b>Son</b>net <b>a</b>s <b>t</b>he <b>usu</b>al <b>star</b>ting <b>poi</b>nt <b>f</b>or <b>knowl</b>edge <b>wo</b>rk. <b>F</b>or <b>t</b>he <b>ex</b>am, <b>u</b>se <b>cou</b>rse 3'<b>s</b> <b>fra</b>me; <b>u</b>se <b>th</b>is <b>tuto</b>rial <b>f</b>or <b>re</b>al-<b>wor</b>ld <b>prod</b>uct <b>u</b>se.

| <b>Mod</b>el | <b>Usa</b>ge | <b>F</b>or | <b>Exc</b>els <b>a</b>t | <b>No</b>te |
|---|---|---|---|---|
| <b>Fab</b>le | <b>Heav</b>iest | <b>Toug</b>hest, <b>lo</b>ng-<b>runn</b>ing, <b>mo</b>st <b>impor</b>tant <b>proj</b>ects | <b>Ha</b>rd <b>op</b>en-<b>end</b>ed <b>prob</b>lems, <b>de</b>ep <b>investi</b>gation <b>ov</b>er <b>lo</b>ts <b>o</b>f <b>mate</b>rial, <b>lo</b>ng <b>wo</b>rk <b>wi</b>th <b>few</b>er <b>che</b>ck-<b>i</b>ns | <b>Bur</b>ns <b>lim</b>it <b>fas</b>ter <b>o</b>n <b>so</b>me <b>pla</b>ns; <b>ru</b>ns <b>o</b>n <b>usa</b>ge <b>cred</b>its <b>o</b>n <b>oth</b>ers |
| <b>Op</b>us | <b>Hea</b>vy | **Start here.** <b>Dai</b>ly <b>dri</b>ver <b>f</b>or <b>comp</b>lex <b>cod</b>ing <b>a</b>nd <b>knowl</b>edge <b>wo</b>rk | <b>Produ</b>ction-<b>rea</b>dy <b>co</b>de, <b>comp</b>lex <b>anal</b>ysis <b>need</b>ing <b>judg</b>ment | <b>Us</b>es <b>mo</b>re <b>lim</b>it <b>th</b>an <b>Son</b>net <b>b</b>ut <b>oft</b>en <b>fini</b>shes <b>ha</b>rd <b>wo</b>rk <b>i</b>n <b>few</b>er <b>tur</b>ns |
| <b>Son</b>net | <b>Mode</b>rate | <b>Effic</b>ient <b>f</b>or <b>simp</b>ler <b>tas</b>ks | <b>Ever</b>yday <b>poli</b>shed <b>do</b>cs, <b>sli</b>des, <b>she</b>ets | <b>Fas</b>ter, <b>chea</b>per, <b>so</b>me <b>qual</b>ity <b>lo</b>ss <b>o</b>n <b>ha</b>rd <b>wo</b>rk |
| <b>Hai</b>ku | <b>Ligh</b>test | <b>Hi</b>gh-<b>vol</b>ume, <b>co</b>st-<b>sensi</b>tive <b>wo</b>rk; <b>mai</b>nly <b>f</b>or <b>peo</b>ple <b>buil</b>ding <b>prod</b>ucts | <b>Summa</b>ries, <b>compac</b>tions, DB <b>quer</b>ies, <b>classif</b>ication | <b>N</b>ot <b>recomm</b>ended <b>a</b>s <b>a</b> <b>defa</b>ult |

- <b>Capab</b>ility = <b>t</b>he <b>knowl</b>edge, <b>reaso</b>ning <b>a</b>nd <b>judg</b>ment <b>t</b>he <b>mod</b>el <b>bri</b>ngs; <b>cont</b>ext <b>a</b>nd <b>stee</b>ring <b>c</b>an'<b>t</b> <b>rai</b>se <b>i</b>t.
- <b>Mo</b>re <b>capa</b>ble → <b>bet</b>ter <b>wi</b>th <b>ambig</b>uity <b>a</b>nd <b>lo</b>ng <b>tas</b>ks <b>whe</b>re <b>o</b>ne <b>wro</b>ng <b>st</b>ep <b>casc</b>ades; <b>oft</b>en <b>few</b>er <b>tur</b>ns.
- <b>Pla</b>ns: <b>Fr</b>ee = <b>Hai</b>ku + <b>Son</b>net. <b>Pa</b>id <b>ad</b>ds <b>Op</b>us <b>a</b>nd <b>mo</b>re <b>head</b>room. <b>Fab</b>le <b>acc</b>ess <b>depe</b>nds <b>o</b>n <b>pl</b>an (<b>somet</b>imes <b>usa</b>ge <b>cred</b>its). <b>Adm</b>ins <b>c</b>an <b>rest</b>rict <b>whi</b>ch <b>mod</b>els <b>app</b>ear.
- <b>Op</b>us <b>i</b>s <b>t</b>he <b>defa</b>ult <b>o</b>n <b>P</b>ro, <b>M</b>ax, <b>Ult</b>ra <b>a</b>nd <b>Te</b>am. <b>I</b>f <b>yo</b>ur <b>o</b>rg <b>defa</b>ults <b>t</b>o <b>Son</b>net, <b>sta</b>rt <b>the</b>re.

#### Choosing the Right Claude Model: Two knobs: model and effort

- **Model** <b>se</b>ts <b>capab</b>ility (<b>a</b>nd <b>co</b>st <b>p</b>er <b>tok</b>en).
- **Effort** <b>se</b>ts <b>thorou</b>ghness: <b>hig</b>her = <b>lon</b>ger <b>thin</b>king, <b>mo</b>re <b>to</b>ol <b>cal</b>ls, <b>mo</b>re <b>se</b>lf-<b>chec</b>king, <b>mo</b>re <b>tok</b>ens.

**Procedure:** <b>sta</b>rt <b>a</b>t <b>defa</b>ult. <b>I</b>f <b>t</b>he <b>res</b>ult <b>i</b>s <b>o</b>ff, <b>fir</b>st <b>che</b>ck <b>pro</b>mpt <b>a</b>nd <b>fil</b>es <b>ga</b>ve <b>Cla</b>ude <b>wh</b>at <b>i</b>t <b>nee</b>ded. <b>Th</b>en <b>cha</b>nge **one setting at a time, effort first.**

| <b>Wh</b>at <b>y</b>ou <b>not</b>ice | <b>D</b>o |
|---|---|
| <b>Mis</b>sed <b>instru</b>ctions, <b>lo</b>ng <b>wo</b>rk <b>sto</b>ps <b>ear</b>ly | <b>Rai</b>se <b>eff</b>ort |
| <b>Sti</b>ll <b>sho</b>rt <b>o</b>f <b>qual</b>ity <b>wi</b>th <b>fu</b>ll <b>cont</b>ext <b>a</b>nd <b>rai</b>sed <b>eff</b>ort | <b>Swi</b>tch <b>t</b>o <b>a</b> <b>lar</b>ger <b>mod</b>el |
| <b>Verb</b>ose <b>with</b>out <b>bet</b>ter <b>qual</b>ity, <b>sco</b>pe <b>cre</b>ep | <b>Low</b>er <b>eff</b>ort |
| <b>Qual</b>ity <b>fi</b>ne <b>a</b>t <b>low</b>er <b>eff</b>ort <b>b</b>ut <b>wa</b>nt <b>fas</b>ter | <b>T</b>ry <b>a</b> <b>le</b>ss <b>capa</b>ble <b>mod</b>el (<b>comp</b>are <b>fir</b>st) |

#### Choosing the Right Claude Model: Usage and cost

- <b>Usa</b>ge <b>coun</b>ted <b>i</b>n **tokens** (<b>read</b>ing <b>pro</b>mpt, <b>fil</b>es, <b>thin</b>king, <b>writ</b>ing).
- <b>Mod</b>el → <b>co</b>st **per token**. <b>Eff</b>ort → **how many tokens** <b>a</b> <b>ta</b>sk <b>us</b>es.
- <b>Wh</b>at <b>matt</b>ers <b>i</b>s **cost per task**: <b>o</b>n <b>lo</b>ng/<b>ambig</b>uous <b>wo</b>rk <b>a</b> <b>capa</b>ble <b>mod</b>el <b>m</b>ay <b>ta</b>ke 2 <b>tur</b>ns <b>v</b>s 6, <b>s</b>o <b>i</b>t <b>c</b>an <b>b</b>e <b>chea</b>per <b>over</b>all.
- <b>T</b>o <b>sa</b>ve <b>lim</b>it, **lower effort first**: <b>kee</b>ps <b>t</b>he <b>mod</b>el'<b>s</b> <b>judg</b>ment; <b>switc</b>hing <b>mod</b>el <b>chan</b>ges <b>bo</b>th <b>co</b>st <b>a</b>nd <b>capab</b>ility.

#### Choosing the Right Claude Model: Picking by the work

<b>T</b>wo <b>quest</b>ions: <b>h</b>ow <b>lo</b>ng <b>wou</b>ld <b>i</b>t <b>ta</b>ke <b>with</b>out AI? <b>H</b>ow <b>cle</b>ar <b>i</b>s <b>t</b>he <b>corr</b>ect <b>out</b>put? <b>Lon</b>ger + <b>le</b>ss <b>cle</b>ar → <b>mo</b>re <b>capa</b>ble <b>mod</b>el. <b>Al</b>so <b>wei</b>gh <b>sta</b>kes, <b>h</b>ow <b>eas</b>ily <b>y</b>ou <b>c</b>an <b>ver</b>ify, <b>a</b>nd <b>spe</b>ed <b>nee</b>ded. <b>Exam</b>ple: <b>after</b>noon-<b>t</b>o-<b>a</b>-<b>d</b>ay <b>wo</b>rk <b>wi</b>th <b>judg</b>ment <b>throu</b>ghout (<b>cont</b>ract <b>redli</b>ning, <b>fu</b>ll <b>repo</b>rts, <b>comp</b>lex <b>anal</b>ysis) → <b>Op</b>us <b>clo</b>se <b>f</b>it, <b>Fab</b>le/<b>Son</b>net <b>part</b>ial, <b>Hai</b>ku <b>n</b>ot <b>a</b> <b>f</b>it.

**Try it:** <b>ta</b>ke <b>o</b>ne <b>boun</b>ded <b>ta</b>sk <b>a</b>nd <b>o</b>ne <b>lo</b>ng <b>mul</b>ti-<b>st</b>ep <b>ta</b>sk; <b>def</b>ine "<b>go</b>od" <b>fir</b>st; <b>r</b>un <b>bo</b>th <b>o</b>n <b>Op</b>us <b>a</b>nd <b>Son</b>net <b>wi</b>th <b>sa</b>me <b>pro</b>mpt/<b>fil</b>es <b>a</b>t <b>defa</b>ult <b>eff</b>ort <b>i</b>n <b>n</b>ew <b>cha</b>ts; <b>cou</b>nt <b>stee</b>ring <b>tur</b>ns/<b>retr</b>ies. <b>Sa</b>me <b>tur</b>ns → <b>ke</b>ep <b>yo</b>ur <b>usu</b>al <b>mod</b>el; <b>few</b>er <b>tur</b>ns <b>o</b>r <b>a</b> <b>bet</b>ter <b>fi</b>nd → <b>u</b>se <b>th</b>at <b>o</b>ne.

**Over time:** <b>ea</b>ch <b>n</b>ew <b>mod</b>el (<b>inclu</b>ding <b>a</b> <b>new</b>er <b>vers</b>ion <b>o</b>f <b>you</b>rs) → <b>rer</b>un <b>g</b>o-<b>t</b>o <b>tas</b>ks; <b>y</b>ou <b>m</b>ay <b>g</b>et <b>t</b>he <b>sa</b>me <b>res</b>ult <b>a</b>t <b>low</b>er <b>eff</b>ort, <b>i</b>.e. <b>chea</b>per.

#### Claude Platform 101: Choosing the right model (API)

| <b>Ti</b>er | <b>U</b>se |
|---|---|
| <b>Fab</b>le | <b>Abo</b>ve <b>Op</b>us; <b>toug</b>hest <b>chall</b>enges; <b>cos</b>ts <b>mo</b>re <b>th</b>an <b>Op</b>us |
| <b>Op</b>us | <b>Mo</b>st <b>capa</b>ble <b>co</b>re <b>ti</b>er; <b>slow</b>est, <b>pric</b>iest; <b>de</b>ep <b>reaso</b>ning, <b>comp</b>lex <b>anal</b>ysis, <b>mul</b>ti-<b>st</b>ep <b>cod</b>ing, <b>nuan</b>ced <b>writ</b>ing |
| <b>Son</b>net | <b>Bala</b>nced; <b>mo</b>st <b>produ</b>ction <b>wo</b>rk |
| <b>Hai</b>ku | <b>Fast</b>est, <b>chea</b>pest; <b>classif</b>ication, <b>extra</b>ction, <b>rout</b>ing <b>a</b>t <b>vol</b>ume |

- <b>Bui</b>ld <b>a</b> **simple eval first**: 20–30 <b>represe</b>ntative <b>re</b>al <b>exam</b>ples, <b>sco</b>red <b>agai</b>nst <b>wh</b>at "<b>go</b>od" <b>mea</b>ns.
- <b>R</b>un **Haiku first, step up only if quality fails** (<b>Hai</b>ku → <b>Son</b>net → <b>Op</b>us). *<b>T</b>he <b>rig</b>ht <b>mod</b>el <b>i</b>s <b>t</b>he <b>chea</b>pest <b>o</b>ne <b>who</b>se <b>out</b>put <b>y</b>ou'<b>d</b> <b>sh</b>ip.*
- `response.usage` <b>retu</b>rns `input_tokens` / `output_tokens` (<b>wh</b>at <b>y</b>ou'<b>r</b>e <b>bil</b>led <b>o</b>n).
- <b>Rec</b>ent <b>mod</b>els **think by default** <b>a</b>nd <b>thin</b>king <b>tok</b>ens <b>cou</b>nt <b>tow</b>ard `max_tokens`: <b>lea</b>ve <b>ro</b>om.
- <b>Produ</b>ction: **route per task in one endpoint** (<b>clas</b>sify <b>wi</b>th <b>Hai</b>ku, <b>dra</b>ft <b>cli</b>ent <b>upda</b>tes <b>wi</b>th <b>Son</b>net, RFP <b>respo</b>nses <b>wi</b>th <b>Op</b>us).

#### Product Foundations: Model selection and trade-offs

| <b>Mod</b>el (<b>a</b>s <b>nam</b>ed <b>i</b>n <b>cou</b>rse) | <b>Co</b>st / <b>cont</b>ext | <b>Be</b>st <b>f</b>or |
|---|---|---|
| <b>Cla</b>ude <b>Hai</b>ku 4.5 | <b>Low</b>est; 200k | <b>Re</b>al-<b>ti</b>me <b>ap</b>ps, <b>s</b>ub-<b>age</b>nts, CI/CD, <b>inl</b>ine <b>comple</b>tions, <b>hi</b>gh-<b>vol</b>ume <b>scri</b>pted <b>tas</b>ks |
| <b>Cla</b>ude <b>Son</b>net 4.6 | <b>M</b>id; 1M | **Production default**: <b>dai</b>ly <b>d</b>ev <b>wo</b>rk, <b>funct</b>ions, <b>tes</b>ts, <b>do</b>cs, <b>mo</b>st <b>feat</b>ures; <b>whe</b>re <b>pil</b>ots <b>sta</b>rt |
| <b>Cla</b>ude <b>Op</b>us 4.8 | <b>High</b>est; 1M | <b>Auton</b>omous <b>refac</b>tors, <b>mul</b>ti-<b>ho</b>ur <b>tas</b>ks, <b>archit</b>ecture <b>rev</b>iew; <b>rig</b>ht-<b>fir</b>st-<b>ti</b>me <b>wo</b>rk |

- <b>Deci</b>sion: **start with Sonnet**; <b>Op</b>us <b>f</b>or <b>susta</b>ined <b>reaso</b>ning / <b>lo</b>ng-<b>hori</b>zon / <b>hi</b>gh-<b>auto</b>nomy; <b>Hai</b>ku <b>wh</b>en <b>vol</b>ume <b>a</b>nd <b>co</b>st <b>domi</b>nate.
- **Effort lever first** (<b>chea</b>per <b>th</b>an <b>switc</b>hing <b>ti</b>er): <b>o</b>n <b>Op</b>us 4.8 `xhigh` <b>i</b>s <b>recomm</b>ended <b>f</b>or <b>cod</b>ing/<b>agen</b>tic <b>wo</b>rk; <b>o</b>n <b>Son</b>net 4.6 <b>eff</b>ort <b>go</b>es <b>u</b>p <b>t</b>o `high`. <b>Sma</b>ll <b>tas</b>ks (<b>un</b>it <b>tes</b>ts <b>f</b>or <b>a</b> 20-<b>li</b>ne <b>func</b>tion) <b>ga</b>in <b>noth</b>ing <b>fr</b>om <b>mo</b>re <b>eff</b>ort; <b>mul</b>ti-<b>fi</b>le <b>refac</b>tors <b>wi</b>th <b>cro</b>ss-<b>mod</b>ule <b>anal</b>ysis <b>d</b>o.
- **Model selection = architecture decision; effort = performance lever.**
- <b>Scen</b>ario: 50 <b>de</b>vs <b>doi</b>ng <b>rout</b>ine <b>wo</b>rk + <b>sma</b>ll <b>gro</b>up <b>runn</b>ing <b>overn</b>ight <b>auton</b>omous <b>refac</b>tors → **Sonnet default, Opus for overnight runs** (C). <b>A</b>ll-<b>Hai</b>ku <b>degr</b>ades <b>t</b>he <b>ha</b>rd <b>wo</b>rk; <b>a</b>ll-<b>Op</b>us <b>ad</b>ds ~65% <b>co</b>st <b>f</b>or <b>n</b>o <b>ga</b>in <b>o</b>n <b>rout</b>ine <b>wo</b>rk; <b>a</b>ll-<b>Son</b>net <b>over</b>pays <b>f</b>or <b>hi</b>gh-<b>vol</b>ume <b>scri</b>pted <b>tas</b>ks <b>Hai</b>ku <b>c</b>an <b>d</b>o.


## 2.2 System prompt diagnosis and revision

`[also: AIP]`

**What it is.** <b>Mo</b>st "<b>t</b>he <b>mod</b>el <b>i</b>s <b>incons</b>istent" <b>prob</b>lems <b>a</b>re **underspecified prompts**: <b>t</b>he <b>mod</b>el <b>fil</b>ls <b>ga</b>ps <b>wi</b>th <b>gues</b>ses, <b>a</b>nd <b>diffe</b>rent <b>gues</b>ses <b>o</b>n <b>diffe</b>rent <b>ru</b>ns <b>lo</b>ok <b>li</b>ke <b>inconsi</b>stency.

**Diagnose by symptom.**

| <b>Symp</b>tom | <b>Lik</b>ely <b>underspec</b>ification | <b>Revi</b>sion |
|---|---|---|
| <b>Out</b>put <b>for</b>mat <b>var</b>ies | <b>N</b>o <b>for</b>mat <b>sp</b>ec | <b>Sta</b>te <b>t</b>he <b>exa</b>ct <b>for</b>mat; <b>gi</b>ve <b>a</b>n <b>exam</b>ple; <b>o</b>r <b>u</b>se <b>struc</b>tured <b>out</b>put |
| <b>Answ</b>ers <b>dri</b>ft <b>o</b>ff-<b>top</b>ic | <b>N</b>o <b>sco</b>pe <b>boun</b>dary | <b>Sta</b>te <b>wh</b>at'<b>s</b> <b>i</b>n <b>a</b>nd <b>o</b>ut <b>o</b>f <b>sco</b>pe <b>a</b>nd <b>wh</b>at <b>t</b>o <b>d</b>o <b>wh</b>en <b>ask</b>ed <b>abo</b>ut <b>o</b>ut-<b>o</b>f-<b>sco</b>pe <b>top</b>ics |
| <b>Incons</b>istent <b>to</b>ne <b>o</b>r <b>len</b>gth | <b>N</b>o <b>audi</b>ence <b>o</b>r <b>len</b>gth <b>guid</b>ance | <b>Na</b>me <b>t</b>he <b>audi</b>ence, <b>regi</b>ster <b>a</b>nd <b>len</b>gth <b>ran</b>ge |
| <b>Mak</b>es <b>thi</b>ngs <b>u</b>p <b>wh</b>en <b>da</b>ta <b>i</b>s <b>miss</b>ing | <b>N</b>o <b>instru</b>ction <b>f</b>or <b>miss</b>ing <b>in</b>fo | "<b>I</b>f <b>t</b>he <b>docum</b>ents <b>d</b>on'<b>t</b> <b>cont</b>ain <b>t</b>he <b>ans</b>wer, <b>s</b>ay <b>s</b>o" |
| <b>Refu</b>ses <b>legit</b>imate <b>requ</b>ests | <b>Ov</b>er-<b>bro</b>ad <b>restri</b>ctions | <b>Nar</b>row <b>t</b>he <b>ru</b>le <b>t</b>o <b>t</b>he <b>act</b>ual <b>ri</b>sk; <b>a</b>dd <b>permi</b>tted <b>exam</b>ples |
| <b>Igno</b>res <b>a</b> <b>ru</b>le <b>bur</b>ied <b>a</b>t <b>t</b>he <b>e</b>nd | <b>Confli</b>cting <b>o</b>r <b>bur</b>ied <b>instru</b>ctions | <b>Reso</b>lve <b>confl</b>icts; <b>struc</b>ture <b>wi</b>th <b>head</b>ings <b>o</b>r XML <b>ta</b>gs; <b>p</b>ut <b>prior</b>ities <b>fir</b>st |

**Good revision qualities.** <b>Const</b>rains **scope, format and behavior**, <b>b</b>ut <b>lea</b>ves <b>ro</b>om <b>f</b>or <b>legit</b>imate <b>varia</b>tion (<b>d</b>on'<b>t</b> <b>ha</b>rd-<b>co</b>de <b>o</b>ne <b>phra</b>sing <b>f</b>or <b>eve</b>ry <b>ans</b>wer). <b>Expl</b>ain **why** <b>a</b> <b>ru</b>le <b>exi</b>sts; <b>Cla</b>ude <b>genera</b>lizes <b>bet</b>ter <b>fr</b>om <b>reas</b>ons <b>th</b>an <b>fr</b>om <b>ba</b>re <b>comm</b>ands.

**Exam traps.**
- "<b>A</b>dd MUST <b>a</b>nd NEVER <b>i</b>n <b>capi</b>tals <b>every</b>where" <b>i</b>sn'<b>t</b> <b>a</b> <b>diagn</b>osis. <b>Fi</b>nd <b>t</b>he <b>miss</b>ing <b>specifi</b>cation.
- <b>Ov</b>er-<b>constr</b>aining (<b>forc</b>ing <b>ident</b>ical <b>outp</b>uts) <b>bre</b>aks <b>legit</b>imate <b>varia</b>tion, <b>whi</b>ch <b>t</b>he <b>gui</b>de <b>expli</b>citly <b>penal</b>izes.
- <b>I</b>f <b>t</b>he <b>fail</b>ure <b>i</b>s **enforcement** (<b>f</b>or <b>exam</b>ple "<b>mu</b>st <b>nev</b>er <b>ca</b>ll <b>t</b>he <b>ref</b>und <b>to</b>ol <b>ov</b>er $500"), <b>t</b>he <b>f</b>ix <b>i</b>s <b>co</b>de, <b>n</b>ot <b>pro</b>mpt <b>te</b>xt.

## 2.3 Prompting technique selection

**What it is.** <b>Matc</b>hing <b>t</b>he <b>techn</b>ique <b>t</b>o <b>t</b>he **observed failure**, <b>a</b>t <b>t</b>he <b>low</b>est <b>tok</b>en <b>co</b>st.

| <b>Obse</b>rved <b>fail</b>ure | <b>Techn</b>ique | <b>W</b>hy |
|---|---|---|
| <b>Ta</b>sk <b>i</b>s <b>sim</b>ple; <b>out</b>put <b>i</b>s <b>fi</b>ne <b>b</b>ut <b>forma</b>tting <b>var</b>ies | **Zero-shot** + <b>a</b> <b>cle</b>ar <b>for</b>mat <b>sp</b>ec, <b>o</b>r **structured output** | <b>Chea</b>pest <b>f</b>ix |
| <b>Mod</b>el <b>misr</b>eads <b>t</b>he <b>ta</b>sk <b>sty</b>le <b>o</b>r <b>ed</b>ge <b>cas</b>es | **Few-shot** <b>exam</b>ples (<b>var</b>ied, <b>cove</b>ring <b>ed</b>ge <b>cas</b>es) | <b>Sho</b>ws <b>rat</b>her <b>th</b>an <b>tel</b>ls |
| <b>F</b>ew-<b>sh</b>ot <b>outp</b>uts <b>co</b>py <b>t</b>he <b>exam</b>ples <b>t</b>oo <b>clos</b>ely | <b>Few</b>er <b>o</b>r <b>mo</b>re <b>var</b>ied <b>exam</b>ples; <b>desc</b>ribe <b>t</b>he <b>patt</b>ern <b>inst</b>ead | <b>Exam</b>ples <b>ov</b>er-<b>anc</b>hor |
| <b>Err</b>ors <b>o</b>n <b>mul</b>ti-<b>st</b>ep <b>reaso</b>ning (<b>ma</b>th, <b>log</b>ic, <b>plan</b>ning) | **Native thinking** (<b>adap</b>tive <b>thin</b>king, <b>rai</b>se <b>eff</b>ort) | <b>Bui</b>lt-<b>i</b>n <b>reaso</b>ning, <b>n</b>o <b>pro</b>mpt <b>hac</b>ks |
| <b>Ne</b>ed <b>visi</b>ble <b>reaso</b>ning <b>f</b>or <b>aud</b>it, <b>o</b>r <b>t</b>he <b>mod</b>el <b>lac</b>ks <b>nat</b>ive <b>thin</b>king | **Prompted reasoning** ("<b>rea</b>son <b>st</b>ep <b>b</b>y <b>st</b>ep <b>i</b>n `<thinking>` <b>ta</b>gs, <b>th</b>en <b>ans</b>wer") | <b>Reaso</b>ning <b>y</b>ou <b>c</b>an <b>l</b>og <b>a</b>nd <b>par</b>se |
| <b>Downs</b>tream <b>par</b>ser <b>bre</b>aks | **Structured output** (<b>sch</b>ema + <b>for</b>ced <b>to</b>ol <b>ca</b>ll <b>o</b>r <b>struc</b>tured-<b>out</b>put <b>mo</b>de) + <b>valid</b>ation | <b>Guara</b>ntees <b>sha</b>pe |

**Exam traps.**
- <b>Add</b>ing <b>f</b>ew-<b>sh</b>ot <b>exam</b>ples <b>t</b>o <b>f</b>ix <b>a</b> **reasoning** <b>fail</b>ure <b>was</b>tes <b>tok</b>ens; <b>u</b>se <b>thin</b>king.
- <b>Prom</b>pted <b>reaso</b>ning <b>o</b>n <b>a</b> <b>mod</b>el <b>wi</b>th <b>nat</b>ive <b>thin</b>king <b>dupli</b>cates <b>wo</b>rk <b>a</b>nd <b>co</b>st <b>unl</b>ess <b>y</b>ou <b>ne</b>ed <b>t</b>he <b>reaso</b>ning <b>visi</b>ble <b>i</b>n <b>t</b>he <b>out</b>put.
- <b>Struc</b>tured <b>out</b>put <b>fix</b>es **shape**, <b>n</b>ot **correctness**. <b>Vali</b>date <b>cont</b>ent <b>t</b>oo.

## 2.4 Context composition and token economics

**What it is.** <b>Look</b>ing <b>a</b>t **what fills each request** <b>a</b>nd <b>multip</b>lying <b>b</b>y <b>ca</b>ll <b>vol</b>ume. <b>Eve</b>ry <b>tok</b>en <b>i</b>s <b>pa</b>id <b>o</b>n <b>eve</b>ry <b>ca</b>ll <b>unl</b>ess <b>i</b>t'<b>s</b> <b>cac</b>hed.

**Typical context makeup.**

| <b>Pa</b>rt | <b>Usua</b>lly <b>sta</b>ble? | <b>C</b>ut <b>o</b>r <b>cac</b>he <b>opti</b>ons |
|---|---|---|
| <b>To</b>ol <b>defini</b>tions | <b>Sta</b>ble | <b>Lo</b>ad <b>on</b>ly <b>too</b>ls <b>th</b>is <b>age</b>nt <b>nee</b>ds; <b>progre</b>ssive <b>disco</b>very; <b>cac</b>he |
| <b>Sys</b>tem <b>pro</b>mpt | <b>Sta</b>ble | <b>Cac</b>he; <b>mo</b>ve <b>rar</b>ely <b>us</b>ed <b>instru</b>ctions <b>in</b>to <b>Ski</b>lls |
| <b>Refer</b>ence <b>docum</b>ents | <b>Sta</b>ble <b>p</b>er <b>sess</b>ion | <b>Cac</b>he; <b>retr</b>ieve <b>rele</b>vant <b>par</b>ts <b>inst</b>ead <b>o</b>f <b>every</b>thing |
| <b>Conver</b>sation <b>hist</b>ory | <b>Gro</b>ws | <b>Compa</b>ction; <b>cle</b>ar <b>o</b>ld <b>to</b>ol <b>resu</b>lts |
| <b>To</b>ol <b>resu</b>lts | <b>Gro</b>ws <b>fa</b>st | <b>Ret</b>urn <b>on</b>ly <b>nee</b>ded <b>fie</b>lds; <b>cle</b>ar <b>sta</b>le <b>resu</b>lts |
| <b>Us</b>er <b>tu</b>rn | <b>Dyna</b>mic | <b>N</b>ot <b>cache</b>able; <b>ke</b>ep <b>a</b>t <b>t</b>he <b>e</b>nd |

**Method.** (1) <b>Meas</b>ure <b>tok</b>en <b>cou</b>nts <b>p</b>er <b>pa</b>rt (<b>t</b>he API <b>repo</b>rts <b>usa</b>ge; <b>cou</b>nt-<b>tok</b>ens <b>endpo</b>ints <b>exi</b>st). (2) <b>Mult</b>iply <b>b</b>y <b>cal</b>ls <b>p</b>er <b>d</b>ay. (3) <b>C</b>ut <b>wh</b>at <b>i</b>sn'<b>t</b> **task-relevant**: <b>verb</b>ose <b>to</b>ol <b>outp</b>uts, <b>unu</b>sed <b>to</b>ol <b>defini</b>tions, <b>dupli</b>cated <b>instru</b>ctions. (4) <b>Cac</b>he <b>wh</b>at'<b>s</b> <b>sta</b>ble <b>a</b>nd <b>repe</b>ated.

**Exam traps.** <b>Cutt</b>ing <b>tok</b>ens <b>th</b>at <b>t</b>he <b>ta</b>sk <b>nee</b>ds (<b>f</b>or <b>exam</b>ple <b>trunc</b>ating <b>t</b>he <b>cont</b>ract <b>cla</b>use <b>und</b>er <b>rev</b>iew) <b>fai</b>ls <b>t</b>he "<b>with</b>out <b>los</b>ing <b>ta</b>sk-<b>rele</b>vant <b>inform</b>ation" <b>condi</b>tion. <b>T</b>he <b>be</b>st <b>ans</b>wer <b>redu</b>ces <b>t</b>he <b>bigg</b>est **repeated** <b>co</b>st <b>fir</b>st.

### From the prep courses

#### Claude Platform 101: Context management (API)

<b>Cont</b>ext = <b>every</b>thing <b>Cla</b>ude <b>se</b>es <b>o</b>n <b>a</b> <b>tu</b>rn: <b>sys</b>tem <b>pro</b>mpt, <b>mess</b>age <b>hist</b>ory, <b>to</b>ol <b>defini</b>tions <b>a</b>nd <b>resu</b>lts, <b>fil</b>es <b>a</b>nd <b>ski</b>lls, <b>thin</b>king <b>blo</b>cks. <b>Y</b>ou <b>p</b>ay <b>f</b>or <b>i</b>t <b>i</b>n <b>a</b>nd <b>o</b>ut; <b>wh</b>en <b>t</b>he <b>win</b>dow <b>i</b>s <b>fu</b>ll **the request fails**. <b>Go</b>al: <b>f</b>it <b>t</b>he *<b>rig</b>ht* <b>thi</b>ngs <b>i</b>n.

<b>Fo</b>ur <b>patt</b>erns (<b>thr</b>ee API <b>feat</b>ures + <b>o</b>ne <b>des</b>ign <b>patt</b>ern):

| <b>Patt</b>ern | <b>Wh</b>at | <b>Fix</b>es |
|---|---|---|
| <b>Ju</b>st-<b>i</b>n-<b>ti</b>me <b>cont</b>ext (<b>des</b>ign <b>patt</b>ern) | <b>Lo</b>ad <b>on</b>ly <b>wh</b>at'<b>s</b> <b>nee</b>ded <b>n</b>ow; <b>too</b>ls <b>pu</b>ll <b>mo</b>re <b>o</b>n <b>dem</b>and (<b>e</b>.g. `lookup_building_code` <b>inst</b>ead <b>o</b>f <b>t</b>he <b>who</b>le <b>co</b>de <b>bo</b>ok <b>i</b>n <b>t</b>he <b>pro</b>mpt) | <b>Win</b>dow <b>si</b>ze |
| <b>Ser</b>ver-<b>si</b>de <b>compa</b>ction | `context_management={"edits": [{"type": "compact_20260112"}]}` (<b>be</b>ta `compact-2026-01-12`); <b>au</b>to-<b>summa</b>rizes <b>o</b>ld <b>tur</b>ns <b>pa</b>st <b>a</b> <b>trig</b>ger <b>thres</b>hold | <b>Win</b>dow <b>si</b>ze <b>o</b>n <b>lo</b>ng <b>ru</b>ns |
| <b>Pro</b>mpt <b>cach</b>ing | <b>Ma</b>rk <b>sta</b>ble <b>par</b>ts (<b>sys</b>tem <b>pro</b>mpt, <b>to</b>ol <b>de</b>fs, <b>lo</b>ng <b>do</b>cs) <b>a</b>nd <b>reu</b>se <b>chea</b>ply (<b>e</b>.g. 4k-<b>tok</b>en <b>sys</b>tem <b>pro</b>mpt <b>×</b> 100 <b>cal</b>ls/<b>ho</b>ur) | <b>Co</b>st |
| <b>Mem</b>ory <b>to</b>ol | <b>Cla</b>ude <b>rea</b>ds/<b>wri</b>tes <b>a</b> <b>mem</b>ory <b>direc</b>tory <b>v</b>ia <b>to</b>ol <b>cal</b>ls; **you implement the storage**; <b>Anthr</b>opic <b>au</b>to-<b>inje</b>cts <b>a</b>n <b>instru</b>ction <b>t</b>o <b>che</b>ck <b>mem</b>ory <b>fir</b>st | <b>Statele</b>ssness <b>acr</b>oss <b>sess</b>ions |

<b>Lay</b>er <b>th</b>em <b>i</b>n <b>produ</b>ction. <b>Mana</b>ged <b>age</b>nts <b>sh</b>ip <b>wi</b>th **caching and compaction on by default**.

#### CCDV-P Agent Architecture: How context affects performance and cost

<b>Part</b>ial <b>over</b>lap <b>wi</b>th [AI Capabilities and Limitations](00-claude-basics.md#ai-capabilities-and-limitations-the-big-idea) (<b>knowl</b>edge, <b>work</b>ing <b>mem</b>ory). <b>Wro</b>ng <b>answ</b>ers <b>usua</b>lly <b>co</b>me <b>fr</b>om **missing, incorrect or low-quality context**, <b>n</b>ot <b>decep</b>tion.

<b>Thr</b>ee <b>sour</b>ces <b>o</b>f <b>a</b>n <b>ans</b>wer, <b>i</b>n <b>ord</b>er:
1. **Parametric memory**: <b>knowl</b>edge <b>bak</b>ed <b>in</b>to <b>t</b>he <b>weig</b>hts, <b>a</b> <b>si</b>de <b>eff</b>ect <b>o</b>f <b>lear</b>ning <b>t</b>o <b>pred</b>ict <b>te</b>xt; <b>str</b>ong <b>o</b>n <b>com</b>mon <b>fac</b>ts, <b>wea</b>ker <b>o</b>n <b>nic</b>he/<b>rec</b>ent <b>on</b>es.
2. **Context you supply**: <b>past</b>ing <b>a</b> <b>fa</b>ct <b>o</b>r <b>attac</b>hing <b>a</b> <b>docu</b>ment <b>tur</b>ns <b>a</b>n <b>impos</b>sible <b>ques</b>tion ("<b>gue</b>st <b>wi</b>fi <b>pass</b>word <b>a</b>t <b>o</b>ur <b>Lake</b>side <b>off</b>ice?") <b>in</b>to <b>a</b>n <b>ea</b>sy <b>o</b>ne. <b>Giv</b>ing <b>i</b>t <b>every</b>thing = **context stuffing**; <b>i</b>t <b>wor</b>ks <b>wit</b>hin <b>lim</b>its.
3. **Agentic context**: <b>Cla</b>ude <b>deci</b>des <b>ea</b>ch <b>tu</b>rn <b>whet</b>her <b>t</b>o <b>ans</b>wer <b>fr</b>om <b>wh</b>at <b>i</b>t <b>h</b>as <b>o</b>r <b>ca</b>ll <b>a</b> <b>to</b>ol (<b>sea</b>rch, <b>cale</b>ndar, <b>mess</b>ages), <b>a</b>nd <b>on</b>ly <b>too</b>ls <b>actu</b>ally <b>loa</b>ded. <b>Hig</b>her **effort** → <b>mo</b>re <b>lik</b>ely <b>t</b>o <b>sea</b>rch/<b>re</b>ad/<b>che</b>ck (<b>bet</b>ter <b>ans</b>wer, <b>big</b>ger <b>win</b>dow).

- <b>Flag</b>ship <b>mod</b>els <b>ho</b>ld <b>u</b>p <b>t</b>o **~1M tokens** (~<b>thr</b>ee <b>cop</b>ies <b>o</b>f *<b>Mo</b>by-<b>Di</b>ck*). <b>I</b>t <b>sti</b>ll <b>fil</b>ls <b>beca</b>use <b>mo</b>st <b>tok</b>ens <b>ar</b>en'<b>t</b> <b>you</b>rs: <b>i</b>n <b>t</b>he <b>de</b>mo <b>t</b>he <b>typ</b>ed <b>ques</b>tion <b>w</b>as 28 <b>tok</b>ens, <b>sys</b>tem <b>pro</b>mpt 345, <b>o</b>ne <b>sea</b>rch <b>res</b>ult 184.
- **Compaction:** <b>ne</b>ar <b>t</b>he <b>lim</b>it <b>t</b>he <b>a</b>pp <b>withh</b>olds <b>yo</b>ur <b>tu</b>rn, <b>as</b>ks <b>Cla</b>ude <b>t</b>o <b>summa</b>rize <b>t</b>he <b>conver</b>sation, <b>repl</b>aces <b>hist</b>ory <b>wi</b>th <b>t</b>he <b>summ</b>ary, <b>th</b>en <b>sen</b>ds <b>yo</b>ur <b>tu</b>rn. <b>Bet</b>ter <b>th</b>an <b>ear</b>ly <b>vers</b>ions <b>b</b>ut <b>sti</b>ll <b>a</b> <b>summ</b>ary <b>th</b>at **can lose details**.
- **Written memory** (<b>v</b>s <b>param</b>etric): <b>Cla</b>ude <b>wri</b>tes <b>not</b>es <b>i</b>n <b>o</b>ne <b>conver</b>sation <b>th</b>at <b>a</b>re <b>inse</b>rted <b>a</b>t <b>t</b>he <b>sta</b>rt <b>o</b>f <b>t</b>he <b>ne</b>xt. <b>Cla</b>ude <b>Co</b>de <b>us</b>es **CLAUDE.md** <b>fil</b>es; <b>cla</b>ude.<b>a</b>i <b>kee</b>ps <b>mem</b>ory <b>i</b>n <b>sett</b>ings. <b>Go</b>od <b>mem</b>ory <b>kee</b>ps **durable** <b>fac</b>ts (<b>proj</b>ect, <b>prefer</b>ences, <b>relatio</b>nships) <b>a</b>nd **looks up** <b>chang</b>eable <b>deta</b>ils (RSVP <b>cou</b>nts, <b>quo</b>tes).
- **Prepended context** (<b>exam</b>ple ~19k <b>tok</b>ens <b>bef</b>ore <b>yo</b>ur <b>fir</b>st <b>mess</b>age): <b>sys</b>tem <b>pro</b>mpt (~9k, <b>writ</b>ten <b>b</b>y <b>t</b>he <b>a</b>pp <b>devel</b>oper), <b>mem</b>ory, <b>too</b>ls, <b>ski</b>lls, <b>e</b>tc. <b>Anthr</b>opic <b>publi</b>shes <b>i</b>ts <b>ap</b>ps' <b>sys</b>tem <b>prom</b>pts.
- **Context is re-sent every turn** → <b>a</b> <b>sho</b>rt <b>ques</b>tion <b>la</b>te <b>i</b>n <b>a</b> <b>lo</b>ng <b>ch</b>at <b>cos</b>ts <b>mo</b>re <b>th</b>an <b>i</b>n <b>a</b> <b>fre</b>sh <b>o</b>ne; **starting a new chat** <b>c</b>an <b>b</b>e <b>chea</b>pest <b>a</b>nd <b>fast</b>est.


## 2.5 Cache breakpoints and reusable packaging

**What it is.** <b>Plac</b>ing `cache_control` <b>breakp</b>oints <b>s</b>o <b>t</b>he <b>sta</b>ble <b>pre</b>fix <b>i</b>s <b>reu</b>sed, <b>a</b>nd <b>packa</b>ging <b>repe</b>ated <b>instru</b>ctions <b>s</b>o <b>th</b>ey'<b>r</b>e <b>modu</b>lar.

**Rules.**
- <b>Pre</b>fix <b>ord</b>er <b>i</b>s **tools → system → messages**. <b>Anyt</b>hing <b>th</b>at <b>chan</b>ges <b>invali</b>dates <b>t</b>he <b>cac</b>he **from that point on**.
- **Stable first, dynamic last.** <b>Times</b>tamps, <b>us</b>er <b>nam</b>es, <b>requ</b>est IDs <b>a</b>nd <b>retri</b>eved <b>snip</b>pets <b>g</b>o **after** <b>t</b>he <b>cac</b>hed <b>pre</b>fix, <b>nev</b>er <b>a</b>t <b>t</b>he <b>t</b>op <b>o</b>f <b>t</b>he <b>sys</b>tem <b>pro</b>mpt.
- <b>P</b>ut <b>breakp</b>oints <b>a</b>t <b>t</b>he <b>e</b>nd <b>o</b>f <b>ea</b>ch <b>sta</b>ble <b>blo</b>ck (<b>f</b>or <b>exam</b>ple <b>aft</b>er <b>t</b>he <b>too</b>ls, <b>aft</b>er <b>t</b>he <b>sys</b>tem <b>pro</b>mpt, <b>aft</b>er <b>a</b> <b>lar</b>ge <b>sha</b>red <b>docu</b>ment). <b>Mult</b>iple <b>breakp</b>oints <b>l</b>et <b>part</b>ial <b>reu</b>se <b>surv</b>ive <b>wh</b>en <b>lat</b>er <b>par</b>ts <b>cha</b>nge.
- <b>Bel</b>ow <b>t</b>he <b>mod</b>el'<b>s</b> <b>mini</b>mum <b>cache</b>able <b>len</b>gth, <b>cach</b>ing <b>do</b>es <b>noth</b>ing. <b>Meas</b>ure <b>t</b>he <b>cac</b>he <b>h</b>it <b>ra</b>te <b>i</b>n <b>usa</b>ge <b>telem</b>etry (`cache_read_input_tokens` <b>v</b>s `cache_creation_input_tokens`).

**Packaging.** <b>Repe</b>ated <b>pro</b>mpt <b>seque</b>nces (<b>t</b>he <b>sa</b>me <b>instru</b>ctions <b>i</b>n <b>ma</b>ny <b>ap</b>ps) → **modular prompt components** <b>o</b>r **Skills**. <b>Ski</b>lls <b>ke</b>ep <b>on</b>ly <b>a</b> <b>sho</b>rt <b>descri</b>ption <b>i</b>n <b>cont</b>ext <b>unt</b>il <b>nee</b>ded (<b>progre</b>ssive <b>discl</b>osure), <b>whi</b>ch <b>sav</b>es <b>tok</b>ens <b>a</b>nd <b>centra</b>lizes <b>upda</b>tes.

**Exam traps.**
- <b>Cac</b>he <b>h</b>it <b>ra</b>te <b>ne</b>ar <b>ze</b>ro + <b>a</b> <b>times</b>tamp <b>o</b>r <b>p</b>er-<b>us</b>er <b>gree</b>ting <b>a</b>t <b>t</b>he <b>t</b>op <b>o</b>f <b>t</b>he <b>sys</b>tem <b>pro</b>mpt → <b>mo</b>ve <b>t</b>he <b>dyna</b>mic <b>pa</b>rt <b>aft</b>er <b>t</b>he <b>break</b>point.
- <b>Reord</b>ering <b>too</b>ls <b>p</b>er <b>requ</b>est <b>bre</b>aks <b>t</b>he <b>cac</b>he; <b>ke</b>ep <b>to</b>ol <b>ord</b>er <b>fix</b>ed.
- A <b>pro</b>mpt <b>t</b>oo <b>sho</b>rt <b>t</b>o <b>cac</b>he: <b>cach</b>ing <b>w</b>on'<b>t</b> <b>he</b>lp; <b>red</b>uce <b>tok</b>ens <b>o</b>r <b>acc</b>ept <b>i</b>t.

### Going deeper: caching mechanics and break-even

- **What gets cached** <b>i</b>s <b>t</b>he <b>pro</b>mpt **prefix** <b>u</b>p <b>t</b>o <b>a</b> <b>break</b>point, <b>i</b>n <b>th</b>is <b>ord</b>er: <b>too</b>ls → <b>sys</b>tem <b>pro</b>mpt → <b>mess</b>ages. <b>Chan</b>ging <b>anyt</b>hing <b>earl</b>ier <b>invali</b>dates <b>every</b>thing <b>aft</b>er <b>i</b>t. <b>Th</b>at'<b>s</b> <b>w</b>hy <b>vola</b>tile <b>cont</b>ent (<b>dat</b>es, <b>us</b>er <b>nam</b>es) <b>go</b>es **last**.
- **Breakpoints:** <b>u</b>p <b>t</b>o 4 <b>p</b>er <b>requ</b>est. <b>Bel</b>ow <b>a</b> <b>mod</b>el-<b>spec</b>ific <b>mini</b>mum <b>len</b>gth, <b>noth</b>ing <b>i</b>s <b>cac</b>hed.
- **Lifetime:** 5 <b>minu</b>tes <b>b</b>y <b>defa</b>ult, <b>refre</b>shed <b>o</b>n <b>eve</b>ry <b>h</b>it. <b>A</b> 1-<b>ho</b>ur <b>opt</b>ion <b>exi</b>sts <b>f</b>or <b>pref</b>ixes <b>reu</b>sed <b>le</b>ss <b>oft</b>en.
- **Price relative to normal input tokens:** <b>writ</b>ing <b>cos</b>ts **1.25×** (5-<b>min</b>ute) <b>o</b>r **2×** (1-<b>ho</b>ur); <b>read</b>ing <b>cos</b>ts **0.1×** <b>o</b>n <b>mo</b>st <b>mod</b>els (<b>a</b> <b>f</b>ew <b>t</b>op-<b>ti</b>er <b>mod</b>els <b>cha</b>rge <b>ev</b>en <b>le</b>ss).
- **Break-even:** <b>a</b> 5-<b>min</b>ute <b>cac</b>he <b>pa</b>ys <b>o</b>ff <b>aft</b>er **one** <b>r</b>e-<b>re</b>ad (1.25 + 0.1 < 2). <b>A</b> 1-<b>ho</b>ur <b>cac</b>he <b>nee</b>ds <b>abo</b>ut **two** <b>r</b>e-<b>rea</b>ds. <b>Cach</b>ing <b>somet</b>hing <b>th</b>at <b>i</b>s <b>nev</b>er <b>r</b>e-<b>re</b>ad <b>on</b>ly <b>ad</b>ds <b>co</b>st.
- **Batch + caching:** <b>t</b>he <b>disco</b>unts <b>sta</b>ck, <b>b</b>ut <b>bat</b>ch <b>requ</b>ests <b>r</b>un <b>when</b>ever <b>t</b>he <b>sys</b>tem <b>sched</b>ules <b>th</b>em, <b>s</b>o <b>hi</b>ts <b>a</b>re <b>le</b>ss <b>predic</b>table. <b>T</b>he 1-<b>ho</b>ur <b>life</b>time <b>hel</b>ps.
- **Measure it:** <b>respo</b>nses <b>rep</b>ort <b>cac</b>he-<b>wri</b>te <b>a</b>nd <b>cac</b>he-<b>re</b>ad <b>tok</b>ens <b>separ</b>ately. <b>A</b> <b>fall</b>ing <b>h</b>it <b>ra</b>te <b>i</b>s <b>a</b> <b>regre</b>ssion <b>t</b>o <b>ale</b>rt <b>o</b>n.

**Memory vs caching (trap).** <b>Cach</b>ing <b>mak</b>es <b>r</b>e-<b>read</b>ing <b>t</b>he **same prefix** <b>chea</b>per <b>f</b>or <b>minu</b>tes. <b>T</b>he <b>mem</b>ory <b>to</b>ol <b>kee</b>ps **facts** <b>acr</b>oss <b>sess</b>ions. <b>Diffe</b>rent <b>prob</b>lems.

## 2.6 Reasoning effort and context lifecycle

`[also: CCDV-P]`

**Reasoning effort.** <b>O</b>n <b>curr</b>ent <b>mod</b>els, **effort** <b>cont</b>rols <b>h</b>ow <b>mu</b>ch <b>Cla</b>ude <b>reas</b>ons <b>a</b>nd <b>h</b>ow <b>ma</b>ny <b>tok</b>ens <b>i</b>t <b>spe</b>nds. <b>Allo</b>cate <b>i</b>t <b>li</b>ke <b>atten</b>tion: <b>hi</b>gh <b>o</b>n <b>t</b>he <b>ha</b>rd <b>ste</b>ps (<b>plan</b>ning, <b>diagn</b>osis), <b>l</b>ow <b>o</b>n <b>rout</b>ine <b>ste</b>ps (<b>forma</b>tting, <b>sim</b>ple <b>look</b>ups). <b>Wit</b>hin <b>o</b>ne <b>age</b>nt <b>y</b>ou <b>c</b>an <b>va</b>ry <b>eff</b>ort <b>p</b>er <b>ca</b>ll <b>t</b>o <b>me</b>et <b>late</b>ncy <b>targ</b>ets <b>with</b>out <b>los</b>ing <b>accu</b>racy <b>whe</b>re <b>i</b>t <b>matt</b>ers.

**Context lifecycle strategies.**

| <b>Stra</b>tegy | <b>Mecha</b>nism | <b>Be</b>st <b>f</b>or | <b>Wat</b>ch <b>o</b>ut |
|---|---|---|---|
| **Server-side compaction** | <b>Summa</b>rizes <b>old</b>er <b>hist</b>ory | <b>Gene</b>ral <b>lo</b>ng <b>convers</b>ations; <b>t</b>he <b>defa</b>ult | <b>Summa</b>ries <b>lo</b>se <b>det</b>ail; <b>ke</b>ep <b>crit</b>ical <b>sta</b>te <b>elsew</b>here |
| **Context editing**: <b>to</b>ol-<b>res</b>ult <b>clea</b>ring | <b>Remo</b>ves <b>o</b>ld, <b>r</b>e-<b>fetch</b>able <b>to</b>ol <b>outp</b>uts | <b>Age</b>nts <b>doi</b>ng <b>ma</b>ny <b>fi</b>le <b>rea</b>ds <b>o</b>r <b>sear</b>ches | <b>On</b>ly <b>cle</b>ar <b>wh</b>at <b>c</b>an <b>b</b>e <b>fetc</b>hed <b>aga</b>in |
| **Context editing**: <b>thin</b>king <b>clea</b>ring | <b>Remo</b>ves <b>o</b>ld <b>thin</b>king <b>blo</b>cks | <b>Lo</b>ng <b>agen</b>tic <b>ru</b>ns <b>wi</b>th <b>hea</b>vy <b>thin</b>king | — |
| **Memory tool** | <b>Fi</b>le-<b>bas</b>ed <b>sto</b>re <b>outs</b>ide <b>t</b>he <b>cont</b>ext <b>win</b>dow <b>th</b>at <b>Cla</b>ude <b>rea</b>ds <b>a</b>nd <b>wri</b>tes | <b>Sta</b>te <b>th</b>at <b>mu</b>st <b>surv</b>ive <b>compa</b>ction <b>o</b>r <b>sp</b>an <b>sess</b>ions (<b>pla</b>ns, <b>decis</b>ions, <b>prog</b>ress) | <b>Yo</b>ur <b>co</b>de <b>imple</b>ments <b>stor</b>age; <b>sco</b>pe <b>a</b>nd <b>sec</b>ure <b>i</b>t |
| **Subagents** | <b>Expl</b>ore <b>i</b>n <b>a</b>n <b>isol</b>ated <b>cont</b>ext, <b>ret</b>urn <b>a</b> <b>summ</b>ary | <b>Bro</b>ad <b>sear</b>ches <b>th</b>at <b>wou</b>ld <b>flo</b>od <b>t</b>he <b>ma</b>in <b>cont</b>ext | <b>Hig</b>her <b>tot</b>al <b>tok</b>ens |

**Combining.** <b>Lo</b>ng-<b>runn</b>ing <b>age</b>nts <b>usua</b>lly <b>comb</b>ine <b>th</b>em: <b>mem</b>ory <b>f</b>or <b>dura</b>ble <b>sta</b>te + <b>to</b>ol-<b>res</b>ult <b>clea</b>ring <b>f</b>or <b>blo</b>at + <b>compa</b>ction <b>a</b>s <b>t</b>he <b>saf</b>ety <b>n</b>et. <b>I</b>n <b>Anthr</b>opic'<b>s</b> <b>inte</b>rnal <b>evalu</b>ation <b>o</b>n <b>agen</b>tic <b>sea</b>rch, <b>mem</b>ory <b>comb</b>ined <b>wi</b>th <b>cont</b>ext <b>edit</b>ing <b>outper</b>formed <b>cont</b>ext <b>edit</b>ing <b>alo</b>ne.

**Exam traps.**
- "<b>Swi</b>tch <b>t</b>o <b>a</b> <b>big</b>ger <b>cont</b>ext <b>win</b>dow" <b>on</b>ly <b>del</b>ays <b>t</b>he <b>prob</b>lem.
- <b>Compa</b>ction <b>alo</b>ne <b>f</b>or <b>a</b> <b>ta</b>sk <b>th</b>at <b>nee</b>ds <b>exa</b>ct <b>earl</b>ier <b>figu</b>res (<b>f</b>or <b>exam</b>ple <b>a</b> <b>reconci</b>liation) → <b>pers</b>ist <b>t</b>he <b>exa</b>ct <b>da</b>ta <b>i</b>n <b>mem</b>ory <b>o</b>r <b>fil</b>es.
- <b>Clea</b>ring <b>to</b>ol <b>resu</b>lts <b>th</b>at <b>c</b>an'<b>t</b> <b>b</b>e <b>r</b>e-<b>fetc</b>hed (<b>a</b> <b>o</b>ne-<b>ti</b>me <b>eve</b>nt <b>payl</b>oad) <b>los</b>es <b>da</b>ta.

### Going deeper: extended and interleaved thinking

- **What it is:** <b>t</b>he <b>mod</b>el <b>wri</b>tes <b>i</b>ts <b>reaso</b>ning <b>i</b>n `thinking` <b>blo</b>cks <b>bef</b>ore <b>t</b>he <b>ans</b>wer. <b>Y</b>ou <b>cont</b>rol <b>h</b>ow <b>mu</b>ch: <b>old</b>er API <b>vers</b>ions <b>u</b>se <b>a</b> `budget_tokens` <b>c</b>ap (<b>a</b> <b>so</b>ft <b>lim</b>it; <b>t</b>he <b>mod</b>el <b>m</b>ay <b>st</b>op <b>ear</b>ly); <b>new</b>er <b>mod</b>els <b>u</b>se <b>adap</b>tive <b>thin</b>king <b>wi</b>th <b>t</b>he <b>eff</b>ort <b>sett</b>ing.
- **Billing:** <b>thin</b>king <b>tok</b>ens <b>a</b>re <b>bil</b>led <b>a</b>s **output** <b>tok</b>ens, <b>a</b>nd <b>th</b>ey <b>cou</b>nt <b>tow</b>ard <b>t</b>he <b>m</b>ax-<b>tok</b>ens <b>lim</b>it.
- **Signatures (trap):** <b>thin</b>king <b>blo</b>cks <b>co</b>me <b>ba</b>ck <b>wi</b>th <b>a</b>n <b>encry</b>pted <b>signa</b>ture. <b>Wh</b>en <b>y</b>ou <b>cont</b>inue <b>a</b> <b>to</b>ol-<b>u</b>se <b>tu</b>rn <b>y</b>ou <b>mu</b>st <b>se</b>nd <b>th</b>em <b>ba</b>ck **unchanged**. <b>Drop</b>ping <b>o</b>r <b>edit</b>ing <b>th</b>em <b>cau</b>ses <b>a</b>n <b>err</b>or.
- **Interleaved thinking:** <b>t</b>he <b>mod</b>el <b>thi</b>nks **between** <b>to</b>ol <b>cal</b>ls, <b>reaso</b>ning <b>abo</b>ut <b>ea</b>ch <b>res</b>ult <b>bef</b>ore <b>choo</b>sing <b>t</b>he <b>ne</b>xt <b>ca</b>ll. <b>Valu</b>able <b>f</b>or <b>age</b>nts.
- **Tool choice:** <b>wi</b>th <b>man</b>ual <b>exte</b>nded <b>thin</b>king, <b>y</b>ou <b>c</b>an'<b>t</b> <b>for</b>ce <b>to</b>ol <b>u</b>se; <b>on</b>ly `auto` <b>o</b>r `none` <b>wo</b>rk (`any` <b>o</b>r <b>a</b> <b>nam</b>ed <b>to</b>ol <b>retu</b>rns <b>a</b>n <b>err</b>or).
- **Streaming:** <b>thin</b>king <b>arri</b>ves <b>bef</b>ore <b>t</b>he <b>ans</b>wer. <b>Str</b>eam <b>i</b>t, <b>o</b>r <b>sh</b>ow <b>prog</b>ress, <b>s</b>o <b>use</b>rs <b>ar</b>en'<b>t</b> <b>star</b>ing <b>a</b>t <b>noth</b>ing.
- **When not to use it:** <b>classif</b>ication, <b>sho</b>rt <b>rewr</b>ites, <b>ch</b>it-<b>ch</b>at. <b>I</b>t <b>ad</b>ds <b>late</b>ncy <b>a</b>nd <b>co</b>st <b>wi</b>th <b>n</b>o <b>qual</b>ity <b>ga</b>in.
- **Cache effect:** <b>chan</b>ging <b>thin</b>king <b>sett</b>ings <b>m</b>id-<b>conver</b>sation <b>c</b>an <b>inval</b>idate <b>cac</b>hed <b>mess</b>age <b>pref</b>ixes.

### Going deeper: the memory tool

<b>T</b>he <b>mem</b>ory <b>to</b>ol <b>le</b>ts <b>Cla</b>ude <b>re</b>ad <b>a</b>nd <b>wri</b>te <b>fil</b>es <b>i</b>n <b>a</b> <b>direc</b>tory **you** <b>ho</b>st (<b>cli</b>ent-<b>si</b>de), <b>s</b>o <b>fac</b>ts <b>surv</b>ive <b>acr</b>oss <b>sess</b>ions.

- **Scope it** <b>p</b>er <b>us</b>er (<b>personal</b>ization) <b>o</b>r <b>p</b>er <b>proj</b>ect (<b>a</b> <b>lo</b>ng-<b>runn</b>ing <b>age</b>nt'<b>s</b> <b>prog</b>ress <b>not</b>es). <b>Nev</b>er <b>o</b>ne <b>sha</b>red <b>direc</b>tory <b>acr</b>oss <b>tena</b>nts.
- **Keep it append-mostly and prune it.** <b>What</b>ever <b>Cla</b>ude <b>loa</b>ds <b>fr</b>om <b>mem</b>ory <b>sti</b>ll <b>cos</b>ts <b>cont</b>ext.
- **Secure it:** <b>vali</b>date <b>pat</b>hs <b>s</b>o <b>t</b>he <b>age</b>nt <b>c</b>an'<b>t</b> <b>esc</b>ape <b>i</b>ts <b>direc</b>tory; <b>tre</b>at <b>wh</b>at'<b>s</b> <b>writ</b>ten <b>the</b>re <b>a</b>s <b>untru</b>sted <b>inp</b>ut <b>ne</b>xt <b>ti</b>me <b>i</b>t'<b>s</b> <b>re</b>ad.

### From the prep courses

#### Platform and Model Foundations: Context management

<b>Sig</b>ns <b>a</b> <b>sess</b>ion <b>nee</b>ds <b>he</b>lp: <b>Cla</b>ude <b>sto</b>ps <b>follo</b>wing <b>earl</b>ier <b>instru</b>ctions; <b>repl</b>ies <b>on</b>ly <b>tra</b>ck <b>t</b>he <b>lat</b>est <b>tu</b>rn; <b>accu</b>racy <b>dro</b>ps <b>i</b>n <b>wa</b>ys <b>consi</b>stent <b>wi</b>th <b>miss</b>ing <b>ear</b>ly <b>cont</b>ext.

| <b>Resp</b>onse | <b>Wh</b>en |
|---|---|
| **Restart** | <b>Drif</b>ted <b>bey</b>ond <b>reco</b>very, <b>o</b>r <b>n</b>ew <b>ta</b>sk <b>i</b>n <b>sa</b>me <b>works</b>tream (<b>Proj</b>ect <b>instru</b>ctions/KB <b>car</b>ry <b>ov</b>er; <b>thr</b>ead <b>doe</b>sn'<b>t</b>) |
| **Summarize** | <b>A</b>sk <b>f</b>or <b>sta</b>te <b>summ</b>ary (<b>decis</b>ions, WIP, <b>op</b>en <b>quest</b>ions), <b>pas</b>te <b>in</b>to <b>a</b> <b>n</b>ew <b>ch</b>at |
| **Persist** | <b>In</b>fo <b>nee</b>ded <b>i</b>n <b>a</b>ll <b>fut</b>ure <b>sess</b>ions → <b>Mem</b>ory <b>o</b>r <b>Proj</b>ect KB |

<b>Usa</b>ge <b>lim</b>its: <b>sho</b>rt <b>roll</b>ing <b>sess</b>ion <b>win</b>dow + <b>wee</b>kly <b>lim</b>its <b>o</b>n <b>pa</b>id <b>pla</b>ns (<b>sepa</b>rate <b>wee</b>kly <b>po</b>ol <b>f</b>or <b>t</b>op <b>ti</b>er); <b>va</b>ry <b>b</b>y <b>pl</b>an. <b>F</b>or <b>hea</b>vy <b>wo</b>rk: <b>segm</b>ent <b>tas</b>ks, <b>sa</b>ve <b>inte</b>rim <b>prog</b>ress <b>t</b>o KB, <b>rest</b>art <b>fr</b>om <b>summa</b>ries.

#### Claude Platform 101: Extended thinking

- <b>Cla</b>ude <b>reas</b>ons <b>st</b>ep <b>b</b>y <b>st</b>ep (<b>cha</b>in <b>o</b>f <b>thou</b>ght) <b>bef</b>ore <b>answe</b>ring; <b>prev</b>ents <b>confi</b>dent <b>wro</b>ng <b>answ</b>ers <b>o</b>n <b>mul</b>ti-<b>st</b>ep <b>prob</b>lems.
- <b>O</b>n <b>Op</b>us 5: **adaptive thinking, on by default, no token budget**; <b>Cla</b>ude <b>deci</b>des <b>wh</b>en <b>a</b>nd <b>h</b>ow <b>mu</b>ch.
- <b>Thin</b>king <b>te</b>xt <b>i</b>s <b>hid</b>den <b>unl</b>ess `thinking={"type": "adaptive", "display": "summarized"}` → <b>summ</b>ary <b>retu</b>rned <b>a</b>s `thinking` <b>blo</b>cks.
- <b>Cont</b>rol <b>dep</b>th <b>wi</b>th **`effort` inside `output_config`** (<b>got</b>cha: <b>n</b>ot <b>ne</b>xt <b>t</b>o `thinking`): `low | medium | high` (<b>defa</b>ult) `| xhigh | max`.
- <b>U</b>se <b>f</b>or <b>ma</b>th, <b>mul</b>ti-<b>st</b>ep <b>log</b>ic, <b>debug</b>ging, <b>regul</b>atory <b>anal</b>ysis, <b>tra</b>de-<b>of</b>fs. **Skip** <b>f</b>or <b>classif</b>ication, <b>extra</b>ction, <b>boiler</b>plate (<b>ad</b>ds <b>late</b>ncy <b>a</b>nd <b>co</b>st <b>on</b>ly).
- <b>I</b>n <b>a</b> <b>to</b>ol <b>lo</b>op, <b>se</b>nd <b>Cla</b>ude'<b>s</b> <b>resp</b>onse <b>ba</b>ck **unchanged, thinking blocks included**. <b>Thin</b>king <b>m</b>ay <b>app</b>ear <b>bef</b>ore <b>to</b>ol <b>cal</b>ls, <b>aft</b>er, <b>o</b>r <b>bo</b>th.
- <b>Produ</b>ction <b>val</b>ue: <b>conne</b>cting <b>iss</b>ues <b>acr</b>oss <b>a</b> <b>docu</b>ment (<b>e</b>.g. <b>wi</b>nd-<b>lo</b>ad <b>sp</b>ec <b>i</b>n §3 <b>confli</b>cting <b>wi</b>th <b>a</b> <b>mate</b>rial <b>sp</b>ec <b>elsew</b>here).


---

## Gotchas and exam traps

| <b>I</b>f <b>t</b>he <b>scen</b>ario <b>sa</b>ys… | <b>Ans</b>wer <b>direc</b>tion |
|---|---|
| <b>Lar</b>ge <b>ti</b>er <b>mis</b>ses <b>late</b>ncy SLA; <b>sma</b>ll <b>ti</b>er <b>mis</b>ses <b>accu</b>racy | <b>Rou</b>te: <b>sma</b>ll <b>f</b>or <b>ea</b>sy, <b>lar</b>ge <b>f</b>or <b>ha</b>rd; <b>o</b>r <b>t</b>he <b>med</b>ium <b>ti</b>er <b>i</b>f <b>eva</b>ls <b>pa</b>ss |
| <b>Incons</b>istent <b>forma</b>tting <b>acr</b>oss <b>ru</b>ns | <b>Spec</b>ify <b>for</b>mat; <b>struc</b>tured <b>out</b>put + <b>valid</b>ation |
| <b>Halluc</b>inates <b>wh</b>en <b>in</b>fo <b>miss</b>ing | <b>Instru</b>ction <b>f</b>or <b>miss</b>ing <b>in</b>fo + <b>groun</b>ding + <b>citat</b>ions |
| <b>Mod</b>el <b>mu</b>st <b>nev</b>er <b>exc</b>eed <b>a</b> <b>lim</b>it <b>o</b>n <b>a</b> <b>to</b>ol | <b>Enfo</b>rce <b>i</b>n <b>co</b>de, <b>n</b>ot <b>t</b>he <b>pro</b>mpt |
| <b>Reaso</b>ning <b>err</b>ors <b>o</b>n <b>mul</b>ti-<b>st</b>ep <b>prob</b>lems | <b>Nat</b>ive <b>thin</b>king / <b>rai</b>se <b>eff</b>ort |
| <b>Ne</b>ed <b>audit</b>able <b>reaso</b>ning <b>te</b>xt | <b>Prom</b>pted <b>reaso</b>ning <b>i</b>n <b>ta</b>gs |
| <b>Cac</b>he <b>h</b>it <b>ra</b>te ~0% | <b>Dyna</b>mic <b>cont</b>ent <b>a</b>t <b>t</b>op <b>o</b>f <b>pre</b>fix → <b>mo</b>ve <b>aft</b>er <b>break</b>point |
| <b>Sa</b>me <b>instru</b>ctions <b>co</b>py-<b>pas</b>ted <b>acr</b>oss <b>ma</b>ny <b>ap</b>ps | <b>Modu</b>lar <b>compo</b>nents / <b>Ski</b>lls |
| <b>Age</b>nt <b>qual</b>ity <b>dro</b>ps <b>aft</b>er <b>hou</b>rs | <b>Cont</b>ext <b>lifec</b>ycle: <b>mem</b>ory + <b>clea</b>ring + <b>compa</b>ction |
| <b>Age</b>nt <b>mu</b>st <b>reme</b>mber <b>decis</b>ions <b>acr</b>oss <b>sess</b>ions | <b>Mem</b>ory <b>to</b>ol (<b>secu</b>red, <b>sco</b>ped) |
| <b>Thin</b>king + <b>to</b>ol <b>u</b>se <b>fai</b>ls <b>o</b>n <b>t</b>he <b>fol</b>low-<b>u</b>p <b>ca</b>ll | <b>Thin</b>king <b>blo</b>cks (<b>wi</b>th <b>signa</b>tures) <b>we</b>re <b>drop</b>ped <b>o</b>r <b>edi</b>ted; <b>se</b>nd <b>th</b>em <b>ba</b>ck <b>uncha</b>nged |
| <b>Cac</b>he <b>wri</b>tes <b>hi</b>gh, <b>rea</b>ds <b>ne</b>ar <b>ze</b>ro | <b>Pre</b>fix <b>chan</b>ges <b>eve</b>ry <b>ca</b>ll, <b>o</b>r <b>cont</b>ent <b>i</b>s <b>nev</b>er <b>r</b>e-<b>re</b>ad |
| <b>Rar</b>ely-<b>reu</b>sed <b>lo</b>ng <b>pre</b>fix | 1-<b>ho</b>ur <b>cac</b>he, <b>i</b>f <b>re</b>ad <b>a</b>t <b>lea</b>st <b>abo</b>ut <b>twi</b>ce |
| <b>Ne</b>ed <b>fac</b>ts <b>acr</b>oss <b>sess</b>ions | <b>Mem</b>ory <b>to</b>ol, <b>n</b>ot <b>pro</b>mpt <b>cach</b>ing |
| <b>For</b>ced <b>to</b>ol <b>ca</b>ll <b>wi</b>th <b>man</b>ual <b>thin</b>king <b>o</b>n | <b>Err</b>or; <b>on</b>ly `auto` <b>o</b>r `none` |
| <b>Che</b>ap <b>mod</b>el <b>fai</b>ls <b>a</b>nd <b>retr</b>ies <b>a</b> <b>l</b>ot | <b>Rou</b>te <b>b</b>y <b>co</b>st <b>p</b>er <b>corr</b>ect <b>outc</b>ome, <b>n</b>ot <b>p</b>er <b>tok</b>en |

## Quick-recall summary

- <b>Ti</b>er = <b>chea</b>pest <b>o</b>ne <b>pass</b>ing **all** <b>constr</b>aints; <b>expl</b>ain <b>ea</b>ch <b>rejec</b>tion; <b>cons</b>ider <b>rout</b>ing.
- <b>Inconsi</b>stency <b>usua</b>lly <b>mea</b>ns <b>underspec</b>ification. <b>F</b>ix <b>sco</b>pe, <b>for</b>mat, <b>beha</b>vior <b>a</b>nd <b>miss</b>ing-<b>da</b>ta <b>hand</b>ling; <b>d</b>on'<b>t</b> <b>ov</b>er-<b>const</b>rain.
- <b>Techn</b>ique <b>foll</b>ows <b>fail</b>ure: <b>f</b>ew-<b>sh</b>ot <b>f</b>or <b>ta</b>sk <b>underst</b>anding, <b>thin</b>king <b>f</b>or <b>reaso</b>ning, <b>struc</b>tured <b>out</b>put <b>f</b>or <b>sha</b>pe.
- <b>Tok</b>en <b>econo</b>mics = <b>tok</b>ens <b>p</b>er <b>pa</b>rt × <b>ca</b>ll <b>vol</b>ume. <b>C</b>ut <b>n</b>on-<b>rele</b>vant <b>repe</b>ated <b>tok</b>ens <b>fir</b>st.
- <b>Cac</b>he: <b>too</b>ls → <b>sys</b>tem → <b>mess</b>ages; <b>sta</b>ble <b>fir</b>st; <b>dyna</b>mic <b>la</b>st; <b>meas</b>ure <b>h</b>it <b>ra</b>te.
- <b>Lo</b>ng <b>age</b>nts: <b>eff</b>ort <b>p</b>er <b>st</b>ep + <b>mem</b>ory + <b>cont</b>ext <b>edit</b>ing + <b>compa</b>ction.
