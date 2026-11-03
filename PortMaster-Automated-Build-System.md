# Build Flow

See [Quick Start](Quick-Start) for the steps in detail.

```mermaid
---
config:
  theme: redux
  layout: dagre
---
flowchart TB
    A(["Start<br>Read the wiki :)"]) --> B{"Existing Port?"}
    B -- Yes --> C{"Recipe file?"}
    C -- No --> J["Create recipe for exising port"]
    C -- Yes --> G["Run Build Recipe"]
    B -- No --> D["Create recipe file"]
    D --> E["Create Port from template"]
    E --> F["Commit recipes and port template"]
    F --> U["Check Recipe Updates<br>version, checksum, source"]
    J --> U
    U --> G
    G --> H["Build X86_64 Binary"] & I["Build arm64 Binary"]
    H --> K["Check + package<br>check_port.sh, zip, release"]
    I --> K
    K --> L["test_port.sh on several devices"]
    L --> M["PR to PortMaster-New<br>with report.md"]

     B:::Peach
     C:::Peach
     G:::Ash
     K:::Pine
     M:::Pine
    classDef Pine stroke-width:1px, stroke-dasharray:none, stroke:#254336, fill:#27654A, color:#FFFFFF
    classDef Peach stroke-width:1px, stroke-dasharray:none, stroke:#FBB35A, fill:#FFEFDB, color:#8F632D
    classDef Ash stroke-width:1px, stroke-dasharray:none, stroke:#999999, fill:#EEEEEE, color:#000000
    click A "https://github.com/monkeyx-net/PortMaster-Build-Templates/wiki"
    click G "https://github.com/monkeyx-net/PortMaster-Build-Templates/actions/workflows/build_recipe.yml"
```