# Context Mode

[English](../README.md) | **Português (Brasil)**

**Um plugin gratuito e local para 11 agentes de código. Ele mantém a saída das ferramentas fora da janela de contexto do seu agente e guarda todos os dados de uso na sua máquina. O plugin é gratuito para sempre.**

[![npm downloads](https://img.shields.io/npm/dt/context-mode?label=npm%20downloads)](https://www.npmjs.com/package/context-mode) [![GitHub stars](https://img.shields.io/github/stars/mksglu/context-mode?style=flat&color=yellow)](https://github.com/mksglu/context-mode) [![Discord](https://img.shields.io/discord/1478479412700909750?label=Discord&logo=discord&color=5865f2)](https://discord.gg/DCN9jUgN5v) [![License: ELv2](https://img.shields.io/badge/License-ELv2-blue.svg)](../LICENSE)

**35K estrelas no GitHub · 992K downloads no npm** (lido em 2026-12-01, [stats.json](../stats.json)) · na primeira página do Hacker News e no GitHub Trending: [gráficos e fontes](#adoção-estrelas-e-downloads-no-npm)

> O plugin Context Mode é gratuito e local, com o código-fonte aberto no GitHub. O **Context Mode Gateway** é um serviço hospedado separado, com conta e assinatura próprias. Ele leva a mesma ideia da saída das ferramentas para a conversa inteira: o Gateway Recall mantém sessões longas pesquisáveis, e o Gateway Memory compartilha o que seus agentes aprendem entre sessões e ferramentas. [Veja como o Gateway funciona](https://contextmode.ai/docs/how-saving-works?utm_source=github&utm_medium=readme&utm_content=quote)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/hero-dark.png">
  <img src="assets/readme/hero-light.png" alt="Plugin Context Mode: gratuito e local, zero telemetria, o plugin mantém seus dados na sua máquina. Bench de 2026-11-01: 99,4% dos bytes de saída economizados (mediana de 36 linhas com 10 KB ou mais de saída bruta). Uma sessão completa de depuração (linha g-session-total): 281.261 B brutos para 3.266 B no contexto, cerca de 70K para 817 tokens (estimativa de 4 B por token). Retomada após a compactação (linha e-long-session): uma transcrição de 442.893 B para um bloco de 2.019 B, cerca de 111K para 505 tokens (estimativa). Roda em 10 agentes de código com 9 ferramentas MCP.">
</picture>

**Conteúdo:** [Por quê](#por-quê) · [Adoção](#adoção-estrelas-e-downloads-no-npm) · [Instalação](#instalação) · [Experimente](#experimente) · [Casos de uso](#casos-de-uso) · [Benchmarks](#benchmarks) · [Como funciona](#como-funciona) · [Ferramentas](#ferramentas) · [Segurança e privacidade](#segurança-e-privacidade) · [Context Mode Gateway](#context-mode-gateway) · [Licença](#licença) · [Comunidade](#comunidade)

## Por quê

Um agente de código lê arquivos, executa comandos e busca páginas, e cada resultado vai para a janela de contexto dele.
O plugin Context Mode executa esse trabalho em um sandbox local, guarda a saída completa em um índice SQLite na sua máquina e entrega ao agente a parte que ele pede.

- **O plugin é gratuito para sempre.** Use em casa e no trabalho, sem custo, sob uma licença com código-fonte disponível.
- **Roda na sua máquina.** Os hooks, o sandbox e a busca rodam como processos locais ao lado do seu agente.
- **O plugin mantém seus dados na sua máquina.** Todo índice fica em `~/.context-mode`: um `context.db` por projeto.
- **Zero telemetria.** O plugin mantém todos os dados de uso na sua máquina. [Segurança e privacidade](#segurança-e-privacidade) lista cada chamada de rede que ele faz.
- **Funciona offline depois da instalação.** Execuções no sandbox, indexação de arquivos e busca usam SQLite local e seus próprios runtimes.
- **Code Mode.** O agente escreve um script curto em vez de ler os dados, e só o que o script imprime chega ao contexto: veja [Como funciona, passo 5](#code-mode).
- **Respostas pequenas.** Nas 36 linhas do bench com 10 KB ou mais de saída bruta, a resposta mediana do plugin é 99,4% menor que a saída bruta.

## Adoção: estrelas e downloads no npm

<table><tr>
<td width="50%"><a href="https://contextmode.ai/open-source/stats?utm_source=github&utm_medium=readme&utm_content=adoption#stars"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/star-history-dark.png"><img src="assets/readme/star-history-light.png" alt="Gráfico de linhas das estrelas acumuladas no GitHub de mksglu/context-mode desde 2026-02-23. Uma tarefa diária o redesenha."></picture></a></td>
<td width="50%"><a href="https://contextmode.ai/open-source/stats?utm_source=github&utm_medium=readme&utm_content=adoption#daily"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/readme/npm-downloads-dark.png"><img src="assets/readme/npm-downloads-light.png" alt="Gráfico de área dos downloads por dia no npm de context-mode, nos últimos 90 dias. Uma tarefa diária o redesenha."></picture></a></td>
</tr></table>

Abra o [gráfico interativo](https://contextmode.ai/open-source/stats?utm_source=github&utm_medium=readme&utm_content=adoption#daily) e aponte para uma barra para ler seu valor. As abas lá mostram dias, semanas, meses e anos. As estrelas vêm da API GraphQL do GitHub (`starredAt`); os downloads do npm vêm de `api.npmjs.org/downloads/range`. O total até 2026-10-29 é de 683K downloads no npm (`stats.json` guarda uma cópia diária). Uma tarefa diária redesenha os dois gráficos.

- **Hacker News.** "MCP server that reduces Claude Code context consumption by 98%" chegou à primeira página com mais de 570 pontos e 107 comentários em 2026-02-28 ([discussão](https://news.ycombinator.com/item?id=47193064)).
- **GitHub Trending.** Um bot que acompanha o GitHub Trending registrou o repositório lá em 14 dias entre 2026-04-24 e 2026-10-17 ([uibm/trending-watcher](https://github.com/uibm/trending-watcher/issues?q=%22mksglu%2Fcontext-mode%22)).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/stargazers-dark.png">
  <img src="assets/readme/stargazers-light.png" alt="Empresas que os stargazers de mksglu/context-mode indicam no perfil do GitHub: Microsoft, Tencent, Alibaba, ByteDance, Google e outras.">
</picture>

Com estrelas de engenheiros destas empresas: cada nome é o campo de empresa de 2 ou mais perfis de stargazers, lido com a API GraphQL do GitHub em 2026-11-01 ([dados](assets/readme/data/stargazer-companies.json)).

## Instalação

Escolha seu agente: [Claude Code](#install-claude-code) · [Codex](#install-codex) · [Gemini CLI](#install-gemini) · [Qwen Code](#install-qwen) · [Pi](#install-pi) · [OMP](#install-omp) · [OpenCode](#install-opencode) · [Copilot CLI](#install-copilot-cli) · [Kiro](#install-kiro) · [VS Code](#install-vscode) · [ZCode](#install-zcode)

Abra o bloco do agente e copie o comando de instalação dele. Cada bloco também traz os passos de atualização, verificação e remoção, e o [guia de instalação](https://contextmode.ai/docs/engine/install?utm_source=github&utm_medium=readme&utm_content=install) explica cada um.

O plugin precisa do Node 24.15.0 ou superior, conforme o campo engines do [package.json](../package.json). No Windows, adicione o Git for Windows: as ferramentas de shell rodam no Git Bash, e o doctor verifica se ele existe.
O contextmode é instalado como o pacote npm e comando `context-mode`.
Claude Code, Codex, Gemini CLI e Qwen Code instalam a partir do GitHub, e o comando de cada um indica o branch de release.

<details id="install-claude-code"><summary><b>Claude Code</b></summary>

```sh
claude plugin marketplace add mksglu/context-mode
claude plugin install context-mode@context-mode
```

```sh
# update
claude plugin update context-mode@context-mode
# check
claude plugin list
# remove
claude plugin marketplace remove context-mode
```

Hooks ✓ (package) · MCP ✓ · Skills ✓

</details>
<details id="install-codex"><summary><b>Codex</b></summary>

```sh
codex plugin marketplace add mksglu/context-mode
codex plugin add context-mode@context-mode
# one-time step: trust the plugin hooks
npm i -g context-mode
context-mode setup --agents codex
```

```sh
# update
codex plugin marketplace upgrade context-mode
# check
codex mcp list
# remove
codex plugin remove context-mode@context-mode
```

Hooks ✓ (hook file) · MCP ✓ · Skills ✓

</details>
<details id="install-gemini"><summary><b>Gemini CLI</b></summary>

```sh
gemini extensions install https://github.com/mksglu/context-mode
```

```sh
# update
gemini extensions update context-mode
# check
GEMINI_CLI_TRUST_WORKSPACE=true gemini mcp list
# remove
gemini extensions uninstall context-mode
```

Hooks ✓ (package) · MCP ✓ · Skills ✓

</details>
<details id="install-qwen"><summary><b>Qwen Code</b></summary>

```sh
qwen extensions install https://github.com/mksglu/context-mode:context-mode
```

```sh
# update
qwen extensions update context-mode
# check
qwen extensions list
# remove
qwen extensions uninstall context-mode
```

Hooks ✓ (package) · MCP ✓ · Skills ✓

</details>
<details id="install-pi"><summary><b>Pi</b></summary>

```sh
pi install npm:context-mode
```

```sh
# update
pi update --extensions
# check
pi list
# remove
pi remove npm:context-mode
```

Hooks ✓ (the plugin's own event handlers) · MCP ✓ (ctx tools built into the plugin) · Skills ✓

</details>
<details id="install-omp"><summary><b>OMP</b></summary>

```sh
omp plugin install context-mode
```

```sh
# update
omp plugin upgrade context-mode
# check
omp plugin list
# remove
omp plugin uninstall context-mode
```

Hooks ✓ (the plugin's own event handlers) · MCP ✓ (ctx tools built into the plugin) · Skills ✓

</details>
<details id="install-opencode"><summary><b>OpenCode</b></summary>

```sh
opencode plugin add context-mode
```

```sh
# update
opencode plugin update
# check
opencode mcp list --pure          # OpenCode 1.19
opencode mcp list --standalone    # OpenCode 2
# remove
opencode plugin remove context-mode
```

Hooks ✓ (the plugin's own event handlers) · MCP ✓ · Skills ✓

</details>
<details id="install-copilot-cli"><summary><b>Copilot CLI</b></summary>

```sh
npm i -g context-mode
context-mode setup --agents copilot-cli
```

```sh
# update
context-mode upgrade
# check
context-mode doctor --agents copilot-cli
copilot mcp list
# remove
context-mode setup --remove --agents copilot-cli
```

Hooks ✓ (hook file) · MCP ✓ · Skills ✓

</details>
<details id="install-kiro"><summary><b>Kiro</b></summary>

```sh
npm i -g context-mode
context-mode setup --agents kiro
```

```sh
# update
context-mode upgrade
# check
context-mode doctor --agents kiro
# remove
context-mode setup --remove --agents kiro
```

Hooks ✓ (hook file) · MCP ✓ · Skills ✓

</details>
<details id="install-vscode"><summary><b>VS Code (Copilot)</b></summary>

```sh
npm i -g context-mode
context-mode setup --agents vscode
```

```sh
# update
context-mode upgrade
# check
context-mode doctor --agents vscode
# remove
context-mode setup --remove --agents vscode
```

Hooks ✓ (hook file) · MCP ✓ · Skills ✓

</details>
<details id="install-zcode"><summary><b>ZCode</b></summary>

```sh
zcode plugins marketplace add mksglu/context-mode
zcode plugins install context-mode@context-mode
```

```sh
# update
zcode plugins update context-mode@context-mode
# check
zcode plugins list
# remove
zcode plugins uninstall context-mode@context-mode
```

Hooks ✓ (hook file) · MCP ✓ · Skills ✓

</details>

A via npm funciona para todos os agentes:

```sh
npm i -g context-mode
context-mode setup
```

O setup também serve de reparo. Ele mostra um plano, salva sua configuração anterior e então aplica o plano; quando um passo termina antes da hora, ele restaura a configuração salva. Para desinstalar:

```sh
context-mode setup --remove
npm rm -g context-mode
```

Reinicie o agente e execute `/ctx-doctor` nele. Cada verificação imprime PASS ou um comando de correção, e o [guia do Doctor](https://contextmode.ai/docs/engine/doctor?utm_source=github&utm_medium=readme&utm_content=install-doctor) explica cada uma.

<details><summary><b>Como testamos a instalação</b></summary>

Todo agente recebe hooks, o servidor MCP e as skills do plugin; a última linha de cada bloco acima diz como.
Os hooks chegam a cada agente de uma de três formas: no pacote do plugin (Claude Code, Gemini CLI, Qwen Code), em um arquivo de hook (Codex, Copilot CLI, Kiro, VS Code, ZCode) ou em um plugin dentro do agente (OpenCode, Pi, OMP). O [guia de agentes](https://contextmode.ai/docs/engine/agents?utm_source=github&utm_medium=readme&utm_content=install-agents) mostra o que cada agente executa.
Executamos o binário real de cada agente com o hook do plugin: Claude Code, Codex, Gemini CLI, Qwen Code, Pi, OpenCode, Copilot CLI e ZCode. Cada execução usou um home temporário limpo e um modelo de teste local, na 2.0.0-next.15. O OMP 18.20.0 rodou do mesmo jeito com o ADR-0026, e o CI instala o OMP real no Linux, macOS e Windows.
Para VS Code e Kiro, a verificação cobre a configuração do hook: o VS Code executa o comando do hook com o payload documentado, e o kiro-cli 2.35.2 carrega as 6 entradas de hook.
O CI executa setup, doctor, um hook e um handshake MCP para os 11 agentes a partir do pacote empacotado no Linux, macOS e Windows. Registro: [HOOKS-FIRE.md](architecture/release/HOOKS-FIRE.md).
Cada agente usa seu próprio comando de instalação, e o [ADR-0023](architecture/adr/ADR-0023-native-install.md) explica o porquê.

</details>

Sua primeira tarefa com o plugin, passo a passo: [Primeira sessão](https://contextmode.ai/docs/engine/first-session?utm_source=github&utm_medium=readme&utm_content=install-next). Ou cole agora um prompt de [Experimente](#experimente).

## Experimente

Cole um destes prompts no seu agente depois da instalação. Cada um foi executado uma vez, ao vivo, no Claude Code 2.1.312, e a resposta bateu com os dados de origem ([evidências e passos para repetir](../bench/evidence/try-it-2026-11-02/README.md)). Os números principais em [Benchmarks](#benchmarks) usam a mediana de 5 execuções. Outros agentes fazem o mesmo trabalho com as mesmas ferramentas: `ctx_execute`, `ctx_index` e `ctx_search`.
Depois de um prompt, execute a skill de stats e leia o relatório você mesmo ([Ver a economia](#ver-a-economia)).
```text
On https://react.dev/reference/react/useEffect, show me the example that connects to a chat server and cleans up, and list the rules for the dependency array.
```
O hook envia o WebFetch para o sandbox, e o agente procura na página o exemplo e as regras. 601.984 B brutos, 20.860 B chegaram ao contexto, 96,5% economizados (2026-11-02, 2.0.0-next.26, claude-haiku-5-5).
```text
Fetch https://jsonplaceholder.typicode.com/photos. Which photo has the longest title (give its id and title), and how many photos have a title that contains the word "est"?
```
O agente executa código sobre 5.000 registros JSON no sandbox e recebe duas respostas. 1.039.898 B brutos, 393 B chegaram ao contexto, 99,96% economizados (2026-11-02, 2.0.0-next.26, claude-haiku-5-5). A resposta são dois fatos curtos, então este é o melhor caso dos quatro.
```text
Here is a Linux syslog sample: https://raw.githubusercontent.com/logpai/loghub/master/Linux/Linux_2k.log. How many authentication failures does it contain, and which 3 remote hosts caused the most?
```
O agente conta as falhas em um syslog de 1.999 linhas no sandbox. 216.485 B brutos, 566 B chegaram ao contexto, 99,7% economizados (2026-11-02, 2.0.0-next.26, claude-haiku-5-5).
```text
What are the top 10 stories on the Hacker News front page right now? Give title, points and domain for each.
```
O hook envia o WebFetch para o sandbox, e o agente lê dez histórias da página. 35.087 B brutos, 1.501 B chegaram ao contexto, 95,7% economizados (2026-11-02, 2.0.0-next.26, claude-haiku-5-5). A primeira página muda, então o tamanho bruto muda a cada execução.

### Ver a economia

Execute a skill de stats logo depois de um prompt. Cada agente usa seu próprio comando; a skill chama `ctx_stats` e mostra o relatório sem alterações.

| Agente | Comando |
|---|---|
| Claude Code | `/ctx-stats` |
| Codex | `$ctx-stats` |
| Copilot CLI | `/ctx-stats` |
| Gemini CLI | `Call ctx_stats and show me the report.` |
| Kiro | `Call ctx_stats and show me the report.` |
| OMP | `/skill:ctx-stats` |
| OpenCode | `Call ctx_stats and show me the report.` |
| Pi | `/skill:ctx-stats` |
| Qwen Code | `Call ctx_stats and show me the report.` |
| VS Code (Copilot) | `/ctx-stats` |
| ZCode | `Call ctx_stats and show me the report.` |

As primeiras linhas de um relatório real, depois que o prompt de JSON acima rodou como uma única chamada `ctx_execute`:

```text
context-mode stats
────────────────────────────────────────────────────────────────────────────────

This session · 1 call · <1m active
  1015.5 KB became 3.7 KB: 1011.8 KB kept out (99.6%)
  Without context-mode |████████████████████████████████████████|  1015.5 KB
  With context-mode    |█░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░|     3.7 KB
  about 259K tokens kept out, 1.3 times a 200K window
```
Capturado em 2026-11-03 com a 2.0.0-next.35: `release-out/server.mjs` via MCP em um HOME temporário.

A seguir, os mesmos números para 20 ferramentas reais, em [Casos de uso](#casos-de-uso).

## Casos de uso

Saída real de ferramentas de projetos públicos, processada pelo Context Mode. Bench de 2026-11-01 na 2.0.0-next.23 (commit 16a4bcc5), mediana de 5 execuções.

| O que você faz | Ferramenta | Bruto | Chega ao contexto | Economizado |
|---|---|---:|---:|---:|
| [Ler uma página do navegador](../bench/a-sandbox/README.md#a-devtools-mcp-snapshot) | Chrome DevTools MCP `take_snapshot`, [Code Mode](#code-mode) | 136.514 B | 463 B | 99,7% |
| [Listar 40 issues](../bench/a-sandbox/README.md#a-gh-issue-list-vite) | GitHub CLI `gh issue list --json`, [Code Mode](#code-mode) | 182.943 B | 850 B | 99,5% |
| [Listar 25 pull requests com checks](../bench/a-sandbox/README.md#a-gh-pr-list-vite) | GitHub CLI `gh pr list --json`, [Code Mode](#code-mode) | 195.471 B | 776 B | 99,6% |
| [Consultar a documentação de uma biblioteca](../bench/a-sandbox/README.md#a-context7-query-docs-vite) | Context7 `query-docs`, [Code Mode](#code-mode) | 6.917 B | 473 B | 93,2% |
| [Executar 1.106 testes](../bench/a-sandbox/README.md#a-vitest-run-vite) | Vitest `vitest run --reporter=verbose`, [Code Mode](#code-mode) | 62.909 B | 429 B | 99,3% |
| [Rodar o lint em uma pasta de código](../bench/a-sandbox/README.md#a-biome-lint-vite) | Biome `biome lint --reporter=json`, [Code Mode](#code-mode) | 288.523 B | 577 B | 99,8% |
| [Instalar um workspace](../bench/a-sandbox/README.md#a-pnpm-install-vite) | pnpm `pnpm install --frozen-lockfile`, [Code Mode](#code-mode) | 14.988 B | 199 B | 98,7% |
| [Instalar pacotes](../bench/a-sandbox/README.md#a-npm-install-log) | npm `npm install --loglevel http`, [Code Mode](#code-mode) | 37.761 B | 435 B | 98,8% |
| [Ler logs de contêiner](../bench/a-sandbox/README.md#a-docker-logs-mongo) | Docker `docker logs`, [Code Mode](#code-mode) | 60.374 B | 587 B | 99,0% |
| [Planejar 72 recursos](../bench/a-sandbox/README.md#a-terraform-plan) | Terraform `terraform plan`, [Code Mode](#code-mode) | 34.081 B | 166 B | 99,5% |
| [Ler 300 commits com estatísticas de arquivos](../bench/a-sandbox/README.md#a-git-log-stat-vite) | git `git log --stat`, [Code Mode](#code-mode) | 164.385 B | 268 B | 99,8% |
| [Ler um arquivo de código de 89 KB](../bench/f-hook-redirect/README.md#f-read-vite-config) | Read, enviado ao `ctx_execute` pelo hook | 91.362 B | 375 B | 99,6% |
| [Buscar uma página de documentação de 265 KB](../bench/f-hook-redirect/README.md#f-webfetch-vite-docs) | WebFetch, enviado ao `ctx_index` e ao `ctx_search` | 271.731 B | 439 B | 99,8% |
| [Buscar uma resposta de API de 214 KB](../bench/f-hook-redirect/README.md#f-bash-curl-post) | curl no Bash, substituído depois de executar | 219.175 B | 291 B | 99,9% |
| [Imprimir um git log de 187 KB no Bash](../bench/f-hook-redirect/README.md#f-bash-dump-post) | Bash, saída substituída depois de executar | 191.120 B | 204 B | 99,9% |
| [Imprimir o mesmo git log por uma ferramenta do host](../bench/d-externalize/README.md#d-real-git-log) | Saída de ferramenta do host acima do limite, indexada inteira | 191.120 B | 2.842 B | 98,5% |
| [Imprimir uma resposta de 214 KB da API do GitHub por uma ferramenta do host](../bench/d-externalize/README.md#d-real-github-json) | Saída de ferramenta do host acima do limite, indexada inteira | 219.175 B | 4.060 B | 98,1% |
| [Ler um arquivo de log de 45 KB](../bench/f-hook-redirect/README.md#f-read-large-file) | Read, enviado ao `ctx_execute` pelo hook | 46.216 B | 371 B | 99,2% |
| [Ler um arquivo de código de 60 KB](../bench/f-hook-redirect/README.md#f-read-big-source) | Read, enviado ao `ctx_execute` pelo hook | 61.576 B | 374 B | 99,4% |
| [Depurar uma sessão inteira: 8 saídas, 3 buscas](../bench/g-overhead/README.md#g-session-total) | Todos os hooks e ferramentas | 281.261 B | 3.266 B | 98,8% |

Fonte: [bench/results/2026-11-01-darwin-arm64.json](../bench/results/2026-11-01-darwin-arm64.json), uma linha por linha; [SOURCE.md](../bench/fixtures/data/SOURCE.md) indica de onde vem cada entrada.
Clique em uma tarefa para abrir o caso: o comando, o arquivo de entrada com seu sha256 e o comando de execução, para você rodar a mesma linha na sua máquina.

O agente recebe a parte que pede. A saída completa fica no índice local, e o `ctx_search` a lê de volta.
As linhas com um comando rodam no [sandbox](https://contextmode.ai/docs/engine/sandbox?utm_source=github&utm_medium=readme&utm_content=usecases); o agente então encontra o restante com a [busca](https://contextmode.ai/docs/engine/search?utm_source=github&utm_medium=readme&utm_content=usecases).
A linha do Context7 tem 6.917 B de saída bruta, abaixo da marca de 10 KB da regra do número principal, então o número principal a deixa de fora.

A seguir, como o bench conta esses bytes, em [Benchmarks](#benchmarks).

## Benchmarks

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/fig-saving-dark.png">
  <img src="assets/readme/fig-saving-light.png" alt="Gráfico de barras: mediana de bytes de saída economizados por categoria, para linhas de 10 KB ou mais. Sandbox 99,5%, Batch 93,1%, Externalize 98,3%, Hook redirect 99,8%, Session total 98,8%. A tabela abaixo acrescenta Retrieval, 77,2%.">
</picture>

Regra para todo número principal neste README: linhas com 10 KB ou mais de saída bruta, mediana de 5 execuções por linha, medida com `ctx_bytes` contra `raw_bytes`; uma categoria é a mediana de suas linhas; 1 KB = 1.024 B.
Em todas as 36 linhas assim, nas seis categorias abaixo: o plugin mantém uma mediana de 99,4% dos bytes de saída fora do contexto. Bench na 2.0.0-next.23 (commit 16a4bcc5 e as edições locais que o arquivo registra), macOS arm64, 2026-11-01.

| Categoria | O que roda | Linhas | Mediana economizada |
|---|---|---:|---:|
| a. Sandbox | `ctx_execute` sobre um arquivo ou comando | 19 | 99,5% |
| b. Retrieval | `ctx_search` sobre o índice local | 3 | 77,2% |
| c. Batch | `ctx_batch`: muitos comandos, depois busca | 2 | 93,1% |
| d. Externalize | Saída de ferramenta do host acima do limite, indexada inteira | 4 | 98,3% |
| f. Hook redirect | Um Read, curl ou WebFetch grande enviado ao sandbox | 7 | 99,8% |
| g. Session total | Uma sessão completa roteirizada | 1 | 98,8% |

As respostas da busca (categoria b) trazem o texto correspondente, por isso economizam 77,2%. A categoria e (sessões longas) está em [Sessões mais longas](#sessões-mais-longas). O arquivo completo lista todas as linhas, inclusive as pequenas: [2026-11-01-darwin-arm64.md](../bench/results/2026-11-01-darwin-arm64.md).
Reproduza com `cd bench && node run.mjs`. Precisa apenas de Node puro e roda offline; o [bench/README.md](../bench/README.md) lista cada cenário e suas opções.
Método, arquivos de dados e passos para repetir: [guia de Benchmarks](https://contextmode.ai/docs/engine/benchmarks?utm_source=github&utm_medium=readme&utm_content=benchmarks).

### Sessões mais longas

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/fig-oss-dark.png">
  <img src="assets/readme/fig-oss-light.png" alt="Uma sessão cresce, o contexto continua pequeno. O hook PreToolUse envia uma chamada de ferramenta para ctx_execute ou ctx_index; a saída completa vai para o context.db e uma resposta pequena volta. Na compactação, um snapshot guarda o estado, e ctx_resume e ctx_search o leem de volta.">
</picture>

Digamos que você depure um teste lento a tarde toda. O agente lê arquivos, executa a suíte e busca documentação, e cada resultado vai para a janela de contexto. Quando a janela enche, o host a compacta, e a partir daí o agente vê um resumo curto mais a sua próxima mensagem.

O Context Mode guarda a saída completa de cada chamada grande de ferramenta no `context.db` na sua máquina e entrega ao agente uma resposta pequena. Na compactação, um snapshot de no máximo 2.048 B guarda o estado da sessão. Depois da compactação, o agente chama `ctx_resume` para ler esse snapshot de volta e `ctx_search` para encontrar qualquer saída anterior por palavra-chave.

No bench, uma sessão roteirizada de 40 saídas de ferramentas e uma compactação gerou uma transcrição de 442.893 B, e o bloco do `ctx_resume` que trouxe o agente de volta tinha 2.019 B (linha `e-long-session` no arquivo do bench; [abrir o caso](../bench/e-continuity/README.md#e-long-session)).
No mesmo bench, um log grande de 666.796 B colocou 3.380 B no contexto, e o log completo ficou no índice para o `ctx_search` (linha `d-synth-1m`; [abrir o caso](../bench/d-externalize/README.md#d-synth-1m)).
Como o snapshot escolhe o que guardar: o [guia de Sessões longas](https://contextmode.ai/docs/engine/long-sessions?utm_source=github&utm_medium=readme&utm_content=longer-sessions) e o [ADR-0009](architecture/adr/0009-compaction-and-memory.md).

### Velocidade

Mediana de 5 execuções, bench de 2026-11-01.

| Medida | Resultado |
|---|---|
| Tempo do hook acima de um início simples do `node`, por agente | 7,5 ms a 12,3 ms |
| `ctx_search`, 20 consultas sobre 8 arquivos indexados | 1,62 ms de mediana, 6,70 ms no máximo |
| `ctx_index`, 3 arquivos reais, 625.649 B | 150 ms por MB |

Fonte: linhas `g-hook-kiro` a `g-hook-claude-code`, `g-search-latency` e `g-index-per-mb` do [arquivo do bench](../bench/results/2026-11-01-darwin-arm64.md), com todos os agentes e consultas. Os [casos de overhead](../bench/g-overhead/README.md) mostram como cada um roda.

A seguir, o que acontece dentro de uma chamada de ferramenta, em [Como funciona](#como-funciona).

## Como funciona

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/fig-flow-dark.png">
  <img src="assets/readme/fig-flow-light.png" alt="Uma chamada de ferramenta, passo a passo: o agente executa uma ferramenta, o hook PreToolUse nega um Read grande e nomeia a chamada ctx_execute, o servidor MCP a executa no sandbox, o SQLite FTS5 guarda a saída, e depois da compactação volta um bloco de estado de no máximo 2.048 B.">
</picture>

Uma chamada de ferramenta, em ordem de tempo, da instalação até um erro de hook.

1. **Instalação.** O comando de instalação de cada agente adiciona o servidor MCP, os hooks e as skills `ctx-doctor`, `ctx-stats` e `ctx-upgrade` à pasta de configuração desse agente, por exemplo `~/.codex/skills/<name>/SKILL.md`. O `context-mode setup` escreve ou repara qualquer parte que o comando nativo deixe de fora ([ADR-0023](architecture/adr/ADR-0023-native-install.md)).
2. **Início da sessão.** O hook `SessionStart` abre o banco de dados do projeto. Quando a sessão já rodou antes, o agente recebe uma linha que o instrui a chamar `ctx_resume` ([dispatch.ts](../src/core/hooks/dispatch.ts)).
3. **Verificações do PreToolUse.** Antes de uma ferramenta rodar, o hook `PreToolUse` verifica a chamada em uma ordem fixa: a lista de bloqueio do usuário, WebFetch, curl e wget, comandos HTTP e de build inline, depois um Read de arquivo inteiro acima de `OUTPUT_CAP` (16.384 B) e despejos de um arquivo só pelo shell, como `cat` ou `tail`. Um Read com intervalo de linhas roda normalmente ([decide.ts](../src/core/policy/decide.ts)).
4. **A chamada exata.** Quando uma verificação casa, o hook interrompe a chamada e sua resposta nomeia a chamada `ctx_*` exata a usar, por exemplo `ctx_execute` com `{"language":"shell","code":"<the command>","intent":"<what you need>"}`. Para o WebFetch, a resposta nomeia `ctx_index` e depois `ctx_search` ([read-deny.ts](../src/core/policy/read-deny.ts)).
5. **O sandbox.** Este é o passo do Code Mode: o script do agente roda aqui, e só o que ele imprime volta. O `ctx_execute` grava o script em uma pasta temporária e inicia o runtime a partir de uma lista de argumentos na pasta do projeto. O timeout é `EXEC_TIMEOUT_MS` (600.000 ms, padrão e máximo); ao estourar, ele encerra o grupo de processos inteiro (`taskkill /F /T` no Windows). O processo filho recebe seu ambiente menos variáveis de preload como `NODE_OPTIONS`, e o agente recebe o que o script imprime, no máximo `OUTPUT_CAP` ([execute.ts](../src/core/tools/execute.ts)).
   <a id="code-mode"></a>**Code Mode.** O agente envia um script curto como parâmetro da ferramenta, o script lê os dados no sandbox, e só o que ele imprime vai para o contexto. Duas chamadas reais, na forma que o terminal do Claude Code as mostra:

   `ctx_execute` sobre 5.000 registros JSON, do stream do Claude Code 2.1.312 da execução do Experimente com o Context Mode 2.0.0-next.26 ([04-api-json.json](../bench/evidence/try-it-2026-11-02/04-api-json.json)). Os dados têm 1.039.898 B; o agente recebe 254 B.

   ```text
   ⏺ context-mode - ctx_execute (MCP)(language: "javascript", c…jsonplaceholder.typicode.com/photos\");
     if (!res.ok) throw new Error(\"HTTP \" + res.status);
     const photos = await res.json();
     let longest = null;
     for (const p of photos) {
       if (!longest || p.title.length > longest.title.length) longest = p;
     }
     const withEst = photos.filter(p => p.title.includes(\"est\")).length;
     const ties = photos.filter(p => p.title.length === longest.title.length).map(p => p.id);
     console.log(JSON.stringify({ total: photos.length, longest…nd count of titles containing \"est\"")
     ⎿  exit 0 · 239 B
        {
          "total": 5000,
          "longest": {
            "id": 653,
            "title": "temporibus commodi et fugit doloremque re…rit exercitationem necessitatibus aut",
            "length": 86
          },
          "longestTieIds": [
            653
          ],
          "titlesContainingEst": 892
        }
   ```

   `ctx_batch` sobre um log de instalação e um git log longo, uma chamada MCP ao vivo ao `release-out/server.mjs` do Context Mode 2.0.0-next.36 em 2026-11-03 ([2026-11-03-ctx-batch.json](../bench/evidence/code-mode/2026-11-03-ctx-batch.json)). Os comandos imprimem 228.881 B; o agente recebe 8.667 B, as partes que casam com suas duas consultas, e a saída completa fica no índice.

   ```text
   ⏺ context-mode - ctx_batch (MCP)(commands: ["cat npm-install… queries: ["cache miss","feat commit"])
     ⎿  ## cache miss
        js.org/@esbuild%2fwin32-x64 282ms (cache miss)
        npm http fetch GET 200 https://registry.npmjs.org/@esbuild%2flinux-s390x 79ms (cache miss)
        npm http fetch GET 200 https://registry.npmjs.org/@esbuild%2fopenbsd-x64 101ms (cache miss)
        npm http fetch GET 200 https://registry.npmjs.org/@esbuild%2fwin32-arm64 99ms (cache miss)
        npm http fetch GET 200 https://registry.npmjs.org/@esbuild%2fdarwin-arm64 99ms (cache miss)
        … +95 lines (ctrl+o to expand)
   ```
6. **Indexação.** A saída completa entra no índice em chunks de no máximo `MAX_CHUNK_BYTES` (4.096 B). Um chunk de Markdown fica dentro de uma única seção de título, e um bloco de código que cabe fica inteiro. Cada chunk vai para duas tabelas SQLite FTS5: uma tabela com stemming Porter para palavras e uma tabela de trigramas para caminhos, nomes e partes de palavras ([fts.ts](../src/core/store/fts.ts)).

   `ctx_index` sobre uma cópia do `docs/how-it-works.md` deste repositório, uma chamada MCP ao vivo ao `release-out/server.mjs` do Context Mode 2.0.0-next.36 em 2026-11-03 ([calls.json](../bench/evidence/terminal-calls-2026-11-03/calls.json)). O arquivo tem 11.577 B; o agente recebe 64 B.

   ```text
   ⏺ context-mode - ctx_index (MCP)(path: "how-it-works.md")
     ⎿  Indexed 1 source(s), 17 chunk(s) from s1. Label: how-it-works.md
   ```
7. **Busca.** O `ctx_search` ordena cada tabela com BM25 e junta as duas listas com Reciprocal Rank Fusion: um resultado recebe a pontuação 1/(`RRF_K` + posição), com `RRF_K` = 60. Antes de devolver uma lista vazia, ele tenta uma correção ortográfica a partir das palavras indexadas. A busca cobre esta sessão, este worktree (o padrão) ou o projeto inteiro, e cada trecho tem no máximo `SNIPPET_MAX_BYTES` (800 B) ([search.ts](../src/core/tools/search.ts)).

   `ctx_search` sobre esse índice, na mesma execução, em um projeto que também tem um `AGENTS.md`. Uma busca lê o índice e os arquivos de memória de todos os agentes. O agente recebe 1.268 B: um resultado de conteúdo e um de memória, cada um com sua fonte e título. Para memória compartilhada entre máquinas, agentes e sessões, veja o [Context Mode Gateway Memory](https://contextmode.ai/docs/memory?utm_source=github&utm_medium=readme&utm_content=search-memory).

   ```text
   ⏺ context-mode - ctx_search (MCP)(queries: ["compaction state block"])
     ⎿  Query "compaction state block":
        how-it-works.md #14: ### Session continuity
        
        The hooks log each prompt, edit, command, tool error, i…e same rows always give the same bytes.
        memory AGENTS.md #0: # Agent rules
        … +10 lines (ctrl+o to expand)
   ```
8. **Executar, depois substituir.** Nos hosts que executam a ferramenta primeiro, o hook `PostToolUse` verifica o resultado. Saída acima de `REPLACE_TRIGGER_BYTES` (4.096 B) entra no índice inteira, e o agente recebe os chunks que melhor casam e uma linha de `ctx_search` para o restante ([dispatch.ts](../src/core/hooks/dispatch.ts)).
9. **Journal e compactação.** Os hooks registram cada prompt, edição, comando, erro de ferramenta e decisão em um journal. Depois de uma compactação, o agente recebe um bloco de estado de no máximo `STATE_BUDGET` (2.048 B), e cada linha longa vira um ponteiro `ctx_resume(seq)` para a linha completa; uma resposta do `ctx_resume` tem no máximo `RESUME_CAP` (2.048 B). No prompt seguinte, um bloco de prompt-match traz de volta as linhas do journal que casam com ele por BM25 ([ADR-0009](architecture/adr/0009-compaction-and-memory.md)).

   `ctx_resume` com parâmetros vazios devolve o bloco de estado, na mesma execução: 209 B.

   ```text
   ⏺ context-mode - ctx_resume (MCP)()
     ⎿  <context_mode_state session="mcp:85e67fa2-28ef-45eb-9d5b-a967129b74c0" upto="2">
        indexed how-it-works.md
        source s1: how-it-works.md (11536 B)
        more: ctx_search(queries:[], scope:"session")
        </context_mode_state>
   ```
10. **O banco de dados.** Cada projeto tem um `context.db` em `~/.context-mode`, no `node:sqlite` nativo do Node. O banco roda em modo WAL e executa um checkpoint PASSIVE ao fechar. Um banco novo é construído com um nome temporário e movido para o lugar em um único passo atômico, e o busy timeout é `DB_TIMEOUT_MS` (5.000 ms) ([db.ts](../src/core/store/db.ts)).
11. **Um erro de hook.** Um hook sempre termina com exit 0. Em qualquer erro, ele devolve a resposta de permissão do host e grava uma linha de log em `~/.context-mode/hook-errors.log`, para que seu agente continue funcionando. Um hook iniciado tem `HOOK_TIMEOUT_MS` (5.000 ms) ([fallback.ts](../src/core/hooks/fallback.ts)).

Cada número com seu motivo: [Como funciona](how-it-works.md). As regras que o hook segue: [ADR-0008](architecture/adr/0008-enforcement-rewrite-and-cap.md). A seguir, as [Ferramentas](#ferramentas) que o agente chama.

## Ferramentas

| Ferramenta | O que faz |
|---|---|
| `ctx_execute` | Executa código ou um comando de shell em um sandbox; devolve o que ele imprime |
| `ctx_batch` | Executa muitos comandos, indexa a saída e a pesquisa em uma única chamada |
| `ctx_index` | Indexa um arquivo, um texto ou uma URL no banco de dados do projeto |
| `ctx_search` | Pesquisa o índice local; devolve as partes que casam |
| `ctx_resume` | Devolve o bloco de estado local do plugin (no máximo 2.048 B), ou uma linha completa por `seq` |
| `ctx_stats` | Mostra quanta saída ficou fora do contexto |
| `ctx_doctor` | Verifica a instalação; cada verificação imprime PASS ou um comando de correção |
| `ctx_upgrade` | Instala, atualiza ou desinstala; substitui entradas antigas do contextmode |
| `ctx_purge` | Apaga dados indexados por sessão, fonte ou projeto |

Mais três chamadas reais, da mesma execução ao vivo do Context Mode 2.0.0-next.36 em 2026-11-03 ([calls.json](../bench/evidence/terminal-calls-2026-11-03/calls.json)).

`ctx_stats`: o agente recebe 3.097 B, a primeira linha é o resumo.

```text
⏺ context-mode - ctx_stats (MCP)()
  ⎿  ctx_stats: 82.5% kept out all-time, 82.5% this session.
     … +59 lines (ctrl+o to expand)
```

`ctx_doctor` depois de `context-mode setup --agents claude-code`: 862 B, uma linha por verificação.

```text
⏺ context-mode - ctx_doctor (MCP)()
  ⎿  Environment: context-mode 2.0.0-next.36 (8facf27), agent claude-code 0 (client r20-live)
     Environment: darwin-arm64, Node v26.8.1, shell /bin/zsh
     | Check | Status | Detail | Fix |
     |---|---|---|---|
     | D1 version | PASS | 2.0.0-next.36 (8facf27): ahead of next on npm (2.0.0-next.34) |  |
     | D2 node | PASS | ok |  |
     … +11 lines (ctrl+o to expand)
```

`ctx_purge` apaga uma fonte: 66 B.

```text
⏺ context-mode - ctx_purge (MCP)(source: "how-it-works.md")
  ⎿  ctx_purge: deleted 18 rows (scope: source). This cannot be undone.
```

Referência completa: [Ferramentas](https://contextmode.ai/docs/engine/tools?utm_source=github&utm_medium=readme&utm_content=tools).

Comandos no agente: `/ctx-stats` mostra o resultado do `ctx_stats`, `/ctx-doctor` executa o `ctx_doctor` (envie o relatório junto com um relato de defeito) e `/ctx-upgrade` executa o `ctx_upgrade` e depois o `ctx_doctor`.

## Segurança e privacidade

- O plugin mantém todos os seus dados na sua máquina, um banco de dados por projeto em `~/.context-mode`, e o `ctx_purge` os apaga por sessão, fonte ou projeto. Leia o [guia de Segurança](https://contextmode.ai/docs/engine/security?utm_source=github&utm_medium=readme&utm_content=security).
- O plugin tem zero telemetria: dados de uso, eventos e relatórios de falha ficam na sua máquina. Ele usa a rede em quatro chamadas, cada uma iniciada por você ou pelo seu agente:

| Chamada | Quando | Arquivo |
|---|---|---|
| Busca de uma URL, para o `ctx_index` | Seu agente pede uma página. A busca bloqueia endereços privados e link-local, verifica cada endereço para o qual o nome do host aponta, conecta ao endereço que verificou e verifica de novo a cada redirecionamento. | [fetch.ts](../src/core/sandbox/fetch.ts) |
| Uma leitura das dist-tags do npm, com `git ls-remote` das tags de release como alternativa | Você executa `context-mode doctor`, para verificar se há uma versão nova | [doctor-env.ts](../src/core/ops/doctor-env.ts) |
| `npm i -g context-mode`, ou `gh issue create` | Você executa `context-mode upgrade`, ou aperta uma tecla para enviar o relatório de depuração | [commands.ts](../src/cli/commands.ts) |
| O próprio comando de instalação do seu agente, npm ou git | Você instala ou atualiza | Seu agente |

- O teste de guarda D-PRIVACY-NET-1 em [tests/0008-enforcement.test.mjs](../tests/0008-enforcement.test.mjs) varre o código-fonte atrás de clientes HTTP, sockets, consultas DNS, chamadas de rede do git e spawns de gh ou npm. Ele sinaliza cada novo ponto de chamada, então esta tabela continua verdadeira.
- O Doctor e o relatório de depuração removem segredos pela estrutura antes de imprimir.

O código do `ctx_execute` roda no seu host como o seu usuário, com seus arquivos, sua rede e seu ambiente, exceto as variáveis de preload, então mantenha ligados os pedidos de permissão do seu próprio agente. Aqui "sandbox" significa que a saída fica no sandbox e fora do contexto.
O que o plugin armazena, onde, e como apagar: [Privacidade](https://contextmode.ai/docs/engine/privacy?utm_source=github&utm_medium=readme&utm_content=privacy).

## Context Mode Gateway

O plugin trabalha sobre a saída das ferramentas, na sua máquina, e é completo por si só. O Context Mode Gateway é um serviço hospedado separado, com conta e assinatura próprias. Ele trabalha sobre cada requisição, em todos os seus agentes. Suas 11 funcionalidades, a lista completa: Context Saving, Recall, Memory, Skills, Search, Session resume, Active Context, Instructions, Protect, Prompt caching, Live e Analytics.
Adicione o Gateway quando quiser economia em toda requisição, memória entre sessões e agentes, ou relatórios de custo para uma equipe. Para um projeto em uma máquina, o plugin dá conta do recado. Os dois funcionam juntos: [guia do Gateway](https://contextmode.ai/docs/engine/gateway?utm_source=github&utm_medium=readme&utm_content=gateway).
O Gateway Recall, o Search e o Session resume rodam no servidor do Gateway, entre sessões e agentes. O `ctx_search` e o `ctx_resume` do plugin leem o `context.db` local de um projeto.
Com o Gateway ligado, suas requisições passam pelo servidor dele; o plugin mantém seus próprios dados na sua máquina.

| Produto | Roda | Escopo | Cobrança |
|---|---|---|---|
| Plugin Context Mode | Na sua máquina | Um projeto, `context.db` local | Gratuito |
| Context Mode Gateway | Serviço hospedado | Todas as sessões e agentes | Assinatura, separada do plugin |

Configure o Gateway com um comando:

```sh
npx @context-mode/cli
```

O `npx @context-mode/cli` faz login na sua conta do Gateway, que tem assinatura própria, e grava uma alteração de configuração por agente.
Apps: Claude Code, Claude Desktop, Codex, Codex Desktop, T3 Code, OpenCode e Pi. A CLI do Gateway precisa do Node 20.12 ou superior, conforme o campo engines do npm dela.

<a href="assets/readme/gateway/live.mp4"><img src="assets/readme/gateway/live.webp" width="100%" alt="Tela Live do Gateway durante uma sessão: dinheiro economizado, bytes mantidos fora por requisição, histórico mantido e enviado, e um feed de cada requisição com seu custo e economia"></a>

**Live.** Uma sessão enquanto roda: dinheiro economizado nesta sessão, bytes mantidos fora por requisição, histórico mantido e enviado, e um feed de cada requisição com seu custo e economia. Clique na imagem para ver o vídeo completo.

Documentação: [Como a economia funciona](https://contextmode.ai/docs/how-saving-works?utm_source=github&utm_medium=readme&utm_content=live)

<table>
<tr><td width="50%"><a href="assets/readme/gateway/overview.webp"><img src="assets/readme/gateway/overview-1200.webp" alt="Overview do Gateway: dinheiro economizado, gasto com IA, desconto do prompt cache e custo por requisição em 30 dias"></a><br><b>Overview.</b> Seu gasto e o que o Gateway economizou, por dia, em uma só visão.<br>Documentação: <a href="https://contextmode.ai/docs/how-saving-works?utm_source=github&utm_medium=readme&utm_content=overview">Como a economia funciona</a></td><td width="50%"><a href="assets/readme/gateway/analytics.webp"><img src="assets/readme/gateway/analytics-1200.webp" alt="Analytics do Gateway: dinheiro economizado ao longo do tempo, dividido por origem"></a><br><b>Analytics.</b> De onde vem cada economia: ferramentas ocultas, resultados antigos arquivados, saídas grandes mantidas no arquivo e contexto aparado.<br>Documentação: <a href="https://contextmode.ai/docs/how-saving-works?utm_source=github&utm_medium=readme&utm_content=analytics">Como a economia funciona</a></td></tr>
<tr><td width="50%"><a href="assets/readme/gateway/spend.webp"><img src="assets/readme/gateway/spend-1200.webp" alt="Spend do Gateway: gasto por dia por modelo, custo por requisição e taxa de acerto do cache"></a><br><b>Spend.</b> Gasto por dia e por modelo, custo por requisição e taxa de acerto do cache, para ajudar a planejar um orçamento.<br>Documentação: <a href="https://contextmode.ai/docs/prompt-caching?utm_source=github&utm_medium=readme&utm_content=spend">Prompt caching</a></td><td width="50%"><a href="assets/readme/gateway/memory.webp"><img src="assets/readme/gateway/memory-top-1200.webp" alt="Memory do Gateway: dinheiro economizado pelo Recall e buscas por dia"></a><br><b>Memory.</b> Fatos e decisões passam de uma sessão e de um agente para outro. A tela mostra o que o Recall economizou e quantas buscas encontraram uma resposta.<br>Documentação: <a href="https://contextmode.ai/docs/memory?utm_source=github&utm_medium=readme&utm_content=memory">Memory</a></td></tr>
<tr><td width="50%"><a href="assets/readme/gateway/skills.webp"><img src="assets/readme/gateway/skills-1200.webp" alt="Skills do Gateway: importação do GitHub e a lista de skills instaladas"></a><br><b>Skills.</b> Adicione uma skill uma vez e todos os seus clientes a usam quando ela ajuda. Importe skills do GitHub e veja as instaladas.<br>Documentação: <a href="https://contextmode.ai/docs/skills?utm_source=github&utm_medium=readme&utm_content=skills">Skills</a></td><td width="50%"><a href="assets/readme/gateway/protect.webp"><img src="assets/readme/gateway/protect-1200.webp" alt="Protect do Gateway: uma nova regra de comando que bloqueia terraform destroy"></a><br><b>Protect.</b> Regras que verificam cada comando de shell antes de ele rodar. Aqui, uma regra que impede <code>terraform destroy</code>.<br>Documentação: <a href="https://contextmode.ai/docs/protect?utm_source=github&utm_medium=readme&utm_content=protect">Protect</a></td></tr>
</table>

Os números nestas telas vêm da conta do próprio autor ao longo de 30 dias (3 de out. a 1 de nov. de 2026), então leia-os como o uso de uma conta. Clique em uma imagem para ver o tamanho original.

Três prompts para experimentar com o Gateway ligado. A linha abaixo de cada um nomeia a funcionalidade que ele mostra.
```text
Move this project from Jest to Vitest. Convert every test file, fix the config, run the suite after each batch, and tell me what is left.
```
O Memory mantém o plano e a lista de arquivos ao longo de um trabalho longo.
```text
Pick up where we stopped yesterday on the Jest to Vitest move. What is done, what is left, and which test was failing?
```
O Recall traz de volta o trabalho de ontem em uma sessão nova.
```text
Which date library did we choose on Tuesday, and why did we reject the other two?
```
O Search encontra a resposta em sessões passadas.

<details>
<summary>Funcionalidades do Gateway, de contextmode.ai/docs</summary>

Fonte: [contextmode.ai/docs](https://contextmode.ai/docs/how-saving-works?utm_source=github&utm_medium=readme&utm_content=features):

| Funcionalidade | O que faz | O que você recebe | Detalhes |
|---|---|---|---|
| Context Saving | Dobra a saída antiga de ferramentas, executa o trabalho com dados como código (Code Mode), apara os schemas das ferramentas, coloca marcas de cache | Uma saída de ferramenta acima de 2.048 B vira um ponteiro curto, com a cópia completa arquivada | Economiza mais em sessões com muitas chamadas de ferramenta |
| Recall | O modelo vê o trabalho recente e um índice do trabalho mais antigo; o agente pesquisa o arquivo para o restante | Gateway, Claude Code, Opus 5.5, janela de 200K, 2026-10-04: custo médio por sessão de $4,8627 para $3,0353 (-37,6% em dólares, `ab.json` abaixo) | Custo medido no Claude Code com o Claude Opus 5.5 |
| Memory | Cada fato guarda dois momentos: quando era verdadeiro e quando o Gateway soube dele | Claude Code e Codex em uma conta compartilham um único armazenamento, testado de ponta a ponta | O bloco de memória vai na primeira requisição de uma sessão nova |
| Skills | Um catálogo de skills no Gateway para a sua conta; ele carrega a skill que casa com a sua mensagem | A skill correspondente é carregada na mensagem que precisa dela | Importe skills do GitHub; uma skill carregada entra no prompt por inteiro |
| Search | Pesquisa os prompts, comandos e saídas de ferramentas que passaram, no console e como ferramenta do agente | Encontre qualquer prompt, comando ou saída de ferramenta do passado, pelo console ou pelo seu agente | O console pesquisa os primeiros 4.000 caracteres de cada resultado de ferramenta |
| Session resume | Um comando reconstrói uma conversa como uma sessão nativa do Claude Code ou do Codex | Continue uma conversa no Claude Code ou no Codex | Restaura o texto, os nomes das ferramentas e um resumo; o comando vale por 15 minutos |
| Active Context | Define quanto uma thread carrega antes de suas partes mais antigas irem para o arquivo: 200K, 500K ou 1M de tokens | Escolha o tamanho da janela por thread | Uma imagem mais antiga que a parte mantida vira uma nota de texto curta |
| Instructions | Um texto de no máximo 4.096 caracteres que diz a todos os agentes como responder a você | Lido do cache do provedor depois da primeira requisição | Define como o agente escreve para você |
| Protect | Um firewall de chamadas de ferramenta: verifica comandos de shell, leituras e gravações de arquivos, buscas na web e chamadas a servidores de ferramentas pelo que elas fazem | Cada chamada verificada antes de rodar | Lê a própria chamada, então mantenha o sandbox do seu agente ligado para arquivos de script e caminhos montados em tempo de execução; opcional |
| Prompt caching | Mantém as requisições amigáveis ao cache: marcas de cache na parte fixa do prompt e um cache para páginas buscadas | Incluído nos custos medidos acima | Usa até 4 marcas de cache, o máximo do provedor |
| Live e Analytics | Mostra cada requisição e o que o Gateway economizou, conforme acontece e ao longo do tempo | Veja cada requisição e sua economia, ao vivo e ao longo do tempo | Cobre toda requisição que passa pelo Gateway |

</details>

Somente o Gateway: seu custo contra o Claude Code sozinho, Claude Opus 5.5, dólares médios por sessão a preço de tabela. Os números do plugin estão em [Benchmarks](#benchmarks).

- Seis tarefas curtas (2026-09-29): 24,5% menos dólares no agregado de 176 sessões (21% a 29% por tarefa). [v3-opus55-short.json](https://contextmode.ai/benchmarks/data/v3-opus55-short.json?utm_source=github&utm_medium=readme&utm_content=bench)
- Sessão longa no Claude Code, janela de 200K (2026-10-03/04): custo médio por sessão de $4,8627 para $3,0353 (-37,6% em dólares, média de 3 pares). [ab.json](https://contextmode.ai/benchmarks/recall/200k-r2/ab.json?utm_source=github&utm_medium=readme&utm_content=bench)
- Fixamos as regras antes de cada execução: [contextmode.ai/docs/benchmarks](https://contextmode.ai/docs/benchmarks?utm_source=github&utm_medium=readme&utm_content=bench).

O Gateway roteia para a Anthropic e a OpenAI. O Gateway envia suas requisições ao servidor dele a caminho do modelo. Ele mantém um registro pesquisável das suas sessões para o Recall e o Search, e mascara segredos e endereços de e-mail quando lê de volta uma saída arquivada. A página de privacidade dele está em [contextmode.ai/privacy](https://contextmode.ai/privacy?utm_source=github&utm_medium=readme&utm_content=privacy).
Mantenha o sandbox do seu próprio agente ligado junto com o Protect.

## Licença

Elastic License 2.0 (ELv2, o arquivo `LICENSE`), uma licença com código-fonte disponível. Você pode usar, copiar, alterar e compartilhar o código, e usá-lo no trabalho, sem custo.
A licença reserva três usos ao licenciante:

1. Oferecer o software a terceiros como um serviço hospedado ou gerenciado que lhes dê uma grande parte de suas funcionalidades.
2. Mover, alterar, desativar ou contornar as funções da chave de licença, ou remover ou ocultar o que a chave de licença protege.
3. Alterar, remover ou ocultar os avisos de licença, de direitos autorais ou outros do licenciante.

Escolhemos a ELv2 para que o código-fonte continue aberto a todos e o serviço hospedado fique com o projeto.

## Comunidade

Relate um defeito no [Discord](https://discord.gg/DCN9jUgN5v) com o relatório completo do `/ctx-doctor`, e envie ideias por lá também. O mantenedor escreve cada mudança; o [CONTRIBUTING.md](../CONTRIBUTING.md) mostra como um agente abre uma issue.

**Vídeos.** [Better Stack sobre o Context Mode](https://www.youtube.com/watch?v=QUHrntlfPo4). Faça seu próprio vídeo e compartilhe no [Discord](https://discord.gg/DCN9jUgN5v); adicionamos aqui os vídeos com mais de 10K visualizações.
