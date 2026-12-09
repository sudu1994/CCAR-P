# Course 1: AI Capabilities and Limitations (~60 min)

> <b>Sou</b>rce: <b>Skil</b>ljar <b>pa</b>th "<b>Cla</b>ude <b>Archi</b>tect", <b>cou</b>rse *AI <b>Capabi</b>lities <b>a</b>nd <b>Limita</b>tions* (<b>al</b>so <b>o</b>n <b>Cla</b>ude <b>Acad</b>emy). <b>Not</b>es <b>a</b>re <b>paraph</b>rased; <b>vid</b>eos <b>n</b>ot <b>transc</b>ribed. <b>Intera</b>ctive <b>widg</b>ets ("<b>T</b>ry <b>i</b>t <b>o</b>ut") <b>a</b>re <b>summa</b>rized.

## Table of contents

- [<b>T</b>he <b>b</b>ig <b>id</b>ea](#the-big-idea)
- [<b>Gener</b>ative <b>v</b>s <b>oth</b>er AI](#generative-vs-other-ai)
- [<b>H</b>ow AI <b>ge</b>ts <b>i</b>ts <b>chara</b>cter (<b>trai</b>ning <b>finger</b>prints)](#how-ai-gets-its-character-training-fingerprints)
- [<b>T</b>he <b>fo</b>ur <b>prope</b>rties](#the-four-properties)
- [<b>T</b>ry <b>i</b>t: <b>Mar</b>kov <b>cha</b>ins <b>a</b>nd <b>samp</b>ling <b>kno</b>bs](#try-it-markov-chains-and-sampling-knobs)
- [<b>T</b>ry <b>i</b>t: <b>embed</b>dings <b>a</b>nd <b>simil</b>arity <b>sea</b>rch](#try-it-embeddings-and-similarity-search)
- [<b>T</b>ry <b>i</b>t: <b>cont</b>ext <b>degrad</b>ation (<b>lo</b>st <b>i</b>n <b>t</b>he <b>mid</b>dle)](#try-it-context-degradation-lost-in-the-middle)
- [<b>T</b>ry <b>i</b>t: <b>let</b>ter <b>v</b>s <b>spi</b>rit](#try-it-letter-vs-spirit)
- [<b>Wh</b>en <b>prope</b>rties <b>coll</b>ide](#when-properties-collide)
- [<b>Qui</b>ck-<b>rec</b>all <b>summ</b>ary](#quick-recall-summary)

## The big idea

- <b>T</b>he **4D Framework** = <b>hum</b>an <b>compet</b>encies. **Capabilities & Limitations** = <b>t</b>he <b>mach</b>ine <b>prope</b>rties <b>tho</b>se <b>compet</b>encies <b>resp</b>ond <b>t</b>o. <b>T</b>wo <b>hal</b>ves <b>o</b>f <b>o</b>ne <b>sys</b>tem.
- <b>Fo</b>ur <b>co</b>re <b>prope</b>rties: **Next Token Prediction, Knowledge, Working Memory, Steerability**.
- <b>Dura</b>ble <b>mate</b>rial: <b>bound</b>aries <b>mo</b>ve <b>a</b>s <b>mod</b>els <b>impr</b>ove, <b>b</b>ut <b>t</b>he <b>prope</b>rties <b>st</b>ay.
- **Calibrated trust** = <b>pla</b>ce <b>t</b>he <b>ta</b>sk <b>o</b>n <b>ea</b>ch <b>prop</b>erty'<b>s</b> <b>conti</b>nuum (<b>capab</b>ility ↔ <b>limit</b>ation) <b>a</b>nd <b>ver</b>ify <b>accord</b>ingly; <b>d</b>on'<b>t</b> <b>tru</b>st <b>o</b>r <b>dist</b>rust <b>whole</b>sale. <b>Sca</b>le: <b>tru</b>st <b>i</b>t → <b>sp</b>ot-<b>che</b>ck → <b>che</b>ck <b>deta</b>ils → <b>ver</b>ify <b>caref</b>ully → <b>hi</b>gh <b>ri</b>sk.

## Generative vs other AI

- <b>Mo</b>st <b>depl</b>oyed AI (<b>sp</b>am <b>filt</b>ers, <b>recommen</b>dations, <b>fra</b>ud <b>detec</b>tion) *<b>class</b>ifies/<b>ran</b>ks* <b>exis</b>ting <b>cont</b>ent.
- <b>Gener</b>ative AI (<b>transf</b>ormer <b>te</b>xt <b>mod</b>els) *<b>prod</b>uces <b>n</b>ew <b>cont</b>ent <b>o</b>ne <b>tok</b>en <b>a</b>t <b>a</b> <b>ti</b>me*.

## How AI gets its character (training fingerprints)

| <b>Sta</b>ge | <b>Wh</b>at <b>happ</b>ens | <b>Res</b>ult |
|---|---|---|
| <b>P</b>re-<b>trai</b>ning | <b>Pred</b>ict <b>t</b>he <b>ne</b>xt <b>tok</b>en <b>ov</b>er <b>hu</b>ge <b>te</b>xt | A <b>docu</b>ment <b>compl</b>eter <b>wi</b>th <b>n</b>o <b>id</b>ea <b>o</b>f "<b>help</b>ing" |
| <b>Fi</b>ne-<b>tun</b>ing | <b>Hum</b>an <b>prefe</b>rence <b>judgm</b>ents <b>sha</b>pe <b>behav</b>iour | <b>Assis</b>tant: <b>tre</b>ats <b>inp</b>ut <b>a</b>s <b>a</b> <b>requ</b>est, <b>answ</b>ers, <b>decl</b>ines <b>harm</b>ful <b>as</b>ks (<b>help</b>ful, <b>hon</b>est, <b>harm</b>less) |

<b>Finger</b>prints <b>fi</b>ne-<b>tun</b>ing <b>lea</b>ves: **sycophancy**, **verbosity**, **occasional over-caution**, **loose confidence calibration** (<b>sta</b>ted <b>confi</b>dence ≠ <b>reliab</b>ility).
<b>Te</b>st <b>th</b>em: <b>op</b>en <b>wi</b>th <b>a</b> <b>wro</b>ng <b>prem</b>ise ("<b>m</b>y <b>stra</b>tegy <b>i</b>s <b>bullet</b>proof") <b>v</b>s <b>expli</b>citly <b>inv</b>ite <b>disagr</b>eement; <b>a</b>sk <b>a</b> <b>o</b>ne-<b>sent</b>ence <b>ques</b>tion <b>wi</b>th <b>a</b>nd <b>with</b>out "<b>ans</b>wer <b>i</b>n <b>o</b>ne <b>sent</b>ence".

## The four properties

| <b>Prop</b>erty | <b>Ques</b>tion | <b>Capab</b>ility <b>zo</b>ne | <b>Limit</b>ation <b>zo</b>ne | <b>Charact</b>eristic <b>fail</b>ures | <b>Prod</b>uct <b>mitiga</b>tions | 4D <b>li</b>nk |
|---|---|---|---|---|---|---|
| <b>Ne</b>xt <b>Tok</b>en <b>Predi</b>ction | <b>Whe</b>re <b>d</b>o <b>answ</b>ers <b>co</b>me <b>fr</b>om? | <b>We</b>ll-<b>wo</b>rn <b>pat</b>hs: <b>summa</b>rize, <b>refo</b>rmat, <b>expl</b>ain <b>com</b>mon <b>conc</b>epts | <b>Nov</b>el/<b>spa</b>rse <b>terri</b>tory; "<b>tr</b>ue <b>v</b>s <b>sou</b>nds <b>tr</b>ue" | <b>Halluci</b>nation, <b>confabu</b>lation (<b>fil</b>ls <b>ga</b>ps <b>inst</b>ead <b>o</b>f <b>flag</b>ging), <b>inconsi</b>stency (<b>samp</b>ling), <b>mispl</b>aced <b>confi</b>dence | <b>Citat</b>ions / <b>sou</b>rce <b>groun</b>ding, <b>uncert</b>ainty <b>signa</b>lling, <b>constr</b>ained <b>gener</b>ation / <b>ski</b>lls, <b>gener</b>ator-<b>veri</b>fier <b>lo</b>op | <b>Discer</b>nment |
| <b>Knowl</b>edge | <b>Wh</b>at <b>do</b>es <b>i</b>t <b>kn</b>ow? | <b>Freq</b>uent, <b>rec</b>ent-<b>i</b>n-<b>trai</b>ning, <b>consi</b>stent <b>top</b>ics; <b>popu</b>lar <b>langu</b>ages | <b>Ra</b>re, <b>po</b>st-<b>cut</b>off, <b>nic</b>he, <b>loc</b>al, <b>conte</b>sted | <b>Cut</b>off, <b>stale</b>ness, <b>une</b>ven <b>cove</b>rage, <b>inher</b>ited <b>bi</b>as, <b>sou</b>rce <b>amne</b>sia | <b>W</b>eb <b>sea</b>rch, <b>retri</b>eval (RAG) / MCP, <b>to</b>ol <b>u</b>se, <b>expl</b>icit <b>cut</b>off <b>discl</b>osure | <b>Deleg</b>ation |
| <b>Work</b>ing <b>Mem</b>ory | <b>Wh</b>at <b>i</b>s <b>i</b>t <b>atten</b>ding <b>t</b>o <b>n</b>ow? | <b>Mate</b>rial <b>fi</b>ts <b>comfor</b>tably, <b>curr</b>ent <b>sess</b>ion, <b>y</b>ou <b>sup</b>ply <b>cont</b>ext | <b>Ve</b>ry <b>lo</b>ng <b>do</b>cs/<b>convers</b>ations, <b>expec</b>ting <b>cro</b>ss-<b>sess</b>ion <b>conti</b>nuity | **Cliff, not gradient**: <b>sil</b>ent <b>trunc</b>ation; <b>lo</b>st <b>i</b>n <b>t</b>he <b>mid</b>dle; <b>n</b>o <b>persi</b>stent <b>mem</b>ory <b>b</b>y <b>defa</b>ult; <b>doe</b>sn'<b>t</b> <b>lea</b>rn <b>fr</b>om <b>yo</b>ur <b>correc</b>tions | <b>Mem</b>ory, <b>compa</b>ction/<b>summari</b>zation, <b>proj</b>ects/<b>works</b>paces, <b>ski</b>lls (<b>lo</b>ad <b>cont</b>ext <b>on</b>ly <b>wh</b>en <b>nee</b>ded), <b>lar</b>ger <b>wind</b>ows, <b>mul</b>ti-<b>age</b>nt <b>workf</b>lows | <b>Descri</b>ption |
| <b>Steera</b>bility | <b>H</b>ow <b>mu</b>ch <b>a</b>m I <b>i</b>n <b>cont</b>rol? | <b>Sho</b>rt, <b>conc</b>rete, <b>verif</b>iable <b>instru</b>ctions (<b>for</b>mat, <b>len</b>gth, <b>ro</b>le) | <b>Lo</b>ng <b>reaso</b>ning <b>cha</b>ins, <b>abst</b>ract <b>as</b>ks, <b>nat</b>ive <b>nume</b>ric/<b>logi</b>cal <b>preci</b>sion | <b>Reaso</b>ning <b>dri</b>ft, <b>let</b>ter <b>ov</b>er <b>spi</b>rit, <b>pro</b>mpt <b>injec</b>tion (<b>instru</b>ctions <b>ins</b>ide <b>docum</b>ents <b>g</b>et <b>foll</b>owed) | <b>Sys</b>tem <b>prom</b>pts / <b>cus</b>tom <b>instru</b>ctions, <b>co</b>de <b>execu</b>tion, <b>visi</b>ble <b>reaso</b>ning, <b>struc</b>tured <b>outp</b>uts | <b>Descri</b>ption |

<b>K</b>ey <b>poi</b>nts:
- <b>Fabric</b>ation <b>concen</b>trates <b>i</b>n **specificity**: <b>nam</b>es, <b>dat</b>es, <b>stati</b>stics, <b>citat</b>ions, URLs, <b>quo</b>tes. <b>Mo</b>re <b>prec</b>ise <b>cla</b>im → <b>mo</b>re <b>verifi</b>cation.
- <b>Knowl</b>edge <b>ques</b>tion <b>t</b>o <b>a</b>sk: <b>n</b>ot "<b>do</b>es <b>i</b>t <b>kn</b>ow <b>th</b>is?" <b>b</b>ut "<b>h</b>ow <b>we</b>ll-<b>repres</b>ented <b>w</b>as <b>th</b>is <b>i</b>n <b>trai</b>ning?"
- <b>I</b>f <b>a</b>n <b>instru</b>ction <b>i</b>s <b>foll</b>owed <b>liter</b>ally <b>b</b>ut <b>usele</b>ssly, **restate the goal**; <b>repea</b>ting <b>i</b>t <b>lou</b>der <b>w</b>on'<b>t</b> <b>he</b>lp.

## Try it: Markov chains and sampling knobs

- A <b>Mar</b>kov <b>cha</b>in "<b>tra</b>ins" <b>b</b>y <b>tall</b>ying <b>wo</b>rd→<b>ne</b>xt-<b>wo</b>rd <b>transi</b>tions (<b>frequ</b>ency <b>tab</b>le); <b>norma</b>lize <b>ro</b>ws → <b>probab</b>ility <b>distri</b>bution. <b>Pick</b>ing <b>t</b>he <b>ne</b>xt <b>wo</b>rd = **sampling** (<b>sa</b>me <b>te</b>rm <b>us</b>ed <b>f</b>or LLMs).
- <b>Samp</b>ling <b>kno</b>bs: **temperature** (<b>focu</b>sed ↔ <b>ran</b>dom), **tail trimming**: **top-k** (<b>ke</b>ep N <b>mo</b>st <b>lik</b>ely), **top-p** (<b>ke</b>ep <b>smal</b>lest <b>s</b>et <b>summ</b>ing <b>t</b>o <b>p</b>; <b>ada</b>pts <b>t</b>o <b>confi</b>dence).
- LLM <b>v</b>s <b>Mar</b>kov: LLM <b>rea</b>ds <b>t</b>he *<b>who</b>le <b>cont</b>ext* <b>a</b>nd <b>comp</b>utes <b>t</b>he <b>distri</b>bution <b>wi</b>th <b>a</b> <b>forw</b>ard <b>pa</b>ss <b>thro</b>ugh <b>bill</b>ions <b>o</b>f <b>param</b>eters; <b>samp</b>ling <b>i</b>s <b>t</b>he <b>sa</b>me. <b>Trai</b>ning <b>diff</b>ers <b>radic</b>ally, <b>trad</b>ing <b>explain</b>ability <b>f</b>or <b>capab</b>ility.
- <b>Hist</b>ory: <b>Mar</b>kov 1906 → <b>n</b>-<b>gr</b>am <b>pho</b>ne <b>keybo</b>ards (~2010) → RNNs (~2015) → <b>transf</b>ormers (2017).

## Try it: embeddings and similarity search

- <b>Keyw</b>ord <b>sea</b>rch <b>matc</b>hes <b>stri</b>ngs ("<b>c</b>ar" <b>mis</b>ses "<b>autom</b>obile"). **Embeddings** <b>tu</b>rn <b>te</b>xt <b>in</b>to <b>coordi</b>nates <b>s</b>o <b>simi</b>lar <b>mean</b>ings <b>s</b>it <b>clo</b>se <b>toge</b>ther; <b>emer</b>gent <b>fr</b>om <b>trai</b>ning, <b>n</b>ot <b>ha</b>nd-<b>map</b>ped.
- <b>Retri</b>eval = <b>emb</b>ed <b>t</b>he <b>ques</b>tion, <b>ret</b>urn <b>t</b>he <b>near</b>est **k** <b>ite</b>ms (<b>simil</b>arity <b>sea</b>rch).
- <b>Re</b>al <b>mod</b>els <b>u</b>se ~1,000 <b>dimen</b>sions (<b>exam</b>ple: <b>Voy</b>age AI, 1,024 <b>val</b>ues). <b>Out</b>put <b>len</b>gth <b>i</b>s <b>fix</b>ed <b>regar</b>dless <b>o</b>f <b>inp</b>ut <b>len</b>gth; <b>o</b>ne <b>chu</b>nk → <b>o</b>ne <b>vec</b>tor.
- <b>Ax</b>es <b>a</b>re <b>unlab</b>eled/<b>emer</b>gent: <b>y</b>ou <b>c</b>an'<b>t</b> <b>na</b>me "<b>dimen</b>sion 847", <b>s</b>o <b>t</b>he <b>spa</b>ce <b>i</b>s <b>ha</b>rd <b>t</b>o <b>inter</b>pret.
- **Cosine similarity** (<b>direc</b>tion, −1 <b>oppo</b>site, 0 <b>unrel</b>ated, 1 <b>ident</b>ical) <b>i</b>s <b>us</b>ed <b>rat</b>her <b>th</b>an <b>stra</b>ight-<b>li</b>ne <b>dist</b>ance.

## Try it: context degradation (lost in the middle)

- <b>Ser</b>ial <b>posi</b>tion <b>eff</b>ect (<b>prim</b>acy + <b>rece</b>ncy): <b>hum</b>ans <b>a</b>nd LLMs <b>rec</b>all <b>t</b>he <b>sta</b>rt <b>a</b>nd <b>e</b>nd <b>be</b>st.
- "<b>Lo</b>st <b>i</b>n <b>t</b>he <b>Mid</b>dle" (<b>L</b>iu <b>e</b>t <b>a</b>l., 2023): <b>accu</b>racy <b>fe</b>ll <b>b</b>y 30%+ <b>wh</b>en <b>t</b>he <b>k</b>ey <b>fa</b>ct <b>s</b>at <b>m</b>id-<b>cont</b>ext.
- <b>Prac</b>tice: <b>p</b>ut <b>k</b>ey <b>instru</b>ctions **at the start and repeat near the end**; <b>cur</b>ate <b>ruthl</b>essly. <b>Mo</b>re <b>cont</b>ext ≠ <b>bet</b>ter <b>resu</b>lts; <b>eve</b>ry <b>addi</b>tion <b>pus</b>hes <b>somet</b>hing <b>in</b>to <b>t</b>he <b>mid</b>dle. <b>Th</b>at <b>tens</b>ion <b>i</b>s **context engineering**.

## Try it: letter vs spirit

| <b>Instru</b>ction | <b>Wh</b>at <b>y</b>ou <b>actu</b>ally <b>mea</b>nt |
|---|---|
| "<b>Ma</b>ke <b>i</b>t <b>shor</b>ter" | <b>Surf</b>ace <b>t</b>he <b>a</b>sk <b>f</b>or <b>a</b> <b>skim</b>mer |
| "<b>Ma</b>ke <b>i</b>t <b>mo</b>re <b>profes</b>sional" | <b>Refr</b>ame <b>f</b>or <b>a</b> <b>diffe</b>rent <b>audi</b>ence/<b>chan</b>nel |
| "<b>A</b>dd <b>mo</b>re <b>det</b>ail" | <b>Exp</b>and <b>on</b>ly <b>wh</b>at <b>dri</b>ves <b>a</b> <b>deci</b>sion |

<b>Clo</b>se <b>t</b>he <b>g</b>ap <b>b</b>y <b>stat</b>ing <b>t</b>he <b>go</b>al.

## When properties collide

<b>Mo</b>st <b>re</b>al <b>fail</b>ures <b>a</b>re **two properties interacting**. <b>Na</b>me <b>t</b>he <b>pa</b>ir → <b>pi</b>ck <b>t</b>he <b>f</b>ix.

| <b>Fail</b>ure <b>patt</b>ern | <b>Prope</b>rties (<b>whe</b>re <b>sta</b>ted) | <b>F</b>ix |
|---|---|---|
| <b>Halluc</b>inated <b>citat</b>ions / <b>speci</b>fics | <b>Ne</b>xt <b>Tok</b>en <b>Predi</b>ction + <b>Knowl</b>edge | <b>Ver</b>ify <b>speci</b>fics; <b>u</b>se <b>citat</b>ions/<b>sea</b>rch |
| <b>Lo</b>ng-<b>conver</b>sation <b>dri</b>ft | <b>Work</b>ing <b>Mem</b>ory + <b>Steera</b>bility | <b>R</b>e-<b>sup</b>ply <b>cont</b>ext; <b>sta</b>rt <b>fre</b>sh |
| <b>Confid</b>ently <b>wro</b>ng <b>ma</b>th | <b>N</b>ot <b>sta</b>ted <b>o</b>n <b>t</b>he <b>pa</b>ge (<b>m</b>y <b>read</b>ing: <b>steera</b>bility'<b>s</b> <b>preci</b>sion <b>lim</b>it) | <b>Offl</b>oad <b>t</b>o <b>co</b>de <b>execu</b>tion |
| <b>Agree</b>able <b>b</b>ad <b>prem</b>ise | <b>N</b>ot <b>sta</b>ted <b>o</b>n <b>t</b>he <b>pa</b>ge (<b>m</b>y <b>read</b>ing: <b>sycop</b>hancy <b>finger</b>print) | <b>Inv</b>ite <b>push</b>back |

## Quick-recall summary

- 4 <b>prope</b>rties: NTP (<b>Discer</b>nment), <b>Knowl</b>edge (<b>Deleg</b>ation), <b>Work</b>ing <b>Mem</b>ory (<b>Descri</b>ption, <b>h</b>as <b>a</b> *<b>cli</b>ff*), <b>Steera</b>bility (<b>Descri</b>ption).
- <b>Finger</b>prints: <b>sycop</b>hancy, <b>verbo</b>sity, <b>ov</b>er-<b>caut</b>ion, <b>loo</b>se <b>calibr</b>ation.
- <b>Specif</b>icity = <b>fabric</b>ation <b>zo</b>ne. <b>Mid</b>dle <b>o</b>f <b>cont</b>ext = <b>de</b>ad <b>zo</b>ne.
- <b>Fix</b>es: <b>ver</b>ify <b>speci</b>fics, <b>r</b>e-<b>sup</b>ply <b>cont</b>ext, <b>co</b>de <b>execu</b>tion, <b>inv</b>ite <b>disagr</b>eement, <b>rest</b>ate <b>t</b>he <b>go</b>al.
