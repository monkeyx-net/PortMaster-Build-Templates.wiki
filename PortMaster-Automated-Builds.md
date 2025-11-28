# A picture paints a 1000 words.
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
    J --> G["Run GitHub Action"]
    C -- Yes --> G
    B -- No --> D["Create recipe file"]
    D --> E["Create Port from template"]
    E --> F["Commit recipes and port template"]
    F --> G
    G --> H["Build X86_64 Binary"] & I["Build arm64 Binary"]
    H --> K["Create port for testing"]
    I --> K

     B:::Peach
     C:::Peach
     G:::Ash
     K:::Pine
    classDef Pine stroke-width:1px, stroke-dasharray:none, stroke:#254336, fill:#27654A, color:#FFFFFF
    classDef Peach stroke-width:1px, stroke-dasharray:none, stroke:#FBB35A, fill:#FFEFDB, color:#8F632D
    classDef Ash stroke-width:1px, stroke-dasharray:none, stroke:#999999, fill:#EEEEEE, color:#000000
    click A "https://github.com/monkeyx-net/PortMaster-Build-Templates/wiki"
    click G "https://github.com/monkeyx-net/PortMaster-Build-Templates/actions/workflows/buildrecipe.yml"
```