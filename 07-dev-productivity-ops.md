# Domain 7: Developer Productivity and Operational Enablement (8%)

> **Reading note.** <b>Th</b>is <b>fi</b>le <b>i</b>s <b>se</b>lf-<b>conta</b>ined. <b>Cla</b>ude <b>Co</b>de, <b>t</b>he <b>Age</b>nt SDK, <b>Ski</b>lls <b>a</b>nd MCP <b>a</b>re <b>expla</b>ined <b>he</b>re <b>a</b>nd <b>i</b>n <b>mo</b>re <b>dep</b>th <b>i</b>n [<b>t</b>he <b>bas</b>ics <b>pa</b>ge](00-claude-basics.md). <b>Abbrevi</b>ations <b>a</b>re <b>spel</b>led <b>o</b>ut <b>o</b>n <b>fir</b>st <b>u</b>se <b>a</b>nd <b>lis</b>ted <b>i</b>n <b>t</b>he [<b>glos</b>sary](00-abbreviations-glossary.md).

> **About 5 of the 60 scored items.**
>
> <b>Tes</b>ts <b>whet</b>her <b>y</b>ou <b>c</b>an <b>ro</b>ll <b>Cla</b>ude <b>Co</b>de <b>a</b>nd <b>t</b>he <b>Cla</b>ude <b>Age</b>nt SDK <b>o</b>ut <b>acr</b>oss <b>tea</b>ms <b>saf</b>ely: <b>pack</b>age <b>a</b>nd <b>distr</b>ibute <b>pro</b>ven <b>workf</b>lows, <b>confi</b>gure <b>permis</b>sions, <b>hoo</b>ks <b>a</b>nd <b>subag</b>ents <b>f</b>or <b>intera</b>ctive <b>a</b>nd <b>head</b>less/<b>Conti</b>nuous <b>Integr</b>ation (CI) <b>u</b>se, <b>a</b>nd <b>ke</b>ep <b>hum</b>ans <b>accoun</b>table <b>f</b>or AI-<b>gener</b>ated <b>co</b>de.
>
> <b>Ta</b>gs <b>li</b>ke `[also: CCDV-P]` <b>ma</b>rk <b>mate</b>rial <b>sha</b>red <b>wi</b>th <b>anot</b>her <b>ex</b>am. <b>I</b>t'<b>s</b> <b>sti</b>ll <b>cove</b>red <b>i</b>n <b>fu</b>ll <b>he</b>re.

## Table of contents

- [<b>Ex</b>am <b>ski</b>lls](#exam-skills)
- [7.1 <b>Packa</b>ging <b>a</b>nd <b>distri</b>buting <b>Cla</b>ude <b>Co</b>de <b>workf</b>lows](#71-packaging-and-distributing-claude-code-workflows)
- [7.2 <b>Age</b>nt SDK <b>a</b>nd <b>Cla</b>ude <b>Co</b>de <b>configu</b>ration](#72-agent-sdk-and-claude-code-configuration)
- [7.3 <b>Account</b>ability <b>f</b>or AI-<b>gener</b>ated <b>co</b>de](#73-accountability-for-ai-generated-code)
- [<b>Gotc</b>has <b>a</b>nd <b>ex</b>am <b>tra</b>ps](#gotchas-and-exam-traps)
- [<b>Qui</b>ck-<b>rec</b>all <b>summ</b>ary](#quick-recall-summary)

## Exam skills

> <b>Summa</b>rized <b>fr</b>om <b>t</b>he <b>offi</b>cial CCAR-P <b>ex</b>am <b>gui</b>de <b>v</b>1.1 (<b>effec</b>tive <b>Dece</b>mber 7, 2026).

- **7.1** <b>Dec</b>ide <b>h</b>ow <b>t</b>o <b>pack</b>age <b>a</b> <b>pro</b>ven <b>te</b>am <b>work</b>flow (**skills, hooks, subagents, commands, MCP configuration**) <b>a</b>nd <b>distr</b>ibute <b>i</b>t <b>thro</b>ugh <b>a</b> **marketplace and managed settings**; <b>dec</b>ide <b>whi</b>ch <b>cont</b>rols <b>a</b>re <b>enfo</b>rced **centrally** <b>a</b>nd <b>whi</b>ch <b>a</b>re <b>le</b>ft <b>t</b>o <b>tea</b>ms, <b>s</b>o **unattended runs stay safe**.
- **7.2** <b>Confi</b>gure **permission modes** (`default`, `acceptEdits`, `plan`, `auto`, `dontAsk`, `bypassPermissions`), **hooks**, **subagent definitions**, <b>a</b>nd **headless or CI** <b>opera</b>tion <b>wit</b>hin <b>saf</b>ety <b>a</b>nd <b>autom</b>ation <b>guard</b>rails.
- **7.3** <b>Rev</b>iew <b>h</b>ow <b>a</b> <b>te</b>am <b>gove</b>rns AI-<b>assi</b>sted <b>develo</b>pment; <b>iden</b>tify <b>t</b>he <b>cont</b>rol <b>th</b>at <b>kee</b>ps **humans accountable** <b>f</b>or AI-<b>gener</b>ated <b>co</b>de.

---

## 7.1 Packaging and distributing Claude Code workflows

`[also: CCDV-P]`

**What it is.** A <b>te</b>am <b>h</b>as <b>a</b> <b>work</b>flow <b>th</b>at <b>wor</b>ks (<b>f</b>or <b>exam</b>ple "<b>rev</b>iew <b>a</b> <b>pu</b>ll <b>requ</b>est <b>agai</b>nst <b>o</b>ur <b>stand</b>ards"). <b>Pack</b>age <b>i</b>t <b>s</b>o <b>oth</b>er <b>tea</b>ms <b>g</b>et <b>t</b>he <b>sa</b>me <b>beha</b>vior, <b>a</b>nd <b>dec</b>ide <b>wh</b>at'<b>s</b> <b>loc</b>ked <b>centr</b>ally <b>v</b>s <b>custom</b>izable.

**Building blocks.**

| <b>Compo</b>nent | <b>Wh</b>at <b>i</b>t <b>i</b>s | <b>Exam</b>ple |
|---|---|---|
| **Skills** | <b>Pack</b>aged <b>instru</b>ctions + <b>scri</b>pts <b>loa</b>ded <b>o</b>n <b>dem</b>and | "<b>rele</b>ase-<b>not</b>es" <b>Ski</b>ll <b>wi</b>th <b>temp</b>late <b>a</b>nd <b>valid</b>ator |
| **Slash commands** | <b>Sav</b>ed <b>prom</b>pts <b>invo</b>ked <b>b</b>y <b>na</b>me | `/review-pr` |
| **Subagents** | <b>Specia</b>lized <b>age</b>nts <b>wi</b>th <b>the</b>ir <b>o</b>wn <b>pro</b>mpt, <b>too</b>ls <b>a</b>nd <b>cont</b>ext | A <b>secu</b>rity-<b>rev</b>iew <b>suba</b>gent <b>wi</b>th <b>re</b>ad-<b>on</b>ly <b>too</b>ls |
| **Hooks** | <b>Scri</b>pts <b>th</b>at <b>r</b>un <b>o</b>n <b>eve</b>nts (<b>bef</b>ore/<b>aft</b>er <b>to</b>ol <b>u</b>se, <b>o</b>n <b>st</b>op, <b>e</b>tc.) <b>a</b>nd <b>c</b>an <b>blo</b>ck <b>acti</b>ons | <b>Blo</b>ck `git push --force`; <b>r</b>un <b>lint</b>ers <b>aft</b>er <b>edi</b>ts |
| **MCP configuration** | <b>Whi</b>ch MCP <b>serv</b>ers <b>a</b>re <b>avail</b>able | <b>Appr</b>oved <b>inte</b>rnal <b>ticke</b>ting <b>ser</b>ver |
| **Plugins + marketplace** | <b>Bun</b>dle <b>t</b>he <b>abo</b>ve <b>a</b>nd <b>distr</b>ibute <b>th</b>em; <b>tea</b>ms <b>inst</b>all <b>fr</b>om <b>a</b>n <b>appr</b>oved <b>market</b>place | <b>O</b>rg <b>market</b>place <b>wi</b>th <b>vet</b>ted <b>plug</b>ins |
| **Managed settings** | <b>Organi</b>zation-<b>wi</b>de <b>sett</b>ings <b>th</b>at <b>use</b>rs <b>c</b>an'<b>t</b> <b>over</b>ride | <b>De</b>ny-<b>li</b>st <b>o</b>f <b>comm</b>ands, <b>allo</b>wed MCP <b>serv</b>ers, <b>telem</b>etry <b>o</b>n |

**Central vs team control.**

| <b>Enfo</b>rce <b>centr</b>ally (<b>mana</b>ged <b>sett</b>ings) | <b>Lea</b>ve <b>t</b>o <b>tea</b>ms |
|---|---|
| <b>Dange</b>rous-<b>comm</b>and <b>de</b>ny <b>rul</b>es (<b>for</b>ce <b>pu</b>sh, <b>pr</b>od <b>depl</b>oys, <b>sec</b>ret <b>acc</b>ess) | <b>Te</b>am-<b>spec</b>ific <b>Ski</b>lls <b>a</b>nd <b>comm</b>ands |
| MCP <b>ser</b>ver <b>allow</b>list | <b>Pro</b>mpt <b>word</b>ing <b>f</b>or <b>the</b>ir <b>workf</b>lows |
| <b>Telem</b>etry <b>a</b>nd <b>aud</b>it <b>logg</b>ing | <b>Whi</b>ch <b>appr</b>oved <b>plug</b>ins <b>t</b>o <b>inst</b>all |
| <b>Permi</b>ssion <b>mo</b>de <b>ceil</b>ings <b>f</b>or <b>unatt</b>ended <b>ru</b>ns | <b>Suba</b>gent <b>tun</b>ing <b>wit</b>hin <b>allo</b>wed <b>too</b>ls |
| <b>Mod</b>el/<b>gate</b>way <b>rout</b>ing <b>a</b>nd <b>budg</b>ets | <b>Loc</b>al <b>conven</b>iences |

**Rule.** <b>Anyt</b>hing <b>th</b>at <b>kee</b>ps **unattended** <b>ru</b>ns <b>sa</b>fe (<b>de</b>ny <b>rul</b>es, <b>allow</b>lists, <b>aud</b>it) <b>i</b>s <b>cent</b>ral. <b>Anyt</b>hing <b>abo</b>ut **how** <b>a</b> <b>te</b>am <b>wor</b>ks <b>ins</b>ide <b>tho</b>se <b>lim</b>its <b>i</b>s <b>loc</b>al.

## 7.2 Agent SDK and Claude Code configuration

**Permission modes.**

| <b>Mo</b>de | <b>Ru</b>ns <b>with</b>out <b>ask</b>ing | <b>Be</b>st <b>f</b>or |
|---|---|---|
| `default` | <b>Rea</b>ds <b>on</b>ly | <b>Gett</b>ing <b>star</b>ted, <b>sensi</b>tive <b>wo</b>rk |
| `acceptEdits` | <b>Rea</b>ds, <b>fi</b>le <b>edi</b>ts <b>a</b>nd <b>com</b>mon <b>fi</b>le-<b>sys</b>tem <b>comm</b>ands | <b>Itera</b>ting <b>o</b>n <b>co</b>de <b>y</b>ou'<b>r</b>e <b>revie</b>wing |
| `plan` | <b>Rea</b>ds <b>on</b>ly; <b>resea</b>rches <b>a</b>nd <b>prop</b>oses, <b>doe</b>sn'<b>t</b> <b>ed</b>it <b>sou</b>rce | <b>Explo</b>ring <b>a</b> <b>code</b>base <b>bef</b>ore <b>chan</b>ging <b>i</b>t |
| `auto` | <b>Every</b>thing, <b>wi</b>th <b>backg</b>round <b>saf</b>ety <b>che</b>cks | <b>Lo</b>ng <b>tas</b>ks, <b>le</b>ss <b>pro</b>mpt <b>fati</b>gue |
| `dontAsk` | <b>On</b>ly <b>p</b>re-<b>appr</b>oved <b>too</b>ls; <b>every</b>thing <b>el</b>se <b>i</b>s <b>den</b>ied | <b>Loc</b>ked-<b>do</b>wn CI <b>a</b>nd <b>scri</b>pts |
| `bypassPermissions` | <b>Every</b>thing | **Only** <b>isol</b>ated <b>conta</b>iners <b>a</b>nd VMs |

<b>Mod</b>es <b>s</b>et <b>t</b>he <b>base</b>line; **permission rules** <b>lay</b>er <b>o</b>n <b>t</b>op. **Deny rules block in every mode, including `bypassPermissions`**, <b>whi</b>ch <b>i</b>s <b>w</b>hy <b>a</b> <b>cent</b>ral <b>de</b>ny <b>ru</b>le <b>f</b>or `git push --force` <b>hol</b>ds <b>n</b>o <b>mat</b>ter <b>whi</b>ch <b>mo</b>de <b>a</b> <b>te</b>am <b>pic</b>ks.

**Headless / CI.** <b>R</b>un <b>n</b>on-<b>interac</b>tively <b>i</b>n <b>pipel</b>ines: <b>expl</b>icit <b>to</b>ol <b>allow</b>list, <b>n</b>o <b>secr</b>ets <b>bey</b>ond <b>wh</b>at <b>t</b>he <b>j</b>ob <b>nee</b>ds, <b>hoo</b>ks <b>th</b>at <b>blo</b>ck <b>dange</b>rous <b>comm</b>ands, <b>outp</b>uts <b>a</b>s <b>artif</b>acts <b>o</b>r <b>pu</b>ll <b>requ</b>ests (<b>n</b>ot <b>dir</b>ect <b>pus</b>hes <b>t</b>o <b>prote</b>cted <b>bran</b>ches), <b>budg</b>ets <b>a</b>nd <b>time</b>outs.

**Hooks as guardrails.** A <b>p</b>re-<b>to</b>ol-<b>u</b>se <b>ho</b>ok <b>c</b>an **deterministically** <b>blo</b>ck <b>a</b>n <b>act</b>ion (<b>f</b>or <b>exam</b>ple <b>a</b>ny `git push`, <b>wri</b>tes <b>outs</b>ide <b>t</b>he <b>re</b>po, <b>netw</b>ork <b>cal</b>ls <b>t</b>o <b>unapp</b>roved <b>hos</b>ts). <b>Pro</b>mpt <b>instru</b>ctions <b>li</b>ke "<b>nev</b>er <b>pu</b>sh" <b>ar</b>en'<b>t</b> <b>enforc</b>ement.

**Subagent definitions.** <b>Gi</b>ve <b>ea</b>ch <b>suba</b>gent <b>a</b> <b>focu</b>sed <b>pro</b>mpt, **minimal tools** <b>a</b>nd <b>i</b>ts <b>o</b>wn <b>cont</b>ext. A <b>revi</b>ewer <b>suba</b>gent <b>sho</b>uld <b>b</b>e <b>re</b>ad-<b>on</b>ly.

**Exam traps.**
- `bypassPermissions` <b>o</b>n <b>a</b> <b>devel</b>oper <b>lap</b>top <b>o</b>r <b>a</b> CI <b>run</b>ner <b>wi</b>th <b>produ</b>ction <b>creden</b>tials → <b>wro</b>ng.
- A CI <b>age</b>nt <b>wi</b>th <b>bro</b>ad `Bash(*)` <b>o</b>r `Bash(git *)` <b>permis</b>sions → <b>nar</b>row <b>i</b>t; <b>blo</b>ck <b>pu</b>sh/<b>for</b>ce <b>v</b>ia <b>de</b>ny <b>rul</b>es <b>o</b>r <b>hoo</b>ks.
- <b>Rely</b>ing <b>o</b>n `CLAUDE.md` <b>te</b>xt <b>t</b>o <b>st</b>op <b>dange</b>rous <b>acti</b>ons → <b>u</b>se <b>permis</b>sions <b>a</b>nd <b>hoo</b>ks.

### Going deeper: shared building blocks

- <b>Cla</b>ude <b>Co</b>de <b>a</b>nd <b>t</b>he <b>Age</b>nt SDK <b>sha</b>re <b>t</b>he <b>sa</b>me <b>pie</b>ces (<b>Ski</b>lls, <b>hoo</b>ks, <b>subag</b>ents), <b>s</b>o <b>somet</b>hing <b>bui</b>lt <b>f</b>or <b>o</b>ne <b>c</b>an <b>usua</b>lly <b>b</b>e <b>reu</b>sed <b>i</b>n <b>t</b>he <b>oth</b>er.
- **Hooks enforce policy** (PII <b>redac</b>tion, <b>aud</b>it <b>logg</b>ing, <b>bloc</b>king <b>a</b> <b>comm</b>and) <b>with</b>out <b>touc</b>hing <b>t</b>he <b>age</b>nt'<b>s</b> <b>o</b>wn <b>log</b>ic.
- **Shared MCP servers** <b>gi</b>ve <b>eve</b>ry <b>te</b>am <b>t</b>he <b>sa</b>me <b>gove</b>rned <b>to</b>ol <b>acc</b>ess. <b>Vers</b>ion <b>th</b>em <b>a</b>nd <b>l</b>og <b>eve</b>ry <b>ca</b>ll.
- **Testing agents:** <b>repl</b>ace <b>re</b>al <b>too</b>ls <b>wi</b>th <b>fak</b>es <b>th</b>at <b>ret</b>urn <b>reco</b>rded <b>respo</b>nses, <b>s</b>o <b>ru</b>ns <b>a</b>re <b>repea</b>table <b>a</b>nd <b>che</b>ap.

## 7.3 Accountability for AI-generated code

**What it is.** <b>Whoe</b>ver <b>mer</b>ges <b>co</b>de <b>i</b>s <b>accoun</b>table <b>f</b>or <b>i</b>t, <b>howe</b>ver <b>i</b>t <b>w</b>as <b>writ</b>ten. <b>T</b>he <b>cont</b>rol <b>th</b>at <b>kee</b>ps <b>hum</b>ans <b>accoun</b>table:

- **Human review and approval** <b>requ</b>ired <b>bef</b>ore <b>mer</b>ge (<b>bra</b>nch <b>prote</b>ction), <b>wi</b>th <b>t</b>he <b>revi</b>ewer <b>accoun</b>table <b>f</b>or AI-<b>auth</b>ored <b>chan</b>ges.
- **Attribution and traceability**: <b>kn</b>ow <b>whi</b>ch <b>chan</b>ges <b>we</b>re AI-<b>assi</b>sted (<b>com</b>mit <b>trai</b>lers, <b>pu</b>ll <b>requ</b>est <b>lab</b>els, <b>telem</b>etry).
- **Automated checks** (<b>tes</b>ts, <b>lint</b>ers, <b>secu</b>rity <b>sca</b>ns) <b>a</b>s <b>gat</b>es, <b>n</b>ot <b>substi</b>tutes <b>f</b>or <b>rev</b>iew.
- **AI code review** <b>c</b>an <b>ass</b>ist, <b>b</b>ut <b>r</b>un <b>i</b>t <b>i</b>n **shadow mode** <b>a</b>nd <b>calib</b>rate <b>agai</b>nst <b>hum</b>an <b>rev</b>iew <b>bef</b>ore <b>lett</b>ing <b>i</b>t <b>ga</b>te <b>mer</b>ges.

**Exam traps.**
- "AI <b>rev</b>iew <b>pas</b>sed, <b>s</b>o <b>au</b>to-<b>mer</b>ge" → <b>remo</b>ves <b>hum</b>an <b>account</b>ability.
- "<b>B</b>an AI <b>too</b>ls" → <b>n</b>ot <b>a</b> <b>gover</b>nance <b>cont</b>rol; <b>i</b>t <b>degr</b>ades <b>produc</b>tivity <b>a</b>nd <b>dri</b>ves <b>sha</b>dow <b>u</b>se.
- <b>T</b>he <b>rig</b>ht <b>ans</b>wer <b>kee</b>ps <b>a</b> <b>nam</b>ed <b>hum</b>an <b>appro</b>ving <b>t</b>he <b>cha</b>nge, <b>wi</b>th <b>tracea</b>bility.

---

## Gotchas and exam traps

| <b>I</b>f <b>t</b>he <b>scen</b>ario <b>sa</b>ys… | <b>Ans</b>wer <b>direc</b>tion |
|---|---|
| <b>Sha</b>re <b>a</b> <b>pro</b>ven <b>work</b>flow <b>acr</b>oss <b>tea</b>ms | <b>Pack</b>age <b>a</b>s <b>plu</b>gin (<b>Ski</b>lls, <b>comm</b>ands, <b>subag</b>ents, <b>hoo</b>ks, MCP <b>con</b>fig) + <b>market</b>place |
| <b>Unatt</b>ended <b>ru</b>ns <b>mu</b>st <b>st</b>ay <b>sa</b>fe | <b>Cent</b>ral <b>mana</b>ged <b>sett</b>ings: <b>de</b>ny <b>rul</b>es, <b>allow</b>lists, <b>aud</b>it |
| <b>Blo</b>ck <b>for</b>ce-<b>pu</b>sh / <b>pr</b>od <b>dep</b>loy | <b>Determi</b>nistic <b>hoo</b>ks / <b>de</b>ny <b>rul</b>es, <b>n</b>ot <b>pro</b>mpt <b>te</b>xt |
| <b>Re</b>ad-<b>on</b>ly <b>anal</b>ysis <b>bef</b>ore <b>chan</b>ges | `plan` <b>mo</b>de |
| CI <b>age</b>nt <b>wi</b>th <b>n</b>o <b>prom</b>pts | <b>Expl</b>icit <b>allow</b>list (`dontAsk`), <b>sand</b>box, <b>sco</b>ped <b>secr</b>ets |
| `bypassPermissions` <b>outs</b>ide <b>a</b> <b>sand</b>box | <b>Wro</b>ng |
| AI <b>rev</b>iew <b>gat</b>ing <b>mer</b>ges <b>fr</b>om <b>d</b>ay <b>o</b>ne | <b>Sha</b>dow <b>mo</b>de + <b>calibr</b>ation <b>fir</b>st |
| <b>W</b>ho <b>i</b>s <b>accoun</b>table <b>f</b>or AI <b>co</b>de | <b>T</b>he <b>hum</b>an <b>revi</b>ewer/<b>mer</b>ger; <b>enfo</b>rce <b>rev</b>iew + <b>tracea</b>bility |

## Quick-recall summary

- <b>Pack</b>age <b>workf</b>lows <b>a</b>s <b>Ski</b>lls, <b>comm</b>ands, <b>subag</b>ents, <b>hoo</b>ks <b>a</b>nd MCP <b>con</b>fig; <b>distr</b>ibute <b>v</b>ia <b>a</b> <b>market</b>place; <b>enfo</b>rce <b>saf</b>ety <b>centr</b>ally <b>wi</b>th <b>mana</b>ged <b>sett</b>ings.
- <b>Permi</b>ssion <b>mod</b>es <b>r</b>un <b>fr</b>om <b>mo</b>st <b>caut</b>ious (`default`, `plan`) <b>t</b>o <b>no</b>ne (`bypassPermissions`, <b>sand</b>box <b>on</b>ly).
- <b>Hoo</b>ks <b>a</b>nd <b>permis</b>sions <b>enfo</b>rce; <b>prom</b>pts <b>a</b>nd `CLAUDE.md` <b>adv</b>ise.
- <b>Hum</b>ans <b>st</b>ay <b>accoun</b>table: <b>requ</b>ired <b>rev</b>iew, <b>tracea</b>bility, <b>calib</b>rated AI <b>rev</b>iew.
