#### Repo root +1 graph
- Links: [fonte Mermaid](root-plus-one.mmd) / [SVG](root-plus-one.svg) / [JPEG](root-plus-one.jpg)

```mermaid
flowchart TB
  ROOT["logo/"]
  ROOT --> N001[".mcp/"]
  ROOT --> N002["mbra-logo.jpeg"]
  ROOT --> N003["README.md"]
  classDef root fill:#172554,color:#ffffff,stroke:#38bdf8,stroke-width:2px
  classDef dir fill:#e0f2fe,stroke:#0284c7,color:#0f172a
  classDef file fill:#f8fafc,stroke:#94a3b8,color:#0f172a
  class ROOT root
  class N001 dir
  class N002,N003 file
```
