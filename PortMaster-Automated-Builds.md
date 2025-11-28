# A picture paints a 1000 words.
```mermaid
---
config:
  theme: redux
  layout: dagre
---
flowchart TB
    A(["Start<br>Read the wiki :)"]) --> B{"Existing Port?<br>recipe.sh"}
    B -- Yes --> C{"Recipe file?"}
    C -- No --> J["Create recipe<br>for exising port"]
    J --> G
    C -- Yes --> G["Run GitHub Action"]
    B -- No --> D["Create recipe<br>file"]
    D --> E["Create Port from template"]
    E --> F["Commit recipes and port template"]
    F --> G
    G --> H["Build X86_64 Binary"] & I["Build arm64 Binary"]
    H & I --> K["Create port for testing"]

    click A "https://github.com/monkeyx-net/PortMaster-Build-Templates/wiki"
    click G "https://github.com/monkeyx-net/PortMaster-Build-Templates/actions/workflows/buildrecipe.yml"
```