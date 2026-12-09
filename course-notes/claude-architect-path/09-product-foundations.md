# Course 9: Product Foundations (~40 min, 3 lessons)

> <b>Sou</b>rce: <b>Skil</b>ljar <b>pa</b>th "<b>Cla</b>ude <b>Archi</b>tect", <b>cou</b>rse *<b>Prod</b>uct <b>Founda</b>tions* (<b>part</b>ner/GSI <b>fram</b>ing). <b>Paraph</b>rased. <b>Mod</b>el <b>nam</b>es <b>a</b>nd <b>pri</b>ces <b>da</b>te-<b>sta</b>mp <b>quic</b>kly; <b>ver</b>ify <b>a</b>t <b>anthr</b>opic.com/<b>pric</b>ing <b>bef</b>ore <b>cli</b>ent <b>convers</b>ations.

## Table of contents

- [1. <b>Wh</b>at <b>Cla</b>ude <b>Co</b>de <b>i</b>s <b>a</b>nd <b>h</b>ow <b>i</b>t <b>beha</b>ves](#1-what-claude-code-is-and-how-it-behaves)
- [2. <b>Mod</b>el <b>selec</b>tion <b>a</b>nd <b>tra</b>de-<b>of</b>fs](#2-model-selection-and-trade-offs)
- [3. <b>Plat</b>form <b>opti</b>ons: <b>sev</b>en <b>deplo</b>yment <b>pat</b>hs](#3-platform-options-seven-deployment-paths)
- [<b>Qui</b>ck-<b>rec</b>all <b>summ</b>ary](#quick-recall-summary)

## 1. What Claude Code is and how it behaves

| <b>Ch</b>at <b>inter</b>face | <b>Cla</b>ude <b>Co</b>de |
|---|---|
| <b>Answ</b>ers <b>quest</b>ions, <b>gener</b>ates <b>te</b>xt; <b>n</b>o <b>fi</b>le/<b>term</b>inal/<b>proj</b>ect <b>acc</b>ess; <b>state</b>less <b>betw</b>een <b>mess</b>ages | <b>Rea</b>ds <b>a</b>nd <b>wri</b>tes <b>fil</b>es, <b>ru</b>ns <b>ba</b>sh, <b>edi</b>ts <b>acr</b>oss <b>t</b>he <b>code</b>base, <b>kee</b>ps <b>sess</b>ion <b>cont</b>ext, <b>wor</b>ks <b>unt</b>il <b>do</b>ne |

**Loop:** **Observe** (<b>gr</b>ep, <b>op</b>en <b>rele</b>vant <b>fil</b>es, <b>re</b>ad <b>term</b>inal <b>out</b>put; <b>loo</b>ks <b>bef</b>ore <b>assu</b>ming) → **Plan** (<b>ste</b>ps, <b>fil</b>es, <b>comm</b>ands; <b>c</b>an <b>surf</b>ace <b>t</b>he <b>pl</b>an <b>f</b>or <b>appr</b>oval) → **Act** (<b>re</b>al, <b>log</b>ged, <b>audit</b>able <b>edi</b>ts/<b>comm</b>ands/<b>to</b>ol <b>cal</b>ls) → **Verify** (<b>sho</b>ws <b>res</b>ult, <b>wai</b>ts; <b>fail</b>ures <b>fe</b>ed <b>ba</b>ck <b>in</b>to <b>Obse</b>rve). <b>Ru</b>ns <b>unt</b>il <b>do</b>ne <b>o</b>r <b>pau</b>sed. <b>Log</b>ged, <b>revie</b>wable <b>to</b>ol <b>cal</b>ls <b>a</b>re <b>wh</b>at <b>ma</b>ke <b>auto</b>nomy <b>sa</b>fe <b>t</b>o <b>autho</b>rize.

**Surfaces** (<b>sa</b>me <b>mod</b>el, <b>sa</b>me <b>lo</b>op; <b>t</b>he <b>surf</b>ace <b>chan</b>ges <b>t</b>he <b>integr</b>ation <b>poi</b>nt, <b>n</b>ot <b>t</b>he <b>intell</b>igence):

| <b>Surf</b>ace | <b>Acc</b>ess |
|---|---|
| CLI | **Native**, OS-<b>lev</b>el <b>files</b>ystem + <b>term</b>inal. <b>Base</b>line <b>f</b>or <b>a</b>ll <b>configu</b>ration <b>decis</b>ions |
| IDE <b>exten</b>sions (VS <b>Co</b>de, JetBrains) | <b>Nat</b>ive (<b>ru</b>ns <b>t</b>he <b>loc</b>al <b>age</b>nt) |
| <b>Age</b>nt SDK | <b>What</b>ever <b>t</b>he <b>ho</b>st <b>gra</b>nts (<b>e</b>.g. <b>t</b>he CI <b>run</b>ner'<b>s</b> <b>acc</b>ess) |
| <b>Desk</b>top / <b>W</b>eb / <b>Mob</b>ile | **Scoped**: <b>ru</b>ns <b>i</b>n <b>t</b>he <b>clo</b>ud; <b>files</b>ystem/<b>term</b>inal <b>on</b>ly <b>wh</b>en <b>age</b>nt <b>tool</b>ing <b>i</b>s <b>expli</b>citly <b>invo</b>ked, <b>n</b>ot <b>dire</b>ctly <b>fr</b>om <b>ho</b>st OS |

<b>Tr</b>ue/<b>fal</b>se <b>che</b>ck:
- <b>Cla</b>ude <b>Co</b>de <b>us</b>es <b>a</b> <b>diffe</b>rent <b>mod</b>el <b>ti</b>er <b>th</b>an <b>Cla</b>ude.<b>a</b>i → **False** (<b>sa</b>me <b>fam</b>ily; <b>mod</b>el <b>i</b>s <b>a</b> <b>deplo</b>yment-<b>ti</b>me <b>con</b>fig <b>cho</b>ice).
- <b>I</b>t <b>c</b>an <b>r</b>un <b>ba</b>sh <b>a</b>nd <b>ed</b>it <b>fil</b>es <b>o</b>n <b>i</b>ts <b>mach</b>ine → **True** (<b>too</b>ls <b>a</b>re <b>config</b>urable <b>a</b>nd <b>adm</b>in-<b>restri</b>ctable).
- <b>T</b>he IDE <b>exten</b>sion <b>h</b>as <b>diffe</b>rent <b>capabi</b>lities <b>th</b>an <b>t</b>he CLI → **False** (<b>sa</b>me <b>age</b>nt; <b>wh</b>at <b>matt</b>ers <b>i</b>s <b>acc</b>ess <b>surf</b>ace).

## 2. Model selection and trade-offs

| <b>Mod</b>el (<b>a</b>s <b>nam</b>ed <b>i</b>n <b>cou</b>rse) | <b>Co</b>st / <b>cont</b>ext | <b>Be</b>st <b>f</b>or |
|---|---|---|
| <b>Cla</b>ude <b>Hai</b>ku 4.5 | <b>Low</b>est; 200k | <b>Re</b>al-<b>ti</b>me <b>ap</b>ps, <b>s</b>ub-<b>age</b>nts, CI/CD, <b>inl</b>ine <b>comple</b>tions, <b>hi</b>gh-<b>vol</b>ume <b>scri</b>pted <b>tas</b>ks |
| <b>Cla</b>ude <b>Son</b>net 4.6 | <b>M</b>id; 1M | **Production default**: <b>dai</b>ly <b>d</b>ev <b>wo</b>rk, <b>funct</b>ions, <b>tes</b>ts, <b>do</b>cs, <b>mo</b>st <b>feat</b>ures; <b>whe</b>re <b>pil</b>ots <b>sta</b>rt |
| <b>Cla</b>ude <b>Op</b>us 4.8 | <b>High</b>est; 1M | <b>Auton</b>omous <b>refac</b>tors, <b>mul</b>ti-<b>ho</b>ur <b>tas</b>ks, <b>archit</b>ecture <b>rev</b>iew; <b>rig</b>ht-<b>fir</b>st-<b>ti</b>me <b>wo</b>rk |

- <b>Deci</b>sion: **start with Sonnet**; <b>Op</b>us <b>f</b>or <b>susta</b>ined <b>reaso</b>ning / <b>lo</b>ng-<b>hori</b>zon / <b>hi</b>gh-<b>auto</b>nomy; <b>Hai</b>ku <b>wh</b>en <b>vol</b>ume <b>a</b>nd <b>co</b>st <b>domi</b>nate.
- **Effort lever first** (<b>chea</b>per <b>th</b>an <b>switc</b>hing <b>ti</b>er): <b>o</b>n <b>Op</b>us 4.8 `xhigh` <b>i</b>s <b>recomm</b>ended <b>f</b>or <b>cod</b>ing/<b>agen</b>tic <b>wo</b>rk; <b>o</b>n <b>Son</b>net 4.6 <b>eff</b>ort <b>go</b>es <b>u</b>p <b>t</b>o `high`. <b>Sma</b>ll <b>tas</b>ks (<b>un</b>it <b>tes</b>ts <b>f</b>or <b>a</b> 20-<b>li</b>ne <b>func</b>tion) <b>ga</b>in <b>noth</b>ing <b>fr</b>om <b>mo</b>re <b>eff</b>ort; <b>mul</b>ti-<b>fi</b>le <b>refac</b>tors <b>wi</b>th <b>cro</b>ss-<b>mod</b>ule <b>anal</b>ysis <b>d</b>o.
- **Model selection = architecture decision; effort = performance lever.**
- <b>Scen</b>ario: 50 <b>de</b>vs <b>doi</b>ng <b>rout</b>ine <b>wo</b>rk + <b>sma</b>ll <b>gro</b>up <b>runn</b>ing <b>overn</b>ight <b>auton</b>omous <b>refac</b>tors → **Sonnet default, Opus for overnight runs** (C). <b>A</b>ll-<b>Hai</b>ku <b>degr</b>ades <b>t</b>he <b>ha</b>rd <b>wo</b>rk; <b>a</b>ll-<b>Op</b>us <b>ad</b>ds ~65% <b>co</b>st <b>f</b>or <b>n</b>o <b>ga</b>in <b>o</b>n <b>rout</b>ine <b>wo</b>rk; <b>a</b>ll-<b>Son</b>net <b>over</b>pays <b>f</b>or <b>hi</b>gh-<b>vol</b>ume <b>scri</b>pted <b>tas</b>ks <b>Hai</b>ku <b>c</b>an <b>d</b>o.

## 3. Platform options: seven deployment paths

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

## Quick-recall summary

- <b>Sa</b>me <b>age</b>nt <b>every</b>where; <b>surf</b>aces <b>dif</b>fer <b>i</b>n <b>acc</b>ess (CLI/IDE <b>nat</b>ive, SDK = <b>ho</b>st, <b>Desk</b>top/<b>W</b>eb/<b>Mob</b>ile <b>sco</b>ped).
- <b>Son</b>net <b>defa</b>ult, <b>Op</b>us <b>f</b>or <b>lo</b>ng/<b>auton</b>omous, <b>Hai</b>ku <b>f</b>or <b>vol</b>ume; <b>t</b>ry <b>eff</b>ort <b>bef</b>ore <b>switc</b>hing <b>ti</b>er.
- <b>Defa</b>ult <b>t</b>o <b>Enter</b>prise; <b>clo</b>ud-<b>nat</b>ive <b>on</b>ly <b>f</b>or <b>commit</b>ments/<b>resid</b>ency (<b>fl</b>ag <b>gover</b>nance <b>g</b>ap); API/<b>Cons</b>ole <b>f</b>or <b>proto</b>types.
- <b>Enter</b>prise = SSO + <b>dom</b>ain <b>capt</b>ure, SCIM, RBAC, <b>Compl</b>iance API, <b>mana</b>ged <b>sett</b>ings.
- <b>Stan</b>dard <b>se</b>at <b>h</b>as <b>n</b>o <b>Cla</b>ude <b>Co</b>de.
