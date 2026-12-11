# Domain 7: Developer Productivity and Operational Enablement (8%)

> **Reading note.** <b>Th</b>is <b>fi</b>le <b>i</b>s <b>se</b>lf-<b>conta</b>ined. <b>Cla</b>ude <b>Co</b>de, <b>t</b>he <b>Age</b>nt SDK, <b>Ski</b>lls <b>a</b>nd MCP <b>a</b>re <b>expla</b>ined <b>he</b>re <b>a</b>nd <b>i</b>n <b>mo</b>re <b>dep</b>th <b>i</b>n [<b>t</b>he <b>bas</b>ics <b>pa</b>ge](00-claude-basics.md). <b>Abbrevi</b>ations <b>a</b>re <b>spel</b>led <b>o</b>ut <b>o</b>n <b>fir</b>st <b>u</b>se <b>a</b>nd <b>lis</b>ted <b>i</b>n <b>t</b>he [<b>glos</b>sary](00-abbreviations-glossary.md).

> **About 5 of the 60 scored items.**
>
> <b>Tes</b>ts <b>whet</b>her <b>y</b>ou <b>c</b>an <b>ro</b>ll <b>Cla</b>ude <b>Co</b>de <b>a</b>nd <b>t</b>he <b>Cla</b>ude <b>Age</b>nt SDK <b>o</b>ut <b>acr</b>oss <b>tea</b>ms <b>saf</b>ely: <b>pack</b>age <b>a</b>nd <b>distr</b>ibute <b>pro</b>ven <b>workf</b>lows, <b>confi</b>gure <b>permis</b>sions, <b>hoo</b>ks <b>a</b>nd <b>subag</b>ents <b>f</b>or <b>intera</b>ctive <b>a</b>nd <b>head</b>less/<b>Conti</b>nuous <b>Integr</b>ation (CI) <b>u</b>se, <b>a</b>nd <b>ke</b>ep <b>hum</b>ans <b>accoun</b>table <b>f</b>or AI-<b>gener</b>ated <b>co</b>de.
>
> <b>Ta</b>gs <b>li</b>ke `[also: CCDV-P]` <b>ma</b>rk <b>mate</b>rial <b>sha</b>red <b>wi</b>th <b>anot</b>her <b>ex</b>am. <b>I</b>t'<b>s</b> <b>sti</b>ll <b>cove</b>red <b>i</b>n <b>fu</b>ll <b>he</b>re.

## Table of contents

- [<b>Ex</b>am <b>ski</b>lls](07-dev-productivity-ops.md#exam-skills)
- [7.1 <b>Packa</b>ging <b>a</b>nd <b>distri</b>buting <b>Cla</b>ude <b>Co</b>de <b>workf</b>lows](07-dev-productivity-ops.md#71-packaging-and-distributing-claude-code-workflows)
- [7.2 <b>Age</b>nt SDK <b>a</b>nd <b>Cla</b>ude <b>Co</b>de <b>configu</b>ration](07-dev-productivity-ops.md#72-agent-sdk-and-claude-code-configuration)
- [7.3 <b>Account</b>ability <b>f</b>or AI-<b>gener</b>ated <b>co</b>de](07-dev-productivity-ops.md#73-accountability-for-ai-generated-code)
- [<b>Gotc</b>has <b>a</b>nd <b>ex</b>am <b>tra</b>ps](07-dev-productivity-ops.md#gotchas-and-exam-traps)
- [<b>Qui</b>ck-<b>rec</b>all <b>summ</b>ary](07-dev-productivity-ops.md#quick-recall-summary)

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

### From the prep courses

#### CCDV-P Agent Architecture: Sharing skills

| <b>Met</b>hod | <b>H</b>ow | <b>Be</b>st <b>f</b>or |
|---|---|---|
| <b>Repos</b>itory | <b>Com</b>mit <b>t</b>o **`.claude/skills`**; <b>ever</b>yone <b>w</b>ho <b>clo</b>nes/<b>pul</b>ls <b>ge</b>ts <b>i</b>t | <b>Te</b>am <b>stand</b>ards, <b>proj</b>ect <b>workf</b>lows, <b>code</b>base-<b>spec</b>ific <b>ski</b>lls |
| <b>Plu</b>gin | `skills/<name>/SKILL.md` <b>ins</b>ide <b>a</b> <b>plu</b>gin, <b>distri</b>buted <b>v</b>ia <b>a</b> **marketplace** | <b>Ski</b>lls <b>use</b>ful <b>bey</b>ond <b>o</b>ne <b>proj</b>ect/<b>te</b>am |
| <b>Enter</b>prise <b>mana</b>ged <b>sett</b>ings | `.claude/skills/` <b>ins</b>ide <b>t</b>he <b>mana</b>ged <b>sett</b>ings <b>direc</b>tory (<b>e</b>.g. `/etc/claude-code/.claude/skills/` <b>o</b>n <b>Lin</b>ux) | **Must**-<b>ha</b>ve <b>stand</b>ards, <b>secu</b>rity, <b>compl</b>iance. **Highest priority**: <b>overr</b>ides <b>pers</b>onal <b>a</b>nd <b>proj</b>ect <b>ski</b>lls <b>wi</b>th <b>t</b>he <b>sa</b>me <b>na</b>me |

- <b>Mana</b>ged <b>sett</b>ings <b>al</b>so <b>cont</b>rol <b>plug</b>ins, <b>e</b>.g. **`strictKnownMarketplaces`** (<b>allow</b>list <b>o</b>f <b>market</b>place <b>sour</b>ces, <b>e</b>.g. `{"source": "github", "repo": "acme-corp/approved-plugins"}`, `{"source": "url", "url": ".../marketplace.json"}`).
- **Skills and subagents (gotcha):** <b>a</b> <b>suba</b>gent **doesn't see skills you already invoked**; <b>i</b>t <b>sta</b>rts <b>fre</b>sh (<b>unl</b>ess <b>i</b>t'<b>s</b> <b>a</b> **fork**, <b>whi</b>ch <b>cop</b>ies <b>yo</b>ur <b>conver</b>sation). <b>Wi</b>th <b>t</b>he **Skill tool** <b>i</b>t <b>c</b>an <b>sti</b>ll <b>fi</b>nd <b>a</b>nd <b>inv</b>oke <b>ski</b>lls.
- **Built-in agents (Explore, Plan) don't preload skills.** <b>On</b>ly **custom subagents** <b>prel</b>oad, <b>v</b>ia <b>t</b>he **`skills:` front-matter field**; <b>prelo</b>aded <b>ski</b>lls <b>lo</b>ad **in full** <b>a</b>t <b>sta</b>rt (<b>n</b>ot <b>o</b>n <b>dem</b>and). <b>I</b>f <b>y</b>ou <b>s</b>et <b>a</b> `tools` <b>li</b>st, <b>ke</b>ep **`Skill`** <b>i</b>n <b>i</b>t.

```yaml
---
name: frontend-security-accessibility-reviewer
tools: Bash, Glob, Grep, Read, WebFetch, WebSearch, Skill
model: sonnet
skills: accessibility-audit, performance-check
---
```

#### CCDV-P Agent Architecture: Validating skills for plugins (evals)

- A <b>sha</b>red <b>ski</b>ll <b>i</b>s <b>a</b> <b>sma</b>ll <b>prod</b>uct. <b>Yo</b>ur <b>o</b>wn <b>u</b>se <b>hid</b>es <b>ed</b>ge <b>cas</b>es; <b>teamm</b>ates <b>phr</b>ase <b>thi</b>ngs <b>differ</b>ently. <b>A</b>n **eval** = <b>reali</b>stic <b>requ</b>est <b>i</b>n, <b>jud</b>ge <b>wh</b>at <b>com</b>es <b>o</b>ut, <b>te</b>ll <b>Cla</b>ude <b>wh</b>at <b>t</b>o <b>f</b>ix. <b>N</b>o <b>co</b>de <b>nee</b>ded.
- **skill-creator** (<b>Cla</b>ude'<b>s</b> <b>bui</b>lt-<b>i</b>n <b>ski</b>ll-<b>buil</b>ding <b>hel</b>per) <b>gener</b>ates **2+ realistic prompts** <b>a</b>nd, <b>f</b>or <b>ea</b>ch, <b>a</b> **pair of outputs: with the skill and without it** (<b>base</b>line), <b>s</b>o <b>y</b>ou <b>s</b>ee <b>t</b>he <b>diffe</b>rence <b>t</b>he <b>ski</b>ll <b>mak</b>es.
- <b>Rev</b>iew <b>ea</b>ch <b>pa</b>ir: <b>wou</b>ld I <b>u</b>se <b>t</b>he <b>ski</b>ll <b>vers</b>ion? <b>I</b>f <b>n</b>ot, <b>b</b>e **specific** ("<b>skip</b>ped <b>t</b>he <b>execu</b>tive <b>summ</b>ary", <b>n</b>ot "<b>n</b>ot <b>qui</b>te <b>rig</b>ht"). <b>Sub</b>mit → <b>Cla</b>ude <b>revi</b>ses <b>t</b>he <b>ski</b>ll → <b>r</b>e-<b>r</b>un.
- **Change one thing at a time.** <b>Usua</b>lly 1–2 <b>rou</b>nds. <b>Sh</b>ip <b>b</b>ar: <b>t</b>he <b>cas</b>es <b>y</b>ou <b>ca</b>re <b>abo</b>ut <b>a</b>re **meaningfully better than baseline**, <b>a</b>nd <b>y</b>ou'<b>v</b>e **named the cases you don't handle yet**. <b>Gre</b>at <b>o</b>n <b>fir</b>st <b>pa</b>ss → <b>do</b>ne.
- <b>De</b>mo: <b>meet</b>ing-<b>rec</b>ap <b>ski</b>ll <b>chec</b>ked <b>agai</b>nst "<b>hou</b>se <b>rul</b>es" (<b>lea</b>ds <b>wi</b>th <b>decis</b>ions; <b>eve</b>ry <b>act</b>ion <b>it</b>em <b>h</b>as <b>own</b>er + <b>da</b>te; <b>op</b>en <b>quest</b>ions <b>cal</b>led <b>o</b>ut; <b>und</b>er 150 <b>wor</b>ds): <b>wi</b>th <b>ski</b>ll 4/4, <b>with</b>out 1/4.

#### CCDV-P Agent Architecture: Skills as institutional knowledge

> <b>Wri</b>te <b>a</b> <b>ski</b>ll <b>f</b>or <b>institu</b>tional <b>knowl</b>edge <b>th</b>at **must be applied consistently**; <b>d</b>on'<b>t</b> <b>wri</b>te <b>o</b>ne <b>f</b>or <b>thi</b>ngs <b>th</b>at <b>bel</b>ong <b>i</b>n CLAUDE.<b>m</b>d <b>o</b>r <b>a</b> <b>pro</b>mpt.

- <b>Prer</b>eqs: <b>no</b>ne (CLAUDE.<b>m</b>d <b>hel</b>ps). <b>Inf</b>ra: **one policy with a named owner and a written source of truth**.
- <b>Ste</b>ps: <b>pi</b>ck <b>o</b>ne <b>inconsi</b>stently <b>enfo</b>rced <b>ru</b>le (<b>secu</b>rity <b>stan</b>dard, API <b>conve</b>ntion, <b>bra</b>nd <b>ru</b>le) → <b>wri</b>te <b>i</b>t <b>a</b>s <b>a</b> <b>ski</b>ll (<b>fro</b>nt <b>mat</b>ter = <b>wh</b>en <b>i</b>t <b>trig</b>gers; <b>bo</b>dy = <b>wh</b>at <b>t</b>o <b>d</b>o), <b>fr</b>om <b>t</b>he <b>own</b>er'<b>s</b> <b>sou</b>rce → <b>p</b>ut <b>i</b>t <b>i</b>n `.claude/skills/<name>/` <b>o</b>r <b>a</b> <b>plu</b>gin → **test it triggers** <b>wi</b>th <b>differ</b>ently <b>phra</b>sed <b>requ</b>ests → <b>wh</b>en <b>pol</b>icy <b>chan</b>ges, <b>upd</b>ate <b>t</b>he <b>ski</b>ll <b>wi</b>th **owner sign-off** → <b>engin</b>eers <b>g</b>et <b>i</b>t <b>ne</b>xt <b>sess</b>ion.
- <b>Exam</b>ple `secure-api-review`: <b>gate</b>way JWT <b>o</b>n <b>eve</b>ry <b>endp</b>oint (<b>n</b>o <b>anony</b>mous <b>rou</b>tes <b>outs</b>ide `/health`); <b>vali</b>date <b>bod</b>ies <b>agai</b>nst OpenAPI, <b>rej</b>ect <b>unkn</b>own <b>fie</b>lds; <b>aud</b>it <b>eve</b>nt (<b>act</b>or, <b>act</b>ion, <b>ent</b>ity, <b>times</b>tamp) <b>o</b>n <b>sta</b>te <b>chan</b>ges; **pii-tagged fields never in logs or errors**; <b>r</b>un `scripts/check-endpoints.sh` <b>a</b>nd <b>incl</b>ude <b>out</b>put.
- **Governance:** <b>a</b> <b>ski</b>ll <b>i</b>s <b>a</b>n **advisory** <b>cont</b>rol; <b>noth</b>ing <b>for</b>ces <b>compl</b>iance. A <b>mu</b>st-<b>ho</b>ld <b>pol</b>icy <b>nee</b>ds <b>a</b> **deterministic** <b>lay</b>er: <b>a</b> **hook** <b>th</b>at <b>blo</b>cks <b>a</b>t <b>t</b>he <b>ed</b>it + <b>t</b>he <b>sa</b>me <b>che</b>ck <b>o</b>n <b>t</b>he **PR**. "<b>T</b>he <b>ski</b>ll <b>mak</b>es <b>viola</b>tions <b>ra</b>re <b>a</b>nd <b>t</b>he <b>ho</b>ok <b>mak</b>es <b>th</b>em <b>clo</b>se <b>t</b>o <b>impos</b>sible." <b>Ski</b>ll <b>invoca</b>tions <b>a</b>re <b>log</b>ged <b>i</b>n <b>sess</b>ion <b>tra</b>ces; <b>ski</b>ll <b>chan</b>ges <b>a</b>re <b>revi</b>ewed <b>li</b>ke <b>co</b>de.
- **Measure:** <b>lead</b>ing = <b>ti</b>me <b>fr</b>om <b>pol</b>icy <b>appr</b>oval <b>t</b>o <b>ski</b>ll <b>mer</b>ge; <b>lagg</b>ing = PR <b>find</b>ings <b>cit</b>ing <b>t</b>he <b>pol</b>icy (<b>sho</b>uld <b>tre</b>nd <b>t</b>o <b>ze</b>ro; <b>i</b>f <b>n</b>ot, <b>t</b>he <b>ski</b>ll <b>i</b>sn'<b>t</b> <b>trigg</b>ering <b>o</b>r <b>h</b>as <b>drif</b>ted).

**Hooks as build-time guardrails:** <b>blo</b>ck <b>edi</b>ts <b>t</b>o <b>prote</b>cted <b>pat</b>hs, <b>r</b>un <b>forma</b>tter/<b>lin</b>ter <b>aft</b>er <b>edi</b>ts, <b>ke</b>ep <b>creden</b>tials <b>o</b>ut <b>o</b>f <b>dif</b>fs, <b>ba</b>ck <b>a</b>ny <b>mu</b>st-<b>ho</b>ld <b>ski</b>ll. <b>Ke</b>ep <b>bui</b>ld <b>hoo</b>ks **fast and scoped to the changed file**; <b>hea</b>vy <b>che</b>cks (<b>fu</b>ll <b>te</b>st <b>sui</b>te) <b>a</b>t <b>com</b>mit/PR.

```json
{"hooks": {"PostToolUse": [{"matcher": "Edit|Write",
  "hooks": [{"type": "command", "command": "${CLAUDE_PROJECT_DIR}/.claude/hooks/api-policy.sh", "args": []}]}]}}
```

- <b>Emp</b>ty `args` <b>li</b>st → <b>scr</b>ipt <b>r</b>un **directly, not through a shell**.
- <b>T</b>he <b>scr</b>ipt <b>rea</b>ds `tool_input.file_path` (<b>j</b>q), <b>exi</b>ts 0 <b>f</b>or <b>n</b>on-<b>endp</b>oint <b>fil</b>es, <b>ru</b>ns <b>t</b>he <b>che</b>ck, <b>a</b>nd <b>o</b>n <b>fail</b>ure <b>pri</b>nts <b>t</b>o <b>std</b>err <b>a</b>nd **exits 2**.
- A **PostToolUse hook can't undo the edit**; <b>ex</b>it 2 <b>sho</b>ws <b>Cla</b>ude <b>t</b>he <b>mess</b>age <b>s</b>o <b>i</b>t <b>fix</b>es <b>t</b>he <b>li</b>ne.
- **Edit|Write hooks don't fire when a shell command rewrites a file** → <b>r</b>un <b>t</b>he <b>sa</b>me <b>scr</b>ipt <b>a</b>s <b>a</b> **required PR check** (<b>bra</b>nch <b>prote</b>ction).
- <b>Appr</b>oval-<b>ask</b>ing <b>hoo</b>ks <b>bel</b>ong <b>a</b>t **deploy** <b>gat</b>es, <b>n</b>ot <b>bui</b>ld (<b>a</b> <b>hum</b>an <b>pro</b>mpt <b>dur</b>ing <b>bui</b>ld <b>blo</b>cks <b>eve</b>ry <b>para</b>llel <b>sess</b>ion).

#### CCDV-P Agent Architecture: Plugins

- A **plugin** = <b>o</b>ne <b>instal</b>lable, <b>versi</b>oned <b>un</b>it <b>bund</b>ling **skills, subagents, hooks, MCP server configs**, <b>pl</b>us LSP <b>serv</b>ers, <b>backg</b>round <b>moni</b>tors, <b>the</b>mes, <b>a</b>nd <b>a</b> <b>sli</b>ce <b>o</b>f <b>sett</b>ings.
- <b>Inst</b>all: `/plugin install github@claude-plugins-official` (<b>sho</b>ws <b>deta</b>ils <b>a</b>nd <b>sco</b>pe <b>fir</b>st; <b>m</b>ay <b>pro</b>mpt `/reload-plugins`, <b>o</b>r `--force` <b>i</b>f <b>a</b> <b>rel</b>oad <b>wou</b>ld <b>r</b>e-<b>re</b>ad <b>t</b>he <b>who</b>le <b>conver</b>sation).
- <b>Te</b>am: <b>a</b>dd <b>a</b> <b>priv</b>ate **marketplace** <b>on</b>ce: `/plugin marketplace add your-org/claude-plugins` → <b>cent</b>ral <b>disco</b>very, <b>vers</b>ions, <b>upda</b>tes. <b>Bro</b>wse <b>i</b>n <b>t</b>he **Discover** <b>t</b>ab.
- **Read before you install:** <b>a</b> <b>plu</b>gin <b>ru</b>ns <b>co</b>de **with your privileges**; <b>i</b>ts <b>hoo</b>ks <b>fi</b>re <b>o</b>n <b>eve</b>ry <b>matc</b>hing <b>to</b>ol <b>ca</b>ll (<b>e</b>.g. <b>a</b> <b>St</b>op <b>ho</b>ok <b>cou</b>ld <b>ca</b>ll <b>a</b> <b>netw</b>ork <b>endp</b>oint <b>sile</b>ntly). <b>Cla</b>ude <b>Co</b>de <b>sho</b>ws <b>wh</b>at <b>i</b>t <b>inst</b>alls, <b>estim</b>ated <b>cont</b>ext <b>co</b>st, <b>a</b>nd <b>a</b> <b>warn</b>ing <b>th</b>at <b>Anthr</b>opic <b>doe</b>sn'<b>t</b> <b>cont</b>rol <b>thi</b>rd-<b>par</b>ty <b>plug</b>ins. <b>Commu</b>nity <b>market</b>place <b>list</b>ing = <b>t</b>he <b>aut</b>hor <b>submi</b>tted <b>i</b>t; <b>offi</b>cial <b>market</b>place <b>i</b>s <b>cura</b>ted <b>separ</b>ately. **Listed ≠ trusted.**
- **Components run alongside yours:** **hooks stack** (<b>plu</b>gin + <b>you</b>rs <b>bo</b>th <b>fi</b>re). <b>Ski</b>lls/<b>age</b>nts/<b>comm</b>ands <b>a</b>re **namespaced** <b>b</b>y <b>plu</b>gin <b>na</b>me. A <b>plu</b>gin `settings.json` <b>i</b>s <b>hono</b>red <b>f</b>or <b>on</b>ly **two keys**: `agent` <b>a</b>nd <b>t</b>he <b>suba</b>gent <b>sta</b>tus <b>li</b>ne. **`agent` promotes a plugin subagent to the main thread** (<b>i</b>ts <b>sys</b>tem <b>pro</b>mpt, <b>too</b>ls, <b>mod</b>el) → <b>chan</b>ges <b>defa</b>ult <b>behav</b>iour.
- **Packaging:** <b>sa</b>me `.claude` <b>sha</b>pe: <b>o</b>ne <b>fol</b>der <b>p</b>er <b>ski</b>ll, <b>o</b>ne <b>m</b>d <b>p</b>er <b>suba</b>gent <b>und</b>er `agents/`, `hooks/hooks.json` <b>a</b>nd `.mcp.json` <b>a</b>t <b>plu</b>gin <b>ro</b>ot; <b>disco</b>vered <b>b</b>y <b>conve</b>ntion. <b>Opti</b>onal <b>mani</b>fest **`.claude-plugin/plugin.json`** (<b>na</b>me, <b>vers</b>ion, <b>descri</b>ption, <b>aut</b>hor). **`name` is the only required field**; <b>i</b>t <b>names</b>paces <b>ski</b>lls <b>a</b>s **`/plugin-name:skill-name`**. <b>Vers</b>ion <b>i</b>t <b>li</b>ke <b>a</b> <b>depen</b>dency.

#### CCDV-P Agent Fleet Operations: Governing customizations

<b>Customi</b>zations <b>gove</b>rned: **skills and plugins**, **projects**, **organization instructions**. <b>Ques</b>tion: <b>h</b>ow <b>f</b>ar <b>c</b>an <b>wh</b>at <b>o</b>ne <b>mem</b>ber <b>se</b>ts <b>u</b>p <b>rea</b>ch <b>oth</b>ers? <b>Bene</b>fit = <b>sha</b>red <b>workf</b>lows; <b>ri</b>sk = **sprawl** (<b>ne</b>ar-<b>dupli</b>cates, <b>unte</b>sted <b>workf</b>lows <b>assu</b>med <b>revi</b>ewed, <b>sensi</b>tive <b>da</b>ta <b>v</b>ia <b>o</b>rg-<b>wi</b>de <b>proj</b>ects).

- A <b>plu</b>gin **can't grant a connector or capability** <b>t</b>he <b>mem</b>ber'<b>s</b> <b>gro</b>ups <b>la</b>ck.
- <b>Turn</b>ing **"Public projects" off** <b>mak</b>es <b>a</b>ll <b>pub</b>lic <b>proj</b>ects <b>priv</b>ate (<b>n</b>on-<b>add</b>ed <b>memb</b>ers <b>lo</b>se <b>acc</b>ess); <b>shar</b>ing <b>wi</b>th <b>nam</b>ed <b>peo</b>ple/<b>gro</b>ups <b>conti</b>nues; <b>gro</b>up <b>shar</b>ing <b>i</b>s <b>be</b>ta.
- **Organization instructions** = <b>alw</b>ays-<b>o</b>n <b>cont</b>ext (<b>w</b>ho <b>y</b>ou <b>a</b>re, <b>struc</b>ture, <b>to</b>ne, <b>rul</b>es <b>li</b>ke "<b>ci</b>te <b>t</b>he <b>sou</b>rce <b>docu</b>ment <b>wh</b>en <b>quot</b>ing <b>inte</b>rnal <b>mate</b>rial").
- **Capabilities:** <b>ski</b>lls <b>ne</b>ed **"Cloud code execution and file creation"** (<b>old</b>er <b>lab</b>el "<b>Co</b>de <b>execu</b>tion <b>a</b>nd <b>fi</b>le <b>crea</b>tion") **and "Skills"** <b>o</b>n; <b>a</b> <b>ski</b>ll <b>on</b>ly <b>ru</b>ns <b>i</b>f <b>t</b>he <b>capab</b>ility <b>i</b>t <b>nee</b>ds <b>i</b>s <b>o</b>n.
- **Who can create/use:** <b>ski</b>ll <b>u</b>se <b>i</b>s <b>o</b>rg-<b>wi</b>de; <b>a</b> <b>cus</b>tom <b>ro</b>le'<b>s</b> **Create skills** <b>capab</b>ility <b>cont</b>rols <b>buil</b>ding; <b>shar</b>ing <b>capabi</b>lities <b>cont</b>rol <b>shar</b>ing. A <b>plu</b>gin <b>c</b>an <b>b</b>e **assigned to a specific group**.
- **Four distribution controls:**

| <b>Cont</b>rol | <b>Behav</b>iour |
|---|---|
| <b>Own</b>er <b>provis</b>ioning | <b>Own</b>er (<b>o</b>r <b>ro</b>le <b>wi</b>th <b>Libra</b>ries = "<b>C</b>an <b>man</b>age") <b>uplo</b>ads; <b>reac</b>hes <b>ever</b>yone, <b>enab</b>led <b>b</b>y <b>defa</b>ult (<b>memb</b>ers <b>c</b>an <b>tog</b>gle <b>o</b>ff) |
| <b>Ski</b>ll <b>shar</b>ing (<b>o</b>n <b>b</b>y <b>defa</b>ult) | <b>Sha</b>re <b>wi</b>th <b>spec</b>ific <b>colle</b>agues; <b>th</b>ey <b>c</b>an <b>u</b>se, <b>n</b>ot <b>ed</b>it |
| <b>Sha</b>re <b>wi</b>th <b>gro</b>ups (<b>o</b>ff <b>b</b>y <b>defa</b>ult) | <b>Sha</b>re <b>wi</b>th <b>a</b> <b>gro</b>up <b>th</b>at <b>h</b>as "<b>Sha</b>re <b>resou</b>rces <b>wi</b>th <b>th</b>is <b>gro</b>up" <b>o</b>n |
| <b>Publi</b>shing: **Off / Requires review / Open** | <b>Sub</b>mit <b>t</b>o <b>t</b>he <b>o</b>rg <b>libr</b>ary; <b>rev</b>iew <b>b</b>y <b>a</b>n <b>Own</b>er <b>o</b>r <b>Libra</b>ries <b>mana</b>ger; **no one approves their own**; <b>defa</b>ult <b>val</b>ue <b>var</b>ies <b>b</b>y <b>o</b>rg |

- <b>Exam</b>ple <b>spl</b>it <b>post</b>ure: <b>mo</b>st <b>gro</b>ups <b>bui</b>ld <b>fre</b>ely <b>a</b>nd <b>sha</b>re <b>wit</b>hin <b>t</b>he <b>gro</b>up, <b>wid</b>er <b>spr</b>ead <b>v</b>ia <b>a</b> <b>nam</b>ed <b>revi</b>ewer; <b>a</b> <b>regul</b>ated <b>un</b>it <b>i</b>s **approve-first** (<b>enfo</b>rced <b>b</b>y <b>revi</b>ewer + <b>pol</b>icy; <b>a</b> <b>cus</b>tom <b>ro</b>le <b>c</b>an <b>swi</b>tch <b>o</b>ff <b>ski</b>ll/<b>proj</b>ect <b>shar</b>ing).

#### CCDV-P Agent Fleet Operations: Put recurring work on a schedule (Claude Tag routines)

- <b>Rout</b>ines <b>i</b>n <b>a</b> <b>Sla</b>ck <b>chan</b>nel: <b>wee</b>kly/<b>dai</b>ly <b>repo</b>rts, <b>conti</b>nuous <b>monit</b>oring, <b>regu</b>lar <b>che</b>cks.
- <b>O</b>ne <b>mess</b>age: <b>wh</b>at <b>t</b>o <b>re</b>ad, <b>wh</b>at <b>t</b>o <b>lo</b>ok <b>f</b>or, <b>wh</b>at <b>t</b>o <b>po</b>st, <b>wh</b>en, <b>t</b>he <b>for</b>mat, <b>a</b>nd **what to do when there's nothing** (<b>e</b>.g. "<b>po</b>st <b>noth</b>ing", <b>s</b>o <b>a</b>ny <b>po</b>st <b>mea</b>ns <b>act</b>ion <b>nee</b>ded).
- <b>Sha</b>pe <b>i</b>t <b>b</b>y **replying to the first post's thread**; <b>Cla</b>ude <b>appl</b>ies <b>feed</b>back <b>t</b>o <b>lat</b>er <b>ru</b>ns.
- <b>Rout</b>ines **belong to the channel**: <b>li</b>st <b>wi</b>th `@Claude what routines do you have set up in this channel?` <b>o</b>r `@Claude !scheduled`; <b>pau</b>se/<b>cha</b>nge/<b>st</b>op <b>b</b>y <b>descr</b>ibing <b>o</b>r <b>nam</b>ing <b>th</b>em. <b>Th</b>ey <b>ke</b>ep <b>runn</b>ing <b>i</b>f <b>t</b>he <b>crea</b>tor <b>lea</b>ves; <b>any</b>one <b>i</b>n <b>t</b>he <b>chan</b>nel <b>c</b>an <b>pau</b>se <b>o</b>r <b>st</b>op.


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

### From the prep courses

#### Claude Platform 101: Building with Claude Code

- <b>Cla</b>ude <b>Co</b>de = <b>age</b>nt <b>th</b>at <b>edi</b>ts <b>fil</b>es <b>a</b>nd <b>ru</b>ns <b>comm</b>ands <b>i</b>n <b>yo</b>ur <b>term</b>inal.
- <b>Bui</b>lt-<b>i</b>n **Claude API skill**: <b>au</b>to-<b>loa</b>ds <b>wh</b>en <b>i</b>t <b>dete</b>cts <b>t</b>he TS SDK, <b>o</b>r <b>inv</b>oke `/claude-api`.
- <b>Go</b>od <b>pro</b>mpt <b>nam</b>es **the file, the pattern, the end state**. <b>Cla</b>ude <b>Co</b>de <b>wri</b>tes, <b>ru</b>ns, <b>rea</b>ds <b>err</b>ors, <b>patc</b>hes.
- <b>Sha</b>pe <b>o</b>f <b>mo</b>st API <b>co</b>de: <b>def</b>ine <b>a</b> <b>to</b>ol → <b>ha</b>nd <b>t</b>o <b>a</b> <b>run</b>ner → <b>ret</b>urn <b>res</b>ult. *<b>St</b>ub <b>i</b>t, <b>dele</b>gate <b>i</b>t, <b>rev</b>iew <b>t</b>he <b>di</b>ff.*

#### Claude Code 101: What Claude Code is

- <b>Agen</b>tic <b>cod</b>ing <b>to</b>ol: <b>unders</b>tands <b>t</b>he <b>code</b>base, <b>edi</b>ts <b>fil</b>es, <b>ru</b>ns <b>comm</b>ands, <b>integ</b>rates <b>wi</b>th <b>d</b>ev <b>too</b>ls. <b>Avail</b>able <b>i</b>n <b>term</b>inal, VS <b>Co</b>de, JetBrains, <b>Cla</b>ude <b>Desk</b>top, <b>w</b>eb.
- <b>Diffe</b>rence <b>fr</b>om <b>Cla</b>ude.ai: **direct access to files, terminal and codebase**; <b>i</b>t <b>do</b>es <b>t</b>he <b>wo</b>rk <b>inst</b>ead <b>o</b>f <b>co</b>py-<b>pas</b>te.
- **Agent** = <b>soft</b>ware <b>th</b>at <b>inter</b>acts <b>wi</b>th <b>i</b>ts <b>enviro</b>nment <b>t</b>o <b>rea</b>ch <b>a</b> <b>go</b>al: <b>a</b>n LLM <b>i</b>n <b>a</b> <b>lo</b>op, <b>wi</b>th <b>too</b>ls, <b>serv</b>ices <b>o</b>r <b>oth</b>er <b>age</b>nts.
- <b>C</b>an: <b>re</b>ad/<b>expl</b>ain <b>co</b>de <b>a</b>nd <b>tra</b>ce <b>bu</b>gs; <b>ed</b>it <b>acr</b>oss <b>fil</b>es (<b>refa</b>ctor + <b>upd</b>ate <b>refer</b>ences); <b>r</b>un <b>bui</b>lds/<b>tes</b>ts/<b>inst</b>alls <b>a</b>nd <b>u</b>se <b>out</b>put; <b>sea</b>rch <b>t</b>he <b>w</b>eb.
- <b>Thr</b>ee <b>thi</b>ngs <b>t</b>o <b>reme</b>mber: **context window** (<b>i</b>t <b>sear</b>ches <b>strateg</b>ically <b>rat</b>her <b>th</b>an <b>load</b>ing <b>every</b>thing), **you control permissions**, **it can make mistakes** (<b>misr</b>ead <b>int</b>ent, <b>bu</b>gs, <b>ov</b>er-<b>engine</b>ering) → <b>st</b>ay <b>i</b>n <b>t</b>he <b>lo</b>op.

#### Claude Code 101: How Claude Code works

**Agentic loop:** <b>pro</b>mpt → <b>gat</b>her <b>cont</b>ext (<b>mod</b>el <b>retu</b>rns <b>te</b>xt <b>o</b>r <b>a</b> <b>to</b>ol <b>ca</b>ll) → <b>a</b>ct (<b>ed</b>it, <b>r</b>un) → <b>ver</b>ify <b>agai</b>nst <b>t</b>he <b>go</b>al → <b>do</b>ne, <b>o</b>r <b>lo</b>op <b>aga</b>in. <b>Y</b>ou <b>c</b>an <b>a</b>dd <b>cont</b>ext, <b>inter</b>rupt <b>o</b>r <b>ste</b>er <b>a</b>ny <b>ti</b>me.

- **Context:** <b>wh</b>en <b>fu</b>ll, <b>Cla</b>ude <b>Co</b>de **compacts** (<b>summa</b>rizes/<b>remo</b>ves) <b>automat</b>ically.
- **Tools:** <b>l</b>et <b>Cla</b>ude <b>dec</b>ide *<b>wh</b>en* <b>t</b>o <b>exec</b>ute <b>somet</b>hing; <b>cho</b>sen <b>b</b>y <b>sema</b>ntic <b>underst</b>anding.
- **Permission modes:**

| <b>Mo</b>de | <b>Behav</b>iour |
|---|---|
| <b>Man</b>ual | <b>As</b>ks <b>bef</b>ore <b>edit</b>ing <b>o</b>r <b>runn</b>ing <b>comm</b>ands, <b>exc</b>ept <b>a</b> <b>bui</b>lt-<b>i</b>n <b>re</b>ad-<b>on</b>ly <b>s</b>et (`ls`, `git status`) |
| <b>Acc</b>ept <b>edi</b>ts | <b>Au</b>to-<b>appr</b>oves <b>fi</b>le <b>edi</b>ts <b>a</b>nd <b>com</b>mon <b>files</b>ystem <b>comm</b>ands (`mkdir`, `mv`, `rm`); <b>oth</b>ers <b>a</b>sk |
| <b>Pl</b>an | <b>Rea</b>ds <b>fil</b>es <b>a</b>nd <b>ru</b>ns <b>she</b>ll <b>comm</b>ands <b>t</b>o <b>expl</b>ore; **no source edits**; <b>prod</b>uces <b>a</b> <b>pl</b>an |
| <b>Au</b>to | <b>N</b>o <b>rout</b>ine <b>prom</b>pts; <b>a</b> <b>backg</b>round **classifier** <b>scre</b>ens <b>mo</b>st <b>acti</b>ons, <b>aim</b>ed <b>a</b>t <b>bloc</b>king <b>irreve</b>rsible, <b>destru</b>ctive <b>o</b>r <b>o</b>ut-<b>o</b>f-<b>enviro</b>nment <b>acti</b>ons; <b>bloc</b>ked → <b>saf</b>er <b>appr</b>oach <b>o</b>r <b>as</b>ks |

- <b>Star</b>ting <b>mo</b>de <b>depe</b>nds <b>o</b>n <b>vers</b>ion <b>a</b>nd <b>sett</b>ings; <b>config</b>urable <b>i</b>n <b>t</b>he <b>sett</b>ings <b>fi</b>le. <b>B</b>e <b>care</b>ful <b>skip</b>ping <b>permis</b>sions.

#### Claude Code 101: Installing

- <b>Nee</b>ds **Pro, Max, Ultra, Team or Enterprise**, <b>a</b> <b>Cla</b>ude <b>Cons</b>ole <b>acco</b>unt, <b>o</b>r <b>a</b> <b>suppo</b>rted <b>clo</b>ud <b>prov</b>ider (<b>e</b>.g. <b>Ama</b>zon <b>Bedr</b>ock). <b>Fr</b>ee <b>pl</b>an <b>excl</b>uded.
- macOS/<b>Lin</b>ux/WSL: `curl -fsSL https://claude.ai/install.sh | bash`. <b>Home</b>brew: `brew install --cask claude-code` (<b>n</b>o <b>au</b>to-<b>upd</b>ate <b>b</b>y <b>defa</b>ult).
- <b>Wind</b>ows PowerShell: `irm https://claude.ai/install.ps1 | iex`; CMD: <b>down</b>load <b>a</b>nd <b>r</b>un `install.cmd`; <b>o</b>r `winget install Anthropic.ClaudeCode` (<b>n</b>o <b>au</b>to-<b>upd</b>ate <b>b</b>y <b>defa</b>ult).
- <b>R</b>un `claude` <b>i</b>n <b>t</b>he <b>proj</b>ect <b>direc</b>tory; <b>i</b>t <b>ge</b>ts <b>acc</b>ess <b>t</b>o **that directory and all subfolders**. <b>Si</b>gn <b>i</b>n <b>wi</b>th <b>a</b> <b>Cla</b>ude <b>acco</b>unt <b>o</b>r API <b>k</b>ey; <b>pi</b>ck <b>Enter</b>prise <b>i</b>f <b>yo</b>ur <b>o</b>rg <b>h</b>as <b>i</b>t.
- VS <b>Co</b>de: <b>Anthr</b>opic <b>exten</b>sion (<b>bl</b>ue <b>che</b>ck) → "<b>Cla</b>ude <b>Co</b>de: <b>Op</b>en <b>i</b>n <b>N</b>ew <b>T</b>ab". JetBrains: <b>plu</b>gin <b>ru</b>ns <b>t</b>he `claude` CLI, <b>s</b>o <b>inst</b>all CLI <b>fir</b>st. <b>Desk</b>top <b>a</b>pp: "<b>Co</b>de" <b>t</b>ab (<b>pa</b>id <b>pla</b>ns), <b>fol</b>der-<b>sco</b>ped, <b>c</b>an <b>u</b>se <b>a</b> <b>clo</b>ud <b>enviro</b>nment. <b>W</b>eb: <b>cla</b>ude.ai/<b>co</b>de, **GitHub repos only**.
- <b>Whi</b>ch: <b>term</b>inal <b>ge</b>ts <b>feat</b>ures <b>fir</b>st; IDE ≈ <b>sa</b>me; <b>Desk</b>top <b>go</b>od <b>f</b>or <b>backg</b>round <b>wo</b>rk; <b>w</b>eb <b>f</b>or <b>rem</b>ote GitHub <b>wo</b>rk.

#### Claude Code 101: Your first prompt: permission modes and Plan Mode

- **Shift+Tab** <b>cyc</b>les <b>mod</b>es (<b>man</b>ual, <b>acc</b>ept <b>edi</b>ts, <b>au</b>to, <b>pl</b>an).
- **Plan Mode:** <b>rea</b>ds <b>a</b>nd <b>ru</b>ns <b>comm</b>ands <b>t</b>o <b>rese</b>arch, <b>as</b>ks <b>clari</b>fying <b>quest</b>ions, <b>retu</b>rns <b>a</b> <b>deta</b>iled <b>execu</b>table <b>pl</b>an; <b>edi</b>ts <b>noth</b>ing. <b>U</b>se <b>f</b>or <b>comp</b>lex <b>mul</b>ti-<b>st</b>ep <b>chan</b>ges <b>a</b>nd <b>sa</b>fe <b>co</b>de <b>rev</b>iew.
- <b>Che</b>ck <b>t</b>he <b>pl</b>an <b>nam</b>es <b>t</b>he <b>fil</b>es <b>y</b>ou <b>expe</b>cted <b>bef</b>ore <b>accep</b>ting.
- <b>B</b>e <b>a</b>s <b>descri</b>ptive <b>a</b>s <b>poss</b>ible <b>i</b>n <b>prom</b>pts.

#### Claude Code 101: Explore → Plan → Code → Commit

<b>T</b>he <b>work</b>flow <b>t</b>o <b>reme</b>mber. <b>Skip</b>ping <b>stra</b>ight <b>t</b>o "<b>wri</b>te <b>co</b>de" <b>cau</b>ses <b>cou</b>rse-<b>corre</b>ction <b>lat</b>er.

- **Explore + Plan:** <b>Pl</b>an <b>Mo</b>de; <b>rev</b>iew <b>a</b>nd <b>rev</b>ise <b>t</b>he <b>pl</b>an *<b>bef</b>ore* <b>co</b>de <b>exi</b>sts (<b>chea</b>pest <b>pla</b>ce <b>t</b>o <b>corr</b>ect). <b>T</b>he **Explore subagent** <b>c</b>an <b>summa</b>rize <b>a</b> <b>code</b>base <b>with</b>out <b>pl</b>an <b>mo</b>de.
- **Code:** <b>accep</b>ting <b>t</b>he <b>pl</b>an <b>se</b>ts <b>t</b>he <b>permi</b>ssion <b>mo</b>de (<b>a</b>sk <b>p</b>er <b>ed</b>it, <b>o</b>r <b>au</b>to / <b>au</b>to-<b>acc</b>ept <b>edi</b>ts). <b>Ti</b>ps: **define success criteria**; **add tools** (<b>e</b>.g. <b>Cla</b>ude <b>i</b>n <b>Chr</b>ome <b>s</b>o <b>i</b>t <b>c</b>an <b>te</b>st UI <b>i</b>n <b>a</b> <b>brow</b>ser <b>t</b>ab); **give it a reliable test suite** (<b>bew</b>are <b>fal</b>se <b>posit</b>ives). <b>Recur</b>ring <b>iss</b>ue → <b>a</b>sk <b>Cla</b>ude <b>t</b>o <b>sa</b>ve <b>t</b>he <b>f</b>ix <b>t</b>o CLAUDE.md.
- **Commit:** <b>te</b>st <b>your</b>self, <b>th</b>en <b>r</b>un <b>a</b> **subagent code reviewer** (<b>fre</b>sh <b>cont</b>ext, <b>n</b>o <b>sess</b>ion <b>bi</b>as), <b>th</b>en <b>ha</b>ve <b>Cla</b>ude <b>wri</b>te <b>t</b>he <b>com</b>mit <b>mess</b>age <b>i</b>n <b>yo</b>ur <b>sty</b>le.

#### Claude Code 101: Context management

- <b>Every</b>thing (<b>prom</b>pts, <b>fi</b>le <b>rea</b>ds, <b>to</b>ol <b>cal</b>ls <b>a</b>nd <b>resu</b>lts) <b>cons</b>umes <b>t</b>he <b>win</b>dow. <b>Ne</b>ar <b>t</b>he <b>lim</b>it → **auto-compaction** (<b>m</b>ay <b>lo</b>se <b>det</b>ail).
- `/compact` = <b>summa</b>rize <b>s</b>o <b>f</b>ar, <b>ke</b>ep <b>goi</b>ng <b>o</b>n <b>t</b>he <b>sa</b>me <b>feat</b>ure. `/clear` = <b>wi</b>pe <b>every</b>thing; <b>u</b>se <b>f</b>or <b>a</b> **new feature** <b>t</b>o <b>avo</b>id <b>bi</b>as. `/context` = <b>si</b>ze, <b>bigg</b>est <b>categ</b>ories, <b>vis</b>ual <b>break</b>down.
- <b>Cro</b>ss-<b>sess</b>ion <b>knowl</b>edge → **CLAUDE.md**.
- <b>Sa</b>ve <b>cont</b>ext: **be specific** (<b>vag</b>ue <b>prom</b>pts <b>cau</b>se <b>mo</b>re <b>explor</b>ation = <b>mo</b>re <b>cont</b>ext); **manage MCP servers** (<b>ea</b>ch <b>loa</b>ds <b>to</b>ol <b>nam</b>es + <b>instru</b>ctions <b>b</b>y <b>defa</b>ult, <b>fu</b>ll <b>deta</b>ils <b>o</b>n <b>dem</b>and; <b>tu</b>rn <b>o</b>ff <b>unrel</b>ated <b>on</b>es); **use subagents** (<b>sepa</b>rate <b>cont</b>ext <b>win</b>dow, <b>ret</b>urn <b>on</b>ly <b>a</b> <b>summ</b>ary).

#### Claude Code 101: CLAUDE.md

- <b>Mark</b>down <b>fi</b>le <b>a</b>t <b>proj</b>ect <b>ro</b>ot, **read automatically every session** <b>a</b>nd <b>appe</b>nded <b>t</b>o <b>t</b>he <b>pro</b>mpt: <b>a</b>n <b>onboa</b>rding <b>scr</b>ipt (<b>sta</b>ck, <b>comm</b>ands, <b>co</b>de <b>sty</b>le).
- <b>I</b>f <b>the</b>re'<b>s</b> <b>n</b>o CLAUDE.<b>m</b>d <b>o</b>r CLAUDE.local.<b>m</b>d <b>i</b>n <b>t</b>he <b>work</b>ing <b>direc</b>tory <b>o</b>r <b>abo</b>ve, <b>Cla</b>ude <b>Co</b>de <b>rea</b>ds **AGENTS.md** <b>inst</b>ead <b>b</b>y <b>defa</b>ult.
- <b>Hiera</b>rchy: **project-level** (<b>re</b>po <b>ro</b>ot, <b>com</b>mit <b>i</b>t, <b>sha</b>red) <b>a</b>nd **user-level** (<b>yo</b>ur <b>con</b>fig <b>fol</b>der, <b>pers</b>onal, <b>a</b>ll <b>proj</b>ects).
- <b>Ti</b>ps: <b>sa</b>ve <b>repe</b>ated <b>correc</b>tions <b>in</b>to <b>i</b>t; <b>imp</b>ort <b>do</b>cs <b>wi</b>th `@path` (<b>e</b>.g. `See @README.md`), <b>b</b>ut <b>impo</b>rts <b>lo</b>ad <b>eve</b>ry <b>sess</b>ion, <b>s</b>o <b>on</b>ly <b>wh</b>at'<b>s</b> <b>alw</b>ays <b>nee</b>ded; **start without one** <b>t</b>o <b>s</b>ee <b>whe</b>re <b>y</b>ou <b>corr</b>ect <b>t</b>he <b>mod</b>el, <b>th</b>en `/init` <b>t</b>o <b>gene</b>rate; <b>pru</b>ne <b>lin</b>es <b>y</b>ou <b>wou</b>ldn'<b>t</b> <b>te</b>ll <b>a</b> <b>n</b>ew <b>team</b>mate.

#### Claude Code 101: Subagents

- <b>Cla</b>ude <b>deleg</b>ates <b>a</b> <b>ta</b>sk <b>t</b>o <b>a</b> <b>suba</b>gent <b>th</b>at <b>ru</b>ns **in parallel in its own isolated context window**, <b>do</b>es <b>t</b>he <b>explor</b>ation, <b>a</b>nd <b>retu</b>rns **only a summary**. <b>Kee</b>ps <b>t</b>he <b>ma</b>in <b>cont</b>ext <b>cle</b>an.
- <b>Defi</b>ned <b>a</b>s **Markdown with YAML front matter** (<b>na</b>me, <b>descri</b>ption, <b>pro</b>mpt). <b>Easi</b>est: <b>a</b>sk <b>Cla</b>ude <b>t</b>o <b>gene</b>rate <b>o</b>ne, <b>e</b>.g. <b>a</b> <b>re</b>ad-<b>on</b>ly <b>co</b>de-<b>revi</b>ewer <b>i</b>n `.claude/agents/`.
- `.claude/agents/` = <b>th</b>is <b>proj</b>ect; `~/.claude/agents/` = <b>a</b>ll <b>proj</b>ects. <b>N</b>ew <b>fol</b>der <b>crea</b>ted <b>m</b>id-<b>sess</b>ion → <b>rest</b>art <b>t</b>o <b>lo</b>ad.
- <b>T</b>he <b>descri</b>ption <b>tel</b>ls <b>Cla</b>ude **when** <b>t</b>o <b>ca</b>ll <b>i</b>t.
- <b>Ext</b>ras: **persistent memory** <b>acr</b>oss <b>convers</b>ations; **preload skills** <b>v</b>ia <b>a</b> `skills` <b>k</b>ey (<b>unl</b>ike <b>t</b>he <b>ma</b>in <b>conver</b>sation, <b>t</b>he **whole** <b>ski</b>ll <b>loa</b>ds <b>in</b>to <b>t</b>he <b>suba</b>gent'<b>s</b> <b>cont</b>ext).

#### Claude Code 101: Skills (Claude Code)

- <b>Mos</b>tly <b>a</b> <b>vid</b>eo <b>les</b>son. <b>Upd</b>ate <b>not</b>ed <b>o</b>n <b>t</b>he <b>pa</b>ge: **custom slash commands have been merged into skills.** `/name` <b>ru</b>ns <b>a</b> <b>ski</b>ll <b>o</b>r <b>cus</b>tom <b>comm</b>and, <b>a</b>nd <b>Cla</b>ude <b>c</b>an <b>al</b>so <b>r</b>un <b>eit</b>her <b>its</b>elf <b>wh</b>en <b>i</b>t <b>recog</b>nizes <b>t</b>he <b>situa</b>tion. <b>A</b>dd `disable-model-invocation: true` <b>t</b>o <b>t</b>he <b>fro</b>nt <b>mat</b>ter <b>t</b>o <b>st</b>op <b>autom</b>atic <b>invoc</b>ation.

#### Claude Code 101: MCP in Claude Code

- MCP = <b>op</b>en <b>stan</b>dard <b>conne</b>cting <b>Cla</b>ude <b>Co</b>de <b>t</b>o <b>exte</b>rnal <b>too</b>ls/<b>da</b>ta (<b>e</b>.g. <b>Lin</b>ear <b>iss</b>ues, Context7 <b>do</b>cs <b>ser</b>ver).
- `claude mcp add`. <b>T</b>wo <b>typ</b>es: **HTTP** (<b>rem</b>ote, <b>prov</b>ider-<b>hos</b>ted) <b>a</b>nd **stdio** (<b>loc</b>al <b>proc</b>ess).
- `/mcp` <b>ins</b>ide <b>a</b> <b>sess</b>ion: <b>s</b>ee <b>conne</b>cted <b>serv</b>ers, <b>sta</b>tus, <b>disa</b>ble.
- <b>Sco</b>pes: **Local** (<b>th</b>is <b>proj</b>ect, <b>ju</b>st <b>y</b>ou), **User** (<b>a</b>ll <b>yo</b>ur <b>proj</b>ects), **Project** (`.mcp.json` <b>chec</b>ked <b>in</b>to <b>t</b>he <b>re</b>po; <b>who</b>le <b>te</b>am <b>ge</b>ts <b>t</b>he <b>sa</b>me <b>serv</b>ers).
- <b>Cont</b>ext <b>co</b>st: <b>ea</b>ch <b>ser</b>ver <b>ad</b>ds <b>to</b>ol <b>nam</b>es + <b>instru</b>ctions <b>ev</b>en <b>wh</b>en <b>id</b>le → <b>disa</b>ble <b>unu</b>sed <b>on</b>es. A **CLI equivalent** (`gh`, `aws`) <b>i</b>s <b>mo</b>re <b>cont</b>ext-<b>effic</b>ient. <b>Pa</b>ir <b>a</b> <b>ser</b>ver <b>wi</b>th <b>a</b> **Skill** <b>th</b>at <b>teac</b>hes <b>go</b>od <b>u</b>se. **Tool search is on by default**: <b>fu</b>ll <b>to</b>ol <b>defini</b>tions <b>st</b>ay <b>o</b>ut <b>o</b>f <b>cont</b>ext <b>unt</b>il <b>nee</b>ded.

#### Claude Code 101: Hooks

- <b>R</b>un <b>comm</b>ands <b>a</b>t <b>lifec</b>ycle <b>poi</b>nts. **Deterministic: they always run** (<b>v</b>s CLAUDE.<b>m</b>d <b>instru</b>ctions, <b>whi</b>ch <b>Cla</b>ude <b>usua</b>lly <b>foll</b>ows).
- <b>Us</b>es: <b>au</b>to-<b>for</b>mat <b>aft</b>er <b>edi</b>ts, <b>l</b>og <b>comm</b>ands <b>f</b>or <b>compl</b>iance, <b>blo</b>ck <b>dange</b>rous <b>o</b>ps (<b>e</b>.g. <b>produ</b>ction <b>fil</b>es), <b>not</b>ify <b>wh</b>en <b>do</b>ne.
- <b>Confi</b>gured <b>i</b>n `settings.json`: <b>eve</b>nt + <b>opti</b>onal **matcher** (<b>to</b>ol <b>nam</b>es) + <b>comm</b>and. `/hooks` <b>sho</b>ws <b>a</b> <b>re</b>ad-<b>on</b>ly <b>li</b>st.
- <b>Com</b>mon <b>eve</b>nts: **PreToolUse**, **PostToolUse**, **UserPromptSubmit**, **Stop**, **Notification** (<b>ma</b>ny <b>mo</b>re <b>exi</b>st).
- <b>Exam</b>ple: PostToolUse, <b>matc</b>her `"Edit|Write"`, <b>r</b>un <b>Pret</b>tier <b>o</b>n `tool_input.file_path` (<b>v</b>ia `jq`). <b>Edi</b>ts <b>ma</b>de <b>b</b>y <b>she</b>ll <b>comm</b>ands (<b>e</b>.g. `sed`) <b>d</b>on'<b>t</b> <b>trig</b>ger <b>i</b>t.
- **PreToolUse can block.** <b>Ho</b>ok <b>ge</b>ts <b>to</b>ol <b>na</b>me + <b>inp</b>ut <b>a</b>s JSON <b>o</b>n <b>std</b>in. <b>Ex</b>it **0** = <b>proc</b>eed; <b>ex</b>it **2** = **block**, <b>std</b>err <b>f</b>ed <b>ba</b>ck <b>t</b>o <b>Cla</b>ude; <b>a</b>ny <b>oth</b>er <b>co</b>de = <b>n</b>on-<b>bloc</b>king <b>err</b>or <b>sho</b>wn <b>t</b>o <b>y</b>ou.
- <b>Enfo</b>rce <b>ha</b>rd <b>rul</b>es: <b>blo</b>ck <b>wri</b>tes <b>t</b>o <b>pr</b>od <b>con</b>fig, `rm -rf`, <b>comm</b>its <b>t</b>o <b>ma</b>in.
- `.claude/settings.json` = <b>proj</b>ect-<b>lev</b>el, <b>com</b>mit <b>f</b>or <b>t</b>he <b>te</b>am; <b>u</b>se `$CLAUDE_PROJECT_DIR` <b>t</b>o <b>refer</b>ence <b>proj</b>ect <b>scri</b>pts.
- <b>Ru</b>le: *<b>i</b>f <b>i</b>t <b>mu</b>st <b>hap</b>pen <b>eve</b>ry <b>ti</b>me <b>with</b>out <b>fa</b>il, <b>p</b>ut <b>i</b>t <b>i</b>n <b>a</b> <b>ho</b>ok, <b>n</b>ot <b>a</b> <b>pro</b>mpt.*

#### Claude Code 101: Quiz

7 <b>quest</b>ions; <b>n</b>ot <b>capt</b>ured (<b>star</b>ting <b>i</b>t <b>wou</b>ld <b>beg</b>in <b>a</b>n <b>atte</b>mpt).

#### Product Foundations: What Claude Code is and how it behaves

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

#### Deployment Architecture: Corporate proxy configuration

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

#### Deployment Architecture: LLM gateway pattern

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

#### CCDV-P Runtime Guardrails: Hooks (deep dive)

CLAUDE.<b>m</b>d <b>i</b>s <b>a</b> **request**; <b>a</b> <b>ho</b>ok <b>i</b>s <b>a</b> **guarantee** ("<b>Cla</b>ude <b>c</b>an'<b>t</b> <b>sk</b>ip <b>i</b>t"). ~**30 hook events** <b>exi</b>st; <b>t</b>he <b>on</b>es <b>th</b>at <b>mat</b>ter:

| <b>Eve</b>nt | <b>U</b>se |
|---|---|
| **PreToolUse** | <b>Enforc</b>ement <b>primi</b>tive; <b>c</b>an <b>st</b>op <b>a</b> <b>ca</b>ll <b>bef</b>ore <b>i</b>t <b>ru</b>ns |
| **PostToolUse** | <b>Aft</b>er <b>a</b> <b>succe</b>ssful <b>ca</b>ll: <b>for</b>mat, <b>li</b>nt |
| **Stop** / **SubagentStop** | <b>Ref</b>use <b>t</b>o <b>e</b>nd <b>t</b>he <b>tu</b>rn <b>unt</b>il <b>a</b> <b>condi</b>tion <b>hol</b>ds |
| **PreCompact** / **PostCompact** | <b>Aro</b>und <b>compa</b>ction |
| **InstructionsLoaded** | <b>Wh</b>en CLAUDE.md/<b>ru</b>le <b>fil</b>es <b>lo</b>ad (<b>aud</b>it <b>wh</b>at <b>reac</b>hed <b>cont</b>ext) |
| **SessionStart** | <b>Pri</b>me <b>t</b>he <b>enviro</b>nment; `startup` <b>sou</b>rce = <b>fre</b>sh <b>sta</b>rts <b>on</b>ly |

- **Gotcha:** <b>t</b>o <b>r</b>e-<b>inj</b>ect <b>cont</b>ext <b>aft</b>er <b>compa</b>ction <b>u</b>se **SessionStart with the `compact` matcher**, <b>n</b>ot PostCompact (<b>on</b>ly SessionStart'<b>s</b> <b>out</b>put <b>ge</b>ts <b>ba</b>ck <b>in</b>to <b>t</b>he <b>conver</b>sation).
- **PreToolUse JSON decision** (<b>pri</b>nt JSON, <b>ex</b>it 0): `hookSpecificOutput.permissionDecision` = **`allow` | `deny` | `ask`** (<b>pl</b>us `defer`, <b>on</b>ly <b>f</b>or <b>n</b>on-<b>intera</b>ctive `-p` <b>ru</b>ns <b>whe</b>re <b>a</b> <b>cal</b>ler <b>pau</b>ses <b>a</b>nd <b>resu</b>mes <b>t</b>he <b>to</b>ol); `permissionDecisionReason`; **`updatedInput`** <b>rewr</b>ites <b>t</b>he <b>ca</b>ll (<b>e</b>.g. <b>red</b>act <b>a</b> `sk_live_` <b>sec</b>ret <b>a</b>nd <b>sti</b>ll <b>r</b>un <b>i</b>t). `updatedInput` **replaces the whole input object**: <b>ec</b>ho <b>uncha</b>nged <b>fie</b>lds.
- **Exit codes:** **0** = <b>succ</b>ess (JSON <b>o</b>n <b>std</b>out <b>par</b>sed; <b>pla</b>in <b>te</b>xt <b>igno</b>red <b>exc</b>ept <b>o</b>n **SessionStart, UserPromptSubmit, UserPromptExpansion**, <b>whe</b>re <b>i</b>t'<b>s</b> <b>add</b>ed <b>t</b>o <b>cont</b>ext). **2** = <b>bloc</b>king <b>err</b>or, <b>std</b>err <b>f</b>ed <b>t</b>o <b>Cla</b>ude. **Anything else (including 1) = non-blocking**: <b>log</b>ged, <b>Cla</b>ude <b>carr</b>ies <b>o</b>n. **Exit 1 does not block.**
- <b>Ex</b>it 2 <b>c</b>an <b>blo</b>ck **Stop** (<b>te</b>ll <b>Cla</b>ude <b>i</b>t'<b>s</b> <b>n</b>ot <b>do</b>ne). **PostToolUse is too late to stop the call** <b>b</b>ut <b>c</b>an <b>fe</b>ed <b>te</b>xt <b>ba</b>ck. **Notification and SessionStart ignore blocking.**
- <b>Matc</b>her <b>pic</b>ks <b>t</b>he <b>to</b>ol; <b>a</b>n <b>opti</b>onal **`if`** <b>cla</b>use <b>narr</b>ows <b>t</b>o <b>a</b> <b>spec</b>ific <b>comm</b>and.
- <b>Patt</b>erns: <b>gua</b>rd <b>too</b>ls (PreToolUse), <b>ga</b>te <b>t</b>he <b>tu</b>rn (<b>St</b>op), <b>pres</b>erve <b>sta</b>te <b>acr</b>oss <b>compa</b>ction (SessionStart `compact` <b>prin</b>ting <b>a</b> <b>summ</b>ary <b>o</b>f <b>work</b>ing <b>fil</b>es).

#### CCDV-P Runtime Guardrails: Hooks as approval gates + regulated managed settings

<b>Hoo</b>ks <b>c</b>an **allow, ask, or block**; <b>wh</b>en <b>t</b>he <b>appr</b>over <b>i</b>s <b>some</b>one <b>el</b>se (<b>rele</b>ase <b>mana</b>ger), <b>t</b>he <b>ho</b>ok <b>che</b>cks <b>f</b>or <b>the</b>ir **recorded approval** <b>a</b>nd <b>blo</b>cks <b>unt</b>il <b>i</b>t <b>exi</b>sts. <b>N</b>ot <b>dep</b>loy-<b>spec</b>ific: <b>e</b>.g. <b>blo</b>ck <b>edi</b>ts <b>t</b>o <b>migra</b>tions/<b>inf</b>ra <b>with</b>out <b>a</b> <b>cha</b>nge <b>tic</b>ket (<b>bui</b>ld), <b>st</b>op <b>edi</b>ts <b>t</b>o <b>te</b>st <b>fil</b>es <b>dur</b>ing <b>a</b> <b>f</b>ix <b>ta</b>sk (<b>te</b>st).

- <b>Ste</b>ps: <b>leade</b>rship + <b>cha</b>nge <b>manag</b>ement + <b>compl</b>iance <b>li</b>st <b>t</b>he <b>hum</b>an <b>gat</b>es <b>th</b>at <b>mu</b>st <b>surv</b>ive → <b>plat</b>form <b>engi</b>neer <b>wri</b>tes <b>ea</b>ch <b>a</b>s <b>a</b> <b>ho</b>ok → **team hooks in `.claude/settings.json`**, **non-negotiable hooks in managed settings** (<b>engin</b>eers <b>c</b>an'<b>t</b> <b>disa</b>ble) → **a block explains itself** (<b>rea</b>son + <b>rou</b>te <b>t</b>o <b>appr</b>oval).
- <b>Exam</b>ple <b>matc</b>her **`mcp__deploy-.*__release`** (regex across servers), `args: []` to run without a shell. `release-gate.sh`: dev → allow; staging → allow if `GITHUB_REF` is main (pipeline), else **<b>a</b>sk**; prod → require `CHG-<n>` ticket + commit-hash version, look up the ticket via the change system CLI, **<b>all</b>ow <b>on</b>ly <b>i</b>f <b>appr</b>oved <b>f</b>or <b>th</b>at <b>vers</b>ion**, <b>el</b>se <b>de</b>ny <b>wi</b>th <b>t</b>he <b>rou</b>te; <b>unkn</b>own <b>to</b>ol → <b>de</b>ny.
- **Non-interactive runs can't answer `ask` → denied** (<b>hen</b>ce <b>stag</b>ing <b>all</b>ows <b>fr</b>om <b>ma</b>in, <b>whe</b>re <b>t</b>he <b>mer</b>ge <b>i</b>s <b>t</b>he <b>appr</b>oval).
- **`ask` reason is shown to the person; `deny` reason is shown to Claude** → <b>p</b>ut <b>t</b>he <b>appr</b>oval <b>rou</b>te <b>i</b>n <b>de</b>ny <b>mess</b>ages.
- <b>T</b>he <b>ga</b>te <b>rel</b>ies <b>o</b>n <b>t</b>he <b>age</b>nt <b>hav</b>ing **no write access to the records it reads**. <b>Limit</b>ation: <b>a</b>n <b>engi</b>neer <b>cou</b>ld <b>fa</b>ke `GITHUB_REF` <b>i</b>n <b>the</b>ir <b>o</b>wn <b>sess</b>ion (<b>on</b>ly <b>ski</b>ps <b>the</b>ir <b>o</b>wn <b>pro</b>mpt).
- <b>Gover</b>nance: <b>enfo</b>rced <b>eve</b>ry <b>ti</b>me <b>f</b>or <b>ever</b>yone; <b>all</b>ow/<b>blo</b>ck <b>decis</b>ions <b>log</b>ged <b>wi</b>th <b>times</b>tamps; <b>t</b>he <b>ga</b>te <b>defi</b>nes <b>wh</b>at <b>cou</b>nts <b>a</b>s <b>appr</b>oval.

**Managed settings for a regulated enterprise** (<b>depl</b>oyed <b>v</b>ia MDM <b>o</b>r <b>adm</b>in <b>cons</b>ole; <b>engin</b>eers <b>c</b>an'<b>t</b> <b>over</b>ride):

| <b>Sett</b>ing | <b>Cont</b>rol |
|---|---|
| `permissions.deny`: `Read(.env*)`, `Read(./secrets/**)`, `WebFetch`, `Bash(curl *)`, `Bash(wget *)` | <b>Secr</b>ets <b>o</b>ut <b>o</b>f <b>cont</b>ext; <b>n</b>o <b>to</b>ol-<b>lev</b>el <b>egr</b>ess |
| `permissions.allow`: `Bash(git *)`, `make build/test/lint` | <b>P</b>re-<b>appr</b>ove <b>t</b>he <b>sa</b>fe <b>inn</b>er <b>lo</b>op (<b>avo</b>id <b>pro</b>mpt <b>fati</b>gue) |
| `disableBypassPermissionsMode: "disable"` + `allowManagedPermissionRulesOnly: true` | <b>N</b>o <b>engi</b>neer, <b>proj</b>ect <b>fi</b>le <b>o</b>r <b>fl</b>ag <b>c</b>an <b>wid</b>en <b>rul</b>es |
| `sandbox.enabled`, **`failIfUnavailable`**, **`allowUnsandboxedCommands: false`**, `network.allowedDomains` | OS-<b>lev</b>el <b>egr</b>ess <b>allow</b>list (<b>a</b> <b>to</b>ol <b>de</b>ny <b>o</b>n WebFetch <b>doe</b>sn'<b>t</b> <b>st</b>op <b>a</b> <b>she</b>ll <b>comm</b>and); <b>ref</b>use <b>t</b>o <b>sta</b>rt <b>with</b>out <b>sand</b>box; <b>n</b>o <b>ret</b>ry <b>outs</b>ide <b>sand</b>box |
| `sandbox.credentials` (<b>de</b>ny `~/.ssh`, `~/.aws/credentials`; <b>str</b>ip `GITHUB_TOKEN`) | <b>She</b>ll <b>comm</b>ands <b>cou</b>ld <b>other</b>wise <b>re</b>ad <b>the</b>se; `permissions.deny` <b>on</b>ly <b>gove</b>rns <b>Cla</b>ude'<b>s</b> <b>fi</b>le <b>too</b>ls |
| **`allowManagedHooksOnly`** | <b>On</b>ly <b>mana</b>ged <b>hoo</b>ks <b>r</b>un (<b>proj</b>ect/<b>us</b>er <b>hoo</b>ks <b>bloc</b>ked, <b>s</b>o <b>p</b>ut <b>t</b>he <b>rele</b>ase <b>ga</b>te <b>i</b>n <b>t</b>he <b>mana</b>ged <b>fi</b>le) |
| `disableSideloadFlags` + `strictKnownMarketplaces` | <b>Every</b>thing <b>insta</b>lled <b>ca</b>me <b>v</b>ia <b>t</b>he <b>appr</b>oved <b>market</b>place; <b>p</b>er-<b>r</b>un <b>side</b>load <b>fla</b>gs <b>reje</b>cted |
| `allowManagedMcpServersOnly` | <b>To</b>ol <b>surf</b>ace = <b>plat</b>form-<b>own</b>ed <b>allow</b>list |
| `requiredMinimumVersion` | <b>Ref</b>use <b>t</b>o <b>sta</b>rt <b>bel</b>ow <b>t</b>he <b>asse</b>ssed <b>vers</b>ion |

<b>Meas</b>ure: <b>lead</b>ing = <b>wa</b>it <b>ti</b>me <b>p</b>er <b>ga</b>te (<b>ho</b>ok <b>decis</b>ions <b>i</b>n OTel <b>wi</b>th <b>times</b>tamps); <b>lagg</b>ing = <b>ga</b>te <b>viola</b>tions <b>reac</b>hing <b>produ</b>ction <b>bef</b>ore <b>v</b>s <b>aft</b>er.

#### CCDV-P Runtime Guardrails: Permission modes (all six)

| <b>Mo</b>de | <b>Behav</b>iour |
|---|---|
| <b>Man</b>ual | <b>Rea</b>ds <b>on</b>ly <b>with</b>out <b>promp</b>ting; <b>every</b>thing <b>el</b>se <b>as</b>ks |
| <b>Acc</b>ept <b>edi</b>ts | <b>Rea</b>ds, <b>fi</b>le <b>edi</b>ts, <b>com</b>mon <b>files</b>ystem <b>ba</b>sh <b>with</b>out <b>ask</b>ing |
| <b>Pl</b>an | <b>Rese</b>arch <b>a</b>nd <b>prop</b>ose, <b>n</b>o <b>edi</b>ts; <b>wi</b>th <b>au</b>to <b>avail</b>able, <b>t</b>he <b>class</b>ifier <b>le</b>ts <b>appr</b>oved <b>explor</b>ation <b>comm</b>ands <b>r</b>un |
| **Auto** | <b>Acce</b>pts <b>every</b>thing; <b>a</b> **separate classifier model** <b>revi</b>ews <b>mo</b>st <b>acti</b>ons <b>fir</b>st |
| **Don't ask** (`dontAsk`) | <b>Fi</b>le <b>rea</b>ds <b>i</b>n <b>work</b>ing <b>di</b>rs + <b>p</b>re-<b>appr</b>oved <b>too</b>ls; **anything that would prompt is auto-denied**. <b>F</b>or CI, <b>sched</b>uled <b>jo</b>bs, <b>overn</b>ight <b>batc</b>hes |
| **Bypass permissions** | <b>Ski</b>ps <b>a</b>ll <b>che</b>cks (= `--dangerously-skip-permissions`); **only in isolated containers/VMs** |

- <b>Shi</b>ft+<b>T</b>ab <b>cyc</b>les <b>man</b>ual, <b>acc</b>ept <b>edi</b>ts, <b>pl</b>an, <b>au</b>to.
- <b>Au</b>to <b>class</b>ifier **guards intent**: <b>blo</b>cks <b>pr</b>od <b>depl</b>oys/<b>migra</b>tions, <b>for</b>ce <b>pus</b>hes, <b>pip</b>ing <b>downl</b>oads <b>in</b>to <b>a</b> <b>she</b>ll, <b>send</b>ing <b>sensi</b>tive <b>da</b>ta <b>exter</b>nally, <b>irreve</b>rsibly <b>dele</b>ting <b>p</b>re-<b>exis</b>ting <b>fil</b>es; <b>all</b>ows <b>loc</b>al <b>edi</b>ts, <b>lo</b>ck-<b>fi</b>le <b>inst</b>alls, <b>re</b>ad-<b>on</b>ly <b>requ</b>ests, <b>push</b>ing <b>t</b>o <b>yo</b>ur <b>o</b>wn <b>bra</b>nch.
- <b>I</b>t **doesn't check correctness** → <b>pa</b>ir <b>au</b>to <b>wi</b>th <b>a</b> **Stop hook that runs tests** (<b>int</b>ent <b>bef</b>ore, <b>correc</b>tness <b>aft</b>er).

#### CCDV-P Runtime Guardrails: Verifying unsupervised runs

**Verify in proportion to how little you watched.**
- <b>Ke</b>ep <b>unatt</b>ended <b>ru</b>ns <b>i</b>n **auto, not bypass** (<b>class</b>ifier <b>sti</b>ll <b>scre</b>ens <b>dan</b>ger, <b>b</b>ut <b>nev</b>er <b>jud</b>ges <b>correc</b>tness).
- **Start with the diff, not the summary**: `/code-review`, <b>th</b>en `git diff`; <b>pl</b>an <b>fil</b>es <b>fir</b>st, <b>th</b>en <b>anyt</b>hing <b>outs</b>ide <b>t</b>he <b>pl</b>an.
- **Tests as a gate, not a promise**: <b>St</b>op <b>ho</b>ok <b>ru</b>ns <b>tes</b>ts <b>a</b>nd <b>refu</b>ses <b>t</b>o <b>e</b>nd <b>o</b>n <b>fail</b>ure; PostToolUse <b>lin</b>ts/<b>ty</b>pe-<b>che</b>cks <b>ea</b>ch <b>ed</b>it; **exit 2** <b>fee</b>ds <b>fail</b>ures <b>ba</b>ck <b>s</b>o <b>Cla</b>ude <b>fix</b>es <b>th</b>em.
- <b>Ver</b>ify **headless runs by JSON result and exit code**.
- **Cold second opinion**: <b>fre</b>sh <b>sess</b>ion/<b>suba</b>gent <b>revi</b>ews <b>wi</b>th <b>n</b>o <b>mem</b>ory <b>o</b>f <b>h</b>ow <b>i</b>t <b>w</b>as <b>bui</b>lt.

#### CCDV-P Agent Fleet Operations: Scheduled tasks and headless

<b>Spec</b>trum <b>fr</b>om <b>lea</b>st <b>t</b>o <b>mo</b>st <b>y</b>ou <b>bui</b>ld: **cloud scheduled tasks → headless `-p` → `--bare` → Agent SDK.**

- **Cloud scheduled task** (<b>form</b>erly *<b>rout</b>ines*): <b>pro</b>mpt + <b>re</b>po + <b>conne</b>ctors + <b>trig</b>ger, <b>o</b>n **Anthropic's infrastructure**. <b>Trig</b>gers: **cron**, **HTTP POST** <b>t</b>o <b>i</b>ts <b>endp</b>oint, **GitHub event**. <b>Cre</b>ate <b>a</b>t <b>cla</b>ude.ai/<b>co</b>de/<b>rout</b>ines <b>o</b>r `/schedule daily dependency audit at 9am`.
- <b>Lim</b>its: **research preview**; <b>recur</b>ring <b>sche</b>dule **at most hourly**; <b>ru</b>ns <b>sta</b>rt <b>fr</b>om <b>a</b> **fresh clone of the default branch** <b>a</b>nd <b>pu</b>sh <b>t</b>o <b>a</b> **`claude/` branch** <b>unl</b>ess <b>t</b>he <b>pro</b>mpt <b>nam</b>es <b>anot</b>her (PR-<b>trigg</b>ered <b>ru</b>ns <b>sta</b>rt <b>fr</b>om <b>t</b>he PR <b>he</b>ad <b>i</b>f <b>i</b>t'<b>s</b> <b>t</b>he <b>fir</b>st <b>re</b>po); <b>cont</b>rol <b>pu</b>sh <b>targ</b>ets <b>wi</b>th GitHub <b>bra</b>nch <b>prote</b>ction/<b>rule</b>sets (<b>rul</b>es <b>yo</b>ur <b>conne</b>cted <b>acc</b>ess <b>c</b>an <b>byp</b>ass <b>w</b>on'<b>t</b> <b>blo</b>ck).
- **Headless / non-interactive:** `claude -p "..."` <b>rea</b>ds <b>std</b>in, <b>wri</b>tes <b>std</b>out. <b>Loa</b>ds <b>t</b>he <b>sa</b>me <b>cont</b>ext <b>a</b>s <b>intera</b>ctive (<b>hoo</b>ks, <b>ski</b>lls, <b>plug</b>ins, MCP, CLAUDE.md) <b>unl</b>ess `--bare`.
- **Structured output:** `--output-format json --json-schema '<schema>'` → <b>obj</b>ect <b>i</b>n **`structured_output`** (`jq '.structured_output.functions'`).
- **Multi-step:** <b>capt</b>ure `session_id` <b>fr</b>om JSON <b>a</b>nd `claude --resume <id>` <b>lat</b>er (<b>pl</b>an, <b>th</b>en <b>exec</b>ute).
- **`--bare`**: <b>ski</b>ps <b>au</b>to-<b>disco</b>very <b>o</b>f <b>hoo</b>ks, <b>ski</b>lls, <b>plug</b>ins, MCP, CLAUDE.md; <b>on</b>ly <b>Ba</b>sh/<b>re</b>ad/<b>ed</b>it + <b>wh</b>at <b>y</b>ou <b>pa</b>ss (`--settings`, `--mcp-config`); <b>fas</b>ter <b>a</b>nd <b>ident</b>ical <b>o</b>n <b>eve</b>ry <b>mach</b>ine; **no subscription login → set `ANTHROPIC_API_KEY`**.
- **Agent SDK** (TS/<b>Pyt</b>hon): `query` <b>wi</b>th <b>pro</b>mpt + <b>opti</b>ons (`allowedTools`, <b>sys</b>tem <b>pro</b>mpt, <b>permi</b>ssion <b>mo</b>de); <b>iter</b>ate <b>stre</b>amed <b>mess</b>ages; <b>sa</b>me <b>eng</b>ine <b>ins</b>ide <b>yo</b>ur <b>prod</b>uct.

#### CCDV-P Agent Fleet Operations: Steering long sessions

- **Scope first with plan mode**; <b>actu</b>ally <b>re</b>ad <b>a</b>nd <b>iter</b>ate <b>t</b>he <b>pl</b>an.
- **Directed compaction:** `/compact Focus on the --version flag implementation` (<b>te</b>xt <b>aft</b>er <b>t</b>he <b>comm</b>and <b>sha</b>pes <b>wh</b>at <b>surv</b>ives).
- **Rewind** (<b>E</b>sc <b>twi</b>ce <b>o</b>n <b>emp</b>ty <b>pro</b>mpt; <b>eve</b>ry <b>us</b>er <b>pro</b>mpt <b>i</b>s <b>a</b> <b>check</b>point): <b>rest</b>ore <b>co</b>de <b>a</b>nd <b>conver</b>sation / <b>conver</b>sation <b>on</b>ly / <b>co</b>de <b>on</b>ly / **summarize from here** (<b>comp</b>ress <b>a</b> <b>si</b>de <b>conver</b>sation <b>aft</b>er <b>t</b>he <b>check</b>point) / **summarize up to here** (<b>comp</b>ress <b>a</b> <b>lo</b>ng <b>set</b>up <b>bef</b>ore <b>i</b>t).
- **`/goal <condition>`**: <b>Cla</b>ude <b>kee</b>ps <b>work</b>ing <b>acr</b>oss <b>tur</b>ns <b>unt</b>il <b>a</b> <b>fa</b>st <b>evalu</b>ator <b>conf</b>irms <b>t</b>he <b>condi</b>tion; `/goal clear` <b>canc</b>els. <b>T</b>he <b>evalu</b>ator **reads only the transcript**, <b>s</b>o <b>t</b>he <b>condi</b>tion <b>mu</b>st <b>b</b>e <b>visi</b>ble <b>i</b>n <b>out</b>put (<b>e</b>.g. <b>te</b>st <b>resu</b>lts).
- **Loop**: <b>ru</b>ns <b>a</b> <b>pro</b>mpt <b>o</b>n <b>a</b> <b>fix</b>ed <b>o</b>r <b>se</b>lf-<b>pac</b>ed <b>inte</b>rval (<b>po</b>ll CI/<b>depl</b>oys). <b>E</b>sc <b>sto</b>ps <b>a</b> <b>se</b>lf-<b>pac</b>ed <b>lo</b>op <b>whi</b>le <b>wait</b>ing; <b>fix</b>ed-<b>inte</b>rval <b>loo</b>ps <b>r</b>un <b>unt</b>il <b>cance</b>lled <b>o</b>r **7 days**.
- **Worktrees** <b>f</b>or <b>para</b>llel <b>age</b>nts; <b>cle</b>an <b>workt</b>rees <b>au</b>to-<b>remo</b>ved <b>o</b>n <b>ex</b>it; **`.worktreeinclude`** <b>lis</b>ts <b>g</b>it-<b>igno</b>red <b>fil</b>es (<b>e</b>.g. `.env`) <b>t</b>o <b>co</b>py <b>in</b>to <b>ea</b>ch <b>work</b>tree.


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

### From the prep courses

#### AI Fluency for Builders: Discernment for code: the five lenses

| <b>Le</b>ns | <b>Ques</b>tion | <b>Pa</b>ss <b>loo</b>ks <b>li</b>ke | <b>Com</b>mon AI <b>fail</b>ure |
|---|---|---|---|
| 1 <b>Funct</b>ional <b>integ</b>rity | <b>Do</b>es <b>i</b>t <b>wo</b>rk? | <b>Corr</b>ect <b>out</b>put <b>o</b>n <b>re</b>al <b>inp</b>uts, <b>n</b>ot <b>ju</b>st <b>te</b>st <b>da</b>ta | <b>Pas</b>ses <b>un</b>it <b>tes</b>ts, <b>bre</b>aks <b>o</b>n <b>re</b>al <b>da</b>ta <b>t</b>he <b>pro</b>mpt <b>nev</b>er <b>cove</b>red |
| 2 <b>Produ</b>ction <b>readi</b>ness | <b>Do</b>es <b>i</b>t <b>wo</b>rk <b>we</b>ll? | <b>Hand</b>les <b>concu</b>rrent <b>use</b>rs <b>with</b>out <b>rac</b>es | <b>Fi</b>ne <b>i</b>n <b>d</b>ev, <b>bre</b>aks <b>und</b>er <b>lo</b>ad <b>o</b>r <b>re</b>al <b>inf</b>ra |
| 3 <b>Prob</b>lem <b>f</b>it | <b>I</b>s <b>i</b>t <b>t</b>he <b>rig</b>ht <b>thi</b>ng? | <b>Sol</b>ves <b>t</b>he <b>act</b>ual <b>ne</b>ed, <b>n</b>ot <b>ju</b>st <b>t</b>he <b>lite</b>ral <b>sp</b>ec | <b>Feat</b>ure-<b>comp</b>lete <b>b</b>ut <b>mis</b>ses <b>t</b>he <b>under</b>lying <b>ne</b>ed |
| 4 <b>Exper</b>ience <b>qual</b>ity | <b>I</b>s <b>i</b>t <b>go</b>od? | <b>Use</b>rs <b>fin</b>ish <b>t</b>he <b>co</b>re <b>ta</b>sk <b>unai</b>ded | <b>Gene</b>ric UI <b>th</b>at <b>wor</b>ks <b>b</b>ut <b>fee</b>ls <b>uninv</b>ested |
| 5 <b>Respon</b>sible <b>imp</b>act | <b>I</b>s <b>i</b>t <b>respon</b>sible? | <b>Transp</b>arent <b>abo</b>ut AI'<b>s</b> <b>ro</b>le | AI <b>cont</b>ent <b>prese</b>nted <b>a</b>s <b>authori</b>tative; <b>a</b> <b>gro</b>up <b>le</b>ft <b>o</b>ut <b>b</b>y <b>defa</b>ult |

- <b>Le</b>ns 1 <b>i</b>s <b>ea</b>sy <b>t</b>o <b>te</b>st; <b>b</b>y <b>le</b>ns 5 <b>i</b>t'<b>s</b> <b>hum</b>an <b>judg</b>ment.
- AI <b>bli</b>nd <b>spo</b>ts: **concurrency, security, anything that only breaks at scale**.
- <b>Tas</b>te <b>i</b>s <b>a</b> <b>buil</b>der <b>ski</b>ll: AI <b>deli</b>vers "<b>funct</b>ional"; <b>wor</b>th-<b>usi</b>ng <b>i</b>s <b>o</b>n <b>y</b>ou.

#### AI Fluency for Builders: Discernment for user experience

<b>Fo</b>ur <b>princ</b>iples (UX <b>L</b>ab, <b>fo</b>od-<b>deli</b>very <b>scr</b>een):

| <b>Princ</b>iple | <b>Ru</b>le | AI <b>defa</b>ult <b>prob</b>lem → <b>f</b>ix |
|---|---|---|
| <b>Clar</b>ity | <b>Eve</b>ry <b>elem</b>ent <b>sho</b>ws <b>i</b>ts <b>purp</b>ose | <b>Unlab</b>elled <b>ba</b>ck, <b>gene</b>ric <b>tit</b>le "<b>A</b>pp", <b>unexpl</b>ained <b>ic</b>on, <b>pri</b>ces <b>with</b>out <b>curr</b>ency, "<b>Sub</b>mit" → "<b>Ba</b>ck <b>t</b>o <b>me</b>nu", "<b>Ord</b>er <b>rev</b>iew", "$", "<b>Pla</b>ce <b>Ord</b>er — $16.50" |
| <b>Hiera</b>rchy | <b>Vis</b>ual <b>wei</b>ght = <b>inform</b>ation <b>prio</b>rity | <b>Fl</b>at <b>li</b>st <b>bur</b>ies <b>tot</b>al <b>a</b>nd ETA → <b>ma</b>ke <b>arri</b>val <b>ti</b>me / <b>tot</b>al <b>promi</b>nent, <b>dem</b>ote <b>ord</b>er # |
| <b>Accessi</b>bility | ~1 <b>i</b>n 5 <b>peo</b>ple <b>h</b>as <b>a</b> <b>disab</b>ility; AI <b>desi</b>gns <b>f</b>or <b>t</b>he <b>med</b>ian <b>us</b>er | <b>Col</b>our-<b>on</b>ly <b>sta</b>tus, 9px <b>te</b>xt, <b>jar</b>gon ("<b>q</b>ty", "ETA", "T&C") → <b>te</b>xt <b>lab</b>els ("✓ <b>Ord</b>er <b>confi</b>rmed"), <b>read</b>able <b>si</b>ze, <b>pla</b>in <b>wor</b>ds |
| <b>Feed</b>back | <b>S</b>ay <b>wh</b>at <b>happ</b>ened, <b>wh</b>at <b>t</b>o <b>d</b>o, <b>h</b>ow <b>t</b>o <b>g</b>et <b>he</b>lp | <b>R</b>aw "<b>Err</b>or 503" → "<b>W</b>e <b>cou</b>ldn'<b>t</b> <b>pla</b>ce <b>yo</b>ur <b>ord</b>er… <b>ca</b>rt <b>sav</b>ed… <b>T</b>ry <b>aga</b>in / <b>Ch</b>at <b>wi</b>th <b>supp</b>ort" |

- "<b>Ma</b>ke <b>i</b>t <b>lo</b>ok <b>go</b>od" <b>i</b>s <b>a</b> <b>wi</b>sh, <b>n</b>ot <b>a</b> <b>sp</b>ec. <b>Desc</b>ribe <b>exper</b>ience <b>a</b>s <b>preci</b>sely <b>a</b>s <b>a</b> <b>func</b>tion.
- AI <b>doe</b>sn'<b>t</b> <b>g</b>et <b>accessi</b>bility <b>rig</b>ht <b>b</b>y <b>defa</b>ult: <b>spec</b>ify <b>i</b>t, <b>th</b>en <b>aud</b>it (<b>cont</b>rast, <b>scr</b>een <b>rea</b>der, <b>keyb</b>oard).
- A <b>crit</b>ique <b>f</b>or <b>a</b> <b>colle</b>ague ≠ <b>a</b>n <b>actio</b>nable AI <b>descri</b>ption; <b>lea</b>rn <b>t</b>o <b>trans</b>late.

#### AI Fluency for Builders: Diligence: stand behind what you build

- <b>Y</b>ou <b>o</b>wn <b>t</b>he *<b>outc</b>ome*, <b>n</b>ot <b>t</b>he <b>out</b>put. "AI <b>wro</b>te <b>i</b>t" <b>excu</b>ses <b>noth</b>ing.
- <b>Sh</b>ip-<b>ti</b>me <b>vocab</b>ulary AI <b>w</b>on'<b>t</b> <b>rai</b>se <b>unl</b>ess <b>ask</b>ed: **migrations, versioning, rate limits, feature flags**.
- <b>Tes</b>ts <b>ma</b>ke <b>po</b>st-<b>lau</b>nch <b>cha</b>nge <b>sa</b>fe.
- **Prototype freely, ship selectively**; <b>b</b>e <b>will</b>ing <b>t</b>o <b>depre</b>cate/<b>ve</b>to <b>yo</b>ur <b>o</b>wn <b>wo</b>rk. <b>Deci</b>sion: <b>sh</b>ip <b>i</b>t, <b>f</b>ix <b>i</b>t, <b>o</b>r <b>st</b>op <b>i</b>t.
- <b>Acc</b>ess <b>i</b>s <b>a</b> <b>des</b>ign <b>deci</b>sion: <b>che</b>ck <b>wh</b>om <b>yo</b>ur <b>assump</b>tions <b>excl</b>ude.
- <b>P</b>re-<b>sh</b>ip <b>check</b>list: <b>Underst</b>anding (<b>c</b>an <b>y</b>ou <b>expl</b>ain <b>t</b>he <b>co</b>de?), <b>Test</b>ing (<b>ed</b>ge <b>cas</b>es), <b>Acc</b>ess, <b>Respons</b>ibility (<b>mis</b>use? AI <b>ro</b>le <b>discl</b>osed?), <b>Feed</b>back <b>lo</b>op (<b>h</b>ow <b>wi</b>ll <b>y</b>ou <b>kn</b>ow <b>i</b>t <b>wor</b>ks?).

#### AI Fluency for Builders: Closure

- AI <b>i</b>s <b>stron</b>gest <b>i</b>n <b>t</b>he <b>mid</b>dle <b>o</b>f <b>t</b>he <b>tool</b>kit (<b>impleme</b>ntation). <b>Ke</b>ep <b>empa</b>thy, <b>judg</b>ment <b>a</b>nd <b>ship</b>ping.
- <b>Rob</b>ust <b>descri</b>ption = <b>t</b>he <b>fu</b>ll <b>cha</b>in, <b>end</b>ing <b>i</b>n <b>tes</b>ts; <b>a</b> <b>bro</b>ken <b>li</b>nk <b>casc</b>ades.
- <b>Out</b>put <b>oft</b>en <b>pas</b>ses "<b>do</b>es <b>i</b>t <b>wo</b>rk?" <b>b</b>ut <b>fai</b>ls "<b>i</b>s <b>i</b>t <b>t</b>he <b>rig</b>ht <b>thi</b>ng?".

#### Claude Code 101: Code review

A <b>tr</b>ue <b>summ</b>ary <b>c</b>an <b>sti</b>ll <b>om</b>it <b>chan</b>ges <b>y</b>ou'<b>d</b> <b>wa</b>nt <b>t</b>o <b>kn</b>ow <b>abo</b>ut, <b>a</b>nd <b>t</b>he <b>writ</b>ing <b>sess</b>ion <b>i</b>sn'<b>t</b> <b>t</b>he <b>be</b>st <b>jud</b>ge. **Check twice:** <b>re</b>ad <b>t</b>he <b>di</b>ff <b>your</b>self, <b>th</b>en <b>g</b>et <b>a</b> <b>cle</b>an-<b>cont</b>ext <b>rev</b>iew.

- `/diff` <b>sho</b>ws <b>uncomm</b>itted <b>chan</b>ges (<b>a</b>nd <b>p</b>er-<b>tu</b>rn <b>chan</b>ges). <b>Untra</b>cked <b>n</b>ew <b>fil</b>es <b>sh</b>ow <b>with</b>out <b>lin</b>es; <b>op</b>en <b>th</b>em. `/diff` <b>a</b>nd `/code-review` <b>ne</b>ed **git**; <b>with</b>out <b>g</b>it, <b>a</b>sk <b>Cla</b>ude <b>t</b>o <b>in</b>it + <b>fir</b>st <b>com</b>mit, <b>o</b>r <b>rev</b>iew <b>i</b>n <b>pla</b>in <b>wor</b>ds.
- <b>Lo</b>ok <b>eve</b>ry <b>ti</b>me <b>f</b>or: **changes you didn't ask for** (<b>con</b>fig <b>val</b>ues, <b>rewri</b>tten <b>help</b>ers); **weakened tests** (<b>skip</b>ped, <b>dele</b>ted, <b>loos</b>ened); **new packages and hard-coded values** (<b>depen</b>dency <b>f</b>or <b>o</b>ne <b>func</b>tion, <b>ke</b>ys <b>i</b>n <b>co</b>de).
- <b>Exam</b>ple (<b>sig</b>nup <b>fo</b>rm, 8 <b>fil</b>es): <b>suspi</b>cious = `SignupForm.test.tsx` (+2 −8, <b>te</b>st <b>skip</b>ped/<b>asser</b>tion <b>weak</b>ened), `package.json`/<b>lo</b>ck (<b>n</b>ew <b>depen</b>dency), `config.ts` (API_URL <b>ha</b>rd-<b>cod</b>ed <b>t</b>o <b>local</b>host).
- **Undo:** `/rewind` <b>o</b>r <b>E</b>sc <b>twi</b>ce <b>o</b>n <b>emp</b>ty <b>pro</b>mpt → <b>pi</b>ck <b>pro</b>mpt → "<b>Rest</b>ore <b>co</b>de <b>a</b>nd <b>conver</b>sation". <b>Rol</b>ls <b>ba</b>ck <b>fil</b>es <b>Cla</b>ude <b>edi</b>ted <b>wi</b>th <b>i</b>ts <b>ed</b>it <b>too</b>ls (<b>a</b>nd <b>lat</b>er <b>she</b>ll <b>chan</b>ges <b>t</b>o <b>tho</b>se <b>fil</b>es); **not** <b>fil</b>es <b>chan</b>ged <b>on</b>ly <b>b</b>y <b>she</b>ll <b>comm</b>ands (<b>e</b>.g. <b>pack</b>age <b>inst</b>alls).
- **Second opinion:** `/code-review` <b>ru</b>ns <b>fr</b>om <b>a</b> **clean context** <b>i</b>n <b>t</b>he <b>backg</b>round (<b>seco</b>nds <b>t</b>o <b>minu</b>tes), <b>repo</b>rts, <b>edi</b>ts <b>noth</b>ing <b>unl</b>ess <b>ask</b>ed; <b>cos</b>ts <b>usa</b>ge. `/code-review low` = <b>on</b>ly <b>hi</b>gh-<b>confi</b>dence <b>find</b>ings; `high` = <b>wid</b>er <b>n</b>et. <b>Lat</b>er <b>revi</b>ews <b>reu</b>se <b>t</b>he <b>la</b>st <b>lev</b>el.
- <b>Tri</b>age <b>ea</b>ch <b>find</b>ing: **Fix now / Ask why / Leave it.** <b>Revie</b>wers <b>c</b>an <b>b</b>e <b>wro</b>ng (<b>e</b>.g. "<b>doe</b>sn'<b>t</b> <b>tr</b>im" <b>wh</b>en <b>li</b>ne 4 <b>cal</b>ls `trim()` → <b>a</b>sk <b>w</b>hy). <b>A</b>sk <b>f</b>or **evidence** <b>wi</b>th <b>fix</b>es ("<b>r</b>un <b>t</b>he <b>tes</b>ts <b>a</b>nd <b>sh</b>ow <b>out</b>put"). <b>B</b>ig <b>f</b>ix → <b>rev</b>iew <b>aga</b>in.
- <b>D</b>o <b>bo</b>th <b>che</b>cks <b>wh</b>en <b>a</b> <b>cha</b>nge <b>i</b>s <b>b</b>ig, <b>sensi</b>tive/<b>destru</b>ctive, <b>o</b>r <b>abo</b>ut <b>t</b>o <b>b</b>e <b>sha</b>red.
- <b>N</b>ot <b>t</b>he <b>sa</b>me <b>a</b>s **Claude Code Review** (<b>sepa</b>rate <b>te</b>am <b>prod</b>uct <b>a</b>n <b>o</b>rg <b>Own</b>er <b>enab</b>les <b>p</b>er GitHub <b>re</b>po; <b>pos</b>ts <b>find</b>ings <b>o</b>n PRs).
- <b>Repe</b>ated <b>revi</b>ewer <b>find</b>ing → <b>wri</b>te <b>a</b> <b>ru</b>le <b>i</b>n CLAUDE.md.

#### CCDV-P Agent Fleet Operations: Parallel sessions and subagents

- **Parallel session** = <b>anot</b>her <b>fu</b>ll <b>Cla</b>ude <b>Co</b>de <b>inst</b>ance <b>o</b>n <b>a</b> <b>sepa</b>rate <b>ta</b>sk <b>i</b>n <b>i</b>ts **own Git worktree**; <b>sess</b>ions <b>kn</b>ow <b>noth</b>ing <b>o</b>f <b>ea</b>ch <b>oth</b>er. **Subagent** = <b>sco</b>ped <b>hel</b>per <b>ins</b>ide <b>o</b>ne <b>sess</b>ion (<b>o</b>wn <b>cont</b>ext, <b>to</b>ol <b>lim</b>its) <b>f</b>or <b>recur</b>ring <b>jo</b>bs.
- <b>Para</b>llel <b>sess</b>ions <b>rai</b>se **tasks in flight**; <b>subag</b>ents <b>ke</b>ep <b>ea</b>ch <b>sess</b>ion <b>focu</b>sed. <b>T</b>he <b>engi</b>neer <b>ste</b>ers <b>a</b>nd <b>revi</b>ews.
- <b>Prer</b>eqs: CLAUDE.<b>m</b>d (<b>a</b>ll <b>sess</b>ions <b>re</b>ad <b>i</b>t); <b>feed</b>back <b>lo</b>op <b>hel</b>ps. <b>Inf</b>ra: <b>G</b>it <b>re</b>po; <b>permis</b>sions <b>tun</b>ed <b>s</b>o <b>sess</b>ions <b>d</b>on'<b>t</b> <b>wa</b>it <b>o</b>n <b>prom</b>pts <b>f</b>or <b>sa</b>fe <b>comm</b>ands.
- <b>Ste</b>ps: <b>spl</b>it <b>wo</b>rk <b>in</b>to <b>tas</b>ks <b>touc</b>hing **different files** (<b>u</b>se <b>t</b>he <b>pl</b>an); <b>sha</b>red-<b>fi</b>le <b>tas</b>ks <b>r</b>un <b>sequen</b>tially <b>i</b>n <b>o</b>ne <b>sess</b>ion → `claude --worktree feature-auth`, `claude --worktree fix-rate-limit` → **start with 2–3 sessions**; <b>ceil</b>ing = <b>h</b>ow <b>ma</b>ny <b>stre</b>ams <b>y</b>ou <b>c</b>an **review properly** → <b>repe</b>ated <b>jo</b>bs <b>a</b>s <b>subag</b>ents <b>i</b>n `.claude/agents/` (<b>co</b>de <b>simpl</b>ifier, **verifier** <b>th</b>at <b>ru</b>ns <b>t</b>he <b>a</b>pp <b>a</b>nd <b>repo</b>rts <b>on</b>ly, <b>resea</b>rcher), <b>chec</b>ked <b>in</b>to <b>G</b>it.
- <b>Gover</b>nance: <b>cont</b>rols <b>co</b>me <b>fr</b>om <b>re</b>po <b>con</b>fig (<b>hoo</b>ks, <b>permis</b>sions <b>app</b>ly <b>t</b>o <b>a</b>ll <b>sess</b>ions); <b>acti</b>ons <b>log</b>ged <b>a</b>nd <b>attri</b>buted <b>t</b>o <b>t</b>he <b>engi</b>neer.
- <b>Meas</b>ure: <b>concu</b>rrent <b>sess</b>ions <b>p</b>er <b>engi</b>neer <b>whi</b>le <b>rev</b>iew <b>qual</b>ity <b>hol</b>ds (OTel); <b>mer</b>ged <b>chan</b>ges <b>p</b>er <b>engi</b>neer <b>p</b>er <b>we</b>ek <b>v</b>s <b>rew</b>ork <b>ra</b>te.

#### CCDV-P Agent Fleet Operations: Give Claude a feedback loop

**Always give Claude a way to verify its own work** (<b>tes</b>ts, <b>bui</b>ld, <b>scree</b>nshot <b>di</b>ff); <b>i</b>t <b>iter</b>ates <b>unt</b>il <b>t</b>he <b>che</b>ck <b>pas</b>ses, <b>s</b>o <b>wh</b>at <b>reac</b>hes <b>t</b>he <b>engi</b>neer <b>alre</b>ady <b>pas</b>sed. <b>Diffe</b>rent <b>fr</b>om <b>a</b> **verifier subagent** (<b>a</b> <b>fin</b>al <b>fre</b>sh-<b>cont</b>ext <b>che</b>ck <b>on</b>ce <b>t</b>he <b>sess</b>ion <b>thi</b>nks <b>i</b>t'<b>s</b> <b>do</b>ne).

- <b>Inf</b>ra: <b>o</b>ne-<b>comm</b>and <b>te</b>st <b>a</b>nd <b>bui</b>ld; <b>f</b>or UI, <b>a</b> <b>brow</b>ser <b>o</b>r <b>scree</b>nshot <b>to</b>ol <b>v</b>ia MCP.
- <b>Ste</b>ps: <b>wr</b>ap <b>che</b>cks <b>i</b>n <b>sin</b>gle <b>targ</b>ets (`make test`, <b>n</b>on-<b>ze</b>ro <b>o</b>n <b>fail</b>ure) → <b>li</b>st <b>comm</b>ands **with example healthy output** <b>i</b>n CLAUDE.<b>m</b>d → <b>sta</b>te <b>a</b> **quantifiable target** ("<b>a</b>ll <b>tes</b>ts <b>i</b>n test_status.<b>p</b>y <b>pa</b>ss", "<b>scree</b>nshot <b>matc</b>hes <b>t</b>he <b>mo</b>ck", "<b>retu</b>rns 200 <b>wi</b>th <b>t</b>he <b>n</b>ew <b>fie</b>ld") → **bug fixes: failing test first** (<b>repro</b>duce, <b>conf</b>irm <b>i</b>t <b>fai</b>ls <b>f</b>or <b>t</b>he <b>expe</b>cted <b>rea</b>son, <b>com</b>mit <b>i</b>t, <b>th</b>en <b>f</b>ix **without editing the test**) → UI: <b>imple</b>ment, <b>scree</b>nshot, <b>comp</b>are, <b>adj</b>ust (2–3 <b>rou</b>nds <b>nor</b>mal) → <b>ma</b>ke <b>verifi</b>cation <b>pa</b>rt <b>o</b>f "<b>do</b>ne" <b>i</b>n CLAUDE.<b>m</b>d → **protect the loop**: <b>ho</b>ok <b>bloc</b>king <b>te</b>st-<b>fi</b>le <b>edi</b>ts <b>dur</b>ing <b>f</b>ix <b>tas</b>ks (<b>o</b>r <b>rej</b>ect <b>te</b>st <b>chan</b>ges <b>i</b>n <b>rev</b>iew).

```markdown
## Verifying your work
- Build: make build (must finish with "Build succeeded")
- Test: make test (all green; never skip or delete a failing test)
- Lint: make lint (zero warnings)
Run all three before reporting any task complete, and paste the output. If a test fails, fix the code, not the test.
```

- <b>Evid</b>ence = <b>lite</b>ral <b>toolc</b>hain <b>out</b>put, <b>log</b>ged <b>i</b>n <b>t</b>he <b>trans</b>cript (OTel) <b>a</b>nd <b>t</b>he PR <b>che</b>ck <b>r</b>un; <b>t</b>he <b>co</b>de <b>own</b>er <b>revi</b>ews <b>int</b>ent <b>a</b>nd <b>ri</b>sk.
- <b>Meas</b>ure: <b>fir</b>st-<b>pa</b>ss CI <b>succ</b>ess <b>f</b>or <b>age</b>nt <b>chan</b>ges; <b>rev</b>iew <b>ti</b>me <b>p</b>er PR <b>a</b>nd <b>cha</b>nge <b>fail</b>ure <b>ra</b>te.

#### CCDV-P Agent Fleet Operations: AI in the PR review loop

<b>Cla</b>ude **gives and receives** <b>revi</b>ews: <b>revi</b>ews PRs <b>agai</b>nst <b>pol</b>icy <b>a</b>nd <b>addre</b>sses <b>comm</b>ents <b>o</b>n <b>i</b>ts <b>o</b>wn PRs. <b>Hum</b>ans <b>jud</b>ge **intent and risk**.

- <b>Inf</b>ra: **managed Code Review** (<b>a</b>n <b>Own</b>er <b>enab</b>les <b>i</b>t) <b>o</b>r **`claude-code-action`** <b>i</b>n <b>yo</b>ur CI (<b>wi</b>th <b>Bedr</b>ock/<b>Ver</b>tex/<b>Foun</b>dry <b>i</b>f <b>nee</b>ded); <b>bra</b>nch <b>prote</b>ction <b>requi</b>ring **code-owner approval**.
- **`REVIEW.md`** <b>a</b>t <b>re</b>po <b>ro</b>ot (<b>te</b>ch <b>le</b>ad): <b>pas</b>ses <b>f</b>or **bugs**, **security**, **compliance** <b>wi</b>th `spec.md`, `plan.md` <b>a</b>nd <b>des</b>ign <b>princ</b>iples; <b>wh</b>at <b>cou</b>nts <b>a</b>s **Important vs Nit**; <b>wh</b>at <b>t</b>o <b>sk</b>ip (<b>gener</b>ated <b>pat</b>hs, <b>anyt</b>hing CI <b>enfo</b>rces); <b>c</b>ap <b>ni</b>ts (<b>e</b>.g. <b>m</b>ax 5, <b>summa</b>rize <b>t</b>he <b>re</b>st).
- **Findings never approve or block on their own**; <b>bra</b>nch <b>prote</b>ction <b>sti</b>ll <b>nee</b>ds <b>a</b> <b>co</b>de <b>own</b>er. <b>T</b>o <b>ga</b>te <b>mer</b>ges, <b>re</b>ad <b>t</b>he **machine-readable severity counts** <b>t</b>he <b>che</b>ck <b>r</b>un <b>publi</b>shes.
- `@claude` <b>o</b>n <b>a</b> <b>rev</b>iew <b>comm</b>ent (<b>cla</b>ude-<b>co</b>de-<b>act</b>ion) → <b>Cla</b>ude <b>fix</b>es <b>a</b>nd <b>pus</b>hes; <b>i</b>n <b>t</b>he <b>mana</b>ged <b>serv</b>ice, `@claude review` <b>requ</b>ests <b>a</b> <b>fre</b>sh <b>rev</b>iew. <b>Tea</b>ms <b>wr</b>ap <b>a</b> **"babysit to merge"** <b>sla</b>sh <b>comm</b>and (<b>swe</b>ep <b>unres</b>olved <b>comm</b>ents <b>a</b>nd <b>fail</b>ing <b>che</b>cks <b>unt</b>il <b>gre</b>en <b>a</b>nd <b>awai</b>ting <b>co</b>de-<b>own</b>er <b>appr</b>oval).
- **Second occurrence of a mistake → add to CLAUDE.md** (<b>rev</b>iew <b>rea</b>ds <b>i</b>t; <b>al</b>so <b>fla</b>gs <b>wh</b>en CLAUDE.<b>m</b>d <b>i</b>s <b>outd</b>ated). <b>Mont</b>hly <b>tun</b>ing: <b>ra</b>te <b>find</b>ings, <b>c</b>ap <b>n</b>it <b>vol</b>ume.
- <b>Exam</b>ple <b>find</b>ing <b>on</b>ly <b>poss</b>ible <b>beca</b>use <b>t</b>he <b>compl</b>iance <b>pa</b>ss <b>rea</b>ds <b>t</b>he <b>commi</b>tted `plan.md` (<b>pan</b>el <b>mu</b>st <b>cac</b>he; <b>leg</b>acy <b>sys</b>tem <b>all</b>ows 50 <b>r</b>eq/<b>s</b>).
- <b>Gover</b>nance: **separation of duties** (<b>t</b>he <b>autho</b>ring <b>age</b>nt <b>c</b>an'<b>t</b> <b>appr</b>ove); <b>t</b>he PR <b>i</b>s <b>t</b>he <b>aud</b>it <b>rec</b>ord.
- <b>Meas</b>ure: <b>ti</b>me <b>t</b>o <b>fir</b>st <b>rev</b>iew (<b>minu</b>tes); <b>sha</b>re <b>o</b>f <b>comm</b>ents <b>reso</b>lved <b>with</b>out <b>a</b> <b>hum</b>an <b>touc</b>hing <b>t</b>he <b>bra</b>nch; <b>defe</b>cts <b>cau</b>ght <b>p</b>re-<b>mer</b>ge <b>v</b>s <b>esca</b>ped.

#### CCDV-P Agent Fleet Operations: GitHub Actions and Code Review

**Managed Code Review** (<b>Anthr</b>opic-<b>hos</b>ted, <b>v</b>ia <b>t</b>he <b>Cla</b>ude GitHub <b>a</b>pp):
- <b>Own</b>er <b>enab</b>les **Allow code review** <b>i</b>n <b>Cla</b>ude <b>Co</b>de <b>adm</b>in <b>sett</b>ings, <b>inst</b>alls <b>t</b>he GitHub <b>a</b>pp (<b>a</b> GitHub <b>o</b>rg <b>own</b>er <b>m</b>ay <b>ne</b>ed <b>t</b>o <b>inst</b>all/<b>li</b>nk <b>fir</b>st), <b>pic</b>ks <b>rep</b>os <b>a</b>nd <b>tim</b>ing: **on PR open**, **every push**, <b>o</b>r **only on `@claude review`**.
- <b>Rev</b>iew <b>age</b>nts <b>anal</b>yze <b>t</b>he <b>di</b>ff **against the full codebase**; <b>inl</b>ine <b>comm</b>ents <b>tag</b>ged <b>b</b>y <b>seve</b>rity + <b>summ</b>ary <b>tab</b>le <b>i</b>n <b>t</b>he <b>che</b>ck <b>r</b>un; **deduplicated and ranked**.
- **Never approves or blocks; doesn't push fixes.** <b>Te</b>am <b>a</b>nd <b>Enter</b>prise <b>pla</b>ns. <b>Che</b>ck <b>fix</b>es <b>loca</b>lly <b>wi</b>th `/code-review` (<b>i</b>ts **`--fix`** <b>fl</b>ag <b>appl</b>ies <b>find</b>ings <b>t</b>o <b>yo</b>ur <b>work</b>ing <b>tr</b>ee).

**GitHub Action** `anthropics/claude-code-action@v1` (<b>f</b>or <b>doi</b>ng <b>wo</b>rk, <b>n</b>ot <b>ju</b>st <b>revie</b>wing): <b>set</b>up <b>v</b>ia **`/install-github-app`** (<b>nee</b>ds <b>re</b>po <b>adm</b>in).

| <b>Inp</b>ut | <b>Not</b>es |
|---|---|
| `anthropic_api_key` | <b>Requ</b>ired <b>f</b>or <b>t</b>he <b>Cla</b>ude API <b>unl</b>ess <b>usi</b>ng `claude_code_oauth_token` <b>o</b>r <b>work</b>load <b>iden</b>tity <b>feder</b>ation (<b>Cons</b>ole <b>serv</b>ice <b>acco</b>unt) |
| `github_token` | <b>Opti</b>onal; <b>defa</b>ult <b>authent</b>icates <b>a</b>s <b>t</b>he <b>Cla</b>ude GitHub <b>a</b>pp |
| `trigger_phrase` | <b>Defa</b>ult `@claude` |
| `use_bedrock` / `use_vertex` / `use_foundry` | <b>Rou</b>te <b>v</b>ia <b>yo</b>ur <b>clo</b>ud |
| `prompt` | <b>S</b>et → <b>ru</b>ns <b>o</b>n <b>t</b>he <b>eve</b>nt <b>automat</b>ically; <b>uns</b>et → <b>wai</b>ts <b>f</b>or <b>t</b>he <b>trig</b>ger <b>phr</b>ase |
| `claude_args` | CLI <b>ar</b>gs, <b>e</b>.g. `--max-turns 5 --model <id>`, <b>permi</b>ssion <b>mo</b>de, <b>allo</b>wed <b>too</b>ls |

- `@claude` <b>work</b>flow: <b>gra</b>nt **`id-token: write`**. <b>Sched</b>uled <b>work</b>flow (<b>cr</b>on + `workflow_dispatch`): <b>out</b>put <b>i</b>s <b>i</b>n <b>t</b>he <b>r</b>un <b>l</b>og; <b>doe</b>sn'<b>t</b> <b>comm</b>ent <b>b</b>y <b>its</b>elf.
- <b>Unatt</b>ended: <b>c</b>ap <b>tur</b>ns, <b>d</b>on'<b>t</b>-<b>a</b>sk <b>permi</b>ssion <b>mo</b>de, <b>re</b>ad-<b>on</b>ly <b>too</b>ls <b>f</b>or <b>repo</b>rts.
- <b>Ru</b>le: **reviews → managed service; doing work in CI → the action.**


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
