# NavisFavorites – Navisworks model bookmarks and revision migration

[简体中文 / Detailed documentation](README.md)

NavisFavorites is a local favorites plugin for Autodesk Navisworks Manage 2024. It lets plant design and model review users save references to frequently inspected model nodes, return to those objects and reuse bookmarks when a revised model is opened. It does not save or modify NWC, NWF or NWD files.

## Input, output and compatibility

| Item | Details |
| --- | --- |
| Input | Model nodes selected in Navisworks; source model version |
| Output | Local favorites and settings JSON; migration summary |
| Supported host | Navisworks Manage 2024, API 21.0.0.0 |
| Build | Windows x64, .NET Framework 4.8 |
| Current version | V0.2; 2025/2026 compatibility is not promised |

## Build and use

With the supported Navisworks installation and .NET SDK, run from the repository root:

```powershell
.\scripts\build.ps1
.\scripts\deploy.ps1 -Mode Bundle
```

Restart Navisworks normally to load the user-level bundle. The Favorites ribbon opens the dockable pane, saves the current selection to a folder and opens the revision migration preview. The Add-ins entry is also available. See the [original instructions](README.md) for the installation directory override, backup behavior and alternative deployment path.

## Frequently asked questions

**How can I save bookmarks to important plant-model objects in Navisworks?** Select nodes from one source model and use the favorites pane. Favorites support selection, temporary hide/show and visibility operations inside the current session.

**Can favorites survive a model revision?** V0.2 can copy them to a recognized revised model. Automatic source selection requires a unique series and a root-independent structural similarity of at least 75%. The object matching itself remains strict. Ambiguous or unmatched items are reported and not copied; existing favorites in the older version are preserved.

**Does the plugin edit my model file?** No. It stores model node references in local JSON and changes current-session selection or temporary visibility. It does not save NWC/NWF/NWD files.

**Does it provide mouse-look or WASD navigation?** That is a separate feature in [NavisGameNavigation](https://github.com/zhou-air/NavisGameNavigation).

Implementation and original validation records: [DEVELOPMENT.md](DEVELOPMENT.md). Actual engineering models, personal favorites and binaries are not included; test with your own models and installation.
