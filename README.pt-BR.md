[English](README.md) · Português (Brasil)

# SolidWorks-CLI — IA no SOLIDWORKS pelo seu agente
[![Versão](https://img.shields.io/badge/versão-v0.34.3-0a6f94)](https://startautomation.com.br/solidworks-cli/)
[![Código](https://img.shields.io/badge/código-privado-334155)](LICENSE)
[![Licença](https://img.shields.io/badge/licença-proprietária-b91c1c)](LICENSE)
[![Runtime](https://img.shields.io/badge/.NET%20Framework-4.8-512bd4)](https://startautomation.com.br/solidworks-cli/)
[![Plataforma](https://img.shields.io/badge/plataforma-Windows%20x64-0078d4)](https://startautomation.com.br/solidworks-cli/)
[![Verbos](https://img.shields.io/badge/verbos-92-0a7f3f)](docs/VERBS.md)
[![Escrita](https://img.shields.io/badge/escrita-dry--run%20por%20padrão-d97706)](SECURITY.md)
[![Instalação](https://img.shields.io/badge/instalação-zero%20UAC-0f766e)](#instalação)


> **Não é um servidor MCP.** O SolidWorks-CLI é uma linha de comando: qualquer agente de IA que execute comandos no terminal (Claude Code, Codex, GitHub Copilot, Cursor, Gemini CLI) usa a ferramenta e recebe JSON. [Comparação: CLI, MCP e IA do fabricante](https://startautomation.com.br/solidworks-cli/ia-e-mcp/).

**Automação de SOLIDWORKS assistida por IA via linha de comando — 92 verbos JSON sobre COM late-bound, simulação (dry-run) por padrão, zero UAC, e seus modelos CAD nunca saem da sua máquina.**

> **Repositório público de apresentação por [Codyte](https://github.com/Codyte) / START Automação Industrial Ltda** (CNPJ `67.756.261/0001-07`).
> O SolidWorks-CLI é **software comercial 100% proprietário**; código-fonte e binários não são publicados neste repositório.
> *Produto independente — sem afiliação, autorização ou endosso da Dassault Systèmes SOLIDWORKS Corporation. O SolidWorks-CLI aciona a instalação local de SOLIDWORKS licenciada pelo próprio usuário pela API COM pública e não inclui nem redistribui nenhum binário ou DLL da Dassault Systèmes.*

---

## O que o SolidWorks-CLI faz

O SolidWorks-CLI transforma a API COM local do SOLIDWORKS em **92 verbos previsíveis de linha de comando** com entrada e saída em JSON, projetados para agentes de IA (Claude Code, Codex, Cursor) ou scripts de engenharia locais:

- Inspeciona árvore de recursos, dimensões, furos, propriedades de massa, posicionamentos (mates), interferências e listas de materiais (BOM) em JSON estruturado.
- Cria esboços 2D dimensionados, recursos 3D (extrusão, corte, revolução, filete, chanfro, casca, espelho, padrões lineares/circulares, datums), montagens, mates e desenhos técnicos com 3 vistas.
- Exporta STEP, STL, Parasolid, PDF, DXF e DWG de forma repetível.
- Valida e executa builds transacionais de especificações CAD declarativas em JSON (`solid build --spec`).

## Por que foi projetado assim

Automatizar uma sessão CAD desktop com segurança exige fronteiras técnicas explícitas:

- **ROT, nunca ProgID:** toda conexão passa pela Windows Running Object Table (`solid sessions`, `--pid`), nunca por `CreateObject("SldWorks.Application")`, que pode abrir sessões ocultas (`/embed`) sem suplementos. O CLI e o SOLIDWORKS rodam sempre no mesmo usuário e no mesmo nível de elevação.
- **Mutex Ring-1 de chamador único:** a API COM do SOLIDWORKS é síncrona e de fluxo único. Um mutex global (`Global\SolidWorksCli.Ring1`) recusa chamadas Ring-1 simultâneas com `ring1-busy` entre terminais e subagentes, enquanto verbos Ring-0 (`version`, `env`, `sessions`, `spec-check`, `api-sig`, `where`, `kb`, ...) respondem mesmo com o SOLIDWORKS fechado.
- **COM late-bound, zero DLLs da Dassault:** um único binário Windows x64 em `.NET Framework 4.8` opera sua instalação local de SOLIDWORKS por late binding. Nenhum binário `SolidWorks.Interop.*` ou componente da Dassault é empacotado ou redistribuído.
- **Referências geométricas persistentes (`GetPersistReference3`):** faces, arestas e vértices são endereçados por referências persistentes e handles curtos `@fN` — nunca por índices de seleção frágeis que mudam silenciosamente quando a árvore de recursos é alterada. Handles desatualizados são bloqueados com `handle-stale`.
- **Dry-run por padrão + sandbox e política de pastas:** todo verbo de escrita simula a operação sem alterar nenhum modelo até receber `--apply` explícito. `solid sandbox` copia peças para `workspace/scratch/`, `solid pack-and-go` isola montagens reescrevendo referências, e `workspace/policy.json` protege pastas `readOnly` e `writable`.
- **Especificações CAD declarativas em JSON (`solid build --spec`):** valide parâmetros, unidades, expressões e requisitos offline (`spec-check`, `spec-show`, `spec-set`), extraia especificações de modelos existentes (`spec-extract`) e execute builds transacionais com backup automático e rollback por journal.
- **Base de conhecimento selada (`solid-kb1`):** guias técnicos curados (peculiaridades verificadas da API COM, referência de especificações e receitas reutilizáveis) acompanham o pacote selados à licença e são consultados pelo agente via `solid kb <arquivo>`.

## Exemplo rápido em JSON

Todo verbo devolve um envelope JSON determinístico (`ok`, `verb`, `dryRun`, `data` ou `error`):

```powershell
# 1. Inspeciona a sessão ativa (somente leitura)
solid info --pick activeDocument

# 2. Simula um filete em um handle persistente de aresta (dry-run — não grava nada)
solid fillet --ref '@f12' --radius 1.5mm

# 3. Encadeia uma edição em sandbox numa única conexão COM
solid batch --inline "sandbox --file models/Bracket.SLDPRT; sketch --on top --name S1 --rect 0,0,20,10; cut --sketch S1 --depth 5mm; refs-list --kind edge --limit 1; fillet --ref @f1 --radius 0.5mm" --apply
```

```json
{
  "ok": true,
  "verb": "fillet",
  "dryRun": true,
  "data": {
    "document": "C:\\work\\workspace\\scratch\\Bracket-20260418-101500.SLDPRT",
    "sandbox": true,
    "policy": "writable",
    "radiusMm": 1.5,
    "edges": ["@f12"],
    "wouldDo": "Create constant-radius fillet (1.5 mm) on 1 edge"
  }
}
```

## 9 famílias de verbos (92 verbos)

Consulte o resumo em **[docs/VERBS.md](docs/VERBS.md)** ou a referência web pesquisável completa em **[startautomation.com.br/solidworks-cli/verbos/](https://startautomation.com.br/solidworks-cli/verbos/)**:

| Família | Verbos | O que cobre | Referência web |
|---|---:|---|---|
| **Sessão e Arquivos** | 13 | Conexão ROT, abrir, ativar, reconstruir, checar, salvar, sandbox, Pack and Go | [session-and-files](https://startautomation.com.br/solidworks-cli/verbos/session-and-files/) |
| **Inspeção e Medição** | 15 | Árvore de recursos, dimensões, caixas envoltórias, distâncias, massa, furos, configs, equações | [inspect-and-measure](https://startautomation.com.br/solidworks-cli/verbos/inspect-and-measure/) |
| **Esboços 2D** | 10 | Perfis 2D dimensionados, leitura de esboço, relações, offset, espelho, padrões, aparar | [sketch-authoring](https://startautomation.com.br/solidworks-cli/verbos/sketch-authoring/) |
| **Recursos 3D de Peça** | 17 | Extrusão, corte, revolução, filete, chanfro, casca, espelho, padrões, datums, materiais | [part-features](https://startautomation.com.br/solidworks-cli/verbos/part-features/) |
| **Montagens e Mates** | 10 | Inserir/mover componentes, mates por datum e face, BOM, interferência, diff de montagens | [assemblies-and-mates](https://startautomation.com.br/solidworks-cli/verbos/assemblies-and-mates/) |
| **Desenhos e Exportação** | 7 | Desenhos 3 vistas, vistas de corte, chamadas de furo, STEP / STL / Parasolid / PDF / DXF / DWG | [drawings-and-export](https://startautomation.com.br/solidworks-cli/verbos/drawings-and-export/) |
| **Specs e Build** | 5 | Validação offline de specs, edição de parâmetros, extração de modelos, build transacional | [spec-and-build](https://startautomation.com.br/solidworks-cli/verbos/spec-and-build/) |
| **Referências e API COM** | 7 | Handles persistentes `@fN`, consulta geométrica, reflexão COM Ring-0 e sondagem somente leitura | [geometry-refs-and-api](https://startautomation.com.br/solidworks-cli/verbos/geometry-refs-and-api/) |
| **Ambiente e Segurança** | 8 | Diagnóstico local, sessões ROT, saúde do ambiente, política de pastas, KB selada, lote (batch) | [environment-and-safety](https://startautomation.com.br/solidworks-cli/verbos/environment-and-safety/) |

## Documentação Técnica

- **[docs/VERBS.md](docs/VERBS.md)** — Catálogo completo dos 92 verbos CLI, opções e esquemas JSON.
- **[docs/AGENTS.md](docs/AGENTS.md)** — Manual operacional para agentes: anéis (Ring 0/1), conexão ROT, fluxo dry-run/sandbox e invariantes.
- **[docs/SKILL.md](docs/SKILL.md)** — Ponto de entrada da skill para agentes de IA e permissões de comandos.
- **[docs/INSTALL.md](docs/INSTALL.md)** — Guia de instalação, configuração de `PATH` no espaço do usuário e atualização.
- **[docs/SPEC-DESIGN.md](docs/SPEC-DESIGN.md)** — Formato declarativo JSON de especificações CAD para `solid build --spec`.
- **[docs/EULA.md](docs/EULA.md)** — Contrato de Licença Comercial (EULA).

## Instalação

Instalação em uma linha no espaço do usuário em PowerShell 7 (`pwsh`) — **zero UAC, zero tarefas agendadas, zero Python**:

```powershell
irm https://startautomation.com.br/solidworks-cli/install.ps1 | iex
```

O instalador verifica o hash SHA-256 do pacote, instala em `%USERPROFILE%\.agents\skills\solidworks-cli`, adiciona `solid` ao `PATH` do usuário, cria os vínculos de skill para Claude Code e Codex e executa `solid init` sem tocar em pastas do sistema. Atualize depois no local com `solid update` (preservando `solid.lic` e `workspace/`).

**Requisitos:** Windows 10 ou 11 x64 (`.NET Framework 4.8` incluso), PowerShell 7 (`pwsh`) e uma instalação local licenciada do SOLIDWORKS.

## Avaliação e Licenciamento

- **Avaliação gratuita de 14 dias:** solicite sua licença de teste com e-mail corporativo em **[startautomation.com.br/solidworks-cli/](https://startautomation.com.br/solidworks-cli/)**. A avaliação confirma a data de início uma única vez enviando um payload mínimo de 4 campos (`v`, `machineId`, `serial`, `nonce`) e opera offline no restante dos 14 dias.
- **Licença perpétua — R$ 850 (lote de lançamento):** pagamento único por máquina, **não expira** ativada uma única vez pela internet e depois **100% offline**. Inclui reemissão gratuita em caso de troca de hardware conforme o EULA.

## Segurança e Legal

- **Política de segurança e reporte de vulnerabilidades:** [SECURITY.md](SECURITY.md)
- **Aviso de licença proprietária:** [LICENSE](LICENSE)
- **Contrato de Licença (EULA):** [startautomation.com.br/solidworks-cli/eula](https://startautomation.com.br/solidworks-cli/eula)
- **Suporte e contato comercial:** `carlos@startautomation.com.br` — [startautomation.com.br/solidworks-cli/](https://startautomation.com.br/solidworks-cli/)
