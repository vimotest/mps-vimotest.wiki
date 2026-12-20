# MPS MCP Server

MPS 2026.2 has a built-in server for the Model Context Protocol (MCP). It lets an AI assistant such as Claude Code read the ViMoTest models of the project open in MPS: print a ViewModel or test suite as the editor shows it, look up concepts, list intentions, run the model checker and find usages. This page is for ViMoTest users who want to work on their models with an assistant; it explains how to enable and register the server and what it is useful for, with examples from the LoginView sandbox model.

## What it is

The MCP server runs inside the MPS IDE and offers tools over HTTP. Besides the general IDE tools (files, search, terminal, run configurations) it offers model-aware tools whose names start with `mps_mcp_`. These work on nodes, concepts and models rather than on the XML files that store them, so an assistant sees the same structure and the same projection as you see in the editor.

The server only reaches projects that are **open in MPS**. Keep MPS running with your project open while the assistant works. Most tools take an optional `projectPath` argument; when several projects are open, the assistant should pass it (`mps_mcp_list_open_projects` lists them).

## Enable the server

1. In MPS, open **Settings › Tools › MCP Server**.
2. Check **Enable MCP Server**.
3. The dialog now shows two endpoints: an SSE endpoint ending in `/sse` and a streamable HTTP endpoint ending in `/stream`, for example `http://127.0.0.1:64342/stream`. The port can differ between installations, so copy the URL from the dialog.

## Register it in an MCP client

Any MCP client that supports HTTP servers can connect. A typical JSON configuration (key names vary slightly between clients):

```json
{
  "mcpServers": {
    "mps": {
      "type": "http",
      "url": "http://127.0.0.1:64342/stream"
    }
  }
}
```

Clients that only support the older SSE transport use the `/sse` endpoint instead.

**Claude Code.** Add the server from a terminal; `mps` is a name of your choice:

```sh
claude mcp add --transport http mps http://127.0.0.1:64342/stream
```

By default this registers it in local scope (only for you, in the current directory). Add `--scope project` to write it into the project's `.mcp.json` instead, which has the same format as the JSON above. `claude mcp list` shows whether the server is connected.

## What it is good for in ViMoTest

The examples below show the tool call an assistant makes (tool name and arguments) and a shortened result from the sandbox model `de.vimotest.examples.loginview`. In practice you ask in plain language, for example "Show me LoginViewModelTests as the editor renders it", and the assistant chooses the tools.

### Find a root and print it as editor text

`mps_mcp_search_root_node_by_name` finds a root by name and returns its node reference; `mps_mcp_print_node` with format `PLAIN TEXT` renders it exactly as the projectional editor does.

```json
mps_mcp_search_root_node_by_name  {"names": ["LoginViewModelTests"]}
```
```text
name: LoginViewModelTests   concept: ViewModelFeatureTestSuite
reference: r:f586de77-73d9-4416-bc27-f5da0303f859(de.vimotest.examples.loginview)/1288452048800251634
virtualFolder: de.vimotest.examples.loginview
```

```json
mps_mcp_print_node  {"nodeReference": "r:f586de77-…(de.vimotest.examples.loginview)/1288452048800251634",
                     "format": "PLAIN TEXT"}
```
```text
feature test suite LoginViewModelTests for viewmodel LoginViewModel  {

  scenario: Load View on empty context

    given empty context

       when call command LoadViewModel
        and fill text Username User
        and fill text Password MyPass123
        and check ShowPassword [x]

       then Username  User  ⟶ shows text 'User'
        and Password  MyPass123  ⟶ shows text 'MyPass123'
        and Login   Login   ⟶ is enabled
  ...
```

Graphical cells without text (such as a check box) appear as `⟦n⟧`; the result's details say which node each one belongs to. This is the most useful tool for reviewing scenarios, explaining a suite or drafting documentation from a model.

### Look up a concept

`mps_mcp_search_concepts` finds concepts by alias or name, `mps_mcp_get_concept_details` lists their properties, references and children. Asked "what is *fill text*?":

```json
mps_mcp_search_concepts  {"searchTexts": ["fill text"]}
```
```text
FillTextCommand        alias "fill text"   language de.vimotest.viewmodel           (the widget command)
FillTextCommandAction  alias "fill text"   language de.vimotest.viewmodel.testing   (the When action)
```

```json
mps_mcp_get_concept_details  {"conceptRefs": ["de.vimotest.viewmodel.testing.structure.FillTextCommandAction"],
                              "detail": "shape"}
```
```text
properties:  text : string
references:  widget -> de.vimotest.viewmodel.structure.ViewWidget  (0..1)
```

### List the intentions on a node

`mps_mcp_list_node_intentions` returns what Alt+Enter would offer on a node, including quick fixes. On the root `LoginViewModel`:

```json
mps_mcp_list_node_intentions  {"nodeReference": "r:f586de77-…(de.vimotest.examples.loginview)/1288452048800231961",
                               "includeAncestors": false}
```
```text
Add Custom File Name                        (de.vimotest.types.intentions)
Add Custom Type Name                        (de.vimotest.types.intentions)
Create test for view model LoginViewModel   (de.vimotest.viewmodel.testing.intentions)
```

The catalog of all ViMoTest intentions is in [Editor Usability and Checks](Editor-Usability-and-Checks#2-intention-catalog).

### Check a root or model for problems

`mps_mcp_check_root_node_problems` runs the model checker. On a single root it returns the problems or `no problems found`; on a model with `perRoot` it returns one line per root:

```json
mps_mcp_check_root_node_problems  {"nodeReference": "de.vimotest.examples.loginview", "perRoot": true}
```
```text
LoginViewModel        ViewModel                   errors 0  warnings 0
LoginViewModelTests   ViewModelFeatureTestSuite   errors 0  warnings 0
generation config     GenerationConfig            errors 0  warnings 0
project config        ProjectConfig               errors 0  warnings 0
```

Leave `autoApplyQuickFixes` off (the default) when you only want a report; with it on, the tool changes the model.

### Find which scenarios use a widget

`mps_mcp_get_compact_project_structure` lists a root's nodes with their ids, and `mps_mcp_query_nodes` with `FIND_USAGES` finds every node that refers to one of them. For the check box `ShowPassword` of `LoginViewModel`:

```json
mps_mcp_get_compact_project_structure  {"startingPoint": "r:f586de77-…(de.vimotest.examples.loginview)/1288452048800231961"}
```
```text
contents[2]: CheckBoxWidget #1288452048800702854 ShowPassword
```

```json
mps_mcp_query_nodes  {"operation": "FIND_USAGES",
                      "parameters": {"nodeReference": "r:f586de77-…(de.vimotest.examples.loginview)/1288452048800702854"}}
```
```text
CheckCommandAction   "check"    root LoginViewModelTests
CheckCommandAction   "check"    root LoginViewModelTests
ViewWidgetAssertion  "assert"   root LoginViewModelTests
```

`ShowPassword` is checked twice in When parts and asserted once in a Then part. The same query answers "can I delete this widget?" or "which tests break if I rename this command?". For the coverage of a whole ViewModel use [Coverage Analysis](Coverage-Analysis).

### Show the generation plan of a model

`mps_mcp_generation` with operation `PLAN` prints what *Show Generation Plan* shows:

```json
mps_mcp_generation  {"operation": "PLAN", "parameters": {"model": "de.vimotest.examples.loginview", "detail": "steps"}}
```
```text
planSource EXPLICIT, origin FACET: de.vimotest.sandbox -> ViMoTestGenPlanMain (applied)
                                   de.vimotest.all.devkit -> ViMoTestGenPlanMain (not applied)
steps: preprocessing -> viewmodel + testing -> 3 forks (Java, C++, C#) -> ALF text
```

See [Devkits and Generation Plans](Devkits-and-GenPlans#how-a-plan-is-attached-to-a-model).

## Safety

The server does not only read. It also offers tools that create, edit and delete nodes and models, apply intentions and quick fixes, run migrations, build the project (which triggers generation into `source_gen`), apply file patches and run terminal commands. An assistant can call any tool your client allows. Review which tools the assistant may call without asking, for example allow the read-only `mps_mcp_print_node`, `mps_mcp_search_*`, `mps_mcp_get_*`, `mps_mcp_query_*`, `mps_mcp_list_*` and `mps_mcp_check_root_node_problems`, and require confirmation for everything else. Keep your models under version control, so that changes made through the server can be reviewed and reverted.

## See also

- [JetBrains MPS Platform](JetBrains-MPS-Platform) · [Editor Usability and Checks](Editor-Usability-and-Checks) · [Coverage Analysis](Coverage-Analysis)
- [Metamodel Quick Index](Metamodel-Quick-Index): concept names to ask for
