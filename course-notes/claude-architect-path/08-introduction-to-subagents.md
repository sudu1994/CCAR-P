# Course 8: Introduction to Subagents (~20 min, 4 lessons)

> <b>Sou</b>rce: <b>Skil</b>ljar <b>pa</b>th "<b>Cla</b>ude <b>Archi</b>tect", <b>cou</b>rse *<b>Introd</b>uction <b>t</b>o <b>subag</b>ents* (<b>Cla</b>ude <b>Co</b>de). <b>Paraph</b>rased.

## Table of contents

- [1. <b>Wh</b>at <b>subag</b>ents <b>a</b>re](#1-what-subagents-are)
- [2. <b>Crea</b>ting <b>a</b> <b>suba</b>gent](#2-creating-a-subagent)
- [3. <b>Desig</b>ning <b>effec</b>tive <b>subag</b>ents](#3-designing-effective-subagents)
- [4. <b>Wh</b>en <b>t</b>o <b>u</b>se (<b>a</b>nd <b>avo</b>id) <b>subag</b>ents](#4-when-to-use-and-avoid-subagents)
- [<b>Qui</b>ck-<b>rec</b>all <b>summ</b>ary](#quick-recall-summary)

## 1. What subagents are

- <b>Specia</b>lized <b>help</b>ers <b>Cla</b>ude <b>Co</b>de <b>deleg</b>ates <b>t</b>o. <b>Ea</b>ch <b>ru</b>ns <b>i</b>n **its own context window**, <b>do</b>es <b>t</b>he <b>wo</b>rk, <b>a</b>nd <b>retu</b>rns **only a summary**; <b>fi</b>le <b>rea</b>ds, <b>sear</b>ches <b>a</b>nd <b>to</b>ol <b>cal</b>ls <b>st</b>ay <b>isol</b>ated.
- <b>Star</b>ting <b>cont</b>ext = **custom system prompt** (<b>fr</b>om <b>i</b>ts <b>con</b>fig <b>fi</b>le) + **task description written by the parent agent**.
- <b>T</b>he <b>re</b>st <b>o</b>f <b>t</b>he <b>suba</b>gent'<b>s</b> <b>conver</b>sation <b>i</b>s <b>sav</b>ed <b>i</b>n <b>a</b> **separate transcript file**.
- <b>Tra</b>de-<b>o</b>ff: <b>t</b>he <b>ma</b>in <b>thr</b>ead <b>doe</b>sn'<b>t</b> <b>s</b>ee <b>h</b>ow <b>t</b>he <b>suba</b>gent <b>reac</b>hed <b>i</b>ts <b>concl</b>usion.
- <b>Exam</b>ple: "<b>whi</b>ch <b>serv</b>ice <b>hand</b>les <b>refu</b>nds?" → <b>Expl</b>ore <b>suba</b>gent <b>rea</b>ds 15 <b>fil</b>es; <b>ma</b>in <b>cont</b>ext <b>reco</b>rds <b>on</b>ly <b>ques</b>tion + <b>ans</b>wer.
- **Built-ins:** <b>Gene</b>ral <b>purp</b>ose (<b>expl</b>ore + <b>a</b>ct, <b>mul</b>ti-<b>st</b>ep), **Explore** (<b>fa</b>st <b>code</b>base <b>sea</b>rch/<b>navig</b>ation), **Plan** (<b>rese</b>arch <b>dur</b>ing <b>pl</b>an <b>mo</b>de).
- <b>Bene</b>fits: <b>focu</b>sed <b>pie</b>ces <b>o</b>f <b>wo</b>rk, <b>cle</b>an <b>ma</b>in <b>cont</b>ext, <b>conc</b>ise <b>resu</b>lts.

## 2. Creating a subagent

- <b>Mark</b>down <b>fi</b>le <b>wi</b>th **YAML front matter**. <b>Easi</b>est: <b>a</b>sk <b>Cla</b>ude <b>t</b>o <b>wri</b>te <b>i</b>t (<b>t</b>he `/agents` <b>wiz</b>ard <b>w</b>as <b>remo</b>ved <b>i</b>n <b>Cla</b>ude <b>Co</b>de v2.1.198; <b>fi</b>le <b>for</b>mat <b>uncha</b>nged).
- <b>Sco</b>pe: `.claude/agents/` = **project-level**; `~/.claude/agents/` = **user-level** (<b>a</b>ll <b>proj</b>ects).
- <b>To</b>ol <b>categ</b>ories <b>t</b>o <b>cho</b>ose <b>fr</b>om: <b>re</b>ad-<b>on</b>ly, <b>ed</b>it, <b>execu</b>tion, MCP, <b>oth</b>er. A <b>revi</b>ewer <b>doe</b>sn'<b>t</b> <b>ne</b>ed <b>ed</b>it <b>too</b>ls <b>b</b>ut <b>m</b>ay <b>ke</b>ep <b>execu</b>tion (<b>t</b>o <b>s</b>ee <b>pend</b>ing <b>chan</b>ges).
- <b>Mod</b>el: `haiku` (<b>fa</b>st/<b>lig</b>ht), `sonnet` (<b>mid</b>dle), `opus` (<b>comp</b>lex <b>anal</b>ysis), `fable`, <b>a</b> <b>fu</b>ll <b>mod</b>el ID, <b>o</b>r **`inherit`** (<b>ma</b>in <b>conver</b>sation'<b>s</b> <b>mod</b>el). <b>Pl</b>us <b>a</b> UI **color**.

```markdown
---
name: code-quality-reviewer
description: Use this agent when you need to review recently written or modified code for quality, security, and best practice compliance.
tools: Bash, Glob, Grep, Read, WebFetch, WebSearch
model: sonnet
color: purple
---
You are an expert code reviewer ... (system prompt)
```

| <b>Fie</b>ld | <b>Purp</b>ose |
|---|---|
| `name` | <b>Uni</b>que ID; <b>inv</b>oke <b>b</b>y <b>ask</b>ing <b>o</b>r `@agent-<name>` |
| `description` | <b>Cont</b>rols **when** <b>Cla</b>ude <b>us</b>es <b>i</b>t. <b>Mul</b>ti-<b>li</b>ne: `\n` <b>o</b>r `description: \|` <b>wi</b>th <b>spa</b>ce-<b>inde</b>nted <b>lin</b>es (<b>unind</b>ented <b>lin</b>es <b>c</b>an <b>bre</b>ak <b>load</b>ing). <b>C</b>an <b>incl</b>ude <b>exam</b>ple <b>convers</b>ations |
| `tools` | <b>Allo</b>wed <b>too</b>ls <b>b</b>y <b>na</b>me |
| `model` | <b>Ali</b>as, <b>fu</b>ll ID, <b>o</b>r `inherit` |
| `color` | UI <b>identif</b>ication |

- <b>Bo</b>dy <b>bel</b>ow <b>t</b>he <b>fro</b>nt <b>mat</b>ter = **system prompt**; <b>b</b>e <b>spec</b>ific <b>abo</b>ut <b>foc</b>us <b>a</b>nd <b>out</b>put <b>struc</b>ture.
- <b>P</b>ut **"proactively"** <b>i</b>n <b>t</b>he <b>descri</b>ption <b>t</b>o <b>ha</b>ve <b>Cla</b>ude <b>dele</b>gate <b>with</b>out <b>bei</b>ng <b>ask</b>ed; <b>a</b>dd <b>conc</b>rete <b>trig</b>ger <b>exam</b>ples.
- <b>N</b>ew <b>age</b>nts <b>fol</b>der <b>m</b>id-<b>sess</b>ion → <b>rest</b>art. <b>N</b>ot <b>trigg</b>ering? <b>Impr</b>ove <b>t</b>he <b>descri</b>ption.

## 3. Designing effective subagents

<b>Poo</b>rly <b>confi</b>gured <b>subag</b>ents <b>wan</b>der, <b>r</b>un <b>t</b>oo <b>lo</b>ng, <b>o</b>r <b>ret</b>urn <b>unus</b>able <b>out</b>put. <b>Fo</b>ur <b>fix</b>es:

1. **Specific descriptions.** <b>Eve</b>ry <b>suba</b>gent'<b>s</b> <b>na</b>me + <b>descri</b>ption <b>i</b>s <b>i</b>n <b>t</b>he <b>ma</b>in <b>age</b>nt'<b>s</b> <b>sys</b>tem <b>pro</b>mpt → <b>deci</b>des **when** <b>t</b>o <b>lau</b>nch. <b>T</b>he <b>ma</b>in <b>age</b>nt <b>al</b>so <b>us</b>es <b>t</b>he <b>descri</b>ption <b>t</b>o **write the subagent's input prompt**. E.g. <b>a</b>dd "<b>y</b>ou <b>mu</b>st <b>te</b>ll <b>t</b>he <b>age</b>nt <b>preci</b>sely <b>whi</b>ch <b>fil</b>es <b>t</b>o <b>rev</b>iew" → <b>ma</b>in <b>age</b>nt <b>lis</b>ts <b>fil</b>es; "<b>ret</b>urn <b>sour</b>ces <b>th</b>at <b>c</b>an <b>b</b>e <b>cit</b>ed" → <b>incl</b>uded <b>i</b>n <b>t</b>he <b>deleg</b>ation.
2. **Structured output format** (<b>t</b>he <b>sin</b>gle <b>mo</b>st <b>impor</b>tant <b>improv</b>ement): <b>crea</b>tes <b>natu</b>ral <b>stop</b>ping <b>poi</b>nts <b>a</b>nd <b>sto</b>ps <b>ov</b>er-<b>lo</b>ng <b>ru</b>ns. <b>Exam</b>ple <b>sect</b>ions <b>f</b>or <b>a</b> <b>revi</b>ewer: <b>Summ</b>ary, <b>Crit</b>ical <b>Iss</b>ues, <b>Maj</b>or <b>Iss</b>ues, <b>Min</b>or <b>Iss</b>ues, <b>Recommen</b>dations, <b>Appr</b>oval <b>Sta</b>tus.
3. **Obstacle reporting:** <b>a</b>dd <b>a</b>n "<b>Obsta</b>cles <b>Encoun</b>tered" <b>sect</b>ion (<b>set</b>up <b>iss</b>ues, <b>enviro</b>nment <b>qui</b>rks, <b>workar</b>ounds, <b>comm</b>ands <b>need</b>ing <b>spec</b>ial <b>fla</b>gs, <b>proble</b>matic <b>depend</b>encies/<b>impo</b>rts) <b>s</b>o <b>t</b>he <b>ma</b>in <b>thr</b>ead <b>doe</b>sn'<b>t</b> <b>redis</b>cover <b>th</b>em.
4. **Limited tool access:** <b>rese</b>arch = <b>Gl</b>ob, <b>Gr</b>ep, <b>Re</b>ad <b>on</b>ly; <b>revi</b>ewer = + <b>Ba</b>sh (<b>f</b>or `git diff`) <b>b</b>ut <b>n</b>o <b>Ed</b>it/<b>Wri</b>te; <b>styl</b>ing/<b>modifi</b>cation <b>age</b>nt = <b>Ed</b>it + <b>Wri</b>te.

## 4. When to use (and avoid) subagents

**Decision rule: does the intermediate work matter?** <b>N</b>o → <b>dele</b>gate. <b>Y</b>es → <b>ke</b>ep <b>i</b>t <b>i</b>n <b>t</b>he <b>ma</b>in <b>thr</b>ead.

<b>U</b>se <b>f</b>or:
- **Research/exploration** (<b>e</b>.g. "JWT <b>valid</b>ation <b>i</b>s <b>i</b>n `middleware/auth.js` <b>li</b>ne 42, <b>cal</b>led <b>fr</b>om `route/api.js`").
- **Code review**: <b>Cla</b>ude <b>revi</b>ews <b>bet</b>ter <b>wh</b>en <b>co</b>de <b>loo</b>ks <b>auth</b>ored <b>b</b>y <b>some</b>one <b>el</b>se; <b>a</b> <b>fre</b>sh <b>cont</b>ext <b>avo</b>ids <b>se</b>lf-<b>rev</b>iew <b>bi</b>as <b>a</b>nd <b>c</b>an <b>enc</b>ode <b>te</b>am <b>rev</b>iew <b>stand</b>ards.
- **Custom system prompts** <b>t</b>he <b>defa</b>ult (<b>conc</b>ise, <b>co</b>de-<b>focu</b>sed) <b>pro</b>mpt <b>doe</b>sn'<b>t</b> <b>su</b>it: <b>copywr</b>iting (<b>to</b>ne, <b>audi</b>ence), <b>styl</b>ing (<b>re</b>ad <b>des</b>ign <b>sys</b>tem <b>fil</b>es <b>fir</b>st).

<b>Avo</b>id:
- **"Expert" personas** ("<b>y</b>ou <b>a</b>re <b>a</b> <b>Pyt</b>hon <b>exp</b>ert"): <b>a</b>dd <b>noth</b>ing <b>Cla</b>ude <b>doe</b>sn'<b>t</b> <b>alre</b>ady <b>kn</b>ow.
- **Sequential pipelines** <b>whe</b>re <b>ea</b>ch <b>st</b>ep <b>depe</b>nds <b>o</b>n <b>t</b>he <b>la</b>st (<b>repro</b>duce → <b>deb</b>ug → <b>f</b>ix): <b>inform</b>ation <b>i</b>s <b>lo</b>st <b>i</b>n <b>hand</b>offs.
- **Test runners**: <b>hi</b>de <b>t</b>he <b>fu</b>ll <b>fail</b>ure <b>out</b>put <b>y</b>ou <b>ne</b>ed; <b>i</b>n <b>test</b>ing <b>th</b>is <b>patt</b>ern <b>perfo</b>rmed **worst** <b>o</b>f <b>a</b>ll <b>configu</b>rations.

## Quick-recall summary

- <b>O</b>wn <b>cont</b>ext <b>win</b>dow; <b>retu</b>rns <b>summ</b>ary; <b>trans</b>cript <b>sto</b>red <b>separ</b>ately.
- <b>Bui</b>lt-<b>i</b>ns: <b>Gene</b>ral <b>purp</b>ose, <b>Expl</b>ore, <b>Pl</b>an.
- <b>Con</b>fig: `.claude/agents/*.md` (<b>proj</b>ect) <b>o</b>r `~/.claude/agents/` (<b>us</b>er); <b>na</b>me, <b>descri</b>ption, <b>too</b>ls, <b>mod</b>el, <b>col</b>or; <b>bo</b>dy = <b>sys</b>tem <b>pro</b>mpt.
- <b>Descri</b>ption <b>dri</b>ves <b>bo</b>th <b>trigg</b>ering <b>a</b>nd <b>t</b>he <b>deleg</b>ation <b>pro</b>mpt; "<b>proact</b>ively" <b>f</b>or <b>au</b>to-<b>u</b>se.
- <b>Effec</b>tive = <b>spec</b>ific <b>descri</b>ption + <b>out</b>put <b>for</b>mat + <b>obsta</b>cles <b>sect</b>ion + <b>lea</b>st-<b>privi</b>lege <b>too</b>ls.
- <b>U</b>se <b>f</b>or <b>rese</b>arch, <b>rev</b>iew, <b>cus</b>tom <b>prom</b>pts; <b>avo</b>id <b>exp</b>ert <b>pers</b>onas, <b>depen</b>dent <b>pipel</b>ines, <b>te</b>st <b>runn</b>ers.
