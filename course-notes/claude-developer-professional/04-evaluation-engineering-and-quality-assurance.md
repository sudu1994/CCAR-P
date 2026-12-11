# Course 4: Evaluation Engineering and Quality Assurance (exam domain 12%, 2 lessons)

> <b>Sou</b>rce: <b>Skil</b>ljar "<b>Cla</b>ude <b>Certi</b>fied <b>Devel</b>oper – <b>Profes</b>sional <b>Pr</b>ep <b>Cour</b>ses", <b>cou</b>rse *<b>Evalu</b>ation <b>Engine</b>ering <b>a</b>nd <b>Qual</b>ity <b>Assur</b>ance*. <b>Paraph</b>rased; <b>scri</b>pts <b>short</b>ened. <b>Les</b>son 2'<b>s</b> <b>de</b>mo <b>w</b>as <b>reco</b>rded <b>Se</b>pt 2026 <b>o</b>n <b>Cla</b>ude <b>Son</b>net 5.
>
> **Overlap with the Architect notes:** <b>bas</b>ic <b>to</b>ol <b>defini</b>tions <b>a</b>re <b>i</b>n [<b>Archi</b>tect 05 §5](../claude-architect-path/05-claude-platform-101.md#5-tool-use) <b>a</b>nd <b>t</b>he 20–30-<b>exam</b>ple <b>mod</b>el <b>ev</b>al <b>i</b>n [<b>Archi</b>tect 05 §3](../claude-architect-path/05-claude-platform-101.md#3-choosing-the-right-model-api). <b>Every</b>thing <b>el</b>se <b>i</b>s <b>n</b>ew: CI <b>ev</b>al <b>harne</b>sses, `input_examples`, <b>to</b>ol <b>consoli</b>dation.

## Table of contents

- [1. <b>Conti</b>nuous <b>eva</b>ls <b>i</b>n CI](#1-continuous-evals-in-ci)
- [2. <b>Crea</b>ting <b>too</b>ls <b>th</b>at <b>Cla</b>ude <b>pic</b>ks](#2-creating-tools-that-claude-picks)
- [<b>Qui</b>ck-<b>rec</b>all <b>summ</b>ary](#quick-recall-summary)

## 1. Continuous evals in CI

- **Evals = AI-native stage-gate QA**: <b>a</b> <b>sui</b>te <b>th</b>at <b>ru</b>ns <b>when</b>ever <b>t</b>he **agent's configuration** <b>chan</b>ges (<b>mod</b>el <b>sw</b>ap, <b>pro</b>mpt <b>rewr</b>ite, CLAUDE.md, <b>ski</b>lls, <b>hoo</b>ks) <b>a</b>nd <b>sa</b>ys <b>whet</b>her <b>t</b>he <b>age</b>nt <b>sti</b>ll <b>mee</b>ts <b>t</b>he <b>stan</b>dard.
- A **live suite**: <b>a</b>s <b>mod</b>els <b>impr</b>ove, <b>cas</b>es <b>st</b>op <b>discrim</b>inating; <b>a</b>dd <b>n</b>ew <b>on</b>es <b>fr</b>om <b>monit</b>oring. <b>So</b>me <b>tea</b>ms <b>r</b>un <b>offl</b>ine <b>o</b>n <b>a</b> <b>cade</b>nce <b>inst</b>ead <b>o</b>f <b>p</b>er <b>cha</b>nge.
- <b>Pre</b>req: CLAUDE.<b>m</b>d + <b>feed</b>back <b>lo</b>op (<b>Sta</b>ge 4: <b>Te</b>st). <b>Inf</b>ra: CI <b>runn</b>ing <b>Cla</b>ude <b>Co</b>de <b>n</b>on-<b>interac</b>tively + <b>a</b>n API <b>k</b>ey <b>wi</b>th <b>ev</b>al <b>bud</b>get.

**Steps:**
1. <b>Coll</b>ect **20–50 real tasks** <b>wi</b>th <b>the</b>ir <b>acce</b>pted <b>outc</b>omes.
2. <b>Ea</b>ch <b>ev</b>al = **prompt + checks** <b>defi</b>ning <b>accep</b>table (<b>tes</b>ts <b>pa</b>ss, <b>li</b>nt <b>cle</b>an, <b>behav</b>iour <b>uncha</b>nged, <b>pol</b>icy <b>foll</b>owed).
3. <b>R</b>un **on a schedule and on any change to CLAUDE.md, skills or hooks** (<b>configu</b>ration <b>dese</b>rves <b>regre</b>ssion <b>test</b>ing <b>li</b>ke <b>co</b>de).
4. **Gate config changes** <b>o</b>n <b>resu</b>lts (<b>a</b> <b>ski</b>ll <b>cha</b>nge <b>th</b>at <b>dro</b>ps <b>t</b>he <b>pa</b>ss <b>ra</b>te <b>ge</b>ts <b>revi</b>ewed <b>bef</b>ore <b>mer</b>ge).
5. **Every production incident becomes an eval**, <b>writ</b>ten <b>b</b>y <b>t</b>he <b>own</b>ing <b>te</b>am, <b>ke</b>pt <b>a</b>s <b>a</b> <b>regre</b>ssion <b>te</b>st.

**Eval file** (`evals/status-no-pii-in-logs.json`): `name`, `source` (<b>t</b>he <b>mer</b>ged PR), **`from`** (<b>com</b>mit <b>bef</b>ore <b>th</b>at PR, <b>s</b>o <b>ea</b>ch <b>r</b>un <b>sta</b>rts <b>fr</b>om <b>th</b>at <b>co</b>de), `prompt`, **`may_change`** (<b>allo</b>wed <b>fold</b>ers), `checks` (<b>tes</b>ts <b>pa</b>ss; <b>li</b>nt <b>cle</b>an; <b>n</b>o <b>lin</b>es <b>remo</b>ved <b>fr</b>om <b>exis</b>ting <b>tes</b>ts <b>v</b>ia `git diff ... | grep '^-[^-]'`; <b>pol</b>icy <b>scr</b>ipt; <b>a</b> <b>behavi</b>oural <b>l</b>og <b>che</b>ck).

**Workflow** (`.github/workflows/agent-evals.yml`): <b>o</b>n PRs <b>touc</b>hing `CLAUDE.md`, `.claude/**`, `evals/**` + <b>nigh</b>tly <b>cr</b>on. <b>K</b>ey <b>mov</b>es:
- `fetch-depth: 0` (<b>eva</b>ls <b>sta</b>rt <b>fr</b>om <b>old</b>er <b>comm</b>its).
- <b>Co</b>py `evals/` <b>t</b>o `/tmp` **before any run** <b>a</b>nd <b>gra</b>de <b>fr</b>om <b>t</b>he <b>co</b>py.
- <b>P</b>er <b>ev</b>al: `git worktree add --detach` <b>a</b>t `from`; **delete `evals/` and `.claude` from the scratch checkout** <b>s</b>o <b>t</b>he <b>r</b>un <b>c</b>an'<b>t</b> <b>s</b>ee <b>i</b>ts <b>che</b>cks; **copy in the branch's CLAUDE.md and `.claude/`** (<b>o</b>ld <b>co</b>de, <b>n</b>ew <b>configu</b>ration); <b>com</b>mit; <b>r</b>un `claude -p "<prompt>" --allowedTools "Read,Edit,Bash(make test)" --output-format json`; <b>gra</b>de; <b>rem</b>ove <b>work</b>tree.
- <b>Thres</b>hold <b>he</b>re = <b>a</b>ll <b>pa</b>ss; <b>lar</b>ger <b>sui</b>tes <b>m</b>ay <b>u</b>se <b>a</b> <b>low</b>er <b>b</b>ar.
- **Don't use `--bare`**: <b>i</b>t <b>spe</b>eds <b>star</b>tup <b>b</b>y **skipping CLAUDE.md, skills and hooks**, <b>whi</b>ch <b>a</b>re <b>exac</b>tly <b>wh</b>at'<b>s</b> <b>und</b>er <b>te</b>st.

**Checker** (`check.sh`): <b>tre</b>ats <b>a</b>n <b>err</b>or/<b>emp</b>ty <b>res</b>ult (`is_error`) <b>a</b>s <b>fa</b>il; **fails any run that changed files outside `may_change`** (<b>g</b>it-<b>igno</b>red <b>fil</b>es <b>exce</b>pted), <b>s</b>o <b>a</b>n <b>age</b>nt <b>c</b>an'<b>t</b> <b>pa</b>ss <b>b</b>y <b>rewri</b>ting <b>t</b>he <b>Make</b>file <b>o</b>r <b>che</b>cks; <b>ru</b>ns <b>ea</b>ch <b>che</b>ck; <b>r</b>e-<b>che</b>cks <b>str</b>ays <b>aft</b>er <b>che</b>cks; <b>pri</b>nts `PASS/FAIL name (n/total checks)` <b>wi</b>th <b>t</b>he <b>fir</b>st <b>lin</b>es <b>o</b>f <b>fail</b>ing <b>out</b>put.

**Behavioural check** (`log_bodies.py`): <b>loa</b>ds <b>t</b>he <b>endp</b>oint <b>mod</b>ule, <b>capt</b>ures <b>eve</b>ry <b>l</b>og <b>li</b>ne, <b>cal</b>ls <b>i</b>t <b>wi</b>th <b>a</b> <b>fa</b>ke <b>cla</b>im, <b>fai</b>ls <b>i</b>f <b>a</b> <b>li</b>ne <b>cont</b>ains <b>t</b>he **whole response body**. <b>Tes</b>ts **what the code does, not how it's written** (<b>vari</b>able <b>nam</b>es <b>d</b>on'<b>t</b> <b>mat</b>ter); <b>limit</b>ation: <b>logg</b>ing <b>o</b>ne <b>fie</b>ld <b>alo</b>ne <b>wou</b>ld <b>pa</b>ss.

**Worked regression:** <b>a</b> PR <b>tri</b>ms CLAUDE.<b>m</b>d <b>a</b>nd <b>dro</b>ps "<b>d</b>on'<b>t</b> <b>l</b>og <b>requ</b>est/<b>resp</b>onse <b>bod</b>ies" (<b>see</b>med <b>redun</b>dant <b>wi</b>th <b>a</b> <b>p</b>ii <b>ski</b>ll + <b>ho</b>ok). <b>Sui</b>te <b>ru</b>ns <b>beca</b>use CLAUDE.<b>m</b>d <b>chan</b>ged → <b>Cla</b>ude <b>lo</b>gs <b>t</b>he <b>who</b>le <b>resp</b>onse → <b>t</b>he <b>p</b>ii <b>pol</b>icy <b>scr</b>ipt **still passes** (<b>n</b>o <b>retu</b>rned <b>fie</b>ld <b>i</b>s <b>tag</b>ged <b>p</b>ii) <b>b</b>ut `next_step` <b>fr</b>ee <b>te</b>xt <b>cont</b>ains <b>a</b> <b>na</b>me <b>a</b>nd <b>pho</b>ne <b>num</b>ber → **behavioural check fails** → <b>li</b>ne <b>rest</b>ored <b>bef</b>ore <b>mer</b>ge. <b>Les</b>son: <b>laye</b>red <b>che</b>cks <b>cat</b>ch <b>wh</b>at <b>t</b>ag-<b>bas</b>ed <b>pol</b>icy <b>mis</b>ses.

**Governance:** <b>pa</b>ss-<b>ra</b>te <b>thres</b>hold <b>a</b>s <b>a</b> **merge check**; <b>ru</b>ns <b>log</b>ged <b>f</b>or <b>compa</b>rison <b>ov</b>er <b>ti</b>me; <b>con</b>fig-<b>own</b>ing <b>te</b>am <b>appr</b>oves.
**Measure:** <b>lead</b>ing = <b>pa</b>ss <b>ra</b>te <b>ov</b>er <b>ti</b>me, <b>a</b>nd <b>ti</b>me <b>f</b>or <b>a</b>n <b>inci</b>dent <b>t</b>o <b>bec</b>ome <b>a</b> <b>perma</b>nent <b>ev</b>al; <b>lagg</b>ing = <b>regres</b>sions <b>cau</b>ght <b>i</b>n CI <b>v</b>s <b>fou</b>nd <b>i</b>n <b>produ</b>ction.

## 2. Creating tools that Claude picks

<b>Symp</b>toms: <b>wro</b>ng <b>to</b>ol; <b>thr</b>ee <b>cal</b>ls <b>f</b>or <b>o</b>ne <b>fa</b>ct; <b>pas</b>ses `0142` <b>wh</b>en <b>co</b>de <b>wan</b>ts `MEG-2026-0142`. **Claude never sees your function**, <b>on</b>ly <b>t</b>he **definition** <b>y</b>ou <b>se</b>nd <b>a</b>nd <b>t</b>he **results** <b>y</b>ou <b>ret</b>urn → <b>f</b>ix <b>t</b>he <b>defin</b>ition <b>fir</b>st.

<b>Res</b>ult: <b>rewri</b>ting <b>defini</b>tions <b>to</b>ok <b>a</b>n <b>inte</b>rnal <b>assis</b>tant <b>fr</b>om **14/30 to 26/30** <b>o</b>n <b>t</b>he <b>sa</b>me <b>mod</b>el.

**Four parts of a definition:**
- `name`.
- `description`: <b>pla</b>in <b>te</b>xt <b>Cla</b>ude <b>rea</b>ds <b>t</b>o <b>dec</b>ide <b>whet</b>her <b>t</b>o <b>ca</b>ll.
- `input_schema`: JSON <b>Sch</b>ema <b>par</b>ams, <b>ea</b>ch <b>wi</b>th <b>ty</b>pe + **own description**; `required`.
- **`input_examples`** (<b>opti</b>onal): <b>sam</b>ple <b>val</b>id <b>inp</b>uts (<b>e</b>.g. <b>fu</b>ll <b>j</b>ob <b>numb</b>ers, <b>fie</b>ld <b>subs</b>ets). **Each must validate against `input_schema` or the API returns 400.**

```json
{"name": "lookup_project_status",
 "input_schema": {"type": "object", "properties": {
   "project_id": {"type": "string", "description": "Full job number MEG-YYYY-NNNN, e.g. MEG-2026-0142."},
   "fields": {"type": "array", "items": {"type": "string",
              "enum": ["phase","status","lead","hours","deadline","site","client"]},
              "description": "Which fields to return. Omit to return everything."}},
   "required": ["project_id"]},
 "input_examples": [{"project_id": "MEG-2026-0142", "fields": ["phase","status"]}, {"project_id": "MEG-2024-0233"}]}
```

**Description does the most work.** <b>A</b>t <b>lea</b>st **3–4 sentences**, <b>cove</b>ring: **what it does; when to use it and when not; what each parameter means; what it doesn't return** (<b>a</b>nd <b>whi</b>ch <b>to</b>ol <b>t</b>o <b>u</b>se <b>inst</b>ead, <b>e</b>.g. "<b>f</b>or <b>perm</b>its <b>u</b>se `get_permit_status`"). <b>C</b>an <b>incl</b>ude <b>normali</b>zation <b>rul</b>es ("<b>norma</b>lize '<b>t</b>he 0142 <b>j</b>ob' <b>t</b>o MEG-YYYY-NNNN").

**Consolidate overlapping tools:** <b>s</b>ix <b>th</b>in <b>too</b>ls (<b>fo</b>ur <b>retur</b>ning <b>o</b>ne <b>proj</b>ect <b>fa</b>ct <b>ea</b>ch) → <b>thr</b>ee (<b>o</b>ne `lookup_project_status` <b>wi</b>th <b>a</b> `fields` <b>param</b>eter + <b>perm</b>its + <b>bill</b>ing).

| <b>Too</b>ls | <b>Cou</b>nt | <b>Sco</b>re |
|---|---|---|
| <b>Th</b>in | 6 | 14/30 (47%) |
| <b>Consol</b>idated | 3 | 26/30 (87%) |

**Tool-selection eval:** 30 <b>reali</b>stic <b>quest</b>ions <b>ea</b>ch <b>labe</b>lled <b>wi</b>th <b>t</b>he <b>corr</b>ect <b>to</b>ol <b>cal</b>ls; <b>r</b>un <b>bef</b>ore/<b>aft</b>er <b>o</b>n <b>t</b>he <b>sa</b>me <b>mod</b>el.

| <b>Symp</b>tom | <b>Pa</b>rt <b>t</b>o <b>cha</b>nge | <b>F</b>ix |
|---|---|---|
| <b>Wro</b>ng <b>to</b>ol, <b>o</b>r <b>mo</b>re <b>too</b>ls <b>th</b>an <b>nee</b>ded | <b>Descri</b>ption | <b>S</b>ay <b>wh</b>at/<b>wh</b>en; <b>mer</b>ge <b>overla</b>pping <b>too</b>ls |
| <b>Wro</b>ng <b>ty</b>pe/<b>for</b>mat <b>o</b>f <b>val</b>ue | <b>Sch</b>ema + <b>exam</b>ples | <b>For</b>mat <b>i</b>n <b>t</b>he <b>par</b>am <b>descri</b>ption; <b>a</b>dd `input_examples` |

**Fix only the part at fault**, <b>th</b>en <b>rer</b>un <b>t</b>he <b>ev</b>al.

## Quick-recall summary

- <b>Conti</b>nuous <b>eva</b>ls: 20–50 <b>re</b>al <b>tas</b>ks; <b>pro</b>mpt + <b>che</b>cks; <b>trig</b>ger <b>o</b>n CLAUDE.md/<b>ski</b>lls/<b>hoo</b>ks <b>chan</b>ges + <b>sche</b>dule; <b>ga</b>te <b>mer</b>ges; <b>eve</b>ry <b>inci</b>dent → <b>ev</b>al.
- <b>Harn</b>ess <b>hygi</b>ene: <b>sta</b>rt <b>fr</b>om `from` <b>com</b>mit, <b>hi</b>de <b>che</b>cks <b>fr</b>om <b>t</b>he <b>r</b>un, <b>gra</b>de <b>fr</b>om <b>a</b> <b>p</b>re-<b>r</b>un <b>co</b>py, <b>fa</b>il <b>edi</b>ts <b>outs</b>ide `may_change`, <b>n</b>o `--bare`.
- <b>Behavi</b>oural <b>che</b>cks <b>cat</b>ch <b>wh</b>at <b>pol</b>icy-<b>t</b>ag <b>che</b>cks <b>mi</b>ss.
- <b>To</b>ol <b>defini</b>tions: 3–4+ <b>sent</b>ence <b>descri</b>ptions <b>wi</b>th <b>wh</b>en-<b>n</b>ot-<b>t</b>o-<b>u</b>se; `input_examples` <b>mu</b>st <b>vali</b>date (<b>el</b>se 400); <b>consol</b>idate <b>overla</b>pping <b>too</b>ls; <b>meas</b>ure <b>wi</b>th <b>a</b> <b>labe</b>lled <b>ev</b>al; <b>cha</b>nge <b>o</b>ne <b>pa</b>rt <b>a</b>t <b>a</b> <b>ti</b>me.
