# Claude Certified Developer – Professional: Prep Course Notes

> <b>Compa</b>nion <b>not</b>es <b>f</b>or <b>t</b>he **CCDV-P prep courses** <b>o</b>n <b>Anthr</b>opic <b>Part</b>ner <b>Acad</b>emy (<b>Skil</b>ljar), <b>capt</b>ured <b>Dece</b>mber 2026: <b>eig</b>ht <b>cour</b>ses, <b>o</b>ne <b>p</b>er <b>ex</b>am <b>dom</b>ain. <b>Ea</b>ch <b>fi</b>le <b>sta</b>rts <b>wi</b>th <b>a</b> **skip list** <b>poin</b>ting <b>t</b>o <b>what</b>ever <b>y</b>ou <b>alre</b>ady <b>cove</b>red <b>i</b>n <b>t</b>he [<b>Archi</b>tect <b>pa</b>th <b>not</b>es](../claude-architect-path/README.md).

## Exam at a glance (from the certification page)

70 <b>ite</b>ms (60 <b>sco</b>red, 10 <b>unsc</b>ored), 120 <b>minu</b>tes, <b>pa</b>ss 720/1000 (<b>sca</b>led), $175, <b>val</b>id 12 <b>mon</b>ths, <b>Engl</b>ish <b>o</b>r <b>Japa</b>nese, <b>onl</b>ine <b>proct</b>ored <b>o</b>r <b>Pear</b>son <b>te</b>st <b>cen</b>ter. <b>Devel</b>oper – <b>Founda</b>tions <b>knowl</b>edge <b>i</b>s <b>assu</b>med (<b>recomm</b>ended, <b>n</b>ot <b>requ</b>ired).

## Files and how much you can skip

| <b>Fi</b>le | <b>Cou</b>rse (<b>ex</b>am <b>wei</b>ght) | <b>Less</b>ons | <b>Alre</b>ady <b>cove</b>red <b>elsew</b>here |
|---|---|---|---|
| [01](01-production-integration-reliability-knowledge-grounding.md) | <b>Produ</b>ction <b>Integr</b>ation, <b>Reliab</b>ility, <b>a</b>nd <b>Knowl</b>edge <b>Groun</b>ding (**20%**) | 2 | <b>Sma</b>ll: <b>ser</b>ver <b>too</b>ls <b>a</b>nd MCP <b>bas</b>ics |
| [02](02-advanced-agent-architecture-and-orchestration.md) | <b>Adva</b>nced <b>Age</b>nt <b>Archit</b>ecture <b>a</b>nd <b>Orchest</b>ration (17%) | 12 | **7 of 12 lessons are Architect pages** (<b>subag</b>ents ×3, <b>to</b>ol <b>u</b>se, <b>mana</b>ged <b>age</b>nts ×2, <b>cont</b>ext <b>manag</b>ement) |
| [03](03-observability-and-production-monitoring.md) | <b>Observa</b>bility <b>a</b>nd <b>Produ</b>ction <b>Monit</b>oring (12%) | 3 | <b>Sma</b>ll: <b>Compl</b>iance API/ZDR <b>ment</b>ions |
| [04](04-evaluation-engineering-and-quality-assurance.md) | <b>Evalu</b>ation <b>Engine</b>ering <b>a</b>nd <b>Qual</b>ity <b>Assur</b>ance (12%) | 2 | <b>Sma</b>ll: <b>to</b>ol <b>defini</b>tions, <b>sim</b>ple <b>mod</b>el <b>ev</b>al |
| [05](05-runtime-guardrails-and-production-security.md) | <b>Runt</b>ime <b>Guard</b>rails <b>a</b>nd <b>Produ</b>ction <b>Secu</b>rity (11%) | 9 | **2 of 9 are Architect pages** (<b>Hoo</b>ks <b>fr</b>om <b>Co</b>de 101, MCP); <b>permi</b>ssion <b>mod</b>es <b>par</b>tly |
| [06](06-advanced-debugging-and-incident-response.md) | <b>Adva</b>nced <b>Debug</b>ging <b>a</b>nd <b>Inci</b>dent <b>Resp</b>onse (10%) | 4 | <b>No</b>ne |
| [07](07-agent-fleet-operations-for-software-delivery.md) | <b>Age</b>nt <b>Fle</b>et <b>Opera</b>tions <b>f</b>or <b>Soft</b>ware <b>Deli</b>very (10%) | 8 | <b>Part</b>ial: <b>suba</b>gent <b>fil</b>es, `/compact`, `/rewind`, `/code-review` |
| [08](08-cost-and-latency-optimization-at-scale.md) | <b>Co</b>st <b>a</b>nd <b>Late</b>ncy <b>Optimi</b>zation <b>a</b>t <b>Sca</b>le (8%) | 6 | **2 of 6 are Architect pages** (<b>Choo</b>sing <b>t</b>he <b>rig</b>ht <b>mod</b>el, <b>Wh</b>at <b>i</b>s <b>thin</b>king?) |

**Total:** 46 <b>less</b>ons, <b>o</b>f <b>whi</b>ch **11 are identical to Architect-path lessons** <b>a</b>nd <b>c</b>an <b>b</b>e <b>skip</b>ped <b>outr</b>ight.

## Where each course maps onto this repo's CCAR-P domain files

<b>T</b>he <b>dom</b>ain <b>fil</b>es <b>i</b>n <b>t</b>he <b>re</b>po <b>ro</b>ot ([00](../../00-claude-basics.md)–[07](../../07-dev-productivity-ops.md)) <b>alre</b>ady <b>cov</b>er <b>ma</b>ny <b>o</b>f <b>the</b>se <b>ide</b>as <b>a</b>t <b>ex</b>am <b>lev</b>el. <b>U</b>se <b>th</b>is <b>m</b>ap <b>t</b>o <b>s</b>ee <b>whi</b>ch <b>fi</b>le <b>t</b>o <b>cro</b>ss-<b>re</b>ad; <b>t</b>he <b>cou</b>rse <b>not</b>es <b>a</b>dd <b>t</b>he <b>conc</b>rete <b>comm</b>ands, <b>sett</b>ings <b>a</b>nd <b>numb</b>ers.

| <b>D</b>ev <b>cou</b>rse | <b>Clos</b>est CCAR-P <b>sect</b>ions |
|---|---|
| 01 <b>Integr</b>ation & <b>groun</b>ding | [03 <b>Integr</b>ation](../../03-integration.md) §3.1 <b>lea</b>st <b>privi</b>lege, §3.5 <b>retri</b>eval, §3.6 <b>conne</b>ction <b>mecha</b>nisms, §3.8 <b>reliab</b>ility |
| 02 <b>Age</b>nt <b>archit</b>ecture | [01 <b>Solu</b>tion <b>des</b>ign](../../01-solution-design-architecture.md) §1.4 <b>orches</b>trator/<b>subag</b>ents, §1.6 <b>runt</b>ime <b>selec</b>tion; [02](../../02-models-prompting-context.md) §2.4–2.6 <b>cont</b>ext; [07](../../07-dev-productivity-ops.md) §7.1 <b>packa</b>ging (<b>ski</b>lls, <b>plug</b>ins) |
| 03 <b>Observa</b>bility | [03 <b>Integr</b>ation](../../03-integration.md) §3.4 <b>instrume</b>ntation <b>a</b>nd <b>monit</b>oring; [05](../../05-governance-safety-risk.md) §5.5 <b>compl</b>iance <b>cont</b>rols |
| 04 <b>Evalu</b>ation | [04 <b>Evalu</b>ation](../../04-evaluation-testing-optimization.md) §4.1–4.4, §4.7 <b>mod</b>el <b>migra</b>tion |
| 05 <b>Guard</b>rails & <b>secu</b>rity | [05 <b>Gover</b>nance](../../05-governance-safety-risk.md) §5.1 <b>guard</b>rail <b>place</b>ment, §5.2 <b>pro</b>mpt <b>injec</b>tion, §5.4 <b>hum</b>an-<b>i</b>n-<b>t</b>he-<b>lo</b>op; [03](../../03-integration.md) §3.1–3.2; [07](../../07-dev-productivity-ops.md) §7.2 <b>permi</b>ssion <b>mod</b>es |
| 06 <b>Debug</b>ging & <b>incid</b>ents | [04 <b>Evalu</b>ation](../../04-evaluation-testing-optimization.md) §4.5 <b>ro</b>ot-<b>cau</b>se <b>isola</b>tion; [06](../../06-stakeholder-lifecycle.md) §6.3 <b>operat</b>ional <b>hand</b>off |
| 07 <b>Fle</b>et <b>opera</b>tions | [07 <b>D</b>ev <b>produc</b>tivity](../../07-dev-productivity-ops.md) §7.1–7.3 |
| 08 <b>Co</b>st & <b>late</b>ncy | [04 <b>Evalu</b>ation](../../04-evaluation-testing-optimization.md) §4.6; [02](../../02-models-prompting-context.md) §2.1 <b>mod</b>el <b>tie</b>rs, §2.5 <b>cac</b>he <b>breakp</b>oints, §2.6 <b>eff</b>ort |

## How these notes were made

- <b>Eve</b>ry <b>les</b>son <b>pa</b>ge <b>w</b>as <b>re</b>ad, <b>inclu</b>ding <b>hid</b>den <b>wid</b>get <b>sta</b>tes; <b>lo</b>ng <b>pag</b>es (<b>t</b>he <b>Cla</b>ude <b>T</b>ag <b>adm</b>in <b>gui</b>de) <b>a</b>re <b>summa</b>rized <b>b</b>y <b>the</b>ir <b>cont</b>rols.
- <b>Every</b>thing <b>i</b>s **paraphrased**; <b>co</b>de <b>i</b>s <b>short</b>ened. <b>Prod</b>uct <b>deta</b>ils (<b>fla</b>gs, <b>sett</b>ings <b>ke</b>ys, <b>mod</b>el <b>nam</b>es, <b>pri</b>ces) <b>a</b>re <b>a</b>s <b>t</b>he <b>cour</b>ses <b>sta</b>te <b>th</b>em <b>i</b>n <b>la</b>te 2026; <b>che</b>ck <b>curr</b>ent <b>do</b>cs <b>bef</b>ore <b>rely</b>ing <b>o</b>n <b>th</b>em.
- <b>Seve</b>ral <b>less</b>ons <b>a</b>re <b>reu</b>sed <b>fr</b>om <b>t</b>wo <b>oth</b>er <b>cour</b>ses: <b>a</b>n **Enterprise rollout course** (<b>ficti</b>onal <b>comp</b>any "<b>Plu</b>to", <b>les</b>son <b>numb</b>ers <b>li</b>ke "<b>Les</b>son 9") <b>a</b>nd <b>a</b>n **AI-native SDLC "plays"** <b>sequ</b>ence (<b>Sta</b>ge 1 <b>Pl</b>an … <b>Sta</b>ge 6 <b>Main</b>tain). <b>Bo</b>th <b>a</b>re <b>not</b>ed <b>whe</b>re <b>th</b>ey <b>app</b>ear.
- <b>Quiz</b>zes <b>we</b>re <b>n</b>ot <b>ope</b>ned.
