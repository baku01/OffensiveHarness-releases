<div align="center">

<img src="docs/icon.png" alt="Ícone do Offensive Harness" width="128" height="128">

# Offensive Harness

**O agente de IA para segurança ofensiva que trabalha no seu computador e pede a sua aprovação antes de agir.**<br>
Recon, auditoria de código, análise de binários e correções feitas por um agente que usa ferramentas reais, dentro
de um escopo que você define, com cada efeito revisado por você.

[![Downloads](https://img.shields.io/github/downloads/baku01/OffensiveHarness-releases/total?color=e5484d&label=downloads)](https://github.com/baku01/OffensiveHarness-releases/releases)
[![Última versão](https://img.shields.io/github/v/release/baku01/OffensiveHarness-releases?color=e5484d&label=vers%C3%A3o)](https://github.com/baku01/OffensiveHarness-releases/releases/latest)
![Plataformas](https://img.shields.io/badge/plataformas-macOS%20%7C%20Windows-555)
![Tauri](https://img.shields.io/badge/Tauri-2-24c8db?logo=tauri)
![Rust](https://img.shields.io/badge/Rust-b7410e?logo=rust)
![React](https://img.shields.io/badge/React-19-58c4dc?logo=react)

[Instalação](#instalação) · [Primeiros passos](#primeiros-passos) · [Recursos](#recursos) · [Como funciona](#como-funciona) · [Segurança](#segurança-e-privacidade) · [Desenvolvimento](#desenvolvimento)

<br>

<img src="docs/screenshots/network.png" alt="Conversa em que o agente mapeia uma rede de laboratório, com o painel Rede mostrando hosts, portas e serviços detectados" width="920">

<sub>O agente mapeia uma rede de laboratório autorizada; o painel <b>Rede</b> organiza hosts, portas, versões e os próximos passos.</sub>

</div>

> [!IMPORTANT]
> O Offensive Harness é feito para **testes autorizados**: pentest com contrato, laboratório próprio, CTF, pesquisa
> e defesa. Toda ação com efeito (escrever arquivo, rodar comando, escanear a rede) passa por uma política
> determinística e, por padrão, pela sua aprovação. Use apenas em alvos que você tem permissão para testar.

## Visão geral

O Offensive Harness é um app desktop que conecta modelos de IA às ferramentas de um pentester. Você conversa com o
agente como num chat; ele lê o código, roda comandos, escaneia o escopo e propõe correções, e cada passo aparece na
conversa com o que foi feito e o resultado. Nada roda em servidor de terceiros: o app, os dados e as ferramentas ficam
na sua máquina, e os modelos são os que **você** configura.

- **Agente com ferramentas de verdade:** 59 ferramentas nativas em Rust (arquivos, busca, terminal, browser, nmap,
  SAST, segredos, binários, memória de processos, LSP…), todas desligadas até você ligar.
- **Você no controle:** aprovação por ação com o diff real, três modos de acesso e um modo de planejamento.
- **Escopo isolado:** cada conversa pode ter o próprio *git worktree*; as ferramentas de arquivo não saem dele.
- **Qualquer modelo:** OpenAI, Anthropic, Google, DeepSeek, OpenRouter, Ollama, NotHoly, URLs próprias e as CLIs
  que você já usa (Claude Code, Codex, NotHoly CLI), com anexos de imagem e PDF.
- **Trabalho em paralelo:** subagentes em segundo plano, equipe com quadro de tarefas e workflows orquestrados.
- **Custos às claras:** página de Uso com custo por modelo e por dia, economia de cache e limites das assinaturas.
- **Rastro auditável:** trilha encadeada com HMAC de tudo o que o agente pediu e fez.

## Vídeo de apresentação

<div align="center">

[![Offensive Harness, vídeo de apresentação de 60 segundos](https://raw.githubusercontent.com/baku01/OffensiveHarness-releases/main/media/harness-promo.jpg)](https://github.com/baku01/OffensiveHarness-releases/raw/main/media/harness-promo.mp4)

<sub>Clique para assistir (1080p, 60 s).</sub>

</div>

## Instalação

Baixe o instalador da sua plataforma na
[**última release**](https://github.com/baku01/OffensiveHarness-releases/releases/latest).

| Plataforma | Arquivo | Como instalar |
|---|---|---|
| macOS (Apple Silicon) | `Offensive.Harness_<versão>_aarch64.dmg` | Abra o `.dmg` e arraste o app para Aplicativos. Na primeira vez, clique com o botão direito → **Abrir**, ou rode `xattr -cr "/Applications/Offensive Harness.app"`. |
| macOS (Intel) | `Offensive.Harness_<versão>_x64.dmg` | Igual ao anterior. |
| Windows (64 bits) | `Offensive.Harness_<versão>_x64-setup.exe` | Rode o instalador. O SmartScreen pode pedir **Mais informações → Executar assim mesmo**. |

O app do macOS é assinado em modo *ad hoc*, sem certificado da Apple, e não é notarizado; por isso o primeiro
**Abrir** pelo botão direito. O macOS é a plataforma principal; no Windows o app é compilado e publicado a cada
versão, mas recursos que dependem do sistema (como o executor confinado por `sandbox-exec`) só existem no macOS.

### Requisitos

- **Um modelo de IA:** a chave de API de um provider, um Ollama local, ou uma CLI já logada (Claude Code, Codex ou
  NotHoly CLI). As chaves ficam no seu computador.
- **`git`** no `PATH`, para os worktrees por conversa e os checkpoints.
- **Opcionais:** `nmap` para a ferramenta de scan de rede; Node.js para o motor de engenharia reversa (REA).

## Primeiros passos

<img src="docs/screenshots/home.png" alt="Tela inicial com o compositor, o seletor de modelo e sugestões de tarefas por categoria" width="920">

1. **Adicione um provider** em **Configurações → Provedores**: escolha o tipo, cole a chave (ou aponte para a CLI
   instalada) e clique em **Testar**. Os modelos são descobertos sozinhos.
2. **Escolha uma pasta.** Cada conversa pode ganhar um worktree próprio do repositório, e o agente trabalha nele.
3. **Ligue as ferramentas** que fazem sentido para a tarefa em **Configurações → Ferramentas** ou no seletor
   **Ferramentas** do compositor.
4. **Peça.** Comece pelas sugestões da tela inicial (SAST, engenharia reversa, segredos, web e API, patches) ou
   escreva o seu pedido. Use `@` para citar arquivos e `/` para comandos.
5. **Aprove o que importa.** Quando o agente quiser escrever, executar ou acessar a rede, a conversa mostra o pedido
   com o diff ou o comando exato, e você permite uma vez, permite na sessão ou rejeita.

## Recursos

### O agente trabalha à vista

<img src="docs/screenshots/tools.png" alt="Linha do tempo de um turno do agente, com leituras, comandos, edições, perguntas e a lista de tarefas" width="920">

- Cada turno vira uma **linha do tempo**: o que o agente leu, rodou e alterou, agrupado e expansível, com a saída de
  cada ferramenta.
- **Lista de tarefas** viva no rodapé da conversa, atualizada pelo próprio agente.
- **Fila e direcionamento:** escreva enquanto o agente trabalha; a mensagem entra na fila ou é enviada na hora para
  corrigir o rumo do turno em andamento.
- **Perguntas ao usuário:** quando falta uma decisão (por exemplo, "posso rodar o scan ativo em staging?"), o agente
  pergunta e espera.
- **Anexos:** imagens e PDFs no compositor, enviados nativamente quando o modelo aceita, inclusive pelas CLIs; quando
  não aceita, o arquivo vai como caminho ou texto extraído, nunca some.
- **Modo plano** para discutir a abordagem antes de qualquer ação, e **Duelo** para comparar de 2 a 6 modelos no
  mesmo pedido.

### Nada acontece sem a sua aprovação

<img src="docs/screenshots/approval.png" alt="Cartão de aprovação de uma edição com o diff do arquivo e as opções Rejeitar, Permitir uma vez e Permitir edições nesta sessão" width="920">

- Escrita, execução e acesso à rede geram um **pedido de aprovação de uso único**, com o diff ou o comando reais e o
  hash do conteúdo; o que você aprova é exatamente o que roda.
- **Três modos de acesso por conversa:** *Supervisionado* (leituras livres; escritas e ferramentas sensíveis pedem
  um clique), *Auto-edição* (edições no worktree rodam sem clique; executor e MCP ainda pedem) e *Autônomo* (tudo
  roda sem clique, auditado, mantendo as negações duras). Subagentes herdam o modo de quem os criou.
- **Revisar com IA:** peça a outro modelo uma segunda opinião sobre o pedido antes de decidir.
- Comandos ofensivos rodam num **executor confinado** (`sandbox-exec` no macOS) e só dentro do engajamento autorizado.

### Subagentes, equipe e workflows

<img src="docs/screenshots/subagents.png" alt="Conversa com o painel Subagentes listando agentes em execução, concluídos, com falha e aguardando aprovação" width="920">

- **Subagentes em segundo plano**, com contexto limpo ou com uma cópia da conversa (*fork*), cada um com o próprio
  provider, modelo e esforço de raciocínio.
- **Painel de subagentes:** estado, modelo, última ação e tempo de cada um, inclusive netos; abra qualquer um para
  ver a conversa dele, interromper ou mandar mensagem.
- **Equipe:** um quadro de tarefas compartilhado entre os agentes.
- **Workflow:** um script isolado que orquestra vários subagentes de forma determinística (rodar em paralelo,
  verificar, consolidar).

### Recon, rede e engenharia reversa

- **Scan de rede** com `nmap`: descoberta de hosts, portas, versões e scripts, sempre por aprovação. O painel **Rede**
  junta todos os scans da conversa em hosts, serviços e um mapa da sub-rede, e sugere os próximos passos
  (confirmar versões, aprofundar em SMB, investigar portas filtradas).
- **Auditoria estática (SAST)** e **scanner de segredos** em Rust nativo: injeção de comando, SQL dinâmico, TLS
  inseguro, chaves AWS, tokens do GitHub, PEMs, JWTs.
- **Binários:** cabeçalho Mach-O/ELF, entropia e strings; integração opcional com o motor **REA** de engenharia
  reversa.
- **Memória de processos:** buscar, refinar e ler valores na memória de um processo; abrir o processo e escrever
  pedem aprovação.
- **Browser do agente:** um WebView nativo e anônimo que o agente navega, clica e lê, com a linha do tempo das
  ações e o *filmstrip* das capturas.
- **Terminal:** PTYs interativos para o agente e um terminal separado para você.

### Mudanças, checkpoints e git

<img src="docs/screenshots/changes.png" alt="Painel Mudanças com a lista de arquivos alterados por autor, o diff lado a lado e os botões Commit, Push e PR" width="920">

- O painel **Mudanças** mostra cada arquivo alterado no worktree, quem alterou (agente, subagente ou externo) e o
  diff, com segredos mascarados.
- **Checkpoints por turno:** volte o worktree para antes de qualquer turno.
- **Commit, push e pull request** a partir do painel, sempre por aprovação.

### Uso e custos

| Custo por modelo e por dia | Limites das assinaturas e saldo |
|---|---|
| <img src="docs/screenshots/usage.png" alt="Página de Uso com o custo total, o custo diário em barras e o detalhamento por modelo" width="450"> | <img src="docs/screenshots/limits.png" alt="Aba Limites com as janelas de sessão e semanal do Claude Code e do Codex e o saldo da NotHoly" width="450"> |

- **Custo** e **tokens** por dia, por CLI e por modelo, com a parte de entrada, cache e saída e quanto o cache
  economizou. Os preços vêm, nesta ordem, da sua tabela, do catálogo da NotHoly e da tabela pública da LiteLLM;
  modelo sem preço aparece como "sem preço", nunca como US$ 0.
- **Limites:** quanto resta das janelas de sessão e semanal do Claude Code e do Codex e quando reiniciam, e o saldo e
  o gasto da sua chave da NotHoly.

### Providers, ferramentas e economia de contexto

| Provedores e modelos | Ferramentas nativas |
|---|---|
| <img src="docs/screenshots/providers.png" alt="Configurações de Provedores com NotHoly, Claude Code, OpenAI e Ollama" width="450"> | <img src="docs/screenshots/tools-settings.png" alt="Configurações de Ferramentas com os grupos Default, Offensive e REA e permissões por ferramenta" width="450"> |

- **Providers:** OpenAI, Anthropic, Google (endpoint compatível com OpenAI), DeepSeek, Ollama, OpenRouter, Moonshot,
  NotHoly, URL própria, um catálogo de *presets* e as CLIs **Claude Code**, **Codex** e **NotHoly CLI**, usadas com
  o login que você já tem.
- **Ferramentas:** cada uma com o seu nível de permissão (perguntar, leitura automática ou negar), agrupadas em
  Default, Offensive e REA. Servidores **MCP** e **LSP** entram pela mesma tela.
- **Economia de contexto:** saídas longas de ferramentas são comprimidas de forma recuperável, o histórico é
  compactado quando a janela enche, e há estilos de resposta mais enxutos. O motor é um porte em Rust do Caveman.
- **Protocolos:** cliente MCP, A2A local, cliente ACP e acesso local por WebSocket em `127.0.0.1` com token e
  escopos.

## Como funciona

```mermaid
flowchart TB
    subgraph PC["Seu computador"]
        UI["Interface · React"] <-->|"comandos e eventos (IPC)"| CORE["Núcleo · Rust (Tauri)"]
        CORE --> POL["Política e aprovações"]
        POL --> TOOLS["Ferramentas nativas<br>arquivos, terminal, browser, nmap, SAST, binários"]
        TOOLS --> WT["Worktree da conversa"]
        CORE --> DB[("SQLite + trilha de auditoria")]
        CORE <-->|"stdin/stdout"| CLI["CLIs: Claude Code, Codex, NotHoly"]
    end
    CORE <-->|"HTTPS"| LLM["Providers que você configurou"]
```

1. **A interface** (`src/`, React + TypeScript) mostra a conversa e os painéis e fala com o núcleo por comandos e
   eventos.
2. **O núcleo** (`src-tauri/src/`, Rust) roda o laço do agente: manda o histórico ao modelo, valida cada chamada de
   ferramenta contra o JSON Schema dela, aplica a política e, quando há efeito, espera a sua aprovação.
3. **As ferramentas** rodam em Rust nativo, confinadas ao worktree da conversa; o que é ofensivo passa pelo executor
   confinado.
4. **Tudo é gravado localmente:** conversas e configuração num SQLite, e cada pedido ao provider (redigido) na trilha
   de auditoria antes de sair pela rede.

## Segurança e privacidade

- **Local por padrão.** O app não tem servidor próprio; só fala com os providers que você configurou e com os alvos
  que você aprovou.
- **Segredos fora da configuração.** Chaves de API e tokens ficam num cofre local `.secrets.vault` (modo `0600`, sem
  criptografia) ou no Keychain do sistema com `OH_SECRETS_BACKEND=keyring`. A interface só consegue gravar segredos,
  nunca lê-los.
- **Confinamento.** Ferramentas de arquivo só enxergam o worktree; anexos só são lidos de pastas registradas pelo app;
  o executor ofensivo roda sob `sandbox-exec`.
- **Auditoria.** A trilha `audit.jsonl` é encadeada com HMAC e ancorada, de modo que apagar ou alterar uma linha fica
  visível em **Configurações → Atividade e auditoria**.

## Atualização automática

O app consulta o `latest.json` das releases 8 segundos depois de abrir e a cada 6 horas. Quando há versão nova, ele
avisa; o download, a conferência da assinatura e o reinício acontecem quando você pede. Também dá para buscar na hora
em **Configurações → Sobre**.

## Configuração

| Grupo | O que tem |
|---|---|
| **Geral** | Comportamento do Enter durante a execução, sons das notificações e apresentação de abertura |
| **Aparência** | Tamanho e fonte do texto, do código e do terminal, e zoom da interface |
| **Atalhos de teclado** | Teclas do aplicativo e do compositor |
| **Provedores** | Chaves de API, modelos e tabela de preços |
| **Subagentes** | Permissões, profundidade, paralelismo e modelos dos subagentes |
| **Ferramentas** | Registry nativo, permissões por ferramenta, LSP, executor e traces |
| **Prompts e estilo** | Prompt global, revisões e economia de contexto |
| **Atividade e auditoria** | Tokens, compressão, requests e a cadeia HMAC |
| **Acesso local** | Transporte WebSocket em `127.0.0.1`: token, escopos e clientes conectados |
| **Sobre** | Versão e atualizações |

## Desenvolvimento

Requer Rust estável, as ferramentas de linha de comando do Xcode (no macOS) e [Bun](https://bun.sh).

```sh
bun install
bun run tauri dev     # app completo: Vite em http://localhost:1420 + backend Rust
bun run dev           # só a interface; abra http://localhost:1420/?demo=1 para dados simulados
bun run test          # paridade de IPC, contraste, Vitest e typecheck
cargo test --manifest-path src-tauri/Cargo.toml --lib
```

No modo demo, `&conv=1` abre uma conversa completa e `&scene=tools`, `&scene=nmap` ou `&scene=memory` abrem cenas de
ferramentas. As releases são publicadas pelo CI a partir de uma tag `vX.Y.Z` (`bun run release X.Y.Z`).

| Pasta | Conteúdo |
|---|---|
| `src/` | Interface em React + TypeScript |
| `src-tauri/src/chat/` | Laço do agente, subagentes, equipe, compactação |
| `src-tauri/src/tools/`, `policy/`, `executor/` | Ferramentas nativas, política de permissões e executor confinado |
| `src-tauri/src/providers/`, `cli_agent/` | Providers de API e CLIs |
| `src-tauri/src/economy/` | Compressão de contexto (porte do Caveman) |
| `src-tauri/src/mcp/`, `a2a/`, `lsp/`, `rea/` | Protocolos e engenharia reversa |
| `src-tauri/src/storage/` | SQLite, cofre de segredos e trilha de auditoria |

### Documentação

- [Arquitetura](https://github.com/baku01/OffensiveHarness/blob/main/docs/architecture.md): frontend, backend por módulo, IPC, persistência e segurança.
- [Catálogo de ferramentas](https://github.com/baku01/OffensiveHarness/blob/main/docs/tool-catalog.md): todas as ferramentas, com permissões e exemplos (gerado).
- [Providers](https://github.com/baku01/OffensiveHarness/blob/main/docs/providers.md), [Subagentes](https://github.com/baku01/OffensiveHarness/blob/main/docs/subagentes.md), [Protocolos](https://github.com/baku01/OffensiveHarness/blob/main/docs/protocolos.md) e [Economia de contexto](https://github.com/baku01/OffensiveHarness/blob/main/docs/economia.md).
- [Desenvolvimento](https://github.com/baku01/OffensiveHarness/blob/main/docs/desenvolvimento.md): testes, goldens, scripts, CI e checklist de release.
- [Decisões](https://github.com/baku01/OffensiveHarness/blob/main/docs/decisions.md) e [guia de atualização](https://github.com/baku01/OffensiveHarness/blob/main/docs/upgrade-guide.md).

## Limites conhecidos

- O macOS é a plataforma principal; o Windows recebe builds, mas é menos testado e não tem o executor confinado.
- A suíte automatizada usa servidores locais simulados; providers reais, GitHub real e o Keychain são exercitados
  só no uso.
- O confinamento de caminhos usa o caminho canônico, sem `openat`: corridas de tempo (TOCTOU) e hardlinks têm proteção
  parcial.
- A2A é um subconjunto local (loopback) e o cliente ACP é mínimo, só texto.

## Licenças e créditos

O projeto incorpora portes e adaptações de software de terceiros; os textos e avisos estão em
[NOTICE](https://github.com/baku01/OffensiveHarness/blob/main/NOTICE),
[THIRD_PARTY_NOTICES.md](https://github.com/baku01/OffensiveHarness/blob/main/THIRD_PARTY_NOTICES.md) e
[licenses/](https://github.com/baku01/OffensiveHarness/tree/main/licenses). Em resumo: o motor de compressão do Caveman
(Apache-2.0); interface, subagentes, goal, LSP, workflow e equipe do DeepSeek Harness (MIT); o contador BPE
`tiktoken-rs` (MIT); `sort.Slice` do Go (BSD-3-Clause); e as fontes Geist e Symbols Nerd Font.
