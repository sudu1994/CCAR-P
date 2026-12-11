# Claude Certified Architect – Professional (CCAR-P) Study Notes

<b>Se</b>lf-<b>conta</b>ined <b>stu</b>dy <b>not</b>es <b>f</b>or **CCAR-P**, <b>t</b>he <b>profes</b>sional <b>archi</b>tect <b>ex</b>am <b>i</b>n <b>Anthr</b>opic'<b>s</b> <b>Cla</b>ude <b>Certifi</b>cation <b>Prog</b>ram. <b>Bui</b>lt <b>fr</b>om <b>t</b>he <b>offi</b>cial CCAR-P <b>ex</b>am <b>gui</b>de **version 1.1, effective December 7, 2026** (<b>t</b>he <b>vers</b>ion <b>f</b>or <b>any</b>one <b>sitt</b>ing <b>t</b>he <b>ex</b>am <b>fr</b>om <b>Dece</b>mber 7 <b>onwa</b>rds). <b>Eve</b>ry <b>te</b>rm <b>i</b>s <b>defi</b>ned <b>whe</b>re <b>i</b>t'<b>s</b> <b>us</b>ed.

## How to study with this repo

<b>T</b>he <b>sev</b>en <b>dom</b>ain <b>fil</b>es <b>a</b>re **self-contained and explain every topic from zero**: <b>y</b>ou <b>d</b>on'<b>t</b> <b>ne</b>ed <b>t</b>he <b>Founda</b>tions <b>ex</b>am <b>fir</b>st, <b>a</b>nd <b>y</b>ou <b>nev</b>er <b>ha</b>ve <b>t</b>o <b>ju</b>mp <b>t</b>o <b>anot</b>her <b>pa</b>ge <b>t</b>o <b>under</b>stand <b>a</b> <b>te</b>rm.

1. **Work through the domain files in order (01 to 07).** <b>Ea</b>ch <b>sta</b>rts <b>wi</b>th <b>t</b>he <b>offi</b>cial <b>ski</b>lls, <b>th</b>en <b>expl</b>ains <b>eve</b>ry <b>top</b>ic <b>t</b>he <b>sa</b>me <b>w</b>ay: <b>wh</b>at <b>i</b>t <b>i</b>s <b>i</b>n <b>pla</b>in <b>Engl</b>ish (<b>wi</b>th <b>a</b>n <b>anal</b>ogy <b>whe</b>re <b>i</b>t <b>hel</b>ps), <b>w</b>hy <b>i</b>t <b>exi</b>sts, <b>h</b>ow <b>i</b>t <b>wor</b>ks, <b>h</b>ow <b>t</b>o <b>cho</b>ose <b>betw</b>een <b>opti</b>ons, <b>a</b>nd **exam traps** (<b>scen</b>ario <b>wor</b>ds → <b>ans</b>wer). <b>Ea</b>ch <b>en</b>ds <b>wi</b>th <b>gotc</b>has <b>a</b>nd <b>a</b> <b>qui</b>ck-<b>rec</b>all <b>summ</b>ary.
2. **Use [00-claude-basics.md](00-claude-basics.md) as the 101 layer** <b>f</b>or <b>t</b>he <b>Cla</b>ude <b>plat</b>form <b>pie</b>ces <b>eve</b>ry <b>dom</b>ain <b>assu</b>mes: <b>tok</b>ens, <b>t</b>he <b>Mess</b>ages API, <b>st</b>op <b>reas</b>ons, <b>to</b>ol <b>u</b>se, MCP, <b>Ski</b>lls, <b>Cla</b>ude <b>Co</b>de, <b>t</b>he <b>Age</b>nt SDK, <b>Mana</b>ged <b>Age</b>nts, <b>cach</b>ing, <b>batc</b>hes, <b>thin</b>king <b>a</b>nd <b>eff</b>ort, <b>cont</b>ext <b>manag</b>ement, <b>retri</b>eval, <b>eva</b>ls <b>a</b>nd <b>deplo</b>yment <b>surf</b>aces.
3. **Review [08-cheat-sheet.md](08-cheat-sheet.md)** <b>bef</b>ore <b>t</b>he <b>ex</b>am.
4. **Look up abbreviations in [00-abbreviations-glossary.md](00-abbreviations-glossary.md).** <b>Ea</b>ch <b>i</b>s <b>al</b>so <b>spel</b>led <b>o</b>ut <b>o</b>n <b>fir</b>st <b>u</b>se <b>i</b>n <b>eve</b>ry <b>fi</b>le; <b>ins</b>ide <b>brac</b>kets <b>t</b>he <b>abbrev</b>iation <b>us</b>es <b>squ</b>are <b>brac</b>kets.


> **Numbers like 3.6 or 5.2** are task statements from the official exam guide: `Domain.Task`. 3.6 = Domain 3, task 6. Each one is a `##` section in its domain file, and every reference links to it.

## Course notes

<b>T</b>he <b>not</b>es <b>fr</b>om <b>t</b>he <b>offi</b>cial <b>pr</b>ep <b>cour</b>ses <b>a</b>re <b>fol</b>ded <b>in</b>to <b>t</b>he <b>dom</b>ain <b>fil</b>es, <b>s</b>o <b>every</b>thing <b>o</b>n <b>o</b>ne <b>top</b>ic <b>liv</b>es <b>i</b>n <b>o</b>ne <b>fi</b>le. <b>Ins</b>ide <b>ea</b>ch <b>ta</b>sk <b>y</b>ou'<b>l</b>l <b>fi</b>nd <b>a</b> **From the prep courses** <b>sect</b>ion <b>wi</b>th <b>t</b>he <b>rele</b>vant <b>less</b>ons, <b>labe</b>lled <b>b</b>y <b>cou</b>rse: <b>t</b>he <b>ele</b>ven <b>Cla</b>ude <b>Archi</b>tect <b>pa</b>th <b>cour</b>ses (<b>su</b>ch <b>a</b>s *<b>Cla</b>ude <b>Plat</b>form 101* <b>o</b>r *<b>Deplo</b>yment <b>Archit</b>ecture*) <b>a</b>nd <b>t</b>he <b>eig</b>ht CCDV-P <b>pr</b>ep <b>cour</b>ses, <b>whi</b>ch <b>over</b>lap <b>heav</b>ily <b>wi</b>th CCAR-P (<b>labe</b>lled *CCDV-P …*). <b>Plat</b>form <b>bas</b>ics <b>fr</b>om <b>t</b>he <b>cour</b>ses <b>s</b>it <b>a</b>t <b>t</b>he <b>e</b>nd <b>o</b>f [00-<b>cla</b>ude-<b>bas</b>ics.<b>m</b>d](00-claude-basics.md).

<b>H</b>ow <b>t</b>he <b>cou</b>rse <b>not</b>es <b>we</b>re <b>ma</b>de:

- <b>Eve</b>ry <b>les</b>son <b>pa</b>ge <b>w</b>as <b>re</b>ad, <b>inclu</b>ding <b>hid</b>den <b>ta</b>bs <b>o</b>f <b>intera</b>ctive <b>widg</b>ets; <b>vid</b>eo-<b>on</b>ly <b>less</b>ons <b>we</b>re <b>summa</b>rized <b>fr</b>om <b>the</b>ir <b>Engl</b>ish <b>capt</b>ions.
- <b>Every</b>thing <b>i</b>s **paraphrased**, <b>n</b>ot <b>cop</b>ied, <b>a</b>nd <b>co</b>de <b>samp</b>les <b>a</b>re <b>short</b>ened.
- <b>Prod</b>uct <b>deta</b>ils (<b>mod</b>el <b>nam</b>es, <b>I</b>Ds, <b>fla</b>gs, <b>sett</b>ings <b>ke</b>ys, <b>pri</b>ces, <b>pl</b>an <b>lim</b>its) <b>a</b>re <b>a</b>s <b>t</b>he <b>cour</b>ses <b>sta</b>te <b>th</b>em <b>i</b>n <b>la</b>te 2026. <b>Th</b>ey <b>cha</b>nge <b>fa</b>st, <b>s</b>o <b>che</b>ck <b>curr</b>ent <b>do</b>cs <b>bef</b>ore <b>rely</b>ing <b>o</b>n <b>th</b>em <b>i</b>n <b>produ</b>ction.
- <b>Quiz</b>zes <b>wer</b>en'<b>t</b> <b>ope</b>ned, <b>beca</b>use <b>star</b>ting <b>o</b>ne <b>beg</b>ins <b>a</b> <b>gra</b>ded <b>atte</b>mpt. <b>Whe</b>re <b>a</b> <b>les</b>son <b>sho</b>ws <b>wor</b>ked <b>answ</b>ers, <b>th</b>ey <b>a</b>re <b>incl</b>uded; <b>oth</b>er <b>scen</b>ario <b>pic</b>ks <b>a</b>re <b>mar</b>ked <b>a</b>s <b>t</b>he <b>no</b>te-<b>tak</b>er'<b>s</b> <b>o</b>wn.
- <b>T</b>he <b>cour</b>ses <b>disa</b>gree <b>o</b>n <b>t</b>he <b>mod</b>el <b>lin</b>eup; <b>s</b>ee [<b>t</b>he <b>t</b>wo <b>mod</b>el <b>fra</b>mes](02-models-prompting-context.md#course-notes-two-model-frames) <b>bef</b>ore <b>y</b>ou <b>re</b>ly <b>o</b>n <b>eit</b>her.

## Files

| <b>Fi</b>le | <b>Dom</b>ain | <b>Wei</b>ght |
|---|---|---|
| [00-<b>cla</b>ude-<b>bas</b>ics.<b>m</b>d](00-claude-basics.md) | <b>T</b>he 101 <b>lay</b>er <b>f</b>or <b>t</b>he <b>Cla</b>ude <b>plat</b>form | — |
| [01-<b>solu</b>tion-<b>des</b>ign-<b>archit</b>ecture.<b>m</b>d](01-solution-design-architecture.md) | <b>Dom</b>ain 1: <b>Solu</b>tion <b>Des</b>ign <b>a</b>nd <b>Archit</b>ecture | 18% |
| [02-<b>mod</b>els-<b>promp</b>ting-<b>cont</b>ext.<b>m</b>d](02-models-prompting-context.md) | <b>Dom</b>ain 2: <b>Cla</b>ude <b>Mod</b>els, <b>Promp</b>ting, <b>a</b>nd <b>Cont</b>ext <b>Engine</b>ering | 13% |
| [03-<b>integr</b>ation.<b>m</b>d](03-integration.md) | <b>Dom</b>ain 3: <b>Integr</b>ation | 21% |
| [04-<b>evalu</b>ation-<b>test</b>ing-<b>optimi</b>zation.<b>m</b>d](04-evaluation-testing-optimization.md) | <b>Dom</b>ain 4: <b>Evalu</b>ation, <b>Test</b>ing, <b>a</b>nd <b>Optimi</b>zation | 17% |
| [05-<b>gover</b>nance-<b>saf</b>ety-<b>ri</b>sk.<b>m</b>d](05-governance-safety-risk.md) | <b>Dom</b>ain 5: <b>Gover</b>nance, <b>Saf</b>ety, <b>a</b>nd <b>Ri</b>sk <b>Manag</b>ement | 16% |
| [06-<b>stakeh</b>older-<b>lifec</b>ycle.<b>m</b>d](06-stakeholder-lifecycle.md) | <b>Dom</b>ain 6: <b>Stakeh</b>older <b>Communi</b>cation <b>a</b>nd <b>Lifec</b>ycle <b>Manag</b>ement | 7% |
| [07-<b>d</b>ev-<b>produc</b>tivity-<b>o</b>ps.<b>m</b>d](07-dev-productivity-ops.md) | <b>Dom</b>ain 7: <b>Devel</b>oper <b>Produc</b>tivity <b>a</b>nd <b>Operat</b>ional <b>Enabl</b>ement | 8% |
| [08-<b>che</b>at-<b>she</b>et.<b>m</b>d](08-cheat-sheet.md) | <b>Deci</b>sion <b>tab</b>les, <b>tra</b>ps, <b>keyw</b>ord <b>deco</b>der | — |
| [00-<b>abbrevi</b>ations-<b>glos</b>sary.<b>m</b>d](00-abbreviations-glossary.md) | A–Z <b>abbrevi</b>ations | — |

## Overlap tags

`[also: CCDV-P]` (<b>Cla</b>ude <b>Certi</b>fied <b>Devel</b>oper – <b>Profes</b>sional), `[also: AIP]` (AWS <b>Gener</b>ative AI <b>Devel</b>oper – <b>Profes</b>sional), `[also: SCS]` (AWS <b>Secu</b>rity – <b>Speci</b>alty), `[also: DOP]` (AWS DevOps <b>Engi</b>neer – <b>Profes</b>sional), `[also: SAP]` (AWS <b>Solut</b>ions <b>Archi</b>tect – <b>Profes</b>sional) <b>ma</b>rk <b>sha</b>red <b>mate</b>rial. <b>Every</b>thing <b>i</b>s <b>sti</b>ll <b>cove</b>red <b>i</b>n <b>fu</b>ll <b>he</b>re.

## What changed on December 7, 2026 (v1.1 Dec 7 vs v1.1 Nov)

- **Format:** 63 <b>ite</b>ms → **70 items (60 scored, 10 unscored)**, <b>sti</b>ll 120 <b>minu</b>tes. <b>Unsc</b>ored <b>ite</b>ms <b>a</b>re <b>n</b>ot <b>ident</b>ified.
- **Weights:** <b>Solu</b>tion <b>Des</b>ign 17 → **18%**, <b>Integr</b>ation 19 → **21%**, <b>Evalu</b>ation 16 → **17%**, <b>Gover</b>nance 14 → **16%**, <b>Stakeh</b>older <b>Communi</b>cation 14 → **7%**, <b>Devel</b>oper <b>Produc</b>tivity 7 → **8%**. <b>Mod</b>els/<b>Promp</b>ting <b>sta</b>ys <b>a</b>t 13%.
- **Skills are now written as judgment tasks** ("<b>giv</b>en X, <b>cho</b>ose / <b>iden</b>tify / <b>diag</b>nose"). <b>Ite</b>ms <b>te</b>st <b>decis</b>ions, <b>n</b>ot <b>rec</b>all <b>o</b>f <b>publi</b>shed <b>figu</b>res <b>su</b>ch <b>a</b>s <b>pri</b>ces, <b>cont</b>ext-<b>win</b>dow <b>siz</b>es <b>o</b>r <b>ra</b>te <b>lim</b>its.
- <b>N</b>ew <b>emph</b>asis: <b>deplo</b>yment <b>surf</b>ace <b>a</b>nd <b>age</b>nt <b>runt</b>ime <b>cho</b>ice (<b>Anthr</b>opic API <b>v</b>s <b>Ama</b>zon <b>Bedr</b>ock <b>v</b>s <b>Goo</b>gle <b>Ver</b>tex AI <b>v</b>s <b>Micro</b>soft <b>Foun</b>dry; <b>Mess</b>ages API <b>lo</b>op <b>v</b>s <b>Age</b>nt SDK <b>v</b>s <b>head</b>less <b>Cla</b>ude <b>Co</b>de <b>v</b>s <b>Cla</b>ude <b>Mana</b>ged <b>Age</b>nts), <b>Ski</b>lls-<b>bas</b>ed <b>patt</b>erns, <b>progre</b>ssive <b>disco</b>very, <b>idempo</b>tency <b>f</b>or <b>si</b>de-<b>effec</b>ting <b>too</b>ls, <b>mod</b>el <b>vers</b>ion <b>migra</b>tion, <b>a</b>nd <b>Cla</b>ude <b>Co</b>de <b>packa</b>ging <b>a</b>nd <b>permi</b>ssion <b>mod</b>es.

## Exam at a glance

- 70 <b>scen</b>ario-<b>bas</b>ed <b>ite</b>ms (60 <b>sco</b>red, 10 <b>unsc</b>ored), 120 <b>minu</b>tes, <b>pass</b>ing <b>sco</b>re 720 / 1000 (<b>sca</b>led, <b>crite</b>rion-<b>refer</b>enced). <b>Mult</b>iple <b>cho</b>ice <b>a</b>nd <b>mult</b>iple <b>resp</b>onse; <b>ea</b>ch <b>it</b>em <b>sa</b>ys <b>h</b>ow <b>ma</b>ny <b>t</b>o <b>pi</b>ck.
- $175 USD. <b>Val</b>id 12 <b>mon</b>ths. <b>Fr</b>ee <b>o</b>n-<b>ti</b>me <b>rene</b>wal <b>v</b>ia <b>a</b> <b>n</b>on-<b>proct</b>ored <b>asses</b>sment; <b>a</b> <b>lap</b>sed <b>crede</b>ntial <b>mea</b>ns <b>a</b> <b>fu</b>ll <b>ret</b>ake.
- <b>N</b>o <b>prerequ</b>isites. <b>Founda</b>tions (CCAR-F) <b>i</b>s <b>recomm</b>ended, <b>a</b>nd <b>i</b>ts <b>sco</b>pe <b>i</b>s **assumed knowledge**.
- <b>Recomm</b>ended: 3+ <b>yea</b>rs <b>i</b>n <b>syst</b>ems <b>archit</b>ecture <b>o</b>r <b>plat</b>form <b>engine</b>ering, <b>a</b>nd 6+ <b>mon</b>ths <b>o</b>f <b>han</b>ds-<b>o</b>n <b>produ</b>ction <b>wo</b>rk <b>wi</b>th <b>Cla</b>ude.
- <b>Reta</b>kes: <b>wa</b>it 14 <b>da</b>ys <b>aft</b>er <b>t</b>he 1<b>s</b>t <b>fa</b>il, 30 <b>aft</b>er <b>t</b>he 2<b>n</b>d, 90 <b>aft</b>er <b>t</b>he 3<b>r</b>d; <b>a</b>t <b>mo</b>st 4 <b>atte</b>mpts <b>i</b>n <b>a</b> <b>roll</b>ing 12 <b>mon</b>ths.
- <b>Deli</b>very: <b>Pear</b>son VUE, <b>onl</b>ine (OnVUE) <b>o</b>r <b>a</b>t <b>a</b> <b>te</b>st <b>cen</b>ter. <b>Regi</b>ster <b>thro</b>ugh <b>Anthr</b>opic <b>Part</b>ner <b>Acad</b>emy <b>wi</b>th <b>a</b> <b>Cla</b>ude <b>Part</b>ner <b>Netw</b>ork <b>wo</b>rk <b>ema</b>il.
- <b>Offi</b>cial <b>gui</b>de: <b>down</b>load <b>fr</b>om <b>t</b>he CCAR-P <b>pa</b>ge <b>i</b>n <b>Anthr</b>opic <b>Part</b>ner <b>Acad</b>emy (<b>pi</b>ck <b>t</b>he "<b>Effec</b>tive <b>Dece</b>mber 7, 2026" PDF).

> **How CCAR-P questions work.** <b>Alm</b>ost <b>eve</b>ry <b>it</b>em <b>i</b>s <b>a</b> <b>scen</b>ario <b>whe</b>re <b>t</b>wo <b>opti</b>ons <b>a</b>re <b>defen</b>sible. <b>T</b>he **binding constraint in the stem** (<b>resid</b>ency, <b>irrevers</b>ibility, <b>a</b> <b>late</b>ncy SLA, <b>a</b> <b>co</b>st <b>ceil</b>ing, <b>lea</b>st <b>privi</b>lege) <b>deci</b>des <b>betw</b>een <b>th</b>em. <b>Fi</b>nd <b>t</b>he <b>const</b>raint <b>fir</b>st, <b>th</b>en <b>elimi</b>nate <b>opti</b>ons <b>th</b>at <b>ign</b>ore <b>i</b>t. <b>Pro</b>mpt-<b>on</b>ly <b>fix</b>es <b>f</b>or <b>prob</b>lems <b>th</b>at <b>ne</b>ed <b>determi</b>nistic <b>enforc</b>ement <b>a</b>re <b>alm</b>ost <b>alw</b>ays <b>wro</b>ng.

> <b>Cla</b>ude <b>plat</b>form <b>feat</b>ures <b>mo</b>ve <b>fa</b>st. <b>Whe</b>re <b>the</b>se <b>not</b>es <b>na</b>me <b>a</b> <b>feat</b>ure <b>o</b>r <b>param</b>eter, <b>th</b>ey <b>desc</b>ribe <b>i</b>t <b>on</b>ly <b>a</b>s <b>f</b>ar <b>a</b>s <b>Anthr</b>opic'<b>s</b> <b>offi</b>cial <b>do</b>cs <b>a</b>nd <b>t</b>he <b>ex</b>am <b>gui</b>de <b>d</b>o. <b>Che</b>ck <b>t</b>he <b>do</b>cs <b>bef</b>ore <b>y</b>ou <b>re</b>ly <b>o</b>n <b>a</b> <b>det</b>ail <b>i</b>n <b>produ</b>ction.

## Credits

The **Going deeper** sections fill gaps found by comparing these notes with Patrick Wiloak's [ai-zero-to-hero CCAR-P notes](https://github.com/PatrickWiloak/ai-zero-to-hero/tree/main/certifications/anthropic/claude-certified-architect-professional) (CC BY 4.0). They are rewritten here and checked against Anthropic's and the MCP project's documentation, December 2026. That repo follows the older v1.0 exam guide; these notes follow v1.1.
