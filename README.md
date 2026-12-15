# tia-integration-ai (v3.0)

> Visão conceitual de uma arquitetura agêntica portátil para integração entre Inteligência Artificial e **Siemens TIA Portal (V20 / V21)** via protocolo **MCP (Model Context Protocol)**.

[![Português](https://img.shields.io/badge/lang-Português-green.svg)](README.md)
[![English](https://img.shields.io/badge/lang-English-blue.svg)](README.en.md)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Este repositório apresenta, em alto nível, o conceito central da arquitetura utilizada para apoiar engenharia, análise e manutenção de projetos de automação industrial no **Siemens TIA Portal** com agentes de IA operando em ambientes isolados.

---

## Arquitetura Conceitual

```text
┌──────────────────────────────────────────────────────────┐
│                       LLM Providers                      │
│              (Nuvem ou Modelos Locais / VM)              │
└────────────────────────────┬─────────────────────────────┘
                             │
┌────────────────────────────▼─────────────────────────────┐
│             Runtime Agêntico Portátil (VM)               │
│  ├── Clientes Agênticos & Skills Modulares               │
│  ├── Gestão de Contexto e Memória Persistente            │
│  └── Camada de Governança & Guardrails de Segurança      │
└────────────────────────────┬─────────────────────────────┘
                             │  Protocolo MCP (Local)
       ┌─────────────────────┼─────────────────────┐
       ▼                     ▼                     ▼
┌──────────────┐     ┌───────────────┐     ┌───────────────┐
│  TIA-PORTAL  │     │ PLC-ENGINEER  │     │ MAGIC-CONTEXT │
│     MCP      │     │     MCP       │     │     MCP       │
│  (Openness)  │     │  (Análise &   │     │   (Memória    │
│              │     │  Validação)   │     │  Persistente) │
└──────┬───────┘     └───────┬───────┘     └───────────────┘
       │                     │
       ▼                     ▼
┌──────────────────────────────────────────────────────────┐
│       Siemens TIA Portal (V20 / V21) & Snapshots         │
│       Lógica CLP (LAD/SCL/DB), Hardware, HMI, Git        │
└──────────────────────────────────────────────────────────┘
```

---

## Pilares do Core Arquitetural

| Pilar | Visão Geral |
|---|---|
| **Execução Portátil e Isolada** | Ambiente autocontido projetado para rodar dentro de VMs industriais offline, mantendo o sistema operacional e o TIA Portal isolados da internet enquanto apenas o runtime de IA trafega por um canal controlado. |
| **Camada Multi-MCP** | Separação clara de responsabilidades entre a interface com o TIA Portal (`TIA-PORTAL MCP`), a camada própria de engenharia e análise estática (`PLC-ENGINEER MCP`) e a persistência de conhecimento entre sessões (`MAGIC-CONTEXT`). |
| **`PLC-ENGINEER MCP` (Camada Própria)** | Servidor MCP próprio voltado à engenharia de CLPs Siemens: indexação local e consulta cirúrgica de networks/tags sem sobrecarregar o contexto da IA, validação determinística pré-importação e verificação de integridade estrutural de blocos de dados. |
| **Guardrails Determinísticos** | Camada independente de proteção voltada a ambientes industriais — com restrição rígida para lógica de segurança (Safety / F-Blocks) e checagens prévias antes de qualquer alteração no projeto. |
| **Rastreabilidade & Diagnóstico** | Snapshots somente-leitura versionados localmente em Git e consultas diagnósticas não invasivas para auditoria de mudanças em campo. |

---

## Componentes e Referências

| Componente | Origem / Referência | Papel na Arquitetura |
|---|---|---|
| **PLC-ENGINEER MCP** | **Autoria própria** | Análise estática local, busca cirúrgica por network/tag, validação pré-importação e integridade de contratos de dados |
| **TIA Portal Openness MCP** | [bulaofen0036-coder/TIA_Portal_Openness_MCP](https://github.com/bulaofen0036-coder/TIA_Portal_Openness_MCP) | Interface direta com a API Openness do Siemens TIA Portal (V20 / V21) |
| **Magic Context** | [cortexkit/magic-context](https://github.com/cortexkit/magic-context) | Gestão de contexto e memória persistente de longo prazo |
| **OpenCode** | [opencode.ai](https://opencode.ai) | CLI agêntico portátil |
| **Protocolo MCP** | [Model Context Protocol](https://modelcontextprotocol.io) | Padrão aberto de comunicação entre clientes de IA e servidores de ferramentas |

---

## Licença

MIT — veja [LICENSE](LICENSE).
