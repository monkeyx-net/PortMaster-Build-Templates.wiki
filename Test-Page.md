# Page 2?
```mermaid
---
config:
  theme: redux
  layout: dagre
---
flowchart TB
    A(["Start - read the wiki :)"]) --> B{"Existing Port"}
    B -- Yes --> C{"Recipe file?"}
    C -- No --> J["TBA"]
    C -- Yes --> G["Run GitHub Action"]
    B -- No --> D["Create recipe<br>file"]
    D --> E["Create Port from template"]
    E --> F["Commit recipes and port template"]
    F --> G
    G --> H["Build X86_64 Binary"] & I["Build arm64 Binary"]

    click A "https://github.com/monkeyx-net/PortMaster-Build-Templates/wiki"
    click G "https://github.com/monkeyx-net/PortMaster-Build-Templates/actions/workflows/buildrecipe.yml"
```