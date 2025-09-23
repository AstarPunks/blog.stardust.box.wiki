## Mermaid 例
{{< mermaid >}}
graph TD;
  A[Start] --> B{LoveIt?};
  B -- Yes --> C[Enable TOC / Mermaid / Analytics];
  B -- No  --> D[Switch Theme];
{{< /mermaid >}}

```mermaid
flowchart LR
    L1["Ethereum / Sepolia (L1)"] --> OPNode["op-node (Rollup Node)"]
    OPNode -->|"Engine API (JWT over 8551)"| OPGeth["op-geth (Execution Client)"]
    Users["Users / dApps / Wallets"] -->|"eth_* JSON-RPC (8545/8546)"| OPGeth

```

```mermaid
graph LR;
    A[Hard edge] -->|Link text| B(Round edge)
    B --> C{Decision}
    C -->|One| D[Result one]
    C -->|Two| E[Result two]
```

