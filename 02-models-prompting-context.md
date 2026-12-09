# Domain 2: Claude Models, Prompting, and Context Engineering (13%)

> **Reading note.** <b>Th</b>is <b>fi</b>le <b>i</b>s <b>se</b>lf-<b>conta</b>ined. <b>Tok</b>ens, <b>cach</b>ing, <b>thin</b>king, <b>eff</b>ort <b>a</b>nd <b>cont</b>ext <b>manag</b>ement <b>a</b>re <b>expla</b>ined <b>he</b>re <b>a</b>nd <b>i</b>n <b>mo</b>re <b>dep</b>th <b>i</b>n [<b>t</b>he <b>bas</b>ics <b>pa</b>ge](00-claude-basics.md). <b>Abbrevi</b>ations <b>a</b>re <b>spel</b>led <b>o</b>ut <b>o</b>n <b>fir</b>st <b>u</b>se <b>a</b>nd <b>lis</b>ted <b>i</b>n <b>t</b>he [<b>glos</b>sary](00-abbreviations-glossary.md).

> **About 8 of the 60 scored items.**
>
> <b>Tes</b>ts <b>whet</b>her <b>y</b>ou <b>c</b>an <b>pi</b>ck <b>t</b>he <b>rig</b>ht <b>mod</b>el <b>ti</b>er, <b>f</b>ix <b>a</b> <b>b</b>ad <b>sys</b>tem <b>pro</b>mpt, <b>cho</b>ose <b>t</b>he <b>rig</b>ht <b>promp</b>ting <b>techn</b>ique <b>f</b>or <b>a</b> <b>fail</b>ure, <b>bud</b>get <b>tok</b>ens, <b>pla</b>ce <b>cac</b>he <b>breakp</b>oints, <b>a</b>nd <b>man</b>age <b>cont</b>ext <b>f</b>or <b>lo</b>ng-<b>runn</b>ing <b>age</b>nts.
>
> <b>Ta</b>gs <b>li</b>ke `[also: AIP]` <b>ma</b>rk <b>mate</b>rial <b>y</b>ou <b>m</b>et <b>i</b>n <b>anot</b>her <b>ex</b>am. <b>I</b>t'<b>s</b> <b>sti</b>ll <b>cove</b>red <b>i</b>n <b>fu</b>ll <b>he</b>re.

## Table of contents

- [<b>Ex</b>am <b>ski</b>lls](#exam-skills)
- [2.1 <b>Mod</b>el <b>ti</b>er <b>selec</b>tion](#21-model-tier-selection)
- [2.2 <b>Sys</b>tem <b>pro</b>mpt <b>diagn</b>osis <b>a</b>nd <b>revi</b>sion](#22-system-prompt-diagnosis-and-revision)
- [2.3 <b>Promp</b>ting <b>techn</b>ique <b>selec</b>tion](#23-prompting-technique-selection)
- [2.4 <b>Cont</b>ext <b>compos</b>ition <b>a</b>nd <b>tok</b>en <b>econo</b>mics](#24-context-composition-and-token-economics)
- [2.5 <b>Cac</b>he <b>breakp</b>oints <b>a</b>nd <b>reus</b>able <b>packa</b>ging](#25-cache-breakpoints-and-reusable-packaging)
- [2.6 <b>Reaso</b>ning <b>eff</b>ort <b>a</b>nd <b>cont</b>ext <b>lifec</b>ycle](#26-reasoning-effort-and-context-lifecycle)
- [<b>Gotc</b>has <b>a</b>nd <b>ex</b>am <b>tra</b>ps](#gotchas-and-exam-traps)
- [<b>Qui</b>ck-<b>rec</b>all <b>summ</b>ary](#quick-recall-summary)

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
