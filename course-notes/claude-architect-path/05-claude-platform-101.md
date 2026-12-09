# Course 5: Claude Platform 101 (~90 min, 14 lessons)

> <b>Sou</b>rce: <b>Skil</b>ljar <b>pa</b>th "<b>Cla</b>ude <b>Archi</b>tect", <b>cou</b>rse *<b>Cla</b>ude <b>Plat</b>form 101*. <b>Paraph</b>rased. <b>Co</b>de <b>samp</b>les <b>short</b>ened. <b>Mod</b>el IDs <b>i</b>n <b>t</b>he <b>cou</b>rse <b>we</b>re <b>curr</b>ent <b>a</b>t <b>recor</b>ding; <b>co</b>py <b>curr</b>ent IDs <b>fr</b>om <b>t</b>he <b>mod</b>els <b>over</b>view.

## Table of contents

- [1. <b>Wh</b>at <b>t</b>he <b>Cla</b>ude <b>Plat</b>form <b>i</b>s](#1-what-the-claude-platform-is)
- [2. <b>Yo</b>ur <b>fir</b>st API <b>ca</b>ll](#2-your-first-api-call)
- [3. <b>Choo</b>sing <b>t</b>he <b>rig</b>ht <b>mod</b>el (API)](#3-choosing-the-right-model-api)
- [4. <b>T</b>he <b>age</b>nt <b>lo</b>op](#4-the-agent-loop)
- [5. <b>To</b>ol <b>u</b>se](#5-tool-use)
- [6. <b>Exte</b>nded <b>thin</b>king](#6-extended-thinking)
- [7. <b>Bui</b>lt-<b>i</b>n <b>too</b>ls](#7-built-in-tools)
- [8. <b>Ski</b>lls (API)](#8-skills-api)
- [9. MCP (<b>Mod</b>el <b>Cont</b>ext <b>Prot</b>ocol) <b>v</b>ia <b>t</b>he API](#9-mcp-model-context-protocol-via-the-api)
- [10. <b>Cont</b>ext <b>manag</b>ement (API)](#10-context-management-api)
- [11. <b>Wh</b>at <b>mana</b>ged <b>age</b>nts <b>a</b>re](#11-what-managed-agents-are)
- [12. <b>Buil</b>ding <b>yo</b>ur <b>fir</b>st <b>mana</b>ged <b>age</b>nt](#12-building-your-first-managed-agent)
- [13. <b>Buil</b>ding <b>wi</b>th <b>Cla</b>ude <b>Co</b>de](#13-building-with-claude-code)
- [<b>Qui</b>ck-<b>rec</b>all <b>summ</b>ary](#quick-recall-summary)

## 1. What the Claude Platform is

- <b>Anthr</b>opic'<b>s</b> <b>infrast</b>ructure <b>f</b>or <b>buil</b>ding <b>wi</b>th <b>Cla</b>ude **programmatically**: REST API, SDKs, CLIs, <b>a</b>nd <b>t</b>he **Claude Console** (API <b>ke</b>ys, <b>usa</b>ge, <b>mana</b>ged <b>age</b>nts, <b>pro</b>mpt <b>test</b>ing).
- <b>Thr</b>ee <b>lay</b>ers: **Primitives** (<b>Mess</b>ages API, <b>to</b>ol <b>u</b>se, <b>fil</b>es, <b>w</b>eb <b>sea</b>rch, <b>co</b>de <b>execu</b>tion, MCP <b>serv</b>ers, <b>ski</b>lls) → **Infrastructure** (<b>mana</b>ged <b>age</b>nts, <b>retr</b>ies, <b>que</b>ues, <b>observa</b>bility) → **Controls** (<b>dashb</b>oards, <b>eva</b>ls). <b>Short</b>hand: *<b>bui</b>ld <b>wi</b>th <b>primi</b>tives, <b>sca</b>le <b>o</b>n <b>infrast</b>ructure, <b>r</b>un <b>wi</b>th <b>cont</b>rol.*
- <b>Cons</b>ole <b>mirr</b>ors <b>th</b>is: <b>Sess</b>ions <b>pa</b>ge (<b>mana</b>ged <b>age</b>nt <b>sess</b>ions), <b>Usa</b>ge <b>pa</b>ge.
- <b>Exam</b>ple: <b>he</b>lp-<b>de</b>sk "<b>dra</b>ft <b>rep</b>ly" <b>but</b>ton = <b>o</b>ne `messages.create` <b>wi</b>th `model` (<b>Hai</b>ku <b>f</b>or <b>sim</b>ple <b>draf</b>ting), `max_tokens`, `system` (<b>to</b>ne/<b>guide</b>lines), `messages` (<b>tic</b>ket <b>a</b>s `user`). <b>Y</b>ou <b>a</b>dd <b>Cla</b>ude <b>in</b>to <b>a</b>n <b>exis</b>ting <b>prod</b>uct <b>rat</b>her <b>th</b>an <b>buil</b>ding <b>a</b> <b>chat</b>bot.

## 2. Your first API call

- <b>G</b>et <b>a</b> <b>k</b>ey <b>a</b>t <b>plat</b>form.claude.com; <b>che</b>ck <b>cre</b>dit <b>o</b>n <b>t</b>he <b>Bill</b>ing <b>pa</b>ge.
- <b>P</b>ut `ANTHROPIC_API_KEY=...` <b>i</b>n `.env.local`, <b>a</b>dd <b>i</b>t <b>t</b>o `.gitignore`; <b>nev</b>er <b>hard</b>code <b>ke</b>ys.
- `npm install @anthropic-ai/sdk`. <b>R</b>un TS <b>wi</b>th <b>No</b>de 24+: `node --env-file=.env.local review.mts`.
- <b>Requ</b>est <b>anat</b>omy: **model, max_tokens, messages** (`user`/`assistant` <b>rol</b>es). <b>Opti</b>onal **system** <b>sha</b>pes <b>pers</b>ona.
- `response.content` <b>i</b>s <b>a</b>n **array of blocks** (<b>te</b>xt, tool_use, <b>thin</b>king…): <b>lo</b>op <b>a</b>nd <b>che</b>ck `block.type`.

```ts
const msg = await client.messages.create({
  model: "<model-id>", max_tokens: 2048,
  system: "You are a terse senior code reviewer. One paragraph.",
  messages: [{ role: "user", content: `Review this code:\n${code}` }],
});
for (const b of msg.content) if (b.type === "text") console.log(b.text);
```

- <b>Produc</b>tized: <b>sa</b>me <b>ca</b>ll <b>ins</b>ide <b>a</b> <b>rou</b>te <b>hand</b>ler (<b>e</b>.g. <b>summa</b>rize <b>a</b> <b>trans</b>cript → <b>sa</b>ve <b>insi</b>ghts/<b>ris</b>ks <b>o</b>n <b>t</b>he DB <b>r</b>ow).

## 3. Choosing the right model (API)

| <b>Ti</b>er | <b>U</b>se |
|---|---|
| <b>Fab</b>le | <b>Abo</b>ve <b>Op</b>us; <b>toug</b>hest <b>chall</b>enges; <b>cos</b>ts <b>mo</b>re <b>th</b>an <b>Op</b>us |
| <b>Op</b>us | <b>Mo</b>st <b>capa</b>ble <b>co</b>re <b>ti</b>er; <b>slow</b>est, <b>pric</b>iest; <b>de</b>ep <b>reaso</b>ning, <b>comp</b>lex <b>anal</b>ysis, <b>mul</b>ti-<b>st</b>ep <b>cod</b>ing, <b>nuan</b>ced <b>writ</b>ing |
| <b>Son</b>net | <b>Bala</b>nced; <b>mo</b>st <b>produ</b>ction <b>wo</b>rk |
| <b>Hai</b>ku | <b>Fast</b>est, <b>chea</b>pest; <b>classif</b>ication, <b>extra</b>ction, <b>rout</b>ing <b>a</b>t <b>vol</b>ume |

- <b>Bui</b>ld <b>a</b> **simple eval first**: 20–30 <b>represe</b>ntative <b>re</b>al <b>exam</b>ples, <b>sco</b>red <b>agai</b>nst <b>wh</b>at "<b>go</b>od" <b>mea</b>ns.
- <b>R</b>un **Haiku first, step up only if quality fails** (<b>Hai</b>ku → <b>Son</b>net → <b>Op</b>us). *<b>T</b>he <b>rig</b>ht <b>mod</b>el <b>i</b>s <b>t</b>he <b>chea</b>pest <b>o</b>ne <b>who</b>se <b>out</b>put <b>y</b>ou'<b>d</b> <b>sh</b>ip.*
- `response.usage` <b>retu</b>rns `input_tokens` / `output_tokens` (<b>wh</b>at <b>y</b>ou'<b>r</b>e <b>bil</b>led <b>o</b>n).
- <b>Rec</b>ent <b>mod</b>els **think by default** <b>a</b>nd <b>thin</b>king <b>tok</b>ens <b>cou</b>nt <b>tow</b>ard `max_tokens`: <b>lea</b>ve <b>ro</b>om.
- <b>Produ</b>ction: **route per task in one endpoint** (<b>clas</b>sify <b>wi</b>th <b>Hai</b>ku, <b>dra</b>ft <b>cli</b>ent <b>upda</b>tes <b>wi</b>th <b>Son</b>net, RFP <b>respo</b>nses <b>wi</b>th <b>Op</b>us).

## 4. The agent loop

**Agent** = <b>Cla</b>ude <b>runn</b>ing <b>bo</b>th <b>sid</b>es <b>o</b>f <b>t</b>he <b>lo</b>op <b>with</b>out <b>a</b> <b>hum</b>an: <b>g</b>et <b>ta</b>sk → <b>pi</b>ck <b>to</b>ol → <b>exec</b>ute → <b>rep</b>eat <b>unt</b>il <b>do</b>ne.

<b>Lo</b>op:
1. <b>Se</b>nd <b>mess</b>ages + `tools`.
2. <b>Cla</b>ude <b>retu</b>rns <b>a</b> <b>fin</b>al <b>ans</b>wer <b>o</b>r <b>a</b> `tool_use` <b>requ</b>est.
3. <b>Yo</b>ur <b>co</b>de <b>ru</b>ns <b>t</b>he <b>to</b>ol.
4. <b>Se</b>nd <b>ba</b>ck <b>a</b> `tool_result` (<b>wi</b>th <b>matc</b>hing `tool_use_id`).
5. <b>Rep</b>eat <b>whi</b>le `stop_reason == "tool_use"`. `end_turn` = <b>do</b>ne. **Any other stop reason also ends the loop.**

```python
while True:
    r = client.messages.create(model=M, max_tokens=1024, tools=tools, messages=messages)
    if r.stop_reason == "end_turn":
        print(text_of(r)); break
    elif r.stop_reason == "tool_use":
        results = [{"type": "tool_result", "tool_use_id": b.id, "content": run_tool(b.name, b.input)}
                   for b in r.content if b.type == "tool_use"]
        messages += [{"role": "assistant", "content": r.content},
                     {"role": "user", "content": results}]
    else:  # max_tokens, refusal, ...
        print("Stopped early:", r.stop_reason); break
```

- <b>To</b>ol <b>defin</b>ition = `name`, `description`, `input_schema` (JSON <b>Sch</b>ema).
- **Don't omit the else branch**: <b>a</b> <b>rep</b>ly <b>c</b>ut <b>a</b>t `max_tokens` <b>ad</b>ds <b>noth</b>ing <b>t</b>o `messages`, <b>s</b>o <b>t</b>he <b>lo</b>op <b>wou</b>ld <b>res</b>end (<b>a</b>nd <b>r</b>e-<b>p</b>ay <b>f</b>or) <b>t</b>he <b>sa</b>me <b>requ</b>est <b>fore</b>ver.
- <b>Pyt</b>hon <b>set</b>up: `python3 -m venv .venv`, `pip install anthropic python-dotenv`, `load_dotenv(".env.local")`.
- <b>Weat</b>her <b>de</b>mo = 2 API <b>cal</b>ls, 1 <b>to</b>ol <b>execu</b>tion, 1 <b>ans</b>wer.
- <b>Produ</b>ction <b>exam</b>ple: <b>compl</b>iance <b>age</b>nt <b>rea</b>ds <b>a</b> <b>struc</b>tural <b>rep</b>ort, <b>loo</b>ks <b>u</b>p <b>buil</b>ding <b>cod</b>es <b>v</b>ia <b>a</b> <b>to</b>ol, <b>wri</b>tes <b>find</b>ings <b>t</b>o DB; <b>stre</b>ams <b>t</b>o UI <b>v</b>ia <b>ser</b>ver-<b>se</b>nt <b>eve</b>nts. <b>Sa</b>me <b>lo</b>op, <b>re</b>al <b>too</b>ls.
- **You own the loop and tools; Claude owns the reasoning.** <b>Mana</b>ged <b>age</b>nts <b>r</b>un <b>th</b>is <b>lo</b>op <b>f</b>or <b>y</b>ou.

## 5. Tool use

- A **tool** = <b>a</b> <b>func</b>tion <b>y</b>ou <b>def</b>ine <b>a</b>nd <b>exp</b>ose. **Claude requests; your code executes**; <b>t</b>he <b>res</b>ult <b>go</b>es <b>ba</b>ck; <b>Cla</b>ude <b>conti</b>nues.
- <b>Defin</b>ition = JSON <b>Sch</b>ema <b>wi</b>th **name, description, input_schema**, <b>pas</b>sed <b>a</b>s <b>t</b>he `tools` <b>arr</b>ay.
- **The description is what Claude reads to decide.** <b>Vag</b>ue <b>descri</b>ptions <b>a</b>re <b>t</b>he #1 <b>rea</b>son <b>age</b>nts <b>misf</b>ire <b>o</b>r <b>ign</b>ore <b>too</b>ls.
- `stop_reason: "tool_use"` → <b>r</b>un <b>to</b>ol → <b>se</b>nd <b>a</b> `user` <b>mess</b>age <b>conta</b>ining <b>a</b> `tool_result` <b>blo</b>ck <b>wi</b>th <b>t</b>he <b>matc</b>hing `tool_use_id`.
- <b>Mult</b>iple <b>too</b>ls: <b>Cla</b>ude <b>pic</b>ks <b>whi</b>ch <b>a</b>nd <b>i</b>n <b>wh</b>at <b>ord</b>er (<b>somet</b>imes <b>seve</b>ral <b>i</b>n <b>o</b>ne <b>tu</b>rn). <b>Disp</b>atch <b>o</b>n `name` (<b>swi</b>tch); <b>add</b>ing <b>a</b> <b>to</b>ol = <b>a</b>dd <b>t</b>o <b>arr</b>ay + <b>a</b>dd <b>a</b> <b>ca</b>se.
- **Tool runner** (<b>be</b>ta, <b>i</b>n <b>t</b>he TS, <b>Pyt</b>hon, <b>Ru</b>by, C#, <b>G</b>o, <b>Ja</b>va, PHP SDKs) <b>ru</b>ns <b>t</b>he <b>who</b>le tool_use/tool_result <b>lo</b>op. <b>I</b>n TS <b>u</b>se `betaZodTool()` (<b>Z</b>od ≥ 3.25.0) <b>wi</b>th `name`, `description`, `inputSchema`, `run`; <b>th</b>en `client.beta.messages.toolRunner({...tools})` <b>a</b>nd `await` <b>i</b>t <b>f</b>or <b>t</b>he <b>fin</b>al <b>mess</b>age. <b>Z</b>od <b>al</b>so <b>valid</b>ates <b>Cla</b>ude'<b>s</b> <b>inp</b>ut.
- <b>Re</b>al <b>too</b>ls <b>a</b>re <b>th</b>in <b>wrap</b>pers <b>aro</b>und <b>funct</b>ions <b>y</b>ou <b>alre</b>ady <b>ha</b>ve (<b>e</b>.g. `lookup_building_code`, `search_building_code`).
- <b>Spec</b>trum: <b>r</b>un <b>t</b>he <b>lo</b>op <b>your</b>self → <b>to</b>ol <b>run</b>ner → <b>mana</b>ged <b>age</b>nts (<b>who</b>le <b>age</b>nt <b>hos</b>ted).

## 6. Extended thinking

- <b>Cla</b>ude <b>reas</b>ons <b>st</b>ep <b>b</b>y <b>st</b>ep (<b>cha</b>in <b>o</b>f <b>thou</b>ght) <b>bef</b>ore <b>answe</b>ring; <b>prev</b>ents <b>confi</b>dent <b>wro</b>ng <b>answ</b>ers <b>o</b>n <b>mul</b>ti-<b>st</b>ep <b>prob</b>lems.
- <b>O</b>n <b>Op</b>us 5: **adaptive thinking, on by default, no token budget**; <b>Cla</b>ude <b>deci</b>des <b>wh</b>en <b>a</b>nd <b>h</b>ow <b>mu</b>ch.
- <b>Thin</b>king <b>te</b>xt <b>i</b>s <b>hid</b>den <b>unl</b>ess `thinking={"type": "adaptive", "display": "summarized"}` → <b>summ</b>ary <b>retu</b>rned <b>a</b>s `thinking` <b>blo</b>cks.
- <b>Cont</b>rol <b>dep</b>th <b>wi</b>th **`effort` inside `output_config`** (<b>got</b>cha: <b>n</b>ot <b>ne</b>xt <b>t</b>o `thinking`): `low | medium | high` (<b>defa</b>ult) `| xhigh | max`.
- <b>U</b>se <b>f</b>or <b>ma</b>th, <b>mul</b>ti-<b>st</b>ep <b>log</b>ic, <b>debug</b>ging, <b>regul</b>atory <b>anal</b>ysis, <b>tra</b>de-<b>of</b>fs. **Skip** <b>f</b>or <b>classif</b>ication, <b>extra</b>ction, <b>boiler</b>plate (<b>ad</b>ds <b>late</b>ncy <b>a</b>nd <b>co</b>st <b>on</b>ly).
- <b>I</b>n <b>a</b> <b>to</b>ol <b>lo</b>op, <b>se</b>nd <b>Cla</b>ude'<b>s</b> <b>resp</b>onse <b>ba</b>ck **unchanged, thinking blocks included**. <b>Thin</b>king <b>m</b>ay <b>app</b>ear <b>bef</b>ore <b>to</b>ol <b>cal</b>ls, <b>aft</b>er, <b>o</b>r <b>bo</b>th.
- <b>Produ</b>ction <b>val</b>ue: <b>conne</b>cting <b>iss</b>ues <b>acr</b>oss <b>a</b> <b>docu</b>ment (<b>e</b>.g. <b>wi</b>nd-<b>lo</b>ad <b>sp</b>ec <b>i</b>n §3 <b>confli</b>cting <b>wi</b>th <b>a</b> <b>mate</b>rial <b>sp</b>ec <b>elsew</b>here).

## 7. Built-in tools

**Server tools** (<b>decl</b>ared <b>b</b>y <b>y</b>ou, **run by Anthropic**; <b>n</b>o <b>age</b>nt <b>lo</b>op <b>nee</b>ded, <b>res</b>ult <b>arri</b>ves <b>i</b>n <b>t</b>he <b>sa</b>me <b>resp</b>onse):
- <b>W</b>eb <b>sea</b>rch (<b>wi</b>th <b>citat</b>ions), <b>co</b>de <b>execu</b>tion (<b>Pyt</b>hon <b>sand</b>box), <b>w</b>eb <b>fet</b>ch (<b>fu</b>ll URL <b>cont</b>ent).
- <b>Decl</b>ared <b>wi</b>th <b>a</b> <b>versi</b>oned `type`, <b>e</b>.g. `{"type": "web_search_20260209", "name": "web_search"}`, `{"type": "code_execution_20260120", "name": "code_execution"}`.
- <b>N</b>ew <b>blo</b>ck <b>typ</b>es: `server_tool_use`, <b>a</b>nd <b>res</b>ult <b>blo</b>cks <b>su</b>ch <b>a</b>s `bash_code_execution_tool_result`.

**Client tools** (<b>sch</b>ema <b>bui</b>lt <b>in</b>to/<b>trai</b>ned <b>in</b>to <b>Cla</b>ude, <b>b</b>ut **your code runs them**):
- <b>Mem</b>ory (<b>re</b>ad/<b>wri</b>te <b>acr</b>oss <b>sess</b>ions; <b>fo</b>ur SDKs <b>sh</b>ip <b>a</b> <b>hel</b>per <b>ov</b>er <b>stor</b>age <b>y</b>ou <b>prov</b>ide), <b>Ba</b>sh (<b>persi</b>stent <b>she</b>ll <b>yo</b>ur <b>a</b>pp <b>ru</b>ns).

<b>U</b>se: <b>fa</b>ct-<b>che</b>ck <b>endp</b>oint <b>verif</b>ying <b>nume</b>ric/<b>regul</b>atory <b>cla</b>ims <b>v</b>ia <b>w</b>eb <b>sea</b>rch. <b>Sti</b>ll <b>dou</b>ble-<b>che</b>ck; "<b>o</b>n <b>t</b>he <b>inte</b>rnet" ≠ <b>tr</b>ue.

## 8. Skills (API)

- A <b>Ski</b>ll = <b>fol</b>der <b>wi</b>th **`SKILL.md`** (+ <b>scri</b>pts, <b>resou</b>rces) <b>teac</b>hing <b>Cla</b>ude <b>a</b> <b>proce</b>dure.
- **Tools = what Claude can do; Skills = how you want it done.**
- **Progressive loading:** <b>on</b>ly <b>na</b>me + <b>descri</b>ption <b>lo</b>ad <b>a</b>t <b>sta</b>rt; <b>fu</b>ll <b>Ski</b>ll <b>loa</b>ds <b>wh</b>en <b>jud</b>ged <b>rele</b>vant. <b>Kee</b>ps <b>cont</b>ext <b>le</b>an.
- SKILL.<b>m</b>d <b>h</b>as YAML <b>fro</b>nt <b>mat</b>ter (`name`, `description` <b>say</b>ing <b>wh</b>en <b>t</b>o <b>u</b>se <b>i</b>t) <b>th</b>en <b>instru</b>ctions.
- <b>Upl</b>oad <b>on</b>ce: `client.skills.create(display_name=..., files=files_from_dir("folder"))` → `skill.id`.
- <b>Att</b>ach: `container={"skills": [{"type": "custom", "skill_id": id, "version": "latest"}]}` <b>o</b>n <b>stan</b>dard `messages.create` (GA; <b>t</b>he `skills-2025-10-02` <b>be</b>ta <b>hea</b>der <b>i</b>s <b>n</b>o <b>lon</b>ger <b>nee</b>ded <b>b</b>ut <b>sti</b>ll <b>acce</b>pted). <b>I</b>t'<b>s</b> <b>a</b> <b>li</b>st → <b>lay</b>er <b>seve</b>ral <b>Ski</b>lls.
- **Code execution tool is required**: <b>o</b>n <b>t</b>he API, <b>Ski</b>lls <b>r</b>un <b>ins</b>ide <b>i</b>ts <b>conta</b>iner.
- <b>U</b>se <b>t</b>o <b>standa</b>rdize <b>out</b>put <b>acr</b>oss <b>a</b> <b>te</b>am (<b>eve</b>ry PM <b>ge</b>ts <b>t</b>he <b>sa</b>me <b>sta</b>tus <b>rep</b>ort <b>sha</b>pe).

## 9. MCP (Model Context Protocol) via the API

- <b>W</b>hy MCP: <b>cus</b>tom <b>too</b>ls <b>f</b>or <b>Asa</b>na + <b>Cale</b>ndar + <b>Sla</b>ck = <b>thr</b>ee <b>integr</b>ations **you maintain** <b>fore</b>ver. <b>Wi</b>th MCP <b>t</b>he **service provider publishes and maintains the server** (<b>too</b>ls, <b>descri</b>ptions, <b>sche</b>mas, <b>au</b>th); <b>the</b>ir API <b>chan</b>ges, <b>y</b>ou <b>cha</b>nge <b>noth</b>ing.

| <b>Feat</b>ure | <b>F</b>or | <b>W</b>ho <b>maint</b>ains |
|---|---|---|
| <b>Too</b>ls | <b>Yo</b>ur <b>inte</b>rnal <b>syst</b>ems (DB, <b>trac</b>ker, <b>propri</b>etary APIs) | <b>Y</b>ou |
| <b>Ski</b>lls | <b>Yo</b>ur <b>proce</b>dures (<b>templ</b>ates, <b>check</b>lists) | <b>Y</b>ou (<b>instru</b>ctions) |
| MCP | <b>Thi</b>rd-<b>par</b>ty <b>serv</b>ices | <b>T</b>he <b>prov</b>ider |

<b>Sho</b>rt <b>vers</b>ion: **tools for your stuff, Skills for your processes, MCP for everyone else's stuff.**

- API <b>usa</b>ge (MCP <b>conne</b>ctor, **beta**, <b>hea</b>der `mcp-client-2025-11-20`): `mcp_servers=[{"type": "url", "url": ..., "name": "linear", "authorization_token": ...}]` + `tools=[{"type": "mcp_toolset", "mcp_server_name": "linear"}]`. <b>N</b>o <b>sche</b>mas <b>writ</b>ten: <b>Cla</b>ude **introspects** <b>t</b>he <b>ser</b>ver.
- **Least privilege:** `"default_config": {"enabled": False}` <b>th</b>en <b>ena</b>ble <b>spec</b>ific <b>too</b>ls <b>i</b>n `configs` (<b>e</b>.g. <b>on</b>ly `list_issues`, `get_issue` → <b>re</b>ad-<b>on</b>ly). <b>U</b>se <b>a</b> <b>re</b>ad-<b>on</b>ly API <b>k</b>ey <b>t</b>oo.
- <b>Got</b>cha: <b>Cla</b>ude <b>m</b>ay <b>disp</b>lay <b>too</b>ls <b>pref</b>ixed <b>wi</b>th <b>t</b>he <b>ser</b>ver <b>na</b>me (`linear_list_issues`); **leave the prefix out of `configs`**. <b>Unkn</b>own <b>nam</b>es <b>a</b>re <b>igno</b>red <b>sile</b>ntly, <b>s</b>o <b>a</b> <b>pref</b>ixed <b>na</b>me <b>lea</b>ves <b>t</b>he <b>to</b>ol <b>disa</b>bled.

## 10. Context management (API)

<b>Cont</b>ext = <b>every</b>thing <b>Cla</b>ude <b>se</b>es <b>o</b>n <b>a</b> <b>tu</b>rn: <b>sys</b>tem <b>pro</b>mpt, <b>mess</b>age <b>hist</b>ory, <b>to</b>ol <b>defini</b>tions <b>a</b>nd <b>resu</b>lts, <b>fil</b>es <b>a</b>nd <b>ski</b>lls, <b>thin</b>king <b>blo</b>cks. <b>Y</b>ou <b>p</b>ay <b>f</b>or <b>i</b>t <b>i</b>n <b>a</b>nd <b>o</b>ut; <b>wh</b>en <b>t</b>he <b>win</b>dow <b>i</b>s <b>fu</b>ll **the request fails**. <b>Go</b>al: <b>f</b>it <b>t</b>he *<b>rig</b>ht* <b>thi</b>ngs <b>i</b>n.

<b>Fo</b>ur <b>patt</b>erns (<b>thr</b>ee API <b>feat</b>ures + <b>o</b>ne <b>des</b>ign <b>patt</b>ern):

| <b>Patt</b>ern | <b>Wh</b>at | <b>Fix</b>es |
|---|---|---|
| <b>Ju</b>st-<b>i</b>n-<b>ti</b>me <b>cont</b>ext (<b>des</b>ign <b>patt</b>ern) | <b>Lo</b>ad <b>on</b>ly <b>wh</b>at'<b>s</b> <b>nee</b>ded <b>n</b>ow; <b>too</b>ls <b>pu</b>ll <b>mo</b>re <b>o</b>n <b>dem</b>and (<b>e</b>.g. `lookup_building_code` <b>inst</b>ead <b>o</b>f <b>t</b>he <b>who</b>le <b>co</b>de <b>bo</b>ok <b>i</b>n <b>t</b>he <b>pro</b>mpt) | <b>Win</b>dow <b>si</b>ze |
| <b>Ser</b>ver-<b>si</b>de <b>compa</b>ction | `context_management={"edits": [{"type": "compact_20260112"}]}` (<b>be</b>ta `compact-2026-01-12`); <b>au</b>to-<b>summa</b>rizes <b>o</b>ld <b>tur</b>ns <b>pa</b>st <b>a</b> <b>trig</b>ger <b>thres</b>hold | <b>Win</b>dow <b>si</b>ze <b>o</b>n <b>lo</b>ng <b>ru</b>ns |
| <b>Pro</b>mpt <b>cach</b>ing | <b>Ma</b>rk <b>sta</b>ble <b>par</b>ts (<b>sys</b>tem <b>pro</b>mpt, <b>to</b>ol <b>de</b>fs, <b>lo</b>ng <b>do</b>cs) <b>a</b>nd <b>reu</b>se <b>chea</b>ply (<b>e</b>.g. 4k-<b>tok</b>en <b>sys</b>tem <b>pro</b>mpt <b>×</b> 100 <b>cal</b>ls/<b>ho</b>ur) | <b>Co</b>st |
| <b>Mem</b>ory <b>to</b>ol | <b>Cla</b>ude <b>rea</b>ds/<b>wri</b>tes <b>a</b> <b>mem</b>ory <b>direc</b>tory <b>v</b>ia <b>to</b>ol <b>cal</b>ls; **you implement the storage**; <b>Anthr</b>opic <b>au</b>to-<b>inje</b>cts <b>a</b>n <b>instru</b>ction <b>t</b>o <b>che</b>ck <b>mem</b>ory <b>fir</b>st | <b>Statele</b>ssness <b>acr</b>oss <b>sess</b>ions |

<b>Lay</b>er <b>th</b>em <b>i</b>n <b>produ</b>ction. <b>Mana</b>ged <b>age</b>nts <b>sh</b>ip <b>wi</b>th **caching and compaction on by default**.

## 11. What managed agents are

**Claude Managed Agents** = APIs <b>t</b>o <b>bui</b>ld <b>a</b>nd <b>dep</b>loy <b>age</b>nts <b>a</b>t <b>sca</b>le; <b>t</b>he <b>age</b>nt <b>lo</b>op **hosted by Anthropic** <b>i</b>n <b>a</b>n <b>isol</b>ated <b>conta</b>iner (<b>fi</b>le <b>sys</b>tem, <b>ba</b>sh, <b>w</b>eb <b>sea</b>rch). <b>H</b>as <b>i</b>ts <b>o</b>wn <b>Cons</b>ole <b>sect</b>ion.

<b>Buil</b>ding <b>blo</b>cks: **Agents** (<b>too</b>ls, <b>pers</b>ona, <b>capabi</b>lities), **Sessions** (<b>ru</b>ns <b>fir</b>ed <b>fr</b>om <b>yo</b>ur <b>a</b>pp), **Environments** (<b>sand</b>box <b>pack</b>ages + <b>netw</b>ork <b>cont</b>rols), **Tools** (<b>in</b>cl. <b>cus</b>tom <b>too</b>ls <b>r</b>un <b>b</b>y <b>yo</b>ur <b>ba</b>ck <b>e</b>nd), **MCP**, **Memory** <b>sto</b>re, **Outcomes** (<b>rubr</b>ics + <b>grad</b>ers), **Multi-agent coordination**.

<b>Exam</b>ples:
1. *<b>Kan</b>ban <b>boa</b>rd:* <b>mov</b>ing <b>a</b> <b>tic</b>ket <b>sta</b>rts <b>a</b> <b>sess</b>ion; <b>enviro</b>nment <b>h</b>as <b>Light</b>house/<b>Puppe</b>teer; <b>re</b>po <b>moun</b>ted; <b>rub</b>ric (<b>Light</b>house > 90, <b>n</b>o <b>ren</b>der-<b>bloc</b>king, <b>la</b>zy <b>ima</b>ges). A **separate grader in its own context window** <b>che</b>cks <b>out</b>put; <b>Cla</b>ude <b>fix</b>es <b>a</b>nd <b>resub</b>mits (<b>sco</b>re → 96). <b>Para</b>llel <b>tick</b>ets = <b>para</b>llel <b>sess</b>ions/<b>conta</b>iners. <b>To</b>ol <b>cal</b>ls <b>str</b>eam <b>li</b>ve <b>v</b>ia <b>t</b>he **event stream**.
2. *<b>Recur</b>ring <b>rese</b>arch <b>age</b>nt:* <b>w</b>eb <b>sea</b>rch <b>f</b>or SaaS <b>pric</b>ing, <b>Pyt</b>hon <b>co</b>st <b>anal</b>ysis <b>i</b>n <b>sand</b>box, <b>Exc</b>el <b>Ski</b>ll, <b>Sla</b>ck + <b>Asa</b>na <b>v</b>ia MCP, **memory store** <b>re</b>ad <b>bef</b>ore / <b>writ</b>ten <b>aft</b>er <b>s</b>o <b>repo</b>rts <b>sh</b>ow <b>del</b>tas.
3. *<b>Inci</b>dent <b>resp</b>onse:* <b>ale</b>rt <b>payl</b>oad → <b>sess</b>ion; <b>cus</b>tom <b>to</b>ol <b>cal</b>ls <b>r</b>un <b>b</b>y <b>yo</b>ur <b>ba</b>ck <b>e</b>nd; **coordinator** <b>deleg</b>ates <b>t</b>o <b>thr</b>ee <b>specia</b>lists (<b>o</b>wn <b>cont</b>ext <b>wind</b>ows, <b>sha</b>red <b>fi</b>le <b>sys</b>tem), <b>synthe</b>sizes; **permission policy** <b>hol</b>ds <b>t</b>he <b>Sla</b>ck <b>po</b>st <b>f</b>or <b>hum</b>an <b>appr</b>oval; <b>mem</b>ory <b>spo</b>ts <b>rep</b>eat <b>incid</b>ents.

## 12. Building your first managed agent

<b>U</b>se <b>wh</b>en <b>t</b>he <b>lo</b>op <b>wou</b>ld <b>r</b>un <b>ve</b>ry <b>lo</b>ng (<b>minu</b>tes/<b>hou</b>rs), <b>acr</b>oss <b>ma</b>ny <b>too</b>ls, <b>wi</b>th <b>sta</b>te, <b>fil</b>es <b>a</b>nd <b>res</b>ume-<b>aft</b>er-<b>fail</b>ure. <b>Enab</b>led <b>b</b>y <b>defa</b>ult <b>f</b>or <b>eve</b>ry API <b>acco</b>unt.

<b>Fo</b>ur <b>primi</b>tives, <b>i</b>n <b>ord</b>er:
1. **Agent** – <b>mod</b>el, <b>sys</b>tem <b>pro</b>mpt, <b>tool</b>set (<b>reus</b>able). <b>Bund</b>led <b>tool</b>set: `{"type": "agent_toolset_20260401", "default_config": {"enabled": True}}` (<b>fi</b>le, <b>ba</b>sh, <b>w</b>eb).
2. **Environment** – <b>clo</b>ud <b>o</b>r <b>se</b>lf-<b>hos</b>ted; <b>netwo</b>rking `limited` (<b>on</b>ly `allowed_hosts`) <b>o</b>r `unrestricted` (<b>on</b>ly <b>i</b>f <b>hos</b>ts <b>c</b>an'<b>t</b> <b>b</b>e <b>lis</b>ted <b>i</b>n <b>adva</b>nce). <b>Ea</b>ch <b>sess</b>ion <b>ge</b>ts <b>i</b>ts <b>o</b>wn <b>sand</b>box.
3. **Session** – <b>o</b>ne <b>r</b>un <b>o</b>f <b>a</b>n <b>age</b>nt <b>i</b>n <b>a</b>n <b>enviro</b>nment; <b>t</b>he <b>un</b>it <b>o</b>f <b>wo</b>rk.
4. **Events** – <b>every</b>thing <b>i</b>n <b>a</b>nd <b>o</b>ut.

```python
agent = client.beta.agents.create(name=..., model=..., system=..., tools=[toolset])
env = client.beta.environments.create(name=..., config={"type": "cloud", "networking": {"type": "limited"}})
session = client.beta.sessions.create(agent=agent.id, environment_id=env.id, title=...)
with client.beta.sessions.events.stream(session_id=session.id) as stream:   # open FIRST
    client.beta.sessions.events.send(session_id=session.id, events=[{"type": "user.message", "content": [...]}])
    for event in stream: ...  # agent.message, agent.tool_use, session.status_idle
```

- **Open the stream before sending the kickoff**; <b>i</b>t <b>on</b>ly <b>deli</b>vers <b>eve</b>nts <b>aft</b>er <b>i</b>t <b>ope</b>ns.
- `session.status_idle` = <b>stop</b>ped, <b>wait</b>ing. <b>Che</b>ck `event.stop_reason.type`: `end_turn` (<b>fini</b>shed <b>o</b>r <b>interr</b>upted) <b>v</b>s `requires_action` (<b>a</b> <b>to</b>ol <b>ca</b>ll <b>nee</b>ds <b>yo</b>ur <b>ans</b>wer).
- <b>Eve</b>nt <b>hist</b>ory <b>i</b>s <b>sto</b>red <b>ser</b>ver-<b>si</b>de: <b>o</b>n <b>disco</b>nnect, <b>op</b>en <b>a</b> <b>n</b>ew <b>str</b>eam, <b>li</b>st <b>pa</b>st <b>eve</b>nts, <b>sk</b>ip <b>dupli</b>cates.
- <b>Tra</b>de: <b>y</b>ou <b>dele</b>gate <b>lo</b>op, <b>sand</b>box <b>a</b>nd <b>resuma</b>bility; <b>y</b>ou <b>cons</b>ume <b>eve</b>nts. <b>Man</b>ual <b>lo</b>op = <b>fu</b>ll <b>cont</b>rol.
- <b>Exam</b>ple: <b>fi</b>le-<b>sha</b>re <b>clea</b>nup (<b>so</b>rt <b>thous</b>ands <b>o</b>f <b>fil</b>es, <b>arch</b>ive <b>dup</b>es/<b>ze</b>ro-<b>by</b>te, <b>fl</b>ag <b>uncer</b>tain <b>on</b>es).

## 13. Building with Claude Code

- <b>Cla</b>ude <b>Co</b>de = <b>age</b>nt <b>th</b>at <b>edi</b>ts <b>fil</b>es <b>a</b>nd <b>ru</b>ns <b>comm</b>ands <b>i</b>n <b>yo</b>ur <b>term</b>inal.
- <b>Bui</b>lt-<b>i</b>n **Claude API skill**: <b>au</b>to-<b>loa</b>ds <b>wh</b>en <b>i</b>t <b>dete</b>cts <b>t</b>he TS SDK, <b>o</b>r <b>inv</b>oke `/claude-api`.
- <b>Go</b>od <b>pro</b>mpt <b>nam</b>es **the file, the pattern, the end state**. <b>Cla</b>ude <b>Co</b>de <b>wri</b>tes, <b>ru</b>ns, <b>rea</b>ds <b>err</b>ors, <b>patc</b>hes.
- <b>Sha</b>pe <b>o</b>f <b>mo</b>st API <b>co</b>de: <b>def</b>ine <b>a</b> <b>to</b>ol → <b>ha</b>nd <b>t</b>o <b>a</b> <b>run</b>ner → <b>ret</b>urn <b>res</b>ult. *<b>St</b>ub <b>i</b>t, <b>dele</b>gate <b>i</b>t, <b>rev</b>iew <b>t</b>he <b>di</b>ff.*

## 14. Quiz

<b>N</b>ot <b>capt</b>ured (<b>loa</b>ds <b>interac</b>tively; <b>answe</b>ring <b>wou</b>ld <b>sub</b>mit <b>i</b>t).

## Quick-recall summary

- <b>Plat</b>form = <b>primi</b>tives / <b>infrast</b>ructure / <b>cont</b>rols.
- <b>Requ</b>est = <b>mod</b>el + max_tokens + <b>mess</b>ages (+ <b>sys</b>tem); <b>cont</b>ent <b>i</b>s <b>a</b> <b>blo</b>ck <b>arr</b>ay.
- <b>Mod</b>el <b>cho</b>ice: <b>ev</b>al <b>o</b>f 20–30 <b>re</b>al <b>exam</b>ples, <b>cli</b>mb <b>fr</b>om <b>Hai</b>ku; <b>rou</b>te <b>p</b>er <b>ta</b>sk.
- <b>Age</b>nt <b>lo</b>op: <b>cont</b>inue <b>on</b>ly <b>o</b>n `tool_use`; <b>bre</b>ak <b>o</b>n `end_turn` <b>a</b>nd **every other** <b>st</b>op <b>rea</b>son.
- <b>To</b>ol <b>descri</b>ptions <b>dri</b>ve <b>to</b>ol <b>cho</b>ice. <b>To</b>ol <b>run</b>ner <b>autom</b>ates <b>t</b>he <b>lo</b>op.
- <b>Thin</b>king: <b>adap</b>tive <b>o</b>n <b>Op</b>us 5; `output_config.effort`; <b>ke</b>ep <b>thin</b>king <b>blo</b>cks <b>i</b>n <b>hist</b>ory.
- <b>Ser</b>ver <b>too</b>ls (<b>sea</b>rch, <b>co</b>de <b>ex</b>ec, <b>fet</b>ch) <b>r</b>un <b>b</b>y <b>Anthr</b>opic, <b>n</b>o <b>lo</b>op; <b>cli</b>ent <b>too</b>ls (<b>mem</b>ory, <b>ba</b>sh) <b>r</b>un <b>b</b>y <b>y</b>ou.
- <b>Ski</b>lls: SKILL.md, <b>progre</b>ssive <b>load</b>ing, `container.skills`, <b>nee</b>ds <b>co</b>de <b>execu</b>tion.
- MCP: <b>prov</b>ider-<b>maint</b>ained; `mcp_servers` + `mcp_toolset`; <b>disa</b>ble-<b>b</b>y-<b>defa</b>ult <b>allow</b>list.
- <b>Cont</b>ext: JIT, <b>compa</b>ction, <b>cach</b>ing, <b>mem</b>ory <b>to</b>ol.
- <b>Mana</b>ged <b>age</b>nts: <b>age</b>nt → <b>enviro</b>nment → <b>sess</b>ion → <b>eve</b>nts; <b>op</b>en <b>str</b>eam <b>fir</b>st.
