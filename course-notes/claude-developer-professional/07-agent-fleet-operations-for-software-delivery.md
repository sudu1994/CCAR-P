# Course 7: Agent Fleet Operations for Software Delivery (exam domain 10%, 8 lessons)

> <b>Sou</b>rce: <b>Skil</b>ljar "<b>Cla</b>ude <b>Certi</b>fied <b>Devel</b>oper – <b>Profes</b>sional <b>Pr</b>ep <b>Cour</b>ses", <b>cou</b>rse *<b>Age</b>nt <b>Fle</b>et <b>Opera</b>tions <b>f</b>or <b>Soft</b>ware <b>Deli</b>very*. <b>Paraph</b>rased. <b>Seve</b>ral <b>less</b>ons <b>a</b>re "<b>pla</b>ys" <b>fr</b>om <b>a</b>n AI-<b>nat</b>ive SDLC <b>sequ</b>ence (<b>Sta</b>ge 3 <b>Bui</b>ld, <b>Sta</b>ge 4 <b>Te</b>st, <b>e</b>tc.); "<b>Gover</b>ning <b>customi</b>zations" <b>i</b>s <b>fr</b>om <b>t</b>he <b>Enter</b>prise <b>roll</b>out <b>cou</b>rse (<b>Plu</b>to).
>
> **Overlap with the Architect notes:** <b>suba</b>gent <b>defini</b>tions ([<b>Archi</b>tect 08](../claude-architect-path/08-introduction-to-subagents.md)), `/compact` <b>a</b>nd `/rewind` <b>bas</b>ics ([<b>Archi</b>tect 06 §6–7](../claude-architect-path/06-claude-code-101.md#6-context-management)), `/code-review` <b>v</b>s <b>Cla</b>ude <b>Co</b>de <b>Rev</b>iew ([<b>Archi</b>tect 06 §7](../claude-architect-path/06-claude-code-101.md#7-code-review)), <b>te</b>st-<b>sui</b>te <b>adv</b>ice <b>i</b>n <b>Expl</b>ore → <b>Pl</b>an → <b>Co</b>de → <b>Com</b>mit ([<b>Archi</b>tect 06 §5](../claude-architect-path/06-claude-code-101.md#5-explore--plan--code--commit)). <b>Every</b>thing <b>bel</b>ow <b>ad</b>ds <b>n</b>ew <b>det</b>ail.

## Table of contents

- [1. <b>Para</b>llel <b>sess</b>ions <b>a</b>nd <b>subag</b>ents](#1-parallel-sessions-and-subagents)
- [2. <b>Gi</b>ve <b>Cla</b>ude <b>a</b> <b>feed</b>back <b>lo</b>op](#2-give-claude-a-feedback-loop)
- [3. AI <b>i</b>n <b>t</b>he PR <b>rev</b>iew <b>lo</b>op](#3-ai-in-the-pr-review-loop)
- [4. GitHub <b>Acti</b>ons <b>a</b>nd <b>Co</b>de <b>Rev</b>iew](#4-github-actions-and-code-review)
- [5. <b>Sched</b>uled <b>tas</b>ks <b>a</b>nd <b>head</b>less](#5-scheduled-tasks-and-headless)
- [6. <b>Stee</b>ring <b>lo</b>ng <b>sess</b>ions](#6-steering-long-sessions)
- [7. <b>Gover</b>ning <b>customi</b>zations](#7-governing-customizations)
- [8. <b>P</b>ut <b>recur</b>ring <b>wo</b>rk <b>o</b>n <b>a</b> <b>sche</b>dule (<b>Cla</b>ude <b>T</b>ag <b>rout</b>ines)](#8-put-recurring-work-on-a-schedule-claude-tag-routines)
- [<b>Qui</b>ck-<b>rec</b>all <b>summ</b>ary](#quick-recall-summary)

## 1. Parallel sessions and subagents

- **Parallel session** = <b>anot</b>her <b>fu</b>ll <b>Cla</b>ude <b>Co</b>de <b>inst</b>ance <b>o</b>n <b>a</b> <b>sepa</b>rate <b>ta</b>sk <b>i</b>n <b>i</b>ts **own Git worktree**; <b>sess</b>ions <b>kn</b>ow <b>noth</b>ing <b>o</b>f <b>ea</b>ch <b>oth</b>er. **Subagent** = <b>sco</b>ped <b>hel</b>per <b>ins</b>ide <b>o</b>ne <b>sess</b>ion (<b>o</b>wn <b>cont</b>ext, <b>to</b>ol <b>lim</b>its) <b>f</b>or <b>recur</b>ring <b>jo</b>bs.
- <b>Para</b>llel <b>sess</b>ions <b>rai</b>se **tasks in flight**; <b>subag</b>ents <b>ke</b>ep <b>ea</b>ch <b>sess</b>ion <b>focu</b>sed. <b>T</b>he <b>engi</b>neer <b>ste</b>ers <b>a</b>nd <b>revi</b>ews.
- <b>Prer</b>eqs: CLAUDE.<b>m</b>d (<b>a</b>ll <b>sess</b>ions <b>re</b>ad <b>i</b>t); <b>feed</b>back <b>lo</b>op <b>hel</b>ps. <b>Inf</b>ra: <b>G</b>it <b>re</b>po; <b>permis</b>sions <b>tun</b>ed <b>s</b>o <b>sess</b>ions <b>d</b>on'<b>t</b> <b>wa</b>it <b>o</b>n <b>prom</b>pts <b>f</b>or <b>sa</b>fe <b>comm</b>ands.
- <b>Ste</b>ps: <b>spl</b>it <b>wo</b>rk <b>in</b>to <b>tas</b>ks <b>touc</b>hing **different files** (<b>u</b>se <b>t</b>he <b>pl</b>an); <b>sha</b>red-<b>fi</b>le <b>tas</b>ks <b>r</b>un <b>sequen</b>tially <b>i</b>n <b>o</b>ne <b>sess</b>ion → `claude --worktree feature-auth`, `claude --worktree fix-rate-limit` → **start with 2–3 sessions**; <b>ceil</b>ing = <b>h</b>ow <b>ma</b>ny <b>stre</b>ams <b>y</b>ou <b>c</b>an **review properly** → <b>repe</b>ated <b>jo</b>bs <b>a</b>s <b>subag</b>ents <b>i</b>n `.claude/agents/` (<b>co</b>de <b>simpl</b>ifier, **verifier** <b>th</b>at <b>ru</b>ns <b>t</b>he <b>a</b>pp <b>a</b>nd <b>repo</b>rts <b>on</b>ly, <b>resea</b>rcher), <b>chec</b>ked <b>in</b>to <b>G</b>it.
- <b>Gover</b>nance: <b>cont</b>rols <b>co</b>me <b>fr</b>om <b>re</b>po <b>con</b>fig (<b>hoo</b>ks, <b>permis</b>sions <b>app</b>ly <b>t</b>o <b>a</b>ll <b>sess</b>ions); <b>acti</b>ons <b>log</b>ged <b>a</b>nd <b>attri</b>buted <b>t</b>o <b>t</b>he <b>engi</b>neer.
- <b>Meas</b>ure: <b>concu</b>rrent <b>sess</b>ions <b>p</b>er <b>engi</b>neer <b>whi</b>le <b>rev</b>iew <b>qual</b>ity <b>hol</b>ds (OTel); <b>mer</b>ged <b>chan</b>ges <b>p</b>er <b>engi</b>neer <b>p</b>er <b>we</b>ek <b>v</b>s <b>rew</b>ork <b>ra</b>te.

## 2. Give Claude a feedback loop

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

## 3. AI in the PR review loop

<b>Cla</b>ude **gives and receives** <b>revi</b>ews: <b>revi</b>ews PRs <b>agai</b>nst <b>pol</b>icy <b>a</b>nd <b>addre</b>sses <b>comm</b>ents <b>o</b>n <b>i</b>ts <b>o</b>wn PRs. <b>Hum</b>ans <b>jud</b>ge **intent and risk**.

- <b>Inf</b>ra: **managed Code Review** (<b>a</b>n <b>Own</b>er <b>enab</b>les <b>i</b>t) <b>o</b>r **`claude-code-action`** <b>i</b>n <b>yo</b>ur CI (<b>wi</b>th <b>Bedr</b>ock/<b>Ver</b>tex/<b>Foun</b>dry <b>i</b>f <b>nee</b>ded); <b>bra</b>nch <b>prote</b>ction <b>requi</b>ring **code-owner approval**.
- **`REVIEW.md`** <b>a</b>t <b>re</b>po <b>ro</b>ot (<b>te</b>ch <b>le</b>ad): <b>pas</b>ses <b>f</b>or **bugs**, **security**, **compliance** <b>wi</b>th `spec.md`, `plan.md` <b>a</b>nd <b>des</b>ign <b>princ</b>iples; <b>wh</b>at <b>cou</b>nts <b>a</b>s **Important vs Nit**; <b>wh</b>at <b>t</b>o <b>sk</b>ip (<b>gener</b>ated <b>pat</b>hs, <b>anyt</b>hing CI <b>enfo</b>rces); <b>c</b>ap <b>ni</b>ts (<b>e</b>.g. <b>m</b>ax 5, <b>summa</b>rize <b>t</b>he <b>re</b>st).
- **Findings never approve or block on their own**; <b>bra</b>nch <b>prote</b>ction <b>sti</b>ll <b>nee</b>ds <b>a</b> <b>co</b>de <b>own</b>er. <b>T</b>o <b>ga</b>te <b>mer</b>ges, <b>re</b>ad <b>t</b>he **machine-readable severity counts** <b>t</b>he <b>che</b>ck <b>r</b>un <b>publi</b>shes.
- `@claude` <b>o</b>n <b>a</b> <b>rev</b>iew <b>comm</b>ent (<b>cla</b>ude-<b>co</b>de-<b>act</b>ion) → <b>Cla</b>ude <b>fix</b>es <b>a</b>nd <b>pus</b>hes; <b>i</b>n <b>t</b>he <b>mana</b>ged <b>serv</b>ice, `@claude review` <b>requ</b>ests <b>a</b> <b>fre</b>sh <b>rev</b>iew. <b>Tea</b>ms <b>wr</b>ap <b>a</b> **"babysit to merge"** <b>sla</b>sh <b>comm</b>and (<b>swe</b>ep <b>unres</b>olved <b>comm</b>ents <b>a</b>nd <b>fail</b>ing <b>che</b>cks <b>unt</b>il <b>gre</b>en <b>a</b>nd <b>awai</b>ting <b>co</b>de-<b>own</b>er <b>appr</b>oval).
- **Second occurrence of a mistake → add to CLAUDE.md** (<b>rev</b>iew <b>rea</b>ds <b>i</b>t; <b>al</b>so <b>fla</b>gs <b>wh</b>en CLAUDE.<b>m</b>d <b>i</b>s <b>outd</b>ated). <b>Mont</b>hly <b>tun</b>ing: <b>ra</b>te <b>find</b>ings, <b>c</b>ap <b>n</b>it <b>vol</b>ume.
- <b>Exam</b>ple <b>find</b>ing <b>on</b>ly <b>poss</b>ible <b>beca</b>use <b>t</b>he <b>compl</b>iance <b>pa</b>ss <b>rea</b>ds <b>t</b>he <b>commi</b>tted `plan.md` (<b>pan</b>el <b>mu</b>st <b>cac</b>he; <b>leg</b>acy <b>sys</b>tem <b>all</b>ows 50 <b>r</b>eq/<b>s</b>).
- <b>Gover</b>nance: **separation of duties** (<b>t</b>he <b>autho</b>ring <b>age</b>nt <b>c</b>an'<b>t</b> <b>appr</b>ove); <b>t</b>he PR <b>i</b>s <b>t</b>he <b>aud</b>it <b>rec</b>ord.
- <b>Meas</b>ure: <b>ti</b>me <b>t</b>o <b>fir</b>st <b>rev</b>iew (<b>minu</b>tes); <b>sha</b>re <b>o</b>f <b>comm</b>ents <b>reso</b>lved <b>with</b>out <b>a</b> <b>hum</b>an <b>touc</b>hing <b>t</b>he <b>bra</b>nch; <b>defe</b>cts <b>cau</b>ght <b>p</b>re-<b>mer</b>ge <b>v</b>s <b>esca</b>ped.

## 4. GitHub Actions and Code Review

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

## 5. Scheduled tasks and headless

<b>Spec</b>trum <b>fr</b>om <b>lea</b>st <b>t</b>o <b>mo</b>st <b>y</b>ou <b>bui</b>ld: **cloud scheduled tasks → headless `-p` → `--bare` → Agent SDK.**

- **Cloud scheduled task** (<b>form</b>erly *<b>rout</b>ines*): <b>pro</b>mpt + <b>re</b>po + <b>conne</b>ctors + <b>trig</b>ger, <b>o</b>n **Anthropic's infrastructure**. <b>Trig</b>gers: **cron**, **HTTP POST** <b>t</b>o <b>i</b>ts <b>endp</b>oint, **GitHub event**. <b>Cre</b>ate <b>a</b>t <b>cla</b>ude.ai/<b>co</b>de/<b>rout</b>ines <b>o</b>r `/schedule daily dependency audit at 9am`.
- <b>Lim</b>its: **research preview**; <b>recur</b>ring <b>sche</b>dule **at most hourly**; <b>ru</b>ns <b>sta</b>rt <b>fr</b>om <b>a</b> **fresh clone of the default branch** <b>a</b>nd <b>pu</b>sh <b>t</b>o <b>a</b> **`claude/` branch** <b>unl</b>ess <b>t</b>he <b>pro</b>mpt <b>nam</b>es <b>anot</b>her (PR-<b>trigg</b>ered <b>ru</b>ns <b>sta</b>rt <b>fr</b>om <b>t</b>he PR <b>he</b>ad <b>i</b>f <b>i</b>t'<b>s</b> <b>t</b>he <b>fir</b>st <b>re</b>po); <b>cont</b>rol <b>pu</b>sh <b>targ</b>ets <b>wi</b>th GitHub <b>bra</b>nch <b>prote</b>ction/<b>rule</b>sets (<b>rul</b>es <b>yo</b>ur <b>conne</b>cted <b>acc</b>ess <b>c</b>an <b>byp</b>ass <b>w</b>on'<b>t</b> <b>blo</b>ck).
- **Headless / non-interactive:** `claude -p "..."` <b>rea</b>ds <b>std</b>in, <b>wri</b>tes <b>std</b>out. <b>Loa</b>ds <b>t</b>he <b>sa</b>me <b>cont</b>ext <b>a</b>s <b>intera</b>ctive (<b>hoo</b>ks, <b>ski</b>lls, <b>plug</b>ins, MCP, CLAUDE.md) <b>unl</b>ess `--bare`.
- **Structured output:** `--output-format json --json-schema '<schema>'` → <b>obj</b>ect <b>i</b>n **`structured_output`** (`jq '.structured_output.functions'`).
- **Multi-step:** <b>capt</b>ure `session_id` <b>fr</b>om JSON <b>a</b>nd `claude --resume <id>` <b>lat</b>er (<b>pl</b>an, <b>th</b>en <b>exec</b>ute).
- **`--bare`**: <b>ski</b>ps <b>au</b>to-<b>disco</b>very <b>o</b>f <b>hoo</b>ks, <b>ski</b>lls, <b>plug</b>ins, MCP, CLAUDE.md; <b>on</b>ly <b>Ba</b>sh/<b>re</b>ad/<b>ed</b>it + <b>wh</b>at <b>y</b>ou <b>pa</b>ss (`--settings`, `--mcp-config`); <b>fas</b>ter <b>a</b>nd <b>ident</b>ical <b>o</b>n <b>eve</b>ry <b>mach</b>ine; **no subscription login → set `ANTHROPIC_API_KEY`**.
- **Agent SDK** (TS/<b>Pyt</b>hon): `query` <b>wi</b>th <b>pro</b>mpt + <b>opti</b>ons (`allowedTools`, <b>sys</b>tem <b>pro</b>mpt, <b>permi</b>ssion <b>mo</b>de); <b>iter</b>ate <b>stre</b>amed <b>mess</b>ages; <b>sa</b>me <b>eng</b>ine <b>ins</b>ide <b>yo</b>ur <b>prod</b>uct.

## 6. Steering long sessions

- **Scope first with plan mode**; <b>actu</b>ally <b>re</b>ad <b>a</b>nd <b>iter</b>ate <b>t</b>he <b>pl</b>an.
- **Directed compaction:** `/compact Focus on the --version flag implementation` (<b>te</b>xt <b>aft</b>er <b>t</b>he <b>comm</b>and <b>sha</b>pes <b>wh</b>at <b>surv</b>ives).
- **Rewind** (<b>E</b>sc <b>twi</b>ce <b>o</b>n <b>emp</b>ty <b>pro</b>mpt; <b>eve</b>ry <b>us</b>er <b>pro</b>mpt <b>i</b>s <b>a</b> <b>check</b>point): <b>rest</b>ore <b>co</b>de <b>a</b>nd <b>conver</b>sation / <b>conver</b>sation <b>on</b>ly / <b>co</b>de <b>on</b>ly / **summarize from here** (<b>comp</b>ress <b>a</b> <b>si</b>de <b>conver</b>sation <b>aft</b>er <b>t</b>he <b>check</b>point) / **summarize up to here** (<b>comp</b>ress <b>a</b> <b>lo</b>ng <b>set</b>up <b>bef</b>ore <b>i</b>t).
- **`/goal <condition>`**: <b>Cla</b>ude <b>kee</b>ps <b>work</b>ing <b>acr</b>oss <b>tur</b>ns <b>unt</b>il <b>a</b> <b>fa</b>st <b>evalu</b>ator <b>conf</b>irms <b>t</b>he <b>condi</b>tion; `/goal clear` <b>canc</b>els. <b>T</b>he <b>evalu</b>ator **reads only the transcript**, <b>s</b>o <b>t</b>he <b>condi</b>tion <b>mu</b>st <b>b</b>e <b>visi</b>ble <b>i</b>n <b>out</b>put (<b>e</b>.g. <b>te</b>st <b>resu</b>lts).
- **Loop**: <b>ru</b>ns <b>a</b> <b>pro</b>mpt <b>o</b>n <b>a</b> <b>fix</b>ed <b>o</b>r <b>se</b>lf-<b>pac</b>ed <b>inte</b>rval (<b>po</b>ll CI/<b>depl</b>oys). <b>E</b>sc <b>sto</b>ps <b>a</b> <b>se</b>lf-<b>pac</b>ed <b>lo</b>op <b>whi</b>le <b>wait</b>ing; <b>fix</b>ed-<b>inte</b>rval <b>loo</b>ps <b>r</b>un <b>unt</b>il <b>cance</b>lled <b>o</b>r **7 days**.
- **Worktrees** <b>f</b>or <b>para</b>llel <b>age</b>nts; <b>cle</b>an <b>workt</b>rees <b>au</b>to-<b>remo</b>ved <b>o</b>n <b>ex</b>it; **`.worktreeinclude`** <b>lis</b>ts <b>g</b>it-<b>igno</b>red <b>fil</b>es (<b>e</b>.g. `.env`) <b>t</b>o <b>co</b>py <b>in</b>to <b>ea</b>ch <b>work</b>tree.

## 7. Governing customizations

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

## 8. Put recurring work on a schedule (Claude Tag routines)

- <b>Rout</b>ines <b>i</b>n <b>a</b> <b>Sla</b>ck <b>chan</b>nel: <b>wee</b>kly/<b>dai</b>ly <b>repo</b>rts, <b>conti</b>nuous <b>monit</b>oring, <b>regu</b>lar <b>che</b>cks.
- <b>O</b>ne <b>mess</b>age: <b>wh</b>at <b>t</b>o <b>re</b>ad, <b>wh</b>at <b>t</b>o <b>lo</b>ok <b>f</b>or, <b>wh</b>at <b>t</b>o <b>po</b>st, <b>wh</b>en, <b>t</b>he <b>for</b>mat, <b>a</b>nd **what to do when there's nothing** (<b>e</b>.g. "<b>po</b>st <b>noth</b>ing", <b>s</b>o <b>a</b>ny <b>po</b>st <b>mea</b>ns <b>act</b>ion <b>nee</b>ded).
- <b>Sha</b>pe <b>i</b>t <b>b</b>y **replying to the first post's thread**; <b>Cla</b>ude <b>appl</b>ies <b>feed</b>back <b>t</b>o <b>lat</b>er <b>ru</b>ns.
- <b>Rout</b>ines **belong to the channel**: <b>li</b>st <b>wi</b>th `@Claude what routines do you have set up in this channel?` <b>o</b>r `@Claude !scheduled`; <b>pau</b>se/<b>cha</b>nge/<b>st</b>op <b>b</b>y <b>descr</b>ibing <b>o</b>r <b>nam</b>ing <b>th</b>em. <b>Th</b>ey <b>ke</b>ep <b>runn</b>ing <b>i</b>f <b>t</b>he <b>crea</b>tor <b>lea</b>ves; <b>any</b>one <b>i</b>n <b>t</b>he <b>chan</b>nel <b>c</b>an <b>pau</b>se <b>o</b>r <b>st</b>op.

## Quick-recall summary

- <b>Para</b>llel <b>sess</b>ions <b>i</b>n <b>workt</b>rees (2–3 <b>t</b>o <b>sta</b>rt, <b>cap</b>ped <b>b</b>y <b>rev</b>iew <b>capa</b>city); <b>subag</b>ents <b>f</b>or <b>repe</b>ated <b>jo</b>bs.
- <b>Feed</b>back <b>lo</b>op: <b>o</b>ne-<b>comm</b>and <b>che</b>cks, <b>quanti</b>fiable <b>targ</b>ets, <b>fail</b>ing <b>te</b>st <b>fir</b>st, <b>prot</b>ect <b>tes</b>ts <b>wi</b>th <b>a</b> <b>ho</b>ok.
- REVIEW.<b>m</b>d <b>pas</b>ses; <b>find</b>ings <b>nev</b>er <b>appr</b>ove/<b>blo</b>ck; <b>co</b>de <b>own</b>er <b>appr</b>oves; <b>rep</b>eat <b>mist</b>akes → CLAUDE.md.
- <b>Mana</b>ged <b>Co</b>de <b>Rev</b>iew = <b>find</b>ings <b>on</b>ly; <b>cla</b>ude-<b>co</b>de-<b>act</b>ion = <b>wo</b>rk <b>i</b>n CI (`prompt`, `trigger_phrase`, `claude_args`, `id-token: write`).
- <b>Sched</b>uled <b>tas</b>ks: <b>cr</b>on/HTTP/GitHub <b>trig</b>gers, ≥ <b>hou</b>rly, <b>fre</b>sh <b>clo</b>ne → `claude/` <b>bra</b>nch. `-p` + `--json-schema` → `structured_output`; `--resume`; `--bare` <b>ski</b>ps <b>con</b>fig <b>a</b>nd <b>nee</b>ds <b>a</b>n API <b>k</b>ey.
- <b>Stee</b>ring: <b>dire</b>cted `/compact`, <b>rew</b>ind <b>opti</b>ons, `/goal` (<b>trans</b>cript-<b>check</b>able), <b>lo</b>op (7-<b>d</b>ay <b>m</b>ax), `.worktreeinclude`.
- <b>Gover</b>nance: <b>capabi</b>lities, <b>cre</b>ate/<b>sha</b>re <b>rol</b>es, <b>fo</b>ur <b>distri</b>bution <b>cont</b>rols, <b>publi</b>shing <b>rev</b>iew (<b>n</b>o <b>se</b>lf-<b>appr</b>oval).
