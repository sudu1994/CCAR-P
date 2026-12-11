# Course 1: Production Integration, Reliability, and Knowledge Grounding (exam domain 20%, 2 lessons)

> <b>Sou</b>rce: <b>Skil</b>ljar "<b>Cla</b>ude <b>Certi</b>fied <b>Devel</b>oper – <b>Profes</b>sional <b>Pr</b>ep <b>Cour</b>ses", <b>cou</b>rse *<b>Produ</b>ction <b>Integr</b>ation, <b>Reliab</b>ility, <b>a</b>nd <b>Knowl</b>edge <b>Groun</b>ding*. <b>Paraph</b>rased; <b>co</b>de <b>short</b>ened. <b>De</b>mo <b>reco</b>rded <b>Se</b>pt 2026 <b>o</b>n <b>Cla</b>ude <b>Son</b>net 5.
>
> **Overlap with the Architect notes:** <b>ser</b>ver <b>too</b>ls <b>a</b>nd <b>w</b>eb <b>sea</b>rch <b>bas</b>ics <b>a</b>re <b>i</b>n [<b>Archi</b>tect 05 §7](../claude-architect-path/05-claude-platform-101.md#7-built-in-tools); MCP <b>scop</b>ing <b>i</b>n [<b>Archi</b>tect 05 §9](../claude-architect-path/05-claude-platform-101.md#9-mcp-model-context-protocol-via-the-api); <b>hoo</b>ks <b>a</b>nd <b>permi</b>ssion <b>mod</b>es <b>i</b>n [<b>Archi</b>tect 06](../claude-architect-path/06-claude-code-101.md). **New here:** `allowed_domains`, <b>dyna</b>mic <b>filte</b>ring, `pause_turn`, <b>a</b>nd <b>t</b>he <b>who</b>le CI/CD <b>pl</b>ay.

## Table of contents

- [1. <b>W</b>eb <b>sea</b>rch: <b>answ</b>ers <b>fr</b>om <b>t</b>he <b>sit</b>es <b>y</b>ou <b>tru</b>st](#1-web-search-answers-from-the-sites-you-trust)
- [2. CI/CD <b>integr</b>ation <b>a</b>nd <b>deplo</b>yment](#2-cicd-integration-and-deployment)
- [<b>Qui</b>ck-<b>rec</b>all <b>summ</b>ary](#quick-recall-summary)

## 1. Web search: answers from the sites you trust

<b>Ca</b>se: <b>a</b>n <b>engine</b>ering <b>consul</b>tancy (<b>Meri</b>dian) <b>mu</b>st <b>ver</b>ify <b>fo</b>ur <b>Cana</b>dian <b>stand</b>ards <b>cit</b>ed <b>b</b>y <b>cla</b>use, <b>beca</b>use <b>i</b>t <b>carr</b>ies <b>liabi</b>lity <b>f</b>or <b>wro</b>ng <b>refer</b>ences.

- <b>W</b>eb <b>sea</b>rch <b>i</b>s <b>a</b> **server tool**: <b>o</b>ne <b>ent</b>ry <b>i</b>n `tools`, <b>n</b>o <b>hand</b>ler, <b>n</b>o `tool_result` <b>t</b>o <b>se</b>nd. `type` <b>pic</b>ks <b>t</b>he <b>vers</b>ion (<b>e</b>.g. `web_search_20260209`; <b>co</b>py <b>curr</b>ent <b>val</b>ues <b>fr</b>om <b>t</b>he <b>to</b>ol <b>refer</b>ence); `name` <b>i</b>s <b>alw</b>ays `web_search`.
- **Dynamic filtering:** <b>o</b>n <b>Cla</b>ude 4.6+ <b>wi</b>th `web_search_20260209`+, <b>o</b>n <b>b</b>y <b>defa</b>ult. <b>Cla</b>ude <b>ru</b>ns <b>co</b>de <b>t</b>o <b>fil</b>ter <b>resu</b>lts <b>s</b>o <b>on</b>ly <b>rele</b>vant <b>cont</b>ent <b>reac</b>hes <b>t</b>he <b>cont</b>ext <b>win</b>dow (<b>few</b>er <b>tok</b>ens).
- <b>Usua</b>lly <b>a</b>ll <b>searc</b>hing <b>happ</b>ens <b>i</b>n **one request**. <b>I</b>f <b>t</b>he API <b>retu</b>rns **`stop_reason: "pause_turn"`**, <b>se</b>nd <b>t</b>he <b>resp</b>onse <b>cont</b>ent <b>ba</b>ck <b>a</b>s <b>a</b>n <b>assis</b>tant <b>mess</b>age **with the same tools** <b>a</b>nd <b>Cla</b>ude <b>conti</b>nues.
- <b>Ea</b>ch <b>sea</b>rch <b>i</b>s **billed on top of tokens**. **Not every cloud platform offers web search** (<b>rela</b>ted: <b>Cla</b>ude <b>Co</b>de'<b>s</b> WebSearch <b>to</b>ol <b>i</b>s <b>unavai</b>lable <b>o</b>n <b>Bedr</b>ock, <b>s</b>ee <b>Archi</b>tect 10).
- **`allowed_domains`**: <b>li</b>st <b>o</b>f **bare domains** (<b>n</b>o `https://`), **subdomains included**; <b>restr</b>icts <b>resu</b>lts <b>t</b>o <b>sour</b>ces <b>y</b>ou <b>c</b>an <b>sta</b>nd <b>beh</b>ind (<b>he</b>re <b>csag</b>roup.org, <b>cwbg</b>roup.org, <b>onta</b>rio.ca, <b>can</b>ada.ca).
- <b>Read</b>ing <b>out</b>put: <b>t</b>he <b>ans</b>wer <b>m</b>ay <b>sp</b>an **several text blocks** <b>wi</b>th <b>sear</b>ches <b>betw</b>een → <b>jo</b>in <b>a</b>ll `text` <b>blo</b>cks. <b>Ea</b>ch <b>sea</b>rch <b>ad</b>ds <b>a</b> **`web_search_tool_result`** <b>blo</b>ck <b>who</b>se <b>resu</b>lts <b>ha</b>ve `title` <b>a</b>nd `url`.

```python
TOOLS = [{"type": "web_search_20260209", "name": "web_search",
          "allowed_domains": ["csagroup.org", "cwbgroup.org", "ontario.ca", "canada.ca"]}]
answer = "".join(b.text for b in resp.content if b.type == "text")
```

<b>Res</b>ult <b>i</b>n <b>t</b>he <b>de</b>mo: 2 <b>refer</b>ences <b>corr</b>ect, 1 <b>corr</b>ect <b>exc</b>ept <b>a</b> <b>subcl</b>ause <b>num</b>ber, 1 <b>wro</b>ng.

## 2. CI/CD integration and deployment

**Shift:** <b>tradit</b>ional <b>pipel</b>ines <b>r</b>un <b>determi</b>nistic <b>scri</b>pts <b>a</b>nd <b>wa</b>it <b>f</b>or <b>hum</b>ans <b>o</b>n <b>judg</b>ment <b>ste</b>ps (<b>fla</b>ky <b>tes</b>ts, <b>chang</b>elogs, <b>w</b>hy <b>t</b>he <b>bui</b>ld <b>bro</b>ke). AI-<b>nat</b>ive: <b>Cla</b>ude <b>ru</b>ns **non-interactively** <b>f</b>or <b>judg</b>ment <b>ste</b>ps, **sandboxed with scoped credentials**; <b>deplo</b>yment <b>expo</b>sed <b>v</b>ia **MCP**, <b>ins</b>ide <b>p</b>er-<b>enviro</b>nment <b>gat</b>es.

**Prerequisites:** AI <b>i</b>n <b>t</b>he PR <b>rev</b>iew <b>lo</b>op <b>a</b>nd **hooks as approval gates** <b>fir</b>st (<b>gat</b>es <b>mu</b>st <b>exi</b>st <b>bef</b>ore <b>autom</b>ation <b>accele</b>rates <b>thro</b>ugh <b>th</b>em).
**Infrastructure:** CI <b>wi</b>th **`claude-code-action`** <b>o</b>r <b>a</b>ny <b>run</b>ner <b>call</b>ing **`claude -p`**; <b>mod</b>el <b>v</b>ia API <b>o</b>r <b>Bedr</b>ock/<b>Foun</b>dry/<b>Ver</b>tex (<b>i</b>f <b>traf</b>fic <b>mu</b>st <b>st</b>ay <b>o</b>n <b>t</b>he <b>clo</b>ud <b>agree</b>ment); MCP <b>serv</b>ers <b>f</b>or <b>dep</b>loy <b>targ</b>ets; <b>a</b> <b>sand</b>box <b>prof</b>ile <b>wi</b>th **no standing production credentials**.

**Execution steps:**
1. <b>Sta</b>rt <b>wi</b>th **read-only** <b>judg</b>ment <b>ste</b>ps (`claude -p` <b>t</b>o <b>tri</b>age <b>a</b> <b>fai</b>led <b>bui</b>ld, <b>summa</b>rize <b>a</b> <b>fla</b>ky <b>te</b>st, <b>dra</b>ft <b>a</b> <b>chang</b>elog).
2. <b>A</b>dd **write steps behind existing gates** (<b>li</b>nt <b>fix</b>es, <b>gener</b>ated <b>do</b>cs, <b>rev</b>iew <b>comm</b>ents <b>v</b>ia `@claude` <b>ment</b>ions). <b>Every</b>thing <b>arri</b>ves <b>a</b>s <b>a</b> **PR through branch protection**; <b>n</b>o <b>rou</b>te <b>t</b>o <b>pu</b>sh <b>t</b>o <b>ma</b>in.
3. **Sandbox**: <b>conta</b>iners, <b>netw</b>ork <b>pol</b>icy, <b>sho</b>rt-<b>liv</b>ed <b>sco</b>ped <b>tok</b>ens, <b>n</b>o <b>pr</b>od <b>cre</b>ds <b>b</b>y <b>defa</b>ult.
4. **Deployment via MCP**: <b>dep</b>loy/<b>sta</b>tus/<b>roll</b>back <b>a</b>s <b>too</b>ls <b>sco</b>ped <b>p</b>er <b>enviro</b>nment = <b>a</b>n **allowlist**, <b>n</b>ot <b>a</b> <b>she</b>ll <b>scr</b>ipt <b>wi</b>th <b>creden</b>tials.
5. **Tier autonomy by environment**: <b>d</b>ev <b>depl</b>oys <b>fre</b>ely; <b>stag</b>ing <b>i</b>n <b>betw</b>een; <b>pr</b>od = <b>age</b>nt <b>prep</b>ares, **release manager authorizes**, <b>enfo</b>rced <b>b</b>y <b>a</b> <b>ho</b>ok.
6. **Rollback** = <b>t</b>he <b>mo</b>st <b>rehea</b>rsed <b>pa</b>th: <b>o</b>ne <b>comm</b>and <b>t</b>he <b>age</b>nt <b>c</b>an <b>r</b>un, <b>exerc</b>ised <b>regul</b>arly <b>i</b>n <b>stag</b>ing (<b>us</b>ed <b>b</b>y <b>t</b>he "<b>clos</b>ing <b>t</b>he <b>lo</b>op" <b>pl</b>ay <b>wh</b>en <b>a</b> <b>cont</b>rol <b>ba</b>nd <b>i</b>s <b>brea</b>ched).

```yaml
- name: Triage failed build
  if: failure()
  run: claude -p "Read out/build.log. Identify the likely cause, flaky or real, three-line summary." >> triage.md
```

**Per-environment MCP servers** (`.mcp.json`: `deploy-dev`, `deploy-staging`, `deploy-prod`, <b>ea</b>ch `type: http` <b>wi</b>th <b>i</b>ts <b>o</b>wn <b>bea</b>rer <b>tok</b>en <b>e</b>nv <b>v</b>ar). <b>W</b>hy <b>sepa</b>rate <b>serv</b>ers: **an MCP allow rule names server + tool, not arguments**, <b>s</b>o <b>on</b>ly <b>sepa</b>rate <b>serv</b>ers <b>l</b>et <b>a</b>n <b>allow</b>list <b>te</b>ll <b>stag</b>ing <b>fr</b>om <b>pr</b>od. <b>Too</b>ls: `release` (<b>vers</b>ion, + <b>tic</b>ket <b>i</b>n <b>pr</b>od), `status` (5xx <b>ra</b>te <b>p</b>er <b>endp</b>oint, 5 <b>m</b>in <b>aft</b>er <b>la</b>st <b>rele</b>ase), `rollback`.

```yaml
- name: Release to staging, roll back if unhealthy
  env:
    DEPLOY_STAGING_TOKEN: ${{ secrets.DEPLOY_STAGING_TOKEN }}   # no other env's token
  run: >
    claude -p "Release ${{ github.sha }} to staging, call status, roll back if any 5xx > 1%, write 3 release-note lines."
    --allowedTools "mcp__deploy-staging__release,mcp__deploy-staging__status,mcp__deploy-staging__rollback"
    --permission-mode dontAsk >> release-notes.md
```

- **`dontAsk` mode** <b>den</b>ies <b>a</b>ny <b>ca</b>ll <b>th</b>at <b>wou</b>ld <b>other</b>wise <b>pro</b>mpt → <b>o</b>ff-<b>li</b>st <b>too</b>ls <b>refu</b>sed, <b>j</b>ob <b>nev</b>er <b>han</b>gs.
- <b>To</b>ol <b>nam</b>ing <b>i</b>n <b>all</b>ow <b>rul</b>es: `mcp__<server>__<tool>`.
- **PreToolUse hook on release tools**:

| <b>E</b>nv | <b>Allow</b>list | <b>Rele</b>ase | <b>Appr</b>over |
|---|---|---|---|
| <b>D</b>ev | <b>rele</b>ase, <b>sta</b>tus, <b>roll</b>back | <b>Ho</b>ok <b>all</b>ows | <b>Nob</b>ody |
| <b>Stag</b>ing | <b>rele</b>ase, <b>sta</b>tus, <b>roll</b>back | <b>Ho</b>ok <b>as</b>ks, <b>o</b>r <b>all</b>ows <b>fr</b>om <b>pipe</b>line <b>o</b>n <b>ma</b>in | <b>Engi</b>neer <b>o</b>r <b>appr</b>oved <b>mer</b>ge |
| <b>Pr</b>od | <b>sta</b>tus, <b>roll</b>back | **Denied unless the hook allows** | <b>Rele</b>ase <b>mana</b>ger <b>v</b>ia <b>cha</b>nge <b>tic</b>ket |

- <b>I</b>n `dontAsk`, <b>a</b> <b>ca</b>ll <b>a</b> PreToolUse <b>ho</b>ok **approves** <b>sti</b>ll <b>ru</b>ns; <b>wi</b>th `release` <b>o</b>ff <b>t</b>he <b>pr</b>od <b>allow</b>list, <b>t</b>he <b>ho</b>ok'<b>s</b> <b>all</b>ow <b>i</b>s <b>t</b>he <b>on</b>ly <b>w</b>ay <b>thro</b>ugh → **fails closed** <b>i</b>f <b>t</b>he <b>ho</b>ok <b>doe</b>sn'<b>t</b> <b>r</b>un. `rollback` <b>sta</b>ys <b>allo</b>wed (<b>p</b>re-<b>appr</b>oved <b>runb</b>ook).
- <b>Wi</b>th <b>mana</b>ged <b>sett</b>ings **`allowManagedHooksOnly`**, <b>t</b>he <b>ho</b>ok <b>mu</b>st <b>li</b>ve <b>i</b>n <b>mana</b>ged <b>sett</b>ings; <b>wi</b>th **`allowManagedMcpServersOnly`**, <b>serv</b>ers <b>mu</b>st <b>b</b>e <b>o</b>n <b>t</b>he <b>mana</b>ged <b>allow</b>list.

**Governance:** <b>age</b>nt <b>m</b>ay <b>a</b>ct **up to the production gate, never past it**. <b>Bra</b>nch <b>prote</b>ction (<b>a</b>ll <b>wri</b>tes <b>bec</b>ome PRs); <b>pr</b>od <b>dep</b>loy <b>ho</b>ok <b>nee</b>ds <b>a</b> <b>nam</b>ed <b>rele</b>ase <b>mana</b>ger; <b>ea</b>ch <b>n</b>on-<b>intera</b>ctive <b>r</b>un <b>ac</b>ts <b>und</b>er <b>t</b>he **agent's own identity** (<b>lo</b>gs <b>sepa</b>rate <b>age</b>nt <b>fr</b>om <b>trigg</b>ering <b>engi</b>neer); <b>p</b>er-<b>enviro</b>nment <b>permi</b>ssion <b>tie</b>rs.

**Measure:** <b>lead</b>ing = <b>sha</b>re <b>o</b>f <b>pipe</b>line <b>fail</b>ures <b>tria</b>ged <b>with</b>out <b>pag</b>ing <b>a</b> <b>hum</b>an (CI <b>lo</b>gs); <b>lagg</b>ing = **DORA** <b>metr</b>ics.

## Quick-recall summary

- <b>W</b>eb <b>sea</b>rch: <b>ser</b>ver <b>to</b>ol, `allowed_domains` (<b>ba</b>re, <b>subdo</b>mains <b>incl</b>uded), <b>dyna</b>mic <b>filte</b>ring, `pause_turn` → <b>res</b>end <b>wi</b>th <b>sa</b>me <b>too</b>ls, <b>jo</b>in <b>te</b>xt <b>blo</b>cks, <b>bil</b>led <b>p</b>er <b>sea</b>rch.
- CI: `claude -p` / `claude-code-action`; <b>re</b>ad-<b>on</b>ly <b>fir</b>st; <b>wri</b>tes <b>v</b>ia PRs; <b>sand</b>box <b>wi</b>th <b>n</b>o <b>pr</b>od <b>cre</b>ds.
- <b>O</b>ne MCP <b>ser</b>ver <b>p</b>er <b>enviro</b>nment <b>beca</b>use <b>all</b>ow <b>rul</b>es <b>c</b>an'<b>t</b> <b>s</b>ee <b>argum</b>ents; `--allowedTools` + `--permission-mode dontAsk`.
- PreToolUse <b>ho</b>ok = <b>produ</b>ction <b>ga</b>te; <b>fai</b>ls <b>clo</b>sed; <b>roll</b>back <b>rehea</b>rsed <b>a</b>nd <b>p</b>re-<b>appr</b>oved.
