# Diagrama general inicial del entorno

**Modelo académico, no representa la red real.**

```mermaid
flowchart LR
  C["Ciudadanía / visitantes 🟢"]
  F["Funcionarios / áreas 🟢🟣"]
  I["Internet público 🟢"]
  W["Wi-Fi municipal 🟣 (sin control confirmado)"]
  L["LAN municipal 🟣 (sin control confirmado)"]
  P["Portal institucional 🟢"]
  T["Trámites y formularios 🟢🟣"]
  S["Servidores / aplicaciones 🟣 (control inexistente o no confirmado)"]
  B["Base de datos 🟣 (sin control confirmado)"]
  R["Respaldos / logs 🟣 (no publicados)"]
  FW["Firewall / filtrado 🟣 (no confirmado)"]
  MFA["MFA / acceso reforzado 🟣 (no confirmado)"]

  C --> I --> P
  C --> I --> T
  F --> L
  F --> W
  L --> FW
  W --> FW
  FW --> S
  P --> S
  T --> S
  S --> B
  S --> R
  MFA -. protección propuesta .-> S
```

Leyenda: 🟢 público verificado; 🟣 generado o no confirmado; 🟢🟣 combinación. Los controles marcados como no confirmados no deben interpretarse como vulnerabilidades observadas.
