Graphs are infrastructure diagrams: how your servers and services connect, which API talks to which database, how
traffic flows through a VPN cascade. Nodes can be linked to real panel servers and then show their live status and
load. This page covers building graphs, notes, the inspector, keyboard and mouse controls, autosave, and graphs
inside projects.

<p align="center"><img src="https://raw.githubusercontent.com/vlasovmood/nodepilot/main/docs/screenshots/graph.webp" alt="Infrastructure graph linked to live servers"></p>

## Create a graph

1. Open **Graph** in the sidebar. The **Graphs** page lists all graphs as cards with their node and connection
   counts, the last update time and their project.
2. Click **New graph**. Enter a **Name**, an optional **Description**, and optionally a **Project**.
3. Click **Create**. The editor opens.

To delete a graph, use the card's menu → **Delete**. Its nodes, connections and notes go with it. Servers are not
affected.

## Building blocks

The toolbar in the top-left corner of the canvas has three buttons:

| Button | Adds |
|---|---|
| **Node** | A service node (API, database, VPN…), not linked to any server. |
| **Servers** | Opens **Add servers to graph**: search by name, address or tag, filter by project, tick servers (**Select all** works too) and click **Add N**. Each becomes a node with the **Server** role, linked to that server. Servers already on the graph are marked **already on graph**. |
| **Note** | A sticky note on the canvas. |

New items are placed in free space near the center of the view.

### Node roles

Each node has a role, which sets its icon: **Server**, **API / backend**, **Web / frontend**, **Database**,
**Cache**, **Queue**, **Storage**, **Load balancer / proxy**, **VPN**, **Internet / external service**, **Other**.

### Linking a node to a panel server

Select a node and choose a server under **Panel server** in the inspector. A linked node shows:
- a status dot (online, unreachable, unknown);
- the server's address;
- live CPU and RAM usage.

The data comes from the panel's regular stats polling, so it is as fresh as the server list. When you link a server,
the node takes the server's name unless you have already renamed the node. If the linked server is later deleted
from the panel, the node stays and says **server deleted**. **Not linked** removes the link.

The inspector of a linked node also has an **Open <name>** button. Double-clicking a linked node on the canvas opens
the server page in a new browser tab.

### Connections

Drag from one of the dots on a node's edge to another node. Connections attach to the nearest sides of the two
nodes and follow them as you move things around. Select a connection to change it in the inspector:

| Type | Default look |
|---|---|
| **Link** | Solid line, no arrow. |
| **Dependency** | Solid line with an arrow. |
| **Cascade** | Dashed, animated line with an arrow. |
| **VPN tunnel** | Dotted line, no arrow. |
| **Replication** | Dash-dot line with arrows at both ends. |
| **Other** | Solid line, no arrow. |

- **Label**: short text on the line, for example `5432/tcp`, `HTTPS`, `WireGuard`.
- **Directed (arrow)**: turns the arrow on or off. Picking a type resets this to the type's default.
- **Reverse direction**: swaps source and target (shown for directed connections).
- **Color**: one of the preset colors, or the default.

The label badge on the line shows the type (except for **Link**), the label text, and a note icon if the connection
has a note. Clicking the badge selects the connection.

<p align="center"><img src="https://raw.githubusercontent.com/vlasovmood/nodepilot/main/docs/screenshots/graph-vpn.webp" alt="A VPN cascade drawn with cascade connections"></p>

## Notes on the canvas and on elements

There are two kinds of notes:

- **Canvas notes** (the **Note** button): sticky notes placed anywhere. Double-click a note to type in it, and press
  Esc or click elsewhere to finish. Select a note to resize it by its handles or to change its color and text in the
  inspector. Notes can be connected to nodes like any other node.
- **Element notes:** every node and every connection has a **Note** field in the inspector, for things like ports,
  access details or why two things are connected. A node shows the first line of its note on the canvas. A
  connection with a note shows a note icon on its label.

For longer documentation, use the panel's [Notes](Notes), which support Markdown.

## The inspector

The panel on the right of the canvas changes with the selection:

| Selection | Inspector shows |
|---|---|
| Nothing | **Graph**: **Name**, **Description**, **Project**, node and connection counts, and a short **How it works** help. |
| A node | **Node**: **Name**, **Role**, **Panel server**, **Color**, **Note**, **Delete node**. |
| A connection | **Connection**: **Type**, **Label**, **Directed (arrow)**, **Reverse direction**, **Color**, **Note**, **Delete connection**. |
| A canvas note | **Note**: **Text**, **Color**, **Delete note**. |

Renaming the graph or moving it to another project here is saved like any other change.

## Keyboard and mouse

| Action | How |
|---|---|
| Select | Click a node, connection or note. |
| Select several | Shift+click (Ctrl+click and Cmd+click also work). Shift+drag on empty canvas draws a selection box. |
| Select all nodes | Ctrl+A (Cmd+A on macOS) |
| Copy | Ctrl+C: copies the selected nodes and the connections between them. |
| Cut | Ctrl+X |
| Paste | Ctrl+V: pastes a copy, shifted down and right. Each further paste shifts a bit more. |
| Delete | Delete or Backspace removes the selection. Deleting a node also removes its connections. |
| Open a server | Double-click a linked node. |
| Edit a canvas note | Double-click it. Esc finishes. |
| Pan and zoom | Drag the empty canvas, scroll to zoom, or use the zoom buttons in the bottom-left corner. The minimap in the bottom-right corner can be dragged and zoomed too. |

Copying between graphs: copy nodes in one graph, open another graph (in the same tab or another browser tab) and
paste. The copy goes through the system clipboard, so it also works across tabs. Pasted nodes keep their roles,
server links, colors and notes.

The shortcuts only apply while you work on the canvas. They are ignored while you type in a field, in the inspector,
or while a dialog is open. Positions snap to a 10-pixel grid.

## Autosave and conflicts

There is no Save button. Changes are saved automatically less than a second after you stop editing. The indicator in
the page header shows the state:

| Indicator | Meaning |
|---|---|
| **Saving…** | A change is waiting to be saved or is being saved. |
| **Saved** | Everything is stored on the panel. |
| **Not saved, retrying…** | Saving failed (for example, the panel was unreachable). The editor keeps retrying every few seconds. |
| **Graph was changed in another window** | Someone else saved the graph since you opened it. |

How conflicts are detected: every graph has a version number, and a save is accepted only if it was based on the
latest version. Another browser tab, another user, or an AI agent editing the graph through the API or MCP all bump
the version.

When a conflict happens, the editor stops saving. Click **Load latest** to reload the current version of the graph.
Your unsaved changes in this window are discarded, so redo them after reloading.

Also:
- Leaving the graph page saves pending changes on the way out.
- Closing or reloading the browser tab with unsaved changes triggers the browser's "leave page?" warning.
- The view position and zoom are stored with the graph when the next change is saved.

Limits per graph: 5,000 nodes, 20,000 connections, 4 MB of graph data.

## Graphs in a project

A graph belongs to at most one project. Set it when you create the graph, or later in the inspector (**Project**,
with nothing selected).

On a project page, the **Graphs** tab lists only that project's graphs. **New graph** there preselects the project.
Deleting a project keeps its graphs and just removes them from the project.
