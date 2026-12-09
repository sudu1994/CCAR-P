# CCAR-P Cheat Sheet

> 🔰 <b>N</b>ew <b>t</b>o <b>a</b> <b>te</b>rm? <b>Conc</b>epts <b>li</b>nk <b>t</b>o <b>pla</b>in-<b>Engl</b>ish <b>explan</b>ations <b>i</b>n [<b>t</b>he <b>bas</b>ics <b>pa</b>ge](00-claude-basics.md), <b>a</b>nd <b>eve</b>ry <b>abbrev</b>iation <b>i</b>s <b>spel</b>led <b>o</b>ut <b>o</b>n <b>fir</b>st <b>u</b>se <b>a</b>nd <b>lis</b>ted <b>i</b>n <b>t</b>he [<b>glos</b>sary](00-abbreviations-glossary.md).

> <b>Rap</b>id <b>rev</b>iew: "<b>i</b>f <b>t</b>he <b>scen</b>ario <b>sa</b>ys X → <b>d</b>o Y", <b>t</b>op <b>tra</b>ps, <b>t</b>he <b>met</b>hod. 70 <b>ite</b>ms (60 <b>sco</b>red), 120 <b>minu</b>tes, <b>pa</b>ss 720/1000. <b>Doma</b>ins (<b>fr</b>om <b>Dece</b>mber 7, 2026): <b>Solu</b>tion <b>Des</b>ign 18%, <b>Mod</b>els/<b>Promp</b>ting/<b>Cont</b>ext 13%, <b>Integr</b>ation 21%, <b>Evalu</b>ation 17%, <b>Gover</b>nance 16%, <b>Stakeh</b>older/<b>Lifec</b>ycle 7%, <b>D</b>ev <b>Produc</b>tivity 8%.

## The method for every item

1. **Find the binding constraint** <b>i</b>n <b>t</b>he <b>st</b>em: <b>resid</b>ency, <b>irrevers</b>ibility, <b>late</b>ncy SLA, <b>co</b>st <b>ceil</b>ing, <b>lea</b>st <b>privi</b>lege, <b>account</b>ability, <b>qual</b>ity <b>flo</b>or.
2. **Eliminate** <b>opti</b>ons <b>th</b>at <b>ign</b>ore <b>o</b>r <b>bre</b>ak <b>i</b>t.
3. **Prefer deterministic controls** (<b>co</b>de, <b>permis</b>sions, <b>hoo</b>ks, <b>idempo</b>tency <b>ke</b>ys, <b>gat</b>es) <b>ov</b>er <b>pro</b>mpt <b>instru</b>ctions <b>wh</b>en <b>somet</b>hing <b>mu</b>st <b>b</b>e **enforced**.
4. **Prefer the narrowest fix** <b>th</b>at <b>clo</b>ses <b>t</b>he <b>prob</b>lem <b>with</b>out <b>degra</b>ding <b>a</b> <b>sta</b>ted <b>legit</b>imate <b>u</b>se.
5. **Prefer measurable** (<b>eva</b>ls, <b>telem</b>etry, <b>co</b>st <b>p</b>er <b>compl</b>eted <b>ta</b>sk) <b>ov</b>er <b>impre</b>ssive.
6. <b>Mult</b>iple-<b>resp</b>onse <b>ite</b>ms <b>s</b>ay <b>h</b>ow <b>ma</b>ny <b>t</b>o <b>pi</b>ck; <b>ea</b>ch <b>pi</b>ck <b>mu</b>st <b>sta</b>nd <b>alo</b>ne.

## Keyword → answer decoder

### Design (Domain 1)

| <b>I</b>f <b>t</b>he <b>scen</b>ario <b>sa</b>ys… | <b>D</b>o… |
|---|---|
| <b>Irreve</b>rsible <b>act</b>ion <b>i</b>n <b>a</b> <b>mul</b>ti-<b>st</b>ep <b>age</b>nt | **Deterministic pre-execution gate on that step only** |
| <b>Gat</b>es <b>o</b>n <b>eve</b>ry <b>st</b>ep <b>cau</b>se <b>hou</b>rs <b>o</b>f <b>del</b>ay | <b>Rem</b>ove <b>gat</b>es <b>o</b>n <b>re</b>ad-<b>on</b>ly/<b>rever</b>sible <b>ste</b>ps; <b>ke</b>ep **audit log** |
| <b>Mod</b>el <b>escal</b>ates <b>bas</b>ed <b>o</b>n <b>i</b>ts <b>o</b>wn <b>confi</b>dence | ❌ <b>f</b>or <b>irreve</b>rsible <b>acti</b>ons; <b>u</b>se <b>co</b>de <b>rul</b>es |
| <b>Kno</b>wn, <b>fix</b>ed <b>ste</b>ps; <b>audi</b>tors <b>tra</b>ce <b>eve</b>ry <b>deci</b>sion | **Workflow** (<b>chai</b>ning/<b>rout</b>ing), <b>n</b>ot <b>age</b>nt |
| <b>Sa</b>me <b>exper</b>tise <b>reu</b>sed <b>acr</b>oss <b>tea</b>ms <b>wi</b>th <b>cent</b>ral <b>gover</b>nance | **Skills-based** <b>patt</b>ern |
| <b>Ne</b>ed <b>t</b>o <b>kn</b>ow <b>whi</b>ch <b>pa</b>rt <b>o</b>f <b>a</b> <b>mul</b>ti-<b>age</b>nt <b>r</b>un <b>fai</b>led | **Per-subagent traces** + <b>struc</b>tured <b>retu</b>rns |
| <b>Da</b>ta <b>mu</b>st <b>st</b>ay <b>ins</b>ide <b>t</b>he <b>fi</b>rm'<b>s</b> <b>clo</b>ud <b>boun</b>dary | **Bedrock / Vertex AI / Foundry**; <b>acc</b>ept <b>feat</b>ure <b>l</b>ag + <b>own</b>ing <b>runt</b>ime |
| <b>Wa</b>nt <b>Anthr</b>opic <b>t</b>o <b>ho</b>st <b>t</b>he <b>lo</b>op <b>wi</b>th <b>stat</b>eful <b>sess</b>ions | **Claude Managed Agents** (<b>che</b>ck <b>da</b>ta <b>cust</b>ody, ZDR <b>eligib</b>ility) |
| <b>Ke</b>ep <b>execu</b>tion <b>i</b>n <b>o</b>ur <b>enviro</b>nment <b>b</b>ut <b>u</b>se <b>a</b> <b>pro</b>ven <b>harn</b>ess | **Self-hosted Agent SDK / headless Claude Code** |
| <b>Maxi</b>mum <b>cont</b>rol, <b>sim</b>ple <b>lo</b>op | **Messages API loop** |
| <b>Chea</b>per <b>mod</b>el <b>wi</b>th <b>mo</b>re <b>retr</b>ies | <b>Comp</b>are **cost per completed task** |
| <b>Age</b>nt <b>r</b>an <b>a</b>ll <b>nig</b>ht, <b>hu</b>ge <b>bi</b>ll | <b>Lo</b>op <b>bou</b>nds: <b>itera</b>tions, <b>bud</b>get, <b>wa</b>ll <b>clo</b>ck, <b>circ</b>uit <b>brea</b>ker |
| <b>Plan</b>ning <b>ha</b>rd, <b>ste</b>ps <b>sim</b>ple <b>a</b>nd <b>check</b>able | <b>Plan</b>ner–<b>exec</b>utor |
| <b>Wor</b>ks <b>o</b>n <b>fir</b>st-<b>par</b>ty, <b>fai</b>ls <b>o</b>n <b>Bedr</b>ock/<b>Ver</b>tex | <b>Mod</b>el <b>I</b>Ds <b>dif</b>fer <b>p</b>er <b>plat</b>form |

### Models, prompting, context (Domain 2)

| <b>I</b>f <b>t</b>he <b>scen</b>ario <b>sa</b>ys… | <b>D</b>o… |
|---|---|
| <b>B</b>ig <b>mod</b>el <b>mis</b>ses <b>late</b>ncy, <b>sma</b>ll <b>mis</b>ses <b>accu</b>racy | **Routing** (<b>sma</b>ll <b>ea</b>sy / <b>lar</b>ge <b>ha</b>rd) <b>o</b>r <b>mid</b>dle <b>ti</b>er <b>i</b>f <b>eva</b>ls <b>pa</b>ss |
| <b>Out</b>put <b>for</b>mat <b>incons</b>istent | <b>Spec</b>ify <b>for</b>mat; **structured output + validation** |
| <b>Incons</b>istent / <b>o</b>ff-<b>top</b>ic <b>answ</b>ers | <b>F</b>ix **underspecified** <b>sco</b>pe, <b>for</b>mat, <b>miss</b>ing-<b>da</b>ta <b>beha</b>vior |
| <b>Mul</b>ti-<b>st</b>ep <b>reaso</b>ning <b>err</b>ors | **Native thinking / raise effort** |
| <b>Ne</b>ed <b>audit</b>able <b>reaso</b>ning <b>te</b>xt | **Prompted reasoning** <b>i</b>n <b>ta</b>gs |
| <b>F</b>ew-<b>sh</b>ot <b>outp</b>uts <b>co</b>py <b>exam</b>ples | <b>Few</b>er / <b>mo</b>re <b>var</b>ied <b>exam</b>ples |
| <b>Cac</b>he <b>h</b>it <b>ra</b>te ≈ 0 | <b>Dyna</b>mic <b>cont</b>ent (<b>times</b>tamp, <b>us</b>er <b>na</b>me) <b>a</b>t <b>t</b>op → **move after breakpoint** |
| <b>Sa</b>me <b>instru</b>ction <b>blo</b>ck <b>i</b>n <b>ma</b>ny <b>ap</b>ps | **Modular components / Skills** |
| <b>Age</b>nt <b>degr</b>ades <b>aft</b>er <b>hou</b>rs | **Memory tool + tool-result clearing + compaction** |
| <b>Exa</b>ct <b>figu</b>res <b>nee</b>ded <b>aft</b>er <b>compa</b>ction | <b>Pers</b>ist <b>th</b>em <b>i</b>n **memory / files** |
| <b>Thin</b>king + <b>too</b>ls <b>bre</b>aks <b>o</b>n <b>t</b>he <b>fol</b>low-<b>u</b>p <b>ca</b>ll | <b>Se</b>nd <b>thin</b>king <b>blo</b>cks <b>ba</b>ck <b>uncha</b>nged |
| <b>Cac</b>he <b>nev</b>er <b>re</b>ad <b>ba</b>ck | <b>D</b>on'<b>t</b> <b>cac</b>he; 5-<b>m</b>in <b>wri</b>te <b>i</b>s 1.25×, <b>re</b>ad 0.1× |
| <b>Fac</b>ts <b>mu</b>st <b>pers</b>ist <b>acr</b>oss <b>sess</b>ions | <b>Mem</b>ory <b>to</b>ol, <b>n</b>ot <b>cach</b>ing |

### Integration (Domain 3)

| <b>I</b>f <b>t</b>he <b>scen</b>ario <b>sa</b>ys… | <b>D</b>o… |
|---|---|
| <b>Suba</b>gent <b>h</b>as <b>too</b>ls <b>i</b>t <b>doe</b>sn'<b>t</b> <b>ne</b>ed | **Remove**; <b>lea</b>st <b>privi</b>lege + <b>le</b>ss <b>cont</b>ext |
| <b>Gene</b>ric `bash`/`run_sql` <b>f</b>or <b>a</b> <b>nar</b>row <b>j</b>ob | **Narrow purpose-built tool** |
| API <b>k</b>ey <b>i</b>n <b>pro</b>mpt <b>o</b>r <b>to</b>ol <b>out</b>put | <b>Inj</b>ect <b>i</b>n **tool layer**; <b>secr</b>ets <b>mana</b>ger; <b>sho</b>rt-<b>liv</b>ed <b>sco</b>ped <b>tok</b>ens |
| <b>Age</b>nt <b>c</b>an <b>re</b>ad <b>anot</b>her <b>ten</b>ant'<b>s</b> <b>da</b>ta | **Per-request authorization** <b>o</b>n <b>e</b>nd-<b>us</b>er <b>iden</b>tity |
| <b>Late</b>ncy <b>bind</b>ing, <b>accu</b>racy OK | **Caching, parallel calls, streaming, lower effort** |
| <b>Accu</b>racy <b>bind</b>ing, <b>late</b>ncy <b>head</b>room | **Rerank / contextual retrieval**, <b>hig</b>her <b>ti</b>er/<b>eff</b>ort <b>whe</b>re <b>nee</b>ded |
| <b>Sil</b>ent <b>qual</b>ity <b>fail</b>ure <b>a</b>t <b>sca</b>le | **Quality monitoring** (<b>samp</b>led <b>eva</b>ls), <b>n</b>ot <b>ju</b>st <b>err</b>or <b>rat</b>es |
| IDs / <b>cod</b>es <b>n</b>ot <b>fou</b>nd <b>b</b>y RAG | **Hybrid search** (BM25 + <b>embed</b>dings) |
| <b>Chu</b>nks <b>lo</b>se <b>mean</b>ing | **Contextual retrieval** |
| <b>Sma</b>ll <b>sta</b>ble <b>cor</b>pus, <b>m</b>ax <b>rec</b>all | **Full corpus in context + caching** |
| <b>Mul</b>ti-<b>h</b>op, <b>co</b>de, <b>fre</b>sh <b>da</b>ta | **Agentic search with tools** |
| <b>Capab</b>ility <b>reu</b>sed <b>b</b>y <b>ma</b>ny <b>age</b>nts | **MCP** |
| <b>O</b>ne <b>a</b>pp, <b>late</b>ncy-<b>crit</b>ical | **Direct API call** |
| <b>S</b>ub-<b>ta</b>sk <b>nee</b>ds <b>o</b>wn <b>reaso</b>ning / <b>secu</b>rity <b>boun</b>dary | **Agent-to-agent handoff** |
| <b>Hund</b>reds <b>o</b>f <b>too</b>ls | **Progressive discovery / tool search** |
| 429<b>s</b> <b>a</b>t <b>pe</b>ak | <b>Ra</b>te <b>limi</b>ter, <b>que</b>ue, **backoff + jitter**, `retry-after` |
| 529 / <b>prov</b>ider <b>err</b>ors | <b>Back</b>off + **fallback routing** |
| <b>Dupli</b>cate <b>si</b>de <b>effe</b>cts <b>aft</b>er <b>retr</b>ies | **Idempotency keys** |
| <b>Refu</b>sals <b>spi</b>ke | <b>N</b>ot <b>capa</b>city; <b>insp</b>ect `stop_details`; <b>fall</b>back/<b>hum</b>an |
| <b>N</b>ew <b>rem</b>ote MCP <b>ser</b>ver | <b>Strea</b>mable HTTP + <b>OAu</b>th 2.1 <b>p</b>er <b>us</b>er |
| <b>Doz</b>ens <b>o</b>f <b>too</b>ls, <b>wro</b>ng <b>pic</b>ks | <b>Pru</b>ne/<b>mer</b>ge <b>o</b>r <b>lo</b>ad <b>o</b>n <b>dem</b>and |

### Evaluation (Domain 4)

| <b>I</b>f <b>t</b>he <b>scen</b>ario <b>sa</b>ys… | <b>D</b>o… |
|---|---|
| <b>Confi</b>dent <b>wro</b>ng <b>answ</b>ers <b>reac</b>hed <b>use</b>rs | <b>Miss</b>ing **groundedness** <b>met</b>ric |
| <b>Co</b>st <b>spi</b>ke <b>aft</b>er <b>rele</b>ase | **Cost-per-task** <b>i</b>n <b>rele</b>ase <b>ga</b>te |
| <b>Corr</b>ect <b>ans</b>wer <b>v</b>ia <b>uns</b>afe <b>pa</b>th | <b>Gra</b>de <b>t</b>he **trajectory** |
| <b>Ev</b>al <b>s</b>et ≠ <b>produ</b>ction | **Sample + stratify deployed traffic** |
| <b>Jud</b>ge <b>pref</b>ers <b>fir</b>st <b>opt</b>ion | **Position bias** → <b>sw</b>ap/<b>rando</b>mize |
| <b>Jud</b>ge <b>pref</b>ers <b>lon</b>ger | **Verbosity bias** → <b>anch</b>ored <b>rub</b>ric |
| <b>Jud</b>ge <b>pref</b>ers <b>o</b>wn <b>fam</b>ily | **Self-preference** → <b>diffe</b>rent <b>jud</b>ge / <b>pan</b>el |
| <b>Jud</b>ge <b>sco</b>res <b>shi</b>ft <b>aft</b>er <b>upd</b>ate | **Judge drift** → <b>p</b>in + <b>recali</b>brate <b>v</b>s <b>hum</b>ans |
| <b>Sma</b>ll <b>g</b>ap, <b>o</b>ne <b>r</b>un <b>p</b>er <b>ca</b>se | **Multiple trials per case**, <b>pai</b>red <b>des</b>ign |
| <b>Nee</b>ded <b>fa</b>ct <b>n</b>ot <b>retri</b>eved | **Retrieval failure**, <b>n</b>ot <b>pro</b>mpt |
| <b>Mod</b>el <b>asse</b>rts <b>unsupp</b>orted <b>fa</b>ct | **Hallucination** → <b>groun</b>ding/<b>citat</b>ions |
| <b>N</b>ew <b>mod</b>el <b>regre</b>sses; <b>o</b>ld <b>n</b>ot <b>reti</b>ring | **Pin + defer** |
| <b>O</b>ld <b>mod</b>el <b>reti</b>ring | **Re-tune, re-baseline, progressive rollout** |
| <b>Nigh</b>tly <b>bu</b>lk <b>j</b>ob | <b>Bat</b>ch API: 50% <b>o</b>ff, <b>do</b>ne <b>wit</b>hin 24 <b>h</b> |
| <b>Pro</b>mpt <b>cha</b>nge, <b>sil</b>ent <b>qual</b>ity <b>dr</b>op | <b>Di</b>ff <b>ev</b>al <b>o</b>n <b>he</b>ld-<b>o</b>ut <b>s</b>et + CI <b>ga</b>te |

### Governance (Domain 5)

| <b>I</b>f <b>t</b>he <b>scen</b>ario <b>sa</b>ys… | <b>D</b>o… |
|---|---|
| <b>Act</b>ion-<b>lev</b>el <b>mis</b>use | **Tool-layer limit / deterministic gate** |
| PII <b>leak</b>ing <b>i</b>n <b>answ</b>ers | **Output redaction / filter** |
| <b>Age</b>nt <b>rea</b>ds <b>untru</b>sted <b>cont</b>ent + <b>c</b>an <b>se</b>nd <b>da</b>ta <b>o</b>ut | **Break lethal combination**; <b>egr</b>ess <b>allow</b>list; <b>ga</b>te |
| <b>Thi</b>rd-<b>par</b>ty <b>Ski</b>lls / MCP <b>serv</b>ers | **Vet, pin, allowlist**; <b>out</b>put <b>untru</b>sted |
| "<b>Mu</b>st <b>st</b>ay <b>i</b>n <b>reg</b>ion" | **Residency** (<b>surf</b>ace/<b>reg</b>ion) — <b>n</b>ot ZDR |
| "<b>N</b>o <b>reten</b>tion" | **ZDR** (<b>che</b>ck <b>p</b>er-<b>feat</b>ure <b>eligib</b>ility) |
| <b>Pro</b>ve <b>w</b>ho <b>d</b>id <b>wh</b>at | **Audit logging** |
| <b>Ten</b>ant <b>separ</b>ation | **Tenant isolation** |
| <b>Lo</b>op / <b>ten</b>ant <b>bur</b>ns <b>quo</b>ta | **Per-tenant quotas, loop caps** |
| <b>Sk</b>ew <b>acr</b>oss <b>gro</b>ups | <b>Che</b>ck **data vs framing vs eval design**; <b>p</b>er-<b>gro</b>up <b>metr</b>ics |
| <b>Hea</b>lth <b>da</b>ta | BAA + <b>elig</b>ible <b>feat</b>ures <b>on</b>ly |
| <b>Rig</b>ht <b>t</b>o <b>b</b>e <b>forgo</b>tten | <b>Al</b>so <b>del</b>ete <b>yo</b>ur <b>lo</b>gs, <b>memo</b>ries, <b>inde</b>xes |

### Stakeholders and lifecycle (Domain 6)

| <b>I</b>f <b>t</b>he <b>scen</b>ario <b>sa</b>ys… | <b>D</b>o… |
|---|---|
| SLA <b>prom</b>ises 100% <b>accu</b>racy / <b>n</b>o <b>halluci</b>nation | <b>Conv</b>ert <b>t</b>o **measured targets** + <b>hum</b>an <b>rev</b>iew |
| ADR <b>igno</b>res <b>a</b> <b>stakeh</b>older <b>const</b>raint | <b>Rev</b>ise: <b>const</b>raint, **trade-off, residual risk** |
| ADR <b>cla</b>ims <b>t</b>he <b>mod</b>el "<b>alw</b>ays" <b>do</b>es X | **Calibrated, evidence-based** <b>word</b>ing |
| <b>O</b>ps <b>c</b>an'<b>t</b> <b>resp</b>ond <b>t</b>o <b>qual</b>ity <b>dr</b>op / <b>deprec</b>ation | <b>Miss</b>ing **runbook + alerting** |
| "Is it accurate?" | <b>Meas</b>ured <b>ra</b>te <b>o</b>n <b>re</b>al <b>da</b>ta, <b>n</b>ot <b>a</b> <b>prom</b>ise |

### Developer productivity (Domain 7)

| <b>I</b>f <b>t</b>he <b>scen</b>ario <b>sa</b>ys… | <b>D</b>o… |
|---|---|
| <b>Sha</b>re <b>a</b> <b>pro</b>ven <b>work</b>flow | **Plugin** (<b>Ski</b>lls, <b>comm</b>ands, <b>subag</b>ents, <b>hoo</b>ks, MCP) <b>v</b>ia **marketplace** |
| <b>Unatt</b>ended <b>ru</b>ns <b>mu</b>st <b>st</b>ay <b>sa</b>fe | **Managed settings**: <b>de</b>ny <b>rul</b>es, <b>allow</b>lists, <b>aud</b>it |
| <b>Blo</b>ck <b>for</b>ce-<b>pu</b>sh / <b>pr</b>od <b>dep</b>loy | **Hooks / deny rules** (<b>app</b>ly <b>i</b>n <b>eve</b>ry <b>mo</b>de) |
| <b>Expl</b>ore <b>bef</b>ore <b>chan</b>ging | **`plan`** <b>mo</b>de |
| <b>Loc</b>ked-<b>do</b>wn CI | **`dontAsk`** + <b>expl</b>icit <b>allow</b>list |
| `bypassPermissions` <b>outs</b>ide <b>isol</b>ated <b>conta</b>iner/VM | ❌ |
| AI <b>co</b>de <b>rev</b>iew <b>gat</b>ing <b>mer</b>ges | **Shadow mode + calibration** <b>fir</b>st |
| <b>Account</b>ability <b>f</b>or AI <b>co</b>de | **Human review + traceability** |

## Top 15 traps

1. A **prompt instruction** <b>offe</b>red <b>a</b>s <b>t</b>he <b>cont</b>rol <b>f</b>or <b>somet</b>hing <b>th</b>at <b>mu</b>st <b>b</b>e <b>enfo</b>rced (<b>spe</b>nd <b>lim</b>its, <b>n</b>o-<b>pu</b>sh, <b>n</b>o-<b>exfilt</b>ration, <b>idempo</b>tency).
2. **ZDR** <b>offe</b>red <b>f</b>or <b>a</b> **residency** <b>requir</b>ement.
3. **Gating every step** <b>inst</b>ead <b>o</b>f <b>on</b>ly <b>irreve</b>rsible <b>o</b>r <b>hi</b>gh-<b>sta</b>kes <b>on</b>es.
4. **Model self-confidence** <b>deci</b>ding <b>appro</b>vals <b>f</b>or <b>irreve</b>rsible <b>acti</b>ons.
5. **Bigger model** <b>t</b>o <b>f</b>ix <b>late</b>ncy, <b>throu</b>ghput <b>o</b>r <b>a</b> <b>to</b>ol <b>b</b>ug.
6. **Bigger context window** <b>inst</b>ead <b>o</b>f <b>cont</b>ext <b>manag</b>ement.
7. **Retrying** <b>refu</b>sals <b>a</b>s <b>i</b>f <b>th</b>ey <b>we</b>re <b>ra</b>te <b>lim</b>its.
8. **Retries without idempotency** <b>o</b>n <b>si</b>de-<b>effec</b>ting <b>too</b>ls.
9. **Batching** <b>synchr</b>onous <b>o</b>r <b>si</b>de-<b>effec</b>ting <b>acti</b>ons.
10. **Error-rate-only monitoring** <b>f</b>or <b>a</b> <b>sys</b>tem <b>th</b>at <b>fai</b>ls <b>wi</b>th HTTP 200.
11. **One run per case** <b>t</b>o <b>comp</b>are <b>n</b>on-<b>determi</b>nistic <b>conf</b>igs.
12. **Unpinned models** <b>i</b>n <b>produ</b>ction; <b>migra</b>ting <b>with</b>out <b>r</b>e-<b>basel</b>ining <b>eva</b>ls.
13. **Dynamic content at the top** <b>o</b>f <b>a</b> <b>cac</b>hed <b>pre</b>fix.
14. **Generic, all-powerful tools** <b>whe</b>re <b>nar</b>row <b>on</b>es <b>wou</b>ld <b>d</b>o.
15. **"No trade-off needed"** <b>opti</b>ons: CCAR-P <b>alm</b>ost <b>alw</b>ays <b>expe</b>cts <b>y</b>ou <b>t</b>o <b>na</b>me <b>t</b>he <b>tra</b>de-<b>o</b>ff <b>y</b>ou <b>acc</b>ept.

## Official sample questions (paraphrased)

| <b>Dom</b>ain | <b>Scen</b>ario | <b>Ans</b>wer | <b>W</b>hy <b>t</b>he <b>oth</b>ers <b>fa</b>il |
|---|---|---|---|
| 1 | <b>Leg</b>al <b>requ</b>ires <b>inp</b>uts <b>t</b>o <b>st</b>ay <b>i</b>n <b>t</b>he <b>fi</b>rm'<b>s</b> <b>clo</b>ud <b>boun</b>dary; <b>prod</b>uct <b>wan</b>ts <b>n</b>ew <b>feat</b>ures; <b>plat</b>form <b>wan</b>ts <b>Anthr</b>opic <b>t</b>o <b>ho</b>st <b>t</b>he <b>lo</b>op | <b>Dep</b>loy <b>v</b>ia <b>t</b>he <b>clo</b>ud <b>market</b>place <b>surf</b>ace; <b>acc</b>ept <b>feat</b>ure <b>l</b>ag <b>a</b>nd <b>own</b>ing <b>runt</b>ime/<b>sess</b>ion <b>sta</b>te | ZDR <b>i</b>s <b>abo</b>ut <b>reten</b>tion, <b>n</b>ot <b>loca</b>tion; <b>mirro</b>ring <b>docum</b>ents <b>sti</b>ll <b>mov</b>es <b>inp</b>uts; "<b>n</b>o <b>tra</b>de-<b>o</b>ff" <b>igno</b>res <b>t</b>he <b>surf</b>ace'<b>s</b> <b>lim</b>its |
| 3 | <b>Paym</b>ent <b>to</b>ol <b>retr</b>ies <b>dur</b>ing <b>a</b> <b>ra</b>te-<b>lim</b>it <b>sur</b>ge <b>dupli</b>cate <b>paym</b>ents <b>aft</b>er <b>time</b>outs | **Idempotency key** <b>p</b>er <b>paym</b>ent <b>ca</b>ll | <b>Time</b>out/<b>ret</b>ry <b>tun</b>ing <b>on</b>ly <b>mak</b>es <b>i</b>t <b>rar</b>er; <b>batc</b>hing <b>doe</b>sn'<b>t</b> <b>f</b>it <b>synchr</b>onous <b>si</b>de <b>effe</b>cts; <b>prom</b>pts <b>c</b>an'<b>t</b> <b>cont</b>rol <b>cli</b>ent <b>retr</b>ies |
| 5 | <b>S</b>ix-<b>st</b>ep <b>acco</b>unt <b>cha</b>nge; <b>appr</b>oval <b>o</b>n <b>eve</b>ry <b>st</b>ep <b>cau</b>ses <b>hou</b>rs <b>o</b>f <b>del</b>ay; <b>bill</b>ing <b>cha</b>nge <b>i</b>s <b>irreve</b>rsible | **Pre-execution gate on the billing change only**; <b>oth</b>er <b>ste</b>ps <b>r</b>un <b>wi</b>th <b>aud</b>it <b>l</b>og | <b>Po</b>st-<b>execu</b>tion <b>rev</b>iew <b>c</b>an'<b>t</b> <b>st</b>op <b>a</b>n <b>irreve</b>rsible <b>cha</b>rge; <b>gat</b>ing <b>every</b>thing <b>sti</b>ll <b>del</b>ays; <b>se</b>lf-<b>repo</b>rted <b>confi</b>dence <b>i</b>sn'<b>t</b> <b>a</b> <b>determi</b>nistic <b>ga</b>te |
