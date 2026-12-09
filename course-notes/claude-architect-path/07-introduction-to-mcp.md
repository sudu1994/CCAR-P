# Course 7: Introduction to Model Context Protocol (~60 min, 11 lessons)

> <b>Sou</b>rce: <b>Skil</b>ljar <b>pa</b>th "<b>Cla</b>ude <b>Archi</b>tect", <b>cou</b>rse *<b>Introd</b>uction <b>t</b>o <b>Mod</b>el <b>Cont</b>ext <b>Prot</b>ocol*. <b>Th</b>is <b>cou</b>rse <b>i</b>s **video-only**; <b>not</b>es <b>a</b>re <b>paraph</b>rased <b>fr</b>om <b>t</b>he <b>Engl</b>ish <b>capt</b>ions (<b>au</b>to-<b>capt</b>ions <b>m</b>is-<b>he</b>ar <b>so</b>me <b>nam</b>es, <b>s</b>o <b>co</b>de <b>identi</b>fiers <b>he</b>re <b>m</b>ay <b>dif</b>fer <b>slig</b>htly <b>fr</b>om <b>t</b>he <b>star</b>ter <b>proj</b>ect). <b>T</b>he <b>welc</b>ome <b>vid</b>eo <b>a</b>nd <b>t</b>he <b>satisf</b>action <b>sur</b>vey <b>a</b>re <b>skip</b>ped.

## Table of contents

- [1. <b>Wh</b>at MCP <b>i</b>s <b>a</b>nd <b>w</b>hy <b>i</b>t <b>exi</b>sts](#1-what-mcp-is-and-why-it-exists)
- [2. MCP <b>clie</b>nts <b>a</b>nd <b>t</b>he <b>mess</b>age <b>fl</b>ow](#2-mcp-clients-and-the-message-flow)
- [3. <b>Proj</b>ect: CLI <b>chat</b>bot <b>ov</b>er <b>docum</b>ents](#3-project-cli-chatbot-over-documents)
- [4. <b>Defi</b>ning <b>too</b>ls (<b>ser</b>ver)](#4-defining-tools-server)
- [5. <b>T</b>he MCP <b>Inspe</b>ctor](#5-the-mcp-inspector)
- [6. <b>Implem</b>enting <b>t</b>he <b>cli</b>ent](#6-implementing-the-client)
- [7. <b>Resou</b>rces](#7-resources)
- [8. <b>Acces</b>sing <b>resou</b>rces <b>fr</b>om <b>t</b>he <b>cli</b>ent](#8-accessing-resources-from-the-client)
- [9. <b>Prom</b>pts](#9-prompts)
- [<b>Too</b>ls <b>v</b>s <b>resou</b>rces <b>v</b>s <b>prom</b>pts](#tools-vs-resources-vs-prompts)
- [<b>Qui</b>ck-<b>rec</b>all <b>summ</b>ary](#quick-recall-summary)

## 1. What MCP is and why it exists

- MCP = <b>a</b> **communication layer** <b>th</b>at <b>giv</b>es <b>Cla</b>ude <b>cont</b>ext <b>a</b>nd <b>too</b>ls <b>with</b>out <b>y</b>ou <b>writ</b>ing <b>lo</b>ts <b>o</b>f <b>integr</b>ation <b>co</b>de.
- <b>T</b>wo <b>maj</b>or <b>elem</b>ents: **client** <b>a</b>nd **server**. A <b>ser</b>ver <b>hol</b>ds **tools, resources and prompts**.
- <b>Prob</b>lem: <b>a</b> <b>fu</b>ll GitHub <b>chat</b>bot <b>nee</b>ds <b>a</b> <b>hu</b>ge <b>num</b>ber <b>o</b>f <b>too</b>ls (<b>rep</b>os, PRs, <b>iss</b>ues, <b>proj</b>ects…) <b>who</b>se <b>sche</b>mas <b>a</b>nd <b>funct</b>ions <b>y</b>ou'<b>d</b> <b>wri</b>te, <b>te</b>st <b>a</b>nd <b>main</b>tain.
- MCP **moves defining and running tools from your server to an MCP server**, <b>a</b>n <b>inter</b>face <b>t</b>o <b>a</b>n <b>outs</b>ide <b>serv</b>ice (<b>e</b>.g. <b>a</b> GitHub MCP <b>ser</b>ver <b>wrap</b>ping GitHub <b>functio</b>nality <b>a</b>s <b>too</b>ls).
- FAQ:
  - *<b>W</b>ho <b>wri</b>tes MCP <b>serv</b>ers?* <b>Any</b>one; <b>oft</b>en <b>t</b>he <b>serv</b>ice <b>prov</b>ider <b>shi</b>ps <b>a</b>n <b>offi</b>cial <b>o</b>ne (<b>e</b>.g. AWS).
  - *<b>H</b>ow <b>i</b>s <b>i</b>t <b>diffe</b>rent <b>fr</b>om <b>call</b>ing <b>t</b>he API <b>dire</b>ctly?* <b>Call</b>ing <b>dire</b>ctly <b>mea</b>ns <b>y</b>ou <b>aut</b>hor <b>t</b>he <b>to</b>ol <b>sch</b>ema <b>a</b>nd <b>func</b>tion <b>your</b>self; MCP <b>sav</b>es <b>y</b>ou <b>th</b>at <b>wo</b>rk.
  - *"MCP <b>i</b>s <b>ju</b>st <b>to</b>ol <b>u</b>se."* <b>N</b>o: <b>th</b>ey'<b>r</b>e **complementary**. MCP <b>i</b>s <b>abo</b>ut **who does the work** <b>o</b>f <b>autho</b>ring <b>a</b>nd <b>runn</b>ing <b>too</b>ls.

## 2. MCP clients and the message flow

- <b>T</b>he <b>cli</b>ent <b>i</b>s <b>yo</b>ur <b>co</b>de'<b>s</b> <b>acc</b>ess <b>poi</b>nt <b>t</b>o <b>a</b>n MCP <b>ser</b>ver'<b>s</b> <b>capabi</b>lities.
- MCP <b>i</b>s **transport-agnostic**: <b>comm</b>only **stdio** (<b>cli</b>ent <b>a</b>nd <b>ser</b>ver <b>o</b>n <b>t</b>he <b>sa</b>me <b>mach</b>ine), <b>al</b>so HTTP, WebSockets, <b>e</b>tc.
- <b>Mess</b>ages <b>a</b>re <b>defi</b>ned <b>b</b>y <b>t</b>he MCP <b>sp</b>ec. <b>K</b>ey <b>pai</b>rs: **ListToolsRequest / ListToolsResult**, **CallToolRequest / CallToolResult**.

<b>Fu</b>ll <b>fl</b>ow (<b>us</b>er → <b>yo</b>ur <b>ser</b>ver → MCP <b>cli</b>ent → MCP <b>ser</b>ver → GitHub → <b>Cla</b>ude):
1. <b>Us</b>er <b>as</b>ks "<b>wh</b>at <b>reposi</b>tories <b>d</b>o I <b>ha</b>ve?".
2. <b>Yo</b>ur <b>ser</b>ver <b>nee</b>ds <b>t</b>he <b>to</b>ol <b>li</b>st → <b>as</b>ks MCP <b>cli</b>ent → `ListToolsRequest` → `ListToolsResult`.
3. <b>Yo</b>ur <b>ser</b>ver <b>sen</b>ds <b>que</b>ry + <b>too</b>ls <b>t</b>o <b>Cla</b>ude.
4. <b>Cla</b>ude <b>repl</b>ies <b>wi</b>th <b>a</b> **tool_use** <b>pa</b>rt.
5. <b>Yo</b>ur <b>ser</b>ver <b>as</b>ks <b>t</b>he MCP <b>cli</b>ent <b>t</b>o <b>r</b>un <b>i</b>t → `CallToolRequest` → MCP <b>ser</b>ver <b>cal</b>ls GitHub → `CallToolResult` <b>ba</b>ck.
6. <b>Yo</b>ur <b>ser</b>ver <b>sen</b>ds <b>a</b> **tool_result** <b>i</b>n <b>a</b> <b>us</b>er <b>mess</b>age <b>t</b>o <b>Cla</b>ude.
7. <b>Cla</b>ude <b>wri</b>tes <b>t</b>he <b>fin</b>al <b>ans</b>wer → <b>us</b>er.

## 3. Project: CLI chatbot over documents

- <b>Bui</b>ld <b>a</b> CLI <b>chat</b>bot <b>th</b>at <b>wor</b>ks <b>wi</b>th <b>fa</b>ke <b>i</b>n-<b>mem</b>ory <b>docum</b>ents; <b>a</b> <b>cus</b>tom MCP <b>ser</b>ver <b>initi</b>ally <b>expo</b>ses <b>t</b>wo <b>too</b>ls: **read a document** <b>a</b>nd **edit a document**.
- <b>Re</b>al <b>proj</b>ects <b>usua</b>lly <b>bui</b>ld **either** <b>a</b> <b>cli</b>ent (<b>t</b>o <b>cons</b>ume <b>oth</b>ers' <b>serv</b>ers) **or** <b>a</b> <b>ser</b>ver (<b>t</b>o <b>publ</b>ish <b>a</b> <b>serv</b>ice). <b>Th</b>is <b>cou</b>rse <b>bui</b>lds <b>bo</b>th <b>on</b>ly <b>t</b>o <b>sh</b>ow <b>bo</b>th <b>sid</b>es.
- <b>Star</b>ter <b>co</b>de: `CLIproject.zip`; API <b>k</b>ey <b>i</b>n `.env`; <b>inst</b>all <b>wi</b>th <b>o</b>r <b>with</b>out `uv`; <b>r</b>un `uv run main.py` (<b>o</b>r `python main.py`).

## 4. Defining tools (server)

- <b>Us</b>es <b>t</b>he **official MCP Python SDK**: <b>o</b>ne <b>li</b>ne <b>crea</b>tes <b>t</b>he <b>ser</b>ver; <b>too</b>ls <b>a</b>re <b>decl</b>ared <b>wi</b>th <b>a</b> <b>decor</b>ator <b>a</b>nd <b>t</b>he SDK **generates the JSON schema** <b>f</b>or <b>y</b>ou.
- <b>Patt</b>ern:

```python
@mcp.tool(name="read_contents", description="Read the contents of a document and return it as a string.")
def read_document(doc_id: str = Field(description="Id of the document to read")):
    if doc_id not in docs:
        raise ValueError(f"Doc with id {doc_id} not found")
    return docs[doc_id]
```

- `Field` <b>com</b>es <b>fr</b>om `pydantic`. <b>Sec</b>ond <b>to</b>ol `edit_document(doc_id, old_string, new_string)` <b>do</b>es <b>a</b> <b>fi</b>nd-<b>a</b>nd-<b>repl</b>ace (<b>o</b>ld <b>str</b>ing <b>mu</b>st <b>mat</b>ch <b>exac</b>tly, <b>inclu</b>ding <b>white</b>space).
- <b>I</b>n <b>re</b>al <b>wo</b>rk <b>wri</b>te <b>a</b> <b>ful</b>ler <b>descri</b>ption <b>s</b>o <b>Cla</b>ude <b>kno</b>ws <b>exac</b>tly <b>wh</b>en <b>t</b>o <b>u</b>se <b>t</b>he <b>to</b>ol.

## 5. The MCP Inspector

- <b>T</b>he <b>Pyt</b>hon SDK <b>giv</b>es <b>a</b>n **in-browser debugger**: <b>acti</b>vate <b>yo</b>ur <b>e</b>nv, <b>r</b>un `mcp dev mcp_server.py`, <b>op</b>en <b>t</b>he <b>prin</b>ted <b>addr</b>ess (<b>ser</b>ver <b>o</b>n <b>po</b>rt 6277).
- **Connect** <b>sta</b>rts <b>t</b>he <b>ser</b>ver. <b>Me</b>nu: <b>Resou</b>rces, <b>Prom</b>pts, <b>Too</b>ls… → **List Tools** → <b>sel</b>ect <b>a</b> <b>to</b>ol → <b>fi</b>ll <b>inp</b>uts → **Run Tool**.
- <b>Le</b>ts <b>y</b>ou <b>te</b>st <b>a</b> <b>ser</b>ver <b>li</b>ve <b>with</b>out <b>wir</b>ing <b>i</b>t <b>in</b>to <b>a</b>n <b>a</b>pp. UI <b>i</b>s <b>und</b>er <b>act</b>ive <b>develo</b>pment <b>a</b>nd <b>m</b>ay <b>lo</b>ok <b>diffe</b>rent.

## 6. Implementing the client

- `mcp_client.py` <b>hol</b>ds <b>a</b>n `MCPClient` <b>cla</b>ss <b>wrap</b>ping <b>a</b> **`ClientSession`** (<b>t</b>he SDK'<b>s</b> <b>act</b>ual <b>conne</b>ction <b>t</b>o <b>t</b>he <b>ser</b>ver). <b>T</b>he <b>wrap</b>per <b>exi</b>sts <b>mai</b>nly <b>f</b>or **resource cleanup** (<b>conn</b>ect, <b>clea</b>nup, <b>asy</b>nc <b>ent</b>er/<b>ex</b>it); <b>wrap</b>ping <b>t</b>he <b>sess</b>ion <b>i</b>s <b>com</b>mon <b>prac</b>tice.
- <b>T</b>he <b>cli</b>ent <b>expo</b>ses <b>ser</b>ver <b>functio</b>nality <b>t</b>o <b>t</b>he <b>re</b>st <b>o</b>f <b>yo</b>ur <b>co</b>de (<b>li</b>st <b>too</b>ls, <b>ca</b>ll <b>to</b>ol, <b>li</b>st <b>prom</b>pts, <b>g</b>et <b>pro</b>mpt…).

```python
async def list_tools(self):
    result = await self.session.list_tools()
    return result.tools

async def call_tool(self, tool_name, tool_input):
    return await self.session.call_tool(tool_name, tool_input)
```

- <b>Te</b>st <b>harn</b>ess <b>a</b>t <b>t</b>he <b>bot</b>tom <b>o</b>f <b>t</b>he <b>fi</b>le <b>sta</b>rts <b>t</b>he <b>ser</b>ver <b>a</b>nd <b>pri</b>nts <b>t</b>he <b>to</b>ol <b>li</b>st (<b>ea</b>ch <b>wi</b>th <b>descri</b>ption + <b>inp</b>ut <b>sch</b>ema = <b>wh</b>at <b>ge</b>ts <b>pas</b>sed <b>t</b>o <b>Cla</b>ude). <b>Th</b>en <b>t</b>he CLI <b>c</b>an <b>ans</b>wer "<b>wh</b>at'<b>s</b> <b>i</b>n <b>rep</b>ort.pdf?" <b>b</b>y <b>call</b>ing <b>t</b>he <b>to</b>ol.

## 7. Resources

- <b>Feat</b>ure: <b>typ</b>ing `@` <b>sho</b>ws <b>a</b>n <b>autoco</b>mplete <b>o</b>f <b>docum</b>ents; <b>send</b>ing <b>a</b> <b>mess</b>age <b>wi</b>th `@doc` **fetches the doc and inserts it into the prompt**, <b>s</b>o <b>Cla</b>ude <b>doe</b>sn'<b>t</b> <b>ne</b>ed <b>a</b> <b>to</b>ol <b>ca</b>ll.
- **Resources expose data from the server to the client.** <b>Typic</b>ally **one resource per distinct read operation** (<b>he</b>re: <b>li</b>st <b>d</b>oc IDs; <b>re</b>ad <b>o</b>ne <b>d</b>oc).
- <b>Fl</b>ow: <b>cli</b>ent <b>sen</b>ds **ReadResourceRequest** <b>wi</b>th <b>a</b> **URI** → <b>ser</b>ver <b>ru</b>ns <b>t</b>he <b>matc</b>hing <b>func</b>tion → **ReadResourceResult**.
- <b>T</b>wo <b>kin</b>ds:
  - **Direct (static)**: <b>fix</b>ed URI, <b>e</b>.g. `docs://documents`.
  - **Templated**: URI <b>wi</b>th <b>param</b>eters, <b>e</b>.g. `docs://documents/{doc_id}`; <b>t</b>he SDK <b>par</b>ses <b>t</b>he <b>param</b>eter <b>a</b>nd <b>pas</b>ses <b>i</b>t <b>a</b>s <b>a</b> **keyword argument of the same name**.
- <b>S</b>et <b>a</b> **MIME type** <b>a</b>s <b>a</b> <b>hi</b>nt: `application/json` (<b>cli</b>ent <b>mu</b>st <b>deseri</b>alize) <b>o</b>r `text/plain`. <b>Resou</b>rces <b>c</b>an <b>ret</b>urn <b>a</b>ny <b>da</b>ta (<b>te</b>xt, JSON, <b>bin</b>ary). <b>T</b>he SDK <b>seria</b>lizes <b>ret</b>urn <b>val</b>ues <b>f</b>or <b>y</b>ou.

```python
@mcp.resource("docs://documents", mime_type="application/json")
def list_docs() -> list[str]:
    return list(docs.keys())

@mcp.resource("docs://documents/{doc_id}", mime_type="text/plain")
def fetch_doc(doc_id: str) -> str: ...
```

- <b>Inspe</b>ctor <b>lis</b>ts **static resources** <b>a</b>nd **resource templates** <b>separ</b>ately.

## 8. Accessing resources from the client

```python
async def read_resource(self, uri: str):
    result = await self.session.read_resource(AnyUrl(uri))
    resource = result.contents[0]
    if isinstance(resource, types.TextResourceContents) and resource.mimeType == "application/json":
        return json.loads(resource.text)
    return resource.text
```

- <b>U</b>se <b>t</b>he MIME <b>ty</b>pe <b>t</b>o <b>dec</b>ide <b>whet</b>her <b>t</b>o <b>par</b>se JSON. <b>Wi</b>th <b>th</b>is <b>i</b>n <b>pla</b>ce, `@report.pdf` <b>i</b>n <b>t</b>he CLI <b>inje</b>cts <b>t</b>he <b>docu</b>ment <b>a</b>nd <b>Cla</b>ude <b>answ</b>ers **without using a tool**.

## 9. Prompts

- <b>Feat</b>ure: <b>sla</b>sh <b>comm</b>and `/format <doc_id>` → <b>Cla</b>ude <b>rewr</b>ites <b>t</b>he <b>docu</b>ment <b>i</b>n <b>Mark</b>down (<b>rea</b>ds <b>i</b>t <b>v</b>ia <b>to</b>ol, <b>rewr</b>ites, <b>sav</b>es <b>v</b>ia <b>ed</b>it <b>to</b>ol).
- <b>Use</b>rs <b>cou</b>ld <b>ju</b>st <b>ty</b>pe "<b>refo</b>rmat <b>th</b>is <b>i</b>n <b>Mark</b>down", <b>b</b>ut <b>a</b> **pre-written, tested, evaluated prompt** <b>fr</b>om <b>t</b>he <b>ser</b>ver <b>aut</b>hor <b>giv</b>es <b>bet</b>ter <b>resu</b>lts.
- **Prompts = high-quality, specialized prompt templates the server exposes** <b>f</b>or <b>a</b>ny <b>cli</b>ent <b>t</b>o <b>u</b>se (<b>rat</b>her <b>th</b>an <b>eve</b>ry <b>cli</b>ent <b>writ</b>ing <b>i</b>ts <b>o</b>wn).
- <b>Defi</b>ned <b>wi</b>th <b>a</b> <b>decor</b>ator (<b>na</b>me, <b>opti</b>onal <b>descri</b>ption); <b>ret</b>urn <b>a</b> **list of messages** (<b>us</b>er/<b>assis</b>tant) <b>th</b>at <b>c</b>an <b>b</b>e <b>se</b>nt <b>stra</b>ight <b>t</b>o <b>Cla</b>ude:

```python
from mcp.server.fastmcp.prompts import base

@mcp.prompt(name="format", description="Rewrites the contents of the document in Markdown format.")
def format_document(doc_id: str = Field(description="Id of the document to format")) -> list[base.Message]:
    prompt = f"... {doc_id} ..."  # read doc, rewrite in Markdown, save with edit tool
    return [base.UserMessage(prompt)]
```

- <b>Inspe</b>ctor: <b>Prom</b>pts → <b>Li</b>st → <b>pi</b>ck → <b>ent</b>er <b>ar</b>gs → **Get Prompt** <b>sho</b>ws <b>t</b>he <b>interp</b>olated <b>mess</b>ages.

## Tools vs resources vs prompts

| <b>Primi</b>tive | <b>Purp</b>ose | <b>W</b>ho <b>trig</b>gers <b>i</b>t (<b>a</b>s <b>tau</b>ght) |
|---|---|---|
| <b>Too</b>ls | <b>Acti</b>ons/<b>funct</b>ions <b>Cla</b>ude <b>c</b>an <b>ca</b>ll | <b>Cla</b>ude <b>deci</b>des (tool_use) |
| <b>Resou</b>rces | <b>Exp</b>ose <b>da</b>ta <b>t</b>o <b>t</b>he <b>cli</b>ent <b>b</b>y URI | <b>Yo</b>ur <b>a</b>pp/<b>cli</b>ent (<b>e</b>.g. `@mention` <b>injec</b>tion) |
| <b>Prom</b>pts | <b>Reus</b>able, <b>tes</b>ted <b>pro</b>mpt <b>templ</b>ates | <b>T</b>he <b>us</b>er (<b>e</b>.g. <b>sla</b>sh <b>comm</b>and) |

## Quick-recall summary

- MCP <b>shi</b>fts <b>to</b>ol <b>autho</b>ring/<b>mainte</b>nance <b>t</b>o MCP <b>serv</b>ers; <b>complem</b>entary <b>t</b>o <b>to</b>ol <b>u</b>se.
- <b>Trans</b>port-<b>agno</b>stic (<b>std</b>io, HTTP, WebSockets).
- <b>Mess</b>ages: <b>li</b>st <b>too</b>ls, <b>ca</b>ll <b>to</b>ol, <b>re</b>ad <b>reso</b>urce, <b>g</b>et <b>pro</b>mpt.
- <b>Pyt</b>hon SDK: `@mcp.tool`, `@mcp.resource(uri, mime_type)`, `@mcp.prompt`; `Field` <b>f</b>or <b>a</b>rg <b>descri</b>ptions.
- <b>Sta</b>tic <b>v</b>s <b>templ</b>ated <b>resou</b>rces; MIME <b>ty</b>pe <b>tel</b>ls <b>t</b>he <b>cli</b>ent <b>h</b>ow <b>t</b>o <b>par</b>se.
- <b>Inspe</b>ctor: `mcp dev <server>.py`.
- <b>Cli</b>ent <b>wra</b>ps `ClientSession`; <b>clea</b>nup <b>i</b>s <b>w</b>hy <b>t</b>he <b>wrap</b>per <b>exi</b>sts.
