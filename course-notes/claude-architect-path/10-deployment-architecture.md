# Course 10: Deployment Architecture (~40 min, 5 lessons)

> <b>Sou</b>rce: <b>Skil</b>ljar <b>pa</b>th "<b>Cla</b>ude <b>Archi</b>tect", <b>cou</b>rse *<b>Deplo</b>yment <b>Archit</b>ecture* (<b>part</b>ner/GSI <b>fram</b>ing). <b>Paraph</b>rased. <b>T</b>he <b>scen</b>ario <b>answ</b>ers <b>ar</b>en'<b>t</b> <b>sho</b>wn <b>unt</b>il <b>y</b>ou <b>cli</b>ck, <b>s</b>o <b>t</b>he "<b>be</b>st <b>ans</b>wer" <b>pic</b>ks <b>bel</b>ow <b>a</b>re <b>mi</b>ne, <b>bas</b>ed <b>o</b>n <b>ea</b>ch <b>les</b>son'<b>s</b> <b>teac</b>hing.

## Table of contents

- [1. <b>Deplo</b>yment <b>deci</b>sion <b>frame</b>work](#1-deployment-decision-framework)
- [2. <b>Feat</b>ure <b>par</b>ity <b>ga</b>ps](#2-feature-parity-gaps)
- [3. <b>Corpo</b>rate <b>pro</b>xy <b>configu</b>ration](#3-corporate-proxy-configuration)
- [4. LLM <b>gate</b>way <b>patt</b>ern](#4-llm-gateway-pattern)
- [5. <b>Da</b>ta <b>resid</b>ency, <b>compl</b>iance <b>post</b>ure, ZDR](#5-data-residency-compliance-posture-zdr)
- [<b>Qui</b>ck-<b>rec</b>all <b>summ</b>ary](#quick-recall-summary)

## 1. Deployment decision framework

**Why it's hard to reverse:** <b>t</b>he <b>pa</b>th <b>deci</b>des <b>bill</b>ing, <b>au</b>th, <b>whe</b>re <b>usa</b>ge <b>da</b>ta <b>lan</b>ds <b>a</b>nd <b>whi</b>ch <b>feat</b>ures <b>exi</b>st. <b>Procur</b>ement <b>sig</b>ns <b>agai</b>nst <b>t</b>he <b>bill</b>ing <b>rou</b>te, <b>secu</b>rity <b>revi</b>ews <b>t</b>he <b>au</b>th <b>mod</b>el, <b>fina</b>nce <b>bui</b>lds <b>charg</b>eback <b>o</b>n <b>t</b>he <b>co</b>st <b>surf</b>ace. <b>Rever</b>sing <b>mea</b>ns <b>redo</b>ing <b>a</b>ll <b>thr</b>ee, <b>s</b>o <b>dec</b>ide <b>i</b>n **pre-kickoff (Day −14 to Day 0)** <b>wi</b>th <b>t</b>he <b>secu</b>rity <b>questio</b>nnaire. <b>Tre</b>at <b>i</b>t <b>a</b>s <b>a</b> <b>o</b>ne-<b>w</b>ay <b>do</b>or.

> <b>Work</b>ing <b>ru</b>le: <b>t</b>he <b>cli</b>ent'<b>s</b> **cloud commitments and compliance posture** <b>pi</b>ck <b>t</b>he <b>pa</b>th. <b>Surf</b>ace <b>th</b>em <b>bef</b>ore <b>t</b>he <b>cli</b>ent <b>pic</b>ks <b>b</b>y <b>defa</b>ult.

| <b>Pa</b>th | <b>Bill</b>ing | <b>Au</b>th / <b>aud</b>it / <b>co</b>st | <b>Not</b>es |
|---|---|---|---|
| **Claude for Enterprise (direct)** — <b>recomm</b>ended <b>defa</b>ult | <b>Se</b>at-<b>bas</b>ed <b>cont</b>ract | <b>Cla</b>ude.<b>a</b>i SSO + <b>dom</b>ain <b>capt</b>ure, RBAC, <b>mana</b>ged <b>pol</b>icy <b>sett</b>ings, <b>Compl</b>iance API; <b>usa</b>ge <b>dashb</b>oard | **Only** <b>pa</b>th <b>bund</b>ling <b>Cla</b>ude <b>o</b>n <b>t</b>he <b>w</b>eb; **only** <b>pa</b>th <b>elig</b>ible <b>f</b>or **ZDR** |
| **Amazon Bedrock** | PAYG <b>v</b>ia AWS (<b>bur</b>ns <b>do</b>wn <b>commit</b>ments) | IAM <b>o</b>r <b>Bedr</b>ock API <b>ke</b>ys; CloudTrail; <b>Co</b>st <b>Expl</b>orer; <b>Bedr</b>ock <b>Guard</b>rails <b>f</b>or <b>filte</b>ring | <b>Traf</b>fic <b>sta</b>ys <b>i</b>n <b>cli</b>ent'<b>s</b> AWS <b>acco</b>unt; <b>cli</b>ent <b>enab</b>les <b>mod</b>els <b>p</b>er <b>acco</b>unt <b>a</b>nd <b>reg</b>ion |
| **Google Vertex AI** | <b>V</b>ia GCP | GCP <b>creden</b>tials / ADC, IAM, <b>Clo</b>ud <b>Aud</b>it <b>Lo</b>gs | <b>Mod</b>el <b>Gar</b>den <b>acc</b>ess <b>p</b>er <b>proj</b>ect, **24–48 h approval**; <b>glo</b>bal, <b>mul</b>ti-<b>reg</b>ion <b>a</b>nd <b>regi</b>onal <b>endpo</b>ints |
| **Microsoft Foundry** | <b>V</b>ia <b>Azu</b>re | API <b>k</b>ey <b>o</b>r <b>Ent</b>ra ID, RBAC, <b>Azu</b>re <b>Moni</b>tor | <b>Cli</b>ent <b>provi</b>sions <b>mod</b>el <b>deploy</b>ments <b>i</b>n <b>t</b>he <b>por</b>tal; **requests route to Anthropic-operated infrastructure** (<b>unl</b>ike <b>Bedr</b>ock/<b>Ver</b>tex) |

**Four decision drivers, in order:**
1. **Cloud commitments**: AWS EDP, GCP CUD, <b>Azu</b>re MACC = <b>stron</b>gest <b>pu</b>ll <b>t</b>o <b>th</b>at <b>clo</b>ud (<b>a</b>sk <b>procur</b>ement, <b>n</b>ot <b>ju</b>st IT).
2. **Buying route**: <b>n</b>ew <b>Anthr</b>opic <b>se</b>at <b>cont</b>ract <b>v</b>s PAYG <b>thro</b>ugh <b>a</b>n <b>exis</b>ting <b>market</b>place <b>ven</b>dor (<b>da</b>ys <b>v</b>s <b>mon</b>ths).
3. **Compliance posture**: ZDR → <b>Enter</b>prise <b>dir</b>ect <b>on</b>ly; <b>traf</b>fic <b>mu</b>st <b>st</b>ay <b>i</b>n <b>o</b>wn <b>tena</b>ncy/<b>regi</b>ons → <b>Bedr</b>ock <b>o</b>r <b>Ver</b>tex.
4. **Who manages users and budgets**: <b>Enter</b>prise <b>h</b>as <b>se</b>at <b>manag</b>ement, <b>mana</b>ged <b>sett</b>ings <b>a</b>nd <b>a</b> <b>dashb</b>oard <b>bui</b>lt <b>i</b>n; <b>clo</b>ud <b>pat</b>hs <b>bui</b>ld <b>i</b>t <b>fr</b>om IAM + <b>co</b>st <b>tool</b>ing <b>o</b>r <b>a</b>n LLM <b>gate</b>way.

**Name the trade-off.** <b>Clo</b>ud <b>pat</b>hs: <b>yo</b>ur <b>perim</b>eter <b>a</b>nd <b>tool</b>ing, <b>b</b>ut <b>n</b>o <b>w</b>eb <b>surf</b>ace, <b>n</b>o ZDR, <b>so</b>me <b>capab</b>ility <b>ga</b>ps, <b>a</b>nd <b>y</b>ou <b>mu</b>st **pin model versions** (<b>unpi</b>nned <b>alia</b>ses <b>c</b>an <b>l</b>ag <b>o</b>r <b>poi</b>nt <b>a</b>t <b>mod</b>els <b>n</b>ot <b>enab</b>led) <b>a</b>nd **build the usage dashboard** (<b>Co</b>st <b>Expl</b>orer, GCP <b>Bill</b>ing, <b>Azu</b>re <b>Co</b>st <b>Manag</b>ement, <b>o</b>r <b>a</b> <b>gate</b>way). <b>Enter</b>prise: <b>t</b>he <b>fu</b>ll <b>surf</b>ace, <b>b</b>ut <b>a</b> <b>n</b>ew <b>ven</b>dor, <b>se</b>at <b>pric</b>ing, <b>a</b>nd <b>traf</b>fic <b>t</b>o <b>Anthr</b>opic'<b>s</b> <b>plat</b>form.

**Pre-kickoff blockers by path:**
- <b>Enter</b>prise: SSO + <b>dom</b>ain <b>capt</b>ure <b>wi</b>th <b>t</b>he IdP <b>te</b>am, <b>se</b>at <b>li</b>st <b>a</b>nd <b>rol</b>es, <b>mana</b>ged <b>sett</b>ings, ZDR <b>requ</b>est <b>t</b>o <b>t</b>he <b>acco</b>unt <b>te</b>am (<b>confi</b>rmed <b>p</b>er <b>o</b>rg).
- <b>Bedr</b>ock: <b>u</b>se-<b>ca</b>se <b>fo</b>rm <b>p</b>er AWS <b>acco</b>unt (<b>acc</b>ess <b>immed</b>iate), IAM <b>pol</b>icy <b>f</b>or <b>invoc</b>ation <b>a</b>nd <b>infer</b>ence <b>prof</b>iles, <b>ena</b>ble <b>mod</b>els <b>i</b>n <b>tar</b>get <b>regi</b>ons, <b>p</b>in <b>mod</b>el IDs.
- <b>Ver</b>tex: <b>ena</b>ble <b>Ver</b>tex AI API, <b>requ</b>est <b>Mod</b>el <b>Gar</b>den <b>acc</b>ess **on Day 1** (24–48 <b>h</b>), <b>conf</b>irm <b>regi</b>onal <b>quo</b>ta, <b>p</b>in <b>mod</b>el IDs.
- <b>Foun</b>dry: <b>provi</b>sion <b>reso</b>urce, <b>cre</b>ate <b>deploy</b>ments <b>wi</b>th **fixed versions** (<b>n</b>ot <b>au</b>to-<b>upd</b>ate), <b>agr</b>ee <b>Ent</b>ra <b>rol</b>es <b>o</b>r <b>k</b>ey <b>hand</b>ling, <b>p</b>in <b>deplo</b>yment <b>nam</b>es.

**Scenario (Meridian Capital, 800 devs), my picks:** <b>disco</b>very = **cloud commitments and buying route** <b>fir</b>st; <b>wi</b>th <b>a</b>n <b>unbu</b>rned 3-<b>ye</b>ar AWS EDP → **Bedrock, conditional on the security review**; "ZDR <b>o</b>n <b>Bedr</b>ock?" → **No: ZDR is Enterprise-direct; on Bedrock retention follows AWS policies they control**; "<b>wh</b>at <b>d</b>o <b>w</b>e <b>gi</b>ve <b>u</b>p?" → **name the parity gaps** (<b>n</b>o <b>w</b>eb <b>surf</b>ace, <b>n</b>o <b>Anthr</b>opic ZDR, <b>n</b>o WebSearch, <b>cli</b>ent <b>ow</b>ns <b>vers</b>ion <b>pinn</b>ing) <b>a</b>nd <b>off</b>er <b>a</b> <b>g</b>ap <b>me</b>mo.

**Course artifact:** <b>a</b> *<b>Deplo</b>yment <b>Deci</b>sion <b>D</b>oc* <b>bui</b>lt <b>acr</b>oss <b>t</b>he <b>fi</b>ve <b>less</b>ons (<b>cli</b>ent <b>prof</b>ile + <b>pa</b>th, <b>g</b>ap <b>me</b>mo, <b>netw</b>ork <b>post</b>ure, <b>gate</b>way <b>des</b>ign, <b>compl</b>iance <b>post</b>ure).

## 2. Feature parity gaps

<b>Eve</b>ry <b>g</b>ap <b>ge</b>ts <b>disco</b>vered; <b>t</b>he <b>ques</b>tion <b>i</b>s <b>b</b>y <b>wh</b>om <b>a</b>nd <b>wh</b>en. <b>Typi</b>cal 30-<b>d</b>ay <b>patt</b>ern: <b>we</b>ek 1 <b>a</b> <b>cham</b>pion <b>as</b>ks <b>whe</b>re <b>a</b> <b>feat</b>ure <b>we</b>nt; <b>we</b>ek 2 <b>t</b>he CoE <b>as</b>ks <b>w</b>hy <b>t</b>he <b>dashb</b>oard <b>i</b>s <b>emp</b>ty; <b>D</b>ay 30 <b>t</b>he <b>ga</b>ps <b>rep</b>ort <b>eit</b>her <b>hol</b>ds <b>kno</b>wn <b>ite</b>ms <b>o</b>r <b>surpr</b>ises <b>wi</b>th <b>yo</b>ur <b>na</b>me <b>o</b>n <b>th</b>em.

> A <b>g</b>ap <b>flag</b>ged <b>a</b>t <b>cont</b>ract <b>ti</b>me <b>i</b>s <b>consu</b>lting. <b>T</b>he <b>sa</b>me <b>g</b>ap <b>fou</b>nd <b>i</b>n <b>we</b>ek <b>thr</b>ee <b>i</b>s <b>a</b> <b>def</b>ect <b>wi</b>th <b>yo</b>ur <b>na</b>me <b>o</b>n <b>i</b>t.

| <b>G</b>ap | <b>Pa</b>th |
|---|---|
| **WebSearch unavailable** → <b>sco</b>pe <b>a</b>n <b>appr</b>oved MCP <b>altern</b>ative <b>i</b>n <b>p</b>re-<b>kick</b>off | <b>Bedr</b>ock |
| **No bundled Claude on the web** (<b>on</b>ly <b>Tea</b>ms/<b>Enter</b>prise <b>dir</b>ect <b>ha</b>ve <b>i</b>t) | <b>A</b>ll <b>clo</b>ud <b>pat</b>hs |
| **Anthropic ZDR doesn't apply**; <b>reten</b>tion <b>foll</b>ows <b>prov</b>ider <b>pol</b>icy ("<b>diffe</b>rent <b>cont</b>rol, <b>n</b>ot <b>abs</b>ent <b>cont</b>rol") | <b>A</b>ll <b>clo</b>ud <b>pat</b>hs |
| **Model versions are the client's job**: <b>alia</b>ses <b>li</b>ke `sonnet` <b>m</b>ay <b>l</b>ag <b>o</b>r <b>poi</b>nt <b>a</b>t <b>unena</b>bled <b>mod</b>els; <b>backg</b>round <b>tas</b>ks <b>defa</b>ult <b>t</b>o <b>t</b>he <b>prim</b>ary <b>mod</b>el, <b>n</b>ot <b>a</b> <b>chea</b>per <b>Hai</b>ku-<b>cla</b>ss <b>o</b>ne | <b>A</b>ll <b>clo</b>ud <b>pat</b>hs |
| **Telemetry off by default**: <b>Anthr</b>opic <b>metr</b>ics, <b>err</b>or <b>repor</b>ting <b>a</b>nd `/feedback` <b>disa</b>bled (<b>feed</b>back <b>wri</b>tes <b>a</b> <b>loc</b>al <b>bun</b>dle); <b>adop</b>tion <b>metr</b>ics <b>ne</b>ed OTel <b>o</b>r <b>a</b> <b>gate</b>way | <b>A</b>ll <b>clo</b>ud <b>pat</b>hs |
| **Vertex specifics**: 24–48 <b>h</b> <b>Mod</b>el <b>Gar</b>den <b>appr</b>oval; **MCP tool search off by default** (<b>ena</b>ble <b>i</b>t <b>o</b>r <b>lar</b>ge <b>to</b>ol <b>cata</b>logs <b>lo</b>ad <b>upfr</b>ont); <b>pro</b>mpt <b>cach</b>ing <b>availa</b>bility <b>var</b>ies <b>b</b>y <b>reg</b>ion (<b>Ver</b>tex <b>a</b>nd <b>Bedr</b>ock) — <b>ze</b>ro <b>cac</b>he <b>cou</b>nts → <b>che</b>ck <b>reg</b>ion | <b>Ver</b>tex |

**Gap memo:** <b>o</b>ne <b>pa</b>ge, <b>n</b>ot <b>a</b> <b>ri</b>sk <b>regi</b>ster. <b>Ea</b>ch <b>li</b>ne: **name the gap → place the moment** (<b>whi</b>ch <b>we</b>ek/<b>per</b>son/<b>meet</b>ing) **→ lead with the mitigation**.

**Scenario (Northgate, Bedrock), my picks:** CTO <b>wan</b>ts <b>t</b>o <b>tr</b>im <b>t</b>he <b>me</b>mo → **keep every line, reframed as mitigations, offer to walk security through it**; "WebSearch <b>bro</b>ken?" → **reply with the memo line and the approved MCP alternative** (<b>n</b>ot <b>a</b> <b>supp</b>ort <b>tic</b>ket; <b>n</b>ot <b>pers</b>onal <b>cla</b>ude.<b>a</b>i <b>acco</b>unts); "<b>whe</b>re'<b>s</b> <b>o</b>ur <b>usa</b>ge <b>da</b>ta?" → **explain telemetry is off by default; data lives in their stack (OTel, Cost Explorer, or the gateway).**

## 3. Corporate proxy configuration

- <b>Fir</b>st <b>tic</b>ket <b>o</b>f <b>eve</b>ry <b>enter</b>prise <b>activ</b>ation <b>i</b>s <b>a</b> <b>netw</b>ork <b>tic</b>ket. <b>Fi</b>nd <b>wh</b>at <b>si</b>ts <b>betw</b>een <b>term</b>inal <b>a</b>nd <b>mod</b>el <b>endp</b>oint **before** <b>for</b>ty <b>peo</b>ple <b>inst</b>all.
- **Corporate proxy** (<b>th</b>is <b>les</b>son) = <b>ge</b>ts <b>traf</b>fic <b>o</b>ut <b>o</b>f <b>t</b>he <b>buil</b>ding (HTTP/HTTPS <b>pro</b>xy, TLS <b>inspe</b>ction, <b>allow</b>lists), <b>confi</b>gured <b>v</b>ia <b>stan</b>dard <b>pro</b>xy <b>e</b>nv <b>va</b>rs, <b>own</b>ed <b>b</b>y <b>netw</b>ork/<b>secu</b>rity. **LLM gateway** (<b>les</b>son 4) = <b>gove</b>rns <b>mod</b>el <b>traf</b>fic (<b>au</b>th, <b>budg</b>ets, <b>attrib</b>ution), <b>confi</b>gured <b>v</b>ia <b>ba</b>se-URL <b>overr</b>ides. <b>Th</b>ey <b>sta</b>ck.

```bash
export HTTPS_PROXY=https://proxy.client.com:8080
export HTTP_PROXY=http://proxy.client.com:8080          # fallback
export NO_PROXY="localhost,.client.com,169.254.169.254"  # comma- or space-separated
export HTTPS_PROXY=http://user:pass@proxy.client.com:8080 # basic auth: creds from a secrets manager
```

- <b>Pro</b>xy <b>e</b>nv <b>va</b>rs <b>a</b>re **OS-level; can't be set in Claude Code settings files**. <b>Dep</b>loy <b>o</b>rg-<b>wi</b>de <b>v</b>ia **MDM** (<b>Ja</b>mf/<b>Kan</b>dji <b>o</b>n macOS, <b>regi</b>stry <b>pol</b>icy <b>o</b>n <b>Wind</b>ows).
- **SOCKS proxies not supported.** **NTLM/Kerberos** <b>pro</b>xy <b>au</b>th <b>n</b>ot <b>suppo</b>rted → <b>u</b>se <b>a</b>n LLM <b>gate</b>way <b>th</b>at <b>hand</b>les <b>enter</b>prise <b>au</b>th.
- **TLS inspection** (<b>Zsca</b>ler, <b>Nets</b>kope) <b>r</b>e-<b>sig</b>ns <b>wi</b>th <b>t</b>he <b>corpo</b>rate <b>ro</b>ot CA. <b>Cla</b>ude <b>Co</b>de <b>tru</b>sts <b>t</b>he **OS system store** <b>b</b>y <b>defa</b>ult. <b>I</b>f "<b>se</b>lf-<b>sig</b>ned <b>certif</b>icate <b>i</b>n <b>cha</b>in": <b>poi</b>nt <b>a</b>t <b>t</b>he CA, **never disable verification**.

```bash
export NODE_EXTRA_CA_CERTS=/etc/ssl/corp-root-ca.pem
export CLAUDE_CODE_CERT_STORE=system
export CLAUDE_CODE_CLIENT_CERT=/path/to/client-cert.pem   # mTLS
export CLAUDE_CODE_CLIENT_KEY=/path/to/client-key.pem
```

**Allowlist to hand the network team (with rationale):**

| <b>Dom</b>ain | <b>W</b>hy |
|---|---|
| `api.anthropic.com` | API <b>o</b>n <b>t</b>he <b>dir</b>ect <b>pa</b>th **and the WebFetch domain safety check on every path** (<b>blo</b>ck <b>i</b>t <b>o</b>n <b>Bedr</b>ock <b>a</b>nd WebFetch <b>fai</b>ls <b>unl</b>ess <b>sett</b>ings <b>disa</b>ble <b>t</b>he <b>prefl</b>ight) |
| `claude.ai`, `platform.claude.com` | <b>Au</b>th <b>f</b>or <b>cla</b>ude.<b>a</b>i <b>a</b>nd <b>Cons</b>ole <b>acco</b>unts (<b>mos</b>tly <b>dir</b>ect <b>pa</b>th) |
| `downloads.claude.ai` | <b>Insta</b>ller, <b>au</b>to-<b>upda</b>ter, <b>plu</b>gin <b>downl</b>oads (<b>skipp</b>able <b>i</b>f <b>distri</b>buted <b>v</b>ia <b>o</b>wn <b>regi</b>stry) |
| <b>Prov</b>ider <b>endpo</b>ints | <b>O</b>n <b>Bedr</b>ock/<b>Ver</b>tex/<b>Foun</b>dry, <b>mod</b>el + <b>au</b>th <b>g</b>o <b>t</b>o <b>t</b>he <b>prov</b>ider; <b>Anthr</b>opic <b>telem</b>etry <b>o</b>ff <b>b</b>y <b>defa</b>ult |

<b>Ver</b>ify <b>fin</b>al <b>post</b>ure <b>wi</b>th `/status`.

**Managed settings:** `managed-settings.json` <b>i</b>s <b>a</b>t <b>t</b>he **top of the settings hierarchy** (<b>abo</b>ve <b>us</b>er <b>a</b>nd <b>proj</b>ect); <b>devel</b>opers <b>c</b>an'<b>t</b> <b>over</b>ride. <b>Lo</b>ck <b>permis</b>sions, <b>enfo</b>rce <b>allo</b>wed MCP <b>serv</b>ers, <b>requ</b>ire SSO <b>log</b>in, <b>p</b>in <b>vers</b>ion <b>flo</b>ors. <b>Deli</b>very: **server-managed** <b>v</b>ia <b>t</b>he <b>adm</b>in <b>cons</b>ole (<b>Enter</b>prise <b>on</b>ly), **MDM/OS-level** (<b>pli</b>st / <b>regi</b>stry <b>v</b>ia <b>Ja</b>mf, <b>Kan</b>dji), <b>o</b>r **file-based** <b>i</b>n <b>t</b>he OS <b>sys</b>tem <b>direc</b>tory. <b>A</b>ll <b>ne</b>ed <b>adm</b>in <b>rig</b>hts.

**Scenario (Halvern Bank, 40 hanging terminals), my picks:** <b>g</b>et <b>t</b>he <b>netw</b>ork <b>te</b>am <b>o</b>n (<b>pro</b>xy? TLS <b>inspe</b>ction?) → **push `HTTPS_PROXY`/`NO_PROXY` via MDM** (<b>n</b>ot <b>ch</b>at <b>expo</b>rts; <b>n</b>ot SOCKS) → **`NODE_EXTRA_CA_CERTS`** <b>t</b>o <b>t</b>he <b>corpo</b>rate <b>ro</b>ot CA (<b>nev</b>er `NODE_TLS_REJECT_UNAUTHORIZED=0`) → <b>se</b>nd <b>t</b>he **allowlist with per-domain rationale** (<b>n</b>ot <b>wildc</b>ards, <b>n</b>ot "<b>i</b>t'<b>s</b> <b>ju</b>st 443").

## 4. LLM gateway pattern

**Proxy forwards traffic; gateway understands it** (<b>par</b>ses <b>requ</b>ests, <b>appl</b>ies <b>au</b>th, <b>attri</b>butes <b>co</b>st, <b>ra</b>te-<b>lim</b>its, <b>lo</b>gs, <b>rou</b>tes). <b>Mul</b>ti-<b>te</b>am <b>clie</b>nts <b>wi</b>ll <b>a</b>sk "<b>w</b>ho <b>i</b>s <b>spen</b>ding <b>wh</b>at?"; <b>on</b>ly <b>a</b> <b>gate</b>way <b>answ</b>ers.

<b>Fi</b>ve <b>capabi</b>lities: **centralized authentication** (<b>prov</b>ider <b>cre</b>ds <b>i</b>n <b>o</b>ne <b>pla</b>ce, <b>sho</b>rt-<b>liv</b>ed <b>gate</b>way <b>tok</b>ens <b>f</b>or <b>de</b>vs, <b>rot</b>ate <b>on</b>ce), **per-team cost attribution**, **budget enforcement** (<b>ra</b>te <b>lim</b>its <b>a</b>nd <b>spe</b>nd <b>ca</b>ps <b>a</b>t <b>t</b>he <b>requ</b>est <b>boun</b>dary, <b>bef</b>ore <b>t</b>he <b>mod</b>el <b>ca</b>ll), **model routing** (<b>sw</b>ap <b>provi</b>ders/<b>vers</b>ions <b>beh</b>ind <b>o</b>ne <b>ba</b>se URL), **compliance audit logging** (<b>i</b>n <b>t</b>he <b>cli</b>ent'<b>s</b> <b>sta</b>ck; <b>k</b>ey <b>o</b>n <b>clo</b>ud <b>pat</b>hs <b>whe</b>re <b>telem</b>etry <b>i</b>s <b>o</b>ff).

```bash
# Gateway exposing Anthropic API format
export ANTHROPIC_BASE_URL=https://llm-gateway.client.com
export ANTHROPIC_AUTH_TOKEN=team-token-from-gateway
# Bedrock behind the gateway
export CLAUDE_CODE_USE_BEDROCK=1
export ANTHROPIC_BEDROCK_BASE_URL=https://llm-gateway.client.com/bedrock
export CLAUDE_CODE_SKIP_BEDROCK_AUTH=1
# Vertex behind the gateway
export CLAUDE_CODE_USE_VERTEX=1
export ANTHROPIC_VERTEX_BASE_URL=https://llm-gateway.client.com/vertex
export CLAUDE_CODE_SKIP_VERTEX_AUTH=1
```

- **Skip-auth flags**: <b>Cla</b>ude <b>Co</b>de <b>sto</b>ps <b>sign</b>ing <b>requ</b>ests; <b>t</b>he <b>gate</b>way <b>inje</b>cts <b>prov</b>ider <b>creden</b>tials <b>ser</b>ver-<b>si</b>de.
- <b>Rota</b>ting <b>p</b>er-<b>us</b>er <b>tok</b>ens: **`apiKeyHelper`** <b>i</b>n <b>sett</b>ings <b>ru</b>ns <b>a</b> <b>scr</b>ipt <b>th</b>at <b>fetc</b>hes <b>fr</b>om <b>t</b>he <b>vau</b>lt.
- **Acceptance criterion:** <b>t</b>he <b>gate</b>way <b>mu</b>st <b>forw</b>ard **`anthropic-beta` and `anthropic-version` headers intact**; <b>strip</b>ping <b>th</b>em <b>sile</b>ntly <b>degr</b>ades <b>feat</b>ures <b>a</b>nd <b>loo</b>ks <b>li</b>ke <b>a</b> <b>prod</b>uct <b>b</b>ug.

**Attribution headers** (<b>se</b>nt <b>automat</b>ically, <b>read</b>able <b>with</b>out <b>pars</b>ing <b>bod</b>ies):

| <b>Hea</b>der | <b>Lev</b>el |
|---|---|
| `X-Claude-Code-Session-Id` | <b>Sess</b>ion |
| `X-Claude-Code-Agent-Id` | <b>Suba</b>gent |
| `X-Claude-Code-Parent-Agent-Id` | <b>Lin</b>ks <b>suba</b>gent <b>t</b>o <b>par</b>ent (<b>nes</b>ted <b>ro</b>ll-<b>u</b>p) |

<b>M</b>ap <b>gate</b>way <b>tok</b>ens <b>t</b>o <b>tea</b>ms → <b>co</b>st <b>p</b>er <b>te</b>am <b>p</b>er <b>we</b>ek, <b>sess</b>ions <b>p</b>er <b>devel</b>oper, <b>bud</b>get <b>ale</b>rts.

- **LiteLLM** <b>i</b>s <b>t</b>he <b>refer</b>ence <b>impleme</b>ntation <b>i</b>n <b>Anthr</b>opic'<b>s</b> <b>gate</b>way <b>do</b>cs (<b>supp</b>orts <b>Anthr</b>opic <b>Mess</b>ages <b>a</b>nd OpenAI-<b>compa</b>tible <b>pa</b>ss-<b>thro</b>ugh). **Security notice: LiteLLM PyPI 1.82.7 and 1.82.8 were compromised with credential-stealing malware; don't install them; verify the safe version against code.claude.com/docs/en/llm-gateway.**
- <b>Positi</b>oning: <b>recom</b>mend <b>a</b> <b>gate</b>way **before** <b>t</b>he <b>fir</b>st <b>invo</b>ice <b>surp</b>rise: <b>mo</b>re <b>th</b>an <b>o</b>ne <b>te</b>am, <b>a</b> <b>charg</b>eback <b>requir</b>ement, <b>o</b>r <b>mul</b>ti-<b>clo</b>ud <b>rout</b>ing.

## 5. Data residency, compliance posture, ZDR

<b>Secu</b>rity <b>questio</b>nnaire = <b>fir</b>st <b>p</b>re-<b>kick</b>off <b>ga</b>te. <b>Thr</b>ee <b>quest</b>ions:

1. **Training:** "<b>N</b>o, **unless you explicitly opt in**" (<b>n</b>ot "<b>nev</b>er"). <b>N</b>o <b>trai</b>ning <b>o</b>n <b>co</b>de/<b>prom</b>pts <b>und</b>er <b>comme</b>rcial <b>ter</b>ms (<b>Te</b>am, <b>Enter</b>prise, API, <b>clo</b>ud <b>pat</b>hs). <b>Excep</b>tion: <b>adm</b>in <b>o</b>pt-<b>i</b>n <b>su</b>ch <b>a</b>s <b>t</b>he **Development Partner Program** (<b>n</b>ot <b>avail</b>able <b>o</b>n <b>Bedr</b>ock <b>o</b>r <b>Ver</b>tex).
2. **Retention:** <b>ser</b>ver-<b>si</b>de <b>gove</b>rned <b>b</b>y <b>t</b>he <b>cust</b>omer <b>agree</b>ment; **confirm the window with the account team** <b>rat</b>her <b>th</b>an <b>quot</b>ing <b>a</b> <b>num</b>ber. <b>Al</b>so: <b>Cla</b>ude <b>Co</b>de **caches session transcripts locally in plaintext** <b>und</b>er <b>t</b>he <b>us</b>er'<b>s</b> <b>ho</b>me <b>direc</b>tory (<b>config</b>urable) → <b>a</b> <b>dev</b>ice-<b>manag</b>ement <b>iss</b>ue.
3. **Where data goes:** <b>depe</b>nds <b>o</b>n <b>t</b>he <b>pa</b>th (<b>bel</b>ow).

| <b>Pa</b>th | <b>Encry</b>ption <b>a</b>t <b>re</b>st |
|---|---|
| <b>Anthr</b>opic <b>dir</b>ect | AES-256; ZDR <b>avail</b>able <b>f</b>or <b>elig</b>ible <b>Enter</b>prise <b>or</b>gs |
| <b>Bedr</b>ock | <b>Cli</b>ent'<b>s</b> AWS <b>acco</b>unt; AES-256 <b>wi</b>th AWS-<b>mana</b>ged <b>ke</b>ys, <b>cust</b>omer-<b>mana</b>ged <b>v</b>ia KMS |
| <b>Ver</b>tex | <b>Cli</b>ent'<b>s</b> GCP <b>proj</b>ect; <b>Goo</b>gle-<b>mana</b>ged <b>ke</b>ys, CMEK <b>opti</b>onal |
| <b>Foun</b>dry | <b>Azu</b>re <b>bill</b>ing, <b>Ent</b>ra ID, RBAC <b>app</b>ly, <b>b</b>ut **confirm data routing with Anthropic** <b>bef</b>ore <b>advi</b>sing <b>o</b>n <b>resid</b>ency (<b>les</b>son 1: <b>rou</b>tes <b>t</b>o <b>Anthr</b>opic-<b>oper</b>ated <b>infrast</b>ructure) |

**ZDR, precisely:**
- <b>Appl</b>ies <b>t</b>o **Claude Code on Claude for Enterprise**, **enabled per organization** <b>b</b>y <b>t</b>he <b>acco</b>unt <b>te</b>am <b>aft</b>er <b>eligib</b>ility <b>rev</b>iew. <b>N</b>ot <b>i</b>n <b>stan</b>dard <b>Enter</b>prise <b>b</b>y <b>defa</b>ult; <b>n</b>ot <b>o</b>n <b>clo</b>ud <b>pat</b>hs. <b>Ea</b>ch <b>n</b>ew <b>o</b>rg <b>und</b>er <b>t</b>he <b>acco</b>unt <b>nee</b>ds <b>i</b>ts <b>o</b>wn <b>enabl</b>ement.
- **Covers:** <b>Cla</b>ude <b>Co</b>de <b>infer</b>ence (<b>prom</b>pts <b>a</b>nd <b>respo</b>nses <b>n</b>ot <b>sto</b>red <b>aft</b>er <b>t</b>he <b>resp</b>onse, <b>a</b>ny <b>mod</b>el), <b>exc</b>ept <b>whe</b>re <b>l</b>aw <b>o</b>r <b>abu</b>se <b>hand</b>ling <b>requ</b>ires. <b>Co</b>st <b>cont</b>rols, <b>analy</b>tics <b>a</b>nd <b>aud</b>it <b>lo</b>gs <b>sti</b>ll <b>wo</b>rk.
- **Doesn't cover:** <b>cla</b>ude.<b>a</b>i <b>ch</b>at, <b>Cow</b>ork, <b>adm</b>in <b>meta</b>data (<b>se</b>at <b>assign</b>ments), <b>anyt</b>hing <b>thi</b>rd-<b>par</b>ty MCP <b>serv</b>ers <b>proc</b>ess.
- **Disables:** <b>Cla</b>ude <b>Co</b>de <b>o</b>n <b>t</b>he <b>w</b>eb, <b>rem</b>ote <b>sess</b>ions <b>fr</b>om <b>t</b>he <b>desk</b>top <b>a</b>pp, `/feedback`.
- <b>Flag</b>ged <b>sess</b>ions <b>c</b>an <b>sti</b>ll <b>b</b>e <b>reta</b>ined **up to 2 years** <b>und</b>er <b>t</b>he <b>usa</b>ge <b>pol</b>icy.
- <b>Analy</b>tics <b>und</b>er ZDR <b>sh</b>ow **usage metrics, not contribution metrics** → <b>des</b>ign <b>t</b>he <b>D</b>ay 30 <b>score</b>card <b>accord</b>ingly.

**Residency:** <b>reg</b>ion <b>cont</b>rol <b>liv</b>es <b>o</b>n <b>clo</b>ud <b>pat</b>hs (<b>Bedr</b>ock <b>reg</b>ion <b>selec</b>tion; <b>Ver</b>tex <b>glo</b>bal/<b>mul</b>ti-<b>reg</b>ion/<b>regi</b>onal). <b>Dir</b>ect <b>pa</b>th: <b>availa</b>bility <b>foll</b>ows <b>suppo</b>rted <b>count</b>ries; <b>reg</b>ion-<b>lev</b>el <b>guara</b>ntees <b>a</b>re <b>a</b>n <b>acco</b>unt-<b>te</b>am <b>conver</b>sation; <b>d</b>on'<b>t</b> <b>impro</b>vise.

**Certifications** (<b>se</b>lf-<b>ser</b>ve <b>a</b>t **trust.anthropic.com**): SOC 2 <b>Ty</b>pe 2, ISO 27001:2022, ISO/IEC 27017 <b>a</b>nd 27018, ISO/IEC 42001, CSA STAR <b>Lev</b>el 2, HIPAA (BAA <b>avail</b>able), GDPR, NIST 800-171 <b>attest</b>ation, FedRAMP <b>Hi</b>gh (<b>v</b>ia <b>Cla</b>ude <b>f</b>or <b>Gover</b>nment), <b>ann</b>ual <b>thi</b>rd-<b>par</b>ty <b>p</b>en-<b>te</b>st <b>summa</b>ries.

> <b>Ans</b>wer <b>fr</b>om <b>fac</b>ts <b>y</b>ou <b>c</b>an <b>ci</b>te, <b>na</b>me <b>t</b>he <b>o</b>ne <b>thi</b>ng <b>y</b>ou'<b>l</b>l <b>ver</b>ify, <b>nev</b>er <b>impro</b>vise <b>a</b> <b>guara</b>ntee.

**Scenario (Corvane Health CISO), my picks:** <b>trai</b>ning → **"No under commercial terms unless you opt in"**; <b>reten</b>tion → <b>t</b>he <b>opt</b>ion <b>th</b>at **adds local plaintext transcripts** <b>f</b>or <b>endp</b>oint <b>secu</b>rity (<b>no</b>te: <b>th</b>at <b>opt</b>ion <b>quo</b>tes 30 <b>da</b>ys, <b>whi</b>le <b>t</b>he <b>les</b>son <b>bo</b>dy <b>sa</b>ys <b>t</b>o <b>conf</b>irm <b>t</b>he <b>win</b>dow <b>wi</b>th <b>t</b>he <b>acco</b>unt <b>te</b>am); ZDR + <b>w</b>eb → **they conflict; choose deliberately**; <b>Foun</b>dry <b>tena</b>ncy → **"No: Foundry routes to Anthropic infrastructure; Bedrock/Vertex if hard tenancy is required"**; <b>evid</b>ence → **send Trust Center links today**.

## Quick-recall summary

- <b>Pa</b>th = <b>o</b>ne-<b>w</b>ay <b>do</b>or, <b>deci</b>ded <b>p</b>re-<b>kick</b>off. <b>Ord</b>er: <b>commit</b>ments → <b>buy</b>ing <b>rou</b>te → <b>compl</b>iance → <b>adm</b>in <b>owner</b>ship.
- <b>Enter</b>prise <b>dir</b>ect: <b>w</b>eb <b>surf</b>ace + ZDR <b>eligib</b>ility. <b>Bedr</b>ock/<b>Ver</b>tex: <b>tena</b>ncy + <b>regi</b>ons. <b>Foun</b>dry: <b>Azu</b>re-<b>nat</b>ive <b>b</b>ut <b>Anthr</b>opic-<b>oper</b>ated <b>infrast</b>ructure.
- <b>Clo</b>ud-<b>pa</b>th <b>ga</b>ps: <b>n</b>o <b>w</b>eb, <b>n</b>o ZDR, <b>cli</b>ent <b>pi</b>ns <b>vers</b>ions, <b>telem</b>etry <b>o</b>ff; <b>Bedr</b>ock <b>n</b>o WebSearch; <b>Ver</b>tex <b>to</b>ol <b>sea</b>rch <b>o</b>ff + 24–48 <b>h</b> <b>appr</b>oval.
- <b>Pro</b>xy: `HTTPS_PROXY`/`NO_PROXY` <b>v</b>ia MDM; <b>n</b>o SOCKS/NTLM/<b>Kerb</b>eros; `NODE_EXTRA_CA_CERTS`, <b>nev</b>er <b>disa</b>ble TLS.
- <b>Gate</b>way: <b>ba</b>se URL + <b>tok</b>en + <b>sk</b>ip-<b>au</b>th; <b>forw</b>ard `anthropic-beta`/`anthropic-version`; <b>sess</b>ion/<b>age</b>nt/<b>par</b>ent <b>head</b>ers <b>f</b>or <b>charg</b>eback; <b>avo</b>id LiteLLM 1.82.7/1.82.8.
- ZDR: <b>p</b>er-<b>o</b>rg, <b>Enter</b>prise <b>on</b>ly, <b>disa</b>bles <b>w</b>eb/<b>rem</b>ote <b>sess</b>ions/`/feedback`; <b>flag</b>ged <b>sess</b>ions <b>u</b>p <b>t</b>o 2 <b>yea</b>rs.
