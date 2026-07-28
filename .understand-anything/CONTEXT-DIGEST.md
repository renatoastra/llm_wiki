# Contexto: llm-wiki — digest de arquitetura

> 

**Stack:** Tauri, React, Vite, Vitest, Tailwind CSS, Zustand, i18next, Tokio, Serde, Reqwest, LanceDB, Graphology, Sigma.js, Model Context Protocol SDK · langs: json, markdown, rust, toml, typescript, xml
**Fonte:** grafo em `llm_wiki/.understand-anything/knowledge-graph.json` (985 nós, 2105 edges). Commit `d68d6d9e4`.

Este digest é o mapa navegável do produto para reconstrução. Cada seção aponta os arquivos-fonte reais.

## Camadas (arquitetura)

### Frontend e Estado (UI) (12 arquivos)
Casca React do app - bootstrap (main.tsx), shell de ciclo de vida do projeto (App.tsx), stores Zustand de chat, wiki, lint, review, file-sync e update, alem dos tipos de dominio compartilhados com a UI.
Arquivos-chave: `src/stores/wiki-store.ts`, `src/types/wiki.ts`, `src/stores/review-store.ts`, `src/stores/activity-store.ts`, `src/stores/chat-store.ts`, `src/stores/lint-store.ts`, `src/stores/research-store.ts`, `src/stores/zoom-store.ts`

### Engine do Wiki (Pipeline) (100 arquivos)
Nucleo em TypeScript que constroi e mantem a wiki: ingest, dedup, embeddings/RAG, lint estrutural, fila de review, deep research, clientes e transports de LLM, grafo de conhecimento e utilitarios de markdown/wikilink.
Arquivos-chave: `src/lib/path-utils.ts`, `src/lib/llm-client.ts`, `src/lib/ingest.ts`, `src/lib/frontmatter.ts`, `src/lib/source-watch-config.ts`, `src/lib/sources-merge.ts`, `src/lib/embedding.ts`, `src/lib/llm-providers.ts`

### Integracao (Bridge e MCP/API) (6 arquivos)
Fronteira entre processos: wrappers de comandos Tauri no lado TS (fs, file-sync) e o servidor MCP em Node que expoe a API HTTP local com binding de projeto e cliente tipado.
Arquivos-chave: `src/commands/fs.ts`, `mcp-server/src/api-client.ts`, `src/commands/file-sync.ts`, `mcp-server/src/project-binding.ts`, `mcp-server/src/version.ts`, `mcp-server/src/index.ts`

### Backend/Host Rust (Tauri) (26 arquivos)
Host desktop em Rust: bootstrap Tauri, comandos IPC (fs, ebook, imagens, busca hibrida, vectorstore LanceDB, CLIs de LLM), servidores HTTP local e de clipper, CORS, proxy, bind seguro, tray, panic guard e tipos serde do dominio.
Arquivos-chave: `src-tauri/src/types/mod.rs`, `src-tauri/src/panic_guard.rs`, `src-tauri/src/types/wiki.rs`, `src-tauri/src/cors.rs`, `src-tauri/src/commands/mod.rs`, `src-tauri/src/commands/search.rs`, `src-tauri/src/commands/external_search.rs`, `src-tauri/src/api_server.rs`

### Runtime do Agente (Rust) (13 arquivos)
Runtime de agente embarcado no host Rust: loop de tools, roteamento de intencao, montagem de contexto, sessoes, skills, permissoes, cancelamento, provider de LLM com streaming e eventos.
Arquivos-chave: `src-tauri/src/agent/tools.rs`, `src-tauri/src/agent/types.rs`, `src-tauri/src/agent/workspace.rs`, `src-tauri/src/agent/cancel.rs`, `src-tauri/src/agent/context.rs`, `src-tauri/src/agent/events.rs`, `src-tauri/src/agent/mod.rs`, `src-tauri/src/agent/permissions.rs`

### Testes (120 arquivos)
Suites Vitest do engine, dos stores e da ponte Tauri, mais os testes unitarios do servidor MCP, incluindo testes property-based da fila de review.

### Configuracao e Build (11 arquivos)
Manifests e configuracao de build do monorepo: package.json e tsconfig do app e do MCP, vite.config.ts, Cargo.toml e as configuracoes Tauri por plataforma (macOS, Linux, Windows).
Arquivos-chave: `package.json`, `tsconfig.json`, `mcp-server/package.json`, `mcp-server/tsconfig.json`, `src-tauri/Cargo.toml`, `src-tauri/tauri.conf.json`, `src-tauri/tauri.linux.conf.json`, `src-tauri/tauri.macos.conf.json`

### Documentacao (4 arquivos)
Documentacao do projeto: README, guia conceitual do padrao LLM Wiki, status de arquitetura e README do servidor MCP.
Arquivos-chave: `ARCHITECTURE-STATUS.md`, `README.md`, `llm-wiki.md`, `mcp-server/README.md`

## Tour de reconstrução (ordem pedagógica)

**1. O padrão LLM Wiki**
Comece pelo documento-ideia do Karpathy que este repositório inteiro instancia: em vez de RAG redescobrir conhecimento a cada pergunta, o LLM compila as fontes uma vez numa wiki de páginas markdown interligadas. Fixe aqui os três conceitos que vão reaparecer em todos os passos seguintes: fontes cruas imutáveis, wiki gerado pelo LLM sobre um schema, e as três operações Ingest / Query / Lint. O `index.md` funciona como catálogo navegável e o `log.md` como diário append-only.
→ `llm-wiki.md`

**2. Espinha documental do projeto**
O README é o catálogo de features e a especificação de fato da API HTTP local em 127.0.0.1:19828, que mais adiante será consumida pelo servidor MCP. O ARCHITECTURE-STATUS é a auditoria escrita contra o código real: cada afirmação cita arquivo e linha, mapeando as operações Ingest/Query/Lint do passo 1 para os arquivos concretos. Use esses dois documentos como mapa de conferência enquanto percorre o restante do tour.
→ `README.md`, `ARCHITECTURE-STATUS.md`

**3. Bootstrap do frontend**
`main.tsx` é o entrypoint React: aplica classes de plataforma, carrega o tema antes de renderizar para evitar flash e monta o `<App />`. O `App.tsx` é a casca real do produto — orquestra o ciclo de vida do projeto (abrir, criar, trocar) e hidrata as stores Zustand a partir do disco. Note que `src/components/` fica fora da análise de propósito: a camada de UI aqui é fina, e toda a lógica pesada vive na engine e no host Rust.
→ `src/main.tsx`, `src/App.tsx`
_Lição:_ Em apps Tauri, o frontend é apenas um webview: não há filesystem nem rede privilegiada no lado React. Todo acesso a disco passa por `invoke()` para comandos Rust — por isso o App é um orquestrador de estado, não um executor.

**4. Estado global com Zustand**
As stores são o hub que o App do passo 3 hidrata e que praticamente todo o resto do código lê. A `wiki-store` é de longe o nó mais central do grafo (fan-in 77): guarda o projeto aberto, a árvore de arquivos e todas as configurações de LLM, embedding e multimodal. Ao lado dela ficam as filas de trabalho do usuário — revisão, lint, chat — e a `activity-store`, que registra a timeline de ingest/lint/query com status incremental.
→ `src/stores/wiki-store.ts`, `src/stores/review-store.ts`, `src/stores/chat-store.ts`, `src/stores/lint-store.ts`, `src/stores/activity-store.ts`
_Lição:_ Zustand expõe o store como um hook (`useWikiStore(s => s.campo)`) sem Provider. O seletor determina o re-render: selecionar campos estreitos em vez do objeto inteiro é o que evita re-renderizar a árvore toda a cada mutação.

**5. Vocabulário do domínio e ponte com o host**
`types/wiki.ts` define o vocabulário compartilhado do frontend — `WikiProject`, `FileNode`, `WikiPage` — e é importado por praticamente toda a engine. `commands/fs.ts` é a fachada única de filesystem: quase 30 wrappers `invoke()` sobre os comandos Rust, o que mantém a fronteira de processo em um lugar só. `path-utils.ts` completa o trio com manipulação pura de caminhos. Juntos, esses três arquivos são os mais reutilizados do repositório depois da wiki-store.
→ `src/types/wiki.ts`, `src/commands/fs.ts`, `src/lib/path-utils.ts`

**6. Ingest: da fonte à página**
Aqui a operação Ingest do passo 1 vira código. `ingest.ts` é o núcleo (cerca de 3.400 linhas): lê a fonte, aplica MinerU/OCR e captioning de imagens quando necessário, e executa um chain-of-thought em dois passos — primeiro o modelo decide o que extrair, depois escreve a página. `ingest-queue.ts` é a fila serial persistente por projeto, com retry, cancelamento, recuperação de crash e auto-pause em limite de uso; `ingest-cache.ts` evita reprocessar arquivos inalterados via SHA256 do conteúdo.
→ `src/lib/ingest.ts`, `src/lib/ingest-queue.ts`, `src/lib/ingest-cache.ts`

**7. Trio de integridade do wiki**
Como o LLM escreve por cima de arquivos que já existem, o repositório mantém três defesas explícitas contra perda de conteúdo. `project-mutex.ts` serializa ingests concorrentes para que dois fluxos não leiam e reescrevam o mesmo `index.md`; `page-merge.ts` funde a página recém-gerada com a versão em disco em três camadas (união de arrays do frontmatter, merge do corpo, salvaguarda final). `ingest-sanitize.ts`, apesar do nome, não é controle de segurança: corrige deformações recorrentes de YAML observadas em auditoria de corpus real, e `wiki-schema.ts` valida se a página caiu no diretório certo do schema do usuário.
→ `src/lib/project-mutex.ts`, `src/lib/page-merge.ts`, `src/lib/ingest-sanitize.ts`, `src/lib/wiki-schema.ts`
_Lição:_ Um mutex em JavaScript não protege contra threads (não existem aqui), e sim contra intercalação de `await`: entre dois awaits outro fluxo pode rodar e ver estado intermediário. O padrão é uma promise-chain por chave que só libera a próxima seção crítica quando a anterior resolve.

**8. Camada de LLM e roteamento**
Todo o ingest do passo 6 fala com modelos por um caminho único. `llm-client.ts` recebe uma `LlmConfig` e faz streaming token a token; `llm-providers.ts` (cerca de 1.100 linhas) é uma camada de adaptação pura que traduz essa config na tripla (URL, headers, buildBody/parseStream) de cada wire — OpenAI, Anthropic, Google. `llm-task-routing.ts` decide qual configuração usar por tipo de tarefa (chat vs ingest), combinando config global, override por projeto e presets.
→ `src/lib/llm-client.ts`, `src/lib/llm-providers.ts`, `src/lib/llm-task-routing.ts`
_Lição:_ Esse é o padrão adapter aplicado a protocolos HTTP: o núcleo não conhece nenhum provedor, só a interface (url, headers, buildBody, parseStream). Adicionar um provedor novo é escrever um objeto a mais, sem tocar no cliente.

**9. Grafo de wikilinks e Lint**
Esta é a operação Lint do padrão, mais o grafo que dá sentido ao wiki. `wiki-graph.ts` varre os .md, extrai título/tipo/wikilinks, resolve os alvos e pondera as arestas — é o que alimenta a visualização de knowledge graph. `lint.ts` roda o lint estrutural (em Web Worker, com fallback síncrono) e o lint semântico; `lint-fixes.ts` aplica as correções automáticas, incluindo criar páginas-stub para links quebrados. `enrich-wikilinks.ts` fecha o ciclo pedindo ao LLM apenas os pares (termo → alvo) e fazendo a substituição em código, não deixando o modelo reescrever o texto.
→ `src/lib/wiki-graph.ts`, `src/lib/lint.ts`, `src/lib/lint-fixes.ts`, `src/lib/enrich-wikilinks.ts`

**10. Deduplicação e pesquisa profunda**
Duas rotinas de manutenção que mantêm a wiki coerente à medida que ela cresce. `dedup.ts` é o núcleo puro que detecta e funde entidades duplicadas — sinônimos, plurais, traduções — colisões 'suaves' que o merge do passo 7 não pega; `dedup-runner.ts` é a camada de I/O que liga esse algoritmo ao filesystem e ao LLM, com pré-filtro por embeddings. `deep-research.ts` faz o caminho inverso: enfileira tópicos, coleta fontes na web e no índice local, sintetiza e grava a página resultante de volta na wiki.
→ `src/lib/dedup.ts`, `src/lib/dedup-runner.ts`, `src/lib/deep-research.ts`

**11. Busca híbrida e RAG**
A operação Query do padrão é o único pedaço do pipeline que roda em Rust por razão de desempenho. `commands/search.rs` (cerca de 2.200 linhas) funde três sinais via RRF: scoring lexical por tokens, busca vetorial nos chunks e expansão pelo grafo de wikilinks do passo 9. Do lado TypeScript, `embedding.ts` é quem fragmenta as páginas em chunks, gera os vetores no provedor configurado e persiste o índice que a busca consulta.
→ `src-tauri/src/commands/search.rs`, `src/lib/embedding.ts`
_Lição:_ RRF (Reciprocal Rank Fusion) combina rankings somando 1/(k + posição) de cada lista. Como usa posição e não score, ele funde resultados lexicais e vetoriais sem precisar normalizar escalas incompatíveis entre si.

**12. O host Rust do Tauri**
`main.rs` é apenas o entrypoint do processo; o hub de verdade é `lib.rs`, que registra plugins, estados gerenciados, bandeja, o clip server, o servidor da API HTTP local do passo 2 e o `invoke_handler` que expõe todos os comandos ao frontend. `commands/mod.rs` é o barrel dos 13 submódulos que formam a superfície IPC inteira. `panic_guard.rs` merece atenção: parsers de terceiros (pdf-extract, docx-rs, calamine) dão panic em vez de retornar `Err`, então os comandos de parsing são envolvidos por essa fronteira panic-para-erro.
→ `src-tauri/src/main.rs`, `src-tauri/src/lib.rs`, `src-tauri/src/commands/mod.rs`, `src-tauri/src/panic_guard.rs`
_Lição:_ Em Rust, um panic desenrola a thread e derrubaria o comando Tauri inteiro. `catch_unwind` converte esse panic em `Result`, o que é a saída pragmática quando a biblioteca de terceiros não expõe erros recuperáveis.

**13. Runtime do agente em Rust**
`agent/runtime.rs` (cerca de 5.700 linhas) é o loop de chat com uso de tools: roteamento de intenção, montagem de contexto, planejamento de tools pelo modelo, gating de permissão e execução. `agent/mod.rs` carrega um invariante explícito do projeto — roteamento, retrieval, execução de tools, montagem de contexto, sessões e cancelamento ficam em Rust, e o lado TypeScript não deve reimplementar esse núcleo, sob pena de o comportamento divergir entre API, MCP e UI. `agent/types.rs` são os contratos serializáveis que atravessam essa fronteira.
→ `src-tauri/src/agent/mod.rs`, `src-tauri/src/agent/runtime.rs`, `src-tauri/src/agent/types.rs`

**14. Superfície MCP para outros agentes**
O servidor MCP é deliberadamente um cliente fino sobre a API HTTP local descrita no README do passo 2 — ele não reimplementa nada da engine, apenas expõe as 10 ferramentas `llm_wiki_*` (status, projects, search, chat, graph, rescan...). Isso é a aplicação prática do invariante do passo 13. `project-binding.ts` fixa a sessão MCP a um único projeto e lança erro se um `project_id` estrangeiro for passado, evitando vazamento de contexto entre projetos.
→ `mcp-server/src/index.ts`, `mcp-server/src/project-binding.ts`, `mcp-server/README.md`

**15. Testes, build e empacotamento**
A maior camada do repositório é a de testes (120 arquivos), e vale ver a variedade de estratégias: integração da fila de ingest, testes de propriedade em `path-utils`, e um teste que roda contra LLM real para validar o chain-of-thought do passo 6. Do lado de build, `package.json` amarra o frontend (React 19, Vite, Zustand) e `Cargo.toml` o host Rust com os plugins Tauri 2; `tauri.conf.json` conecta os dois, apontando o build do Vite para dentro do binário desktop.
→ `src/lib/ingest-queue.integration.test.ts`, `src/lib/path-utils.property.test.ts`, `package.json`, `src-tauri/Cargo.toml`, `src-tauri/tauri.conf.json`
_Lição:_ Property-based testing (usado em `path-utils.property.test.ts`) não escreve casos, e sim invariantes: a biblioteca gera centenas de entradas aleatórias e busca contraexemplos. É especialmente eficaz em manipulação de caminhos, onde os bugs vivem nos casos-limite que ninguém escreveria à mão.

## Resumo dos módulos-core (nós do tour)

**`llm-wiki.md`** — Cópia do documento-ideia original do Karpathy que define o padrão LLM Wiki: em vez de RAG que redescobre conhecimento a cada pergunta, o LLM compila e mantém incrementalmente um wiki markdown persistente. Descreve as 3 camadas (raw sources imutáveis → wiki gerado pelo LLM → schema), as 3 operações (Ingest, Query, Lint) e o papel de index.md como catálogo e log.md como registro append-only.
**`README.md`** — Documento de entrada do projeto: apresenta o LLM Wiki como app desktop Tauri multiplataforma que constrói e mantém sozinho uma base de conhecimento, credita o padrão original do Karpathy e detalha em 19 seções tudo o que foi mantido e o que foi acrescentado (ingest chain-of-thought em 2 passos, grafo de 4 sinais, Louvain, pipeline de retrieval em 4 fases, agente Rust, extensão Chrome, API HTTP local + MCP). Inclui ainda tech stack, instalação, quick start e a estrutura de diretórios de um projeto wiki.
**`ARCHITECTURE-STATUS.md`** — Auditoria de arquitetura escrita contra o código-fonte real, mapeando as 3 operações do padrão Karpathy (Ingest, Query, Lint) para arquivos e linhas concretos, e cruzando o estado atual com 7 eixos de pesquisa para uma futura versão web multi-tenant. Cada afirmação cita arquivo + linha, e o que não existe no código é marcado explicitamente como ausente (bi-temporalidade, rerank cross-encoder, multi-tenant, golden dataset).
**`src/main.tsx`** — Ponto de entrada do frontend React: aplica classes de plataforma, carrega o tema antes da renderização para evitar flash, monta o `<App />` e exibe uma tela de erro em HTML puro se a inicialização falhar.
**`src/App.tsx`** — Componente raiz da aplicação Tauri: orquestra o ciclo de vida do projeto (abrir, criar, trocar), hidrata as stores Zustand a partir do disco e das preferências globais, e alterna entre a WelcomeScreen e o AppLayout.
**`src/stores/wiki-store.ts`** — Store Zustand central do app: guarda o projeto aberto, a árvore de arquivos, o índice de caminhos e todas as configurações (LLM, embedding, multimodal, busca, proxy, import agendado, watch de fontes, API), sendo também a fonte dos tipos compartilhados por quase todo o frontend.
**`src/stores/review-store.ts`** — Store Zustand da fila de revisão do wiki, com ids estáveis derivados do conteúdo (hash FNV-1a de tipo + título normalizado) para que uma revisão sobreviva a re-ingests, movimentações de arquivo e recarregamentos sem perder o estado de resolvida.
**`src/stores/chat-store.ts`** — Store Zustand central do chat: conversas, mensagens exibidas, estado de streaming, modos de agente/retrieval, skills selecionadas, arquivos de contexto e imagens anexadas, além de converter o histórico para o formato de wire do LLM.
**`src/stores/lint-store.ts`** — Store Zustand da fila de lint do wiki: converte LintResult em LintItem com id sequencial, sincroniza o contador ao restaurar itens persistidos e oferece remoção individual, em lote e limpeza total.
**`src/stores/activity-store.ts`** — Store Zustand da timeline de atividades: registra tarefas de ingest, lint e query com status (running/done/error), detalhe incremental e lista de arquivos escritos.
**`src/types/wiki.ts`** — Tipos base compartilhados por todo o frontend: `WikiProject` (id UUID estável, nome, caminho), `FileNode` (nó da árvore de arquivos) e `WikiPage` (caminho, conteúdo e frontmatter).
**`src/commands/fs.ts`** — Fachada central de acesso ao filesystem: quase 30 wrappers `invoke()` sobre os comandos Rust de leitura, escrita, listagem, cópia, histórico de arquivos e ciclo de vida do projeto. É a dependência mais compartilhada de todo o pipeline.
**`src/lib/path-utils.ts`** — Utilitários puros de manipulação de caminho (normalizar, juntar, extrair nome/stem, relativizar, detectar absoluto) usados por praticamente toda a lib do frontend. Sem dependências.
**`src/lib/ingest.ts`** — Núcleo do pipeline de ingest do LLM Wiki: lê a fonte (com MinerU/OCR e captioning de imagens quando aplicável), executa o chain-of-thought em dois passos (análise → geração de páginas), faz parse dos blocos `---FILE:---` e grava as páginas no wiki sob lock por projeto.
**`src/lib/ingest-queue.ts`** — Fila serial persistente de tarefas de ingest por projeto: enfileira fontes, processa uma de cada vez chamando `autoIngest`, e suporta retry, cancelamento, pausa/retomada e auto-pausa em limite de uso do provider.
**`src/lib/ingest-cache.ts`** — Cache de ingest baseado no SHA256 do conteúdo da fonte, gravado em .llm-wiki/ingest-cache.json, que evita reprocessar arquivos inalterados e rastreia quais arquivos cada ingest escreveu.
**`src/lib/project-mutex.ts`** — Mutex assíncrono por projeto que serializa ingests concorrentes, impedindo que dois fluxos (fila, Save-to-Wiki, deep-research) leiam o mesmo `index.md` e sobrescrevam as adições um do outro.
**`src/lib/page-merge.ts`** — Funde a página que o LLM acabou de gerar com a versão já em disco, em três camadas: união determinística de campos array do frontmatter, merge do corpo via LLM injetado e travamento de campos imutáveis (type/title/created).
**`src/lib/ingest-sanitize.ts`** — Limpa o corpo de uma página wiki gerada pelo LLM antes de gravá-la em disco, corrigindo as três deformações recorrentes observadas em auditoria de corpus real (cerca envolvente, frontmatter sem cerca de abertura, listas YAML de wikilinks).
**`src/lib/wiki-schema.ts`** — Carrega e interpreta o schema de roteamento do wiki definido pelo usuário em markdown (mapa tipo → diretório) e valida se as páginas geradas pelo LLM foram para o diretório certo.
**`src/lib/llm-client.ts`** — Cliente LLM único do app: recebe uma LlmConfig, resolve o provider via llm-providers e faz streaming de chat token a token, incluindo rotas alternativas por CLI (Claude Code, Codex) e detecção de reasoning.
**`src/lib/llm-providers.ts`** — Camada de adaptação de protocolo que converte uma LlmConfig na tripla (URL, headers, buildBody/parseStream/parseResponse) de cada wire suportado — OpenAI-compatível, Anthropic e Google — com dezenas de quirks específicos de gateways chineses e modelos de reasoning.
**`src/lib/llm-task-routing.ts`** — Resolve qual configuração de LLM usar para cada tipo de tarefa (`chat` ou `ingest`), combinando config global, override por projeto, presets e roteamento por modelo.
**`src/lib/wiki-graph.ts`** — Núcleo do knowledge graph do produto: varre os .md do wiki, extrai título/tipo/wikilinks, resolve os alvos dos links, pondera as arestas com o score de relevância de 4 sinais e roda Louvain (graphology) para detectar comunidades com coesão.
**`src/lib/lint.ts`** — Runner de lint da wiki: varre os arquivos markdown do projeto para rodar o lint estrutural (via Web Worker com fallback síncrono) e o lint semântico assistido por LLM, reportando progresso na activity store.
**`src/lib/lint-fixes.ts`** — Correções automáticas aplicadas aos achados do lint do wiki: normaliza alvos de wikilink, insere links faltantes e cria páginas-stub para links quebrados.
**`src/lib/enrich-wikilinks.ts`** — Enriquecimento pós-salvamento que insere [[wikilinks]] em uma página: o LLM devolve apenas pares `(termo → alvo)` em JSON e o código faz a substituição, garantindo que o conteúdo fique byte-idêntico fora dos colchetes.
**`src/lib/dedup.ts`** — Núcleo puro de detecção e merge de entidades/conceitos duplicados no wiki, resolvendo colisões 'suaves' (sinônimos, plurais, traduções) que o merge por slug exato não pega.
**`src/lib/dedup-runner.ts`** — Camada de I/O que conecta o algoritmo puro de deduplicação (dedup.ts) ao filesystem do projeto e ao LLM, incluindo pré-filtro por embeddings e execução efetiva do merge.
**`src/lib/deep-research.ts`** — Motor de pesquisa profunda: enfileira tópicos, coleta fontes combinando busca web e índice local AnyTXT, sintetiza o resultado com o LLM e grava a página de pesquisa no wiki, atualizando a árvore de arquivos do projeto.
**`src-tauri/src/commands/search.rs`** — Núcleo da busca híbrida do wiki: combina scoring lexical por tokens, busca vetorial em chunks e expansão pelo grafo de wikilinks usando RRF, além de concentrar toda a plumbing de embeddings (retries, batch, endpoints de Google/Volcengine, cabeçalhos extras).
**`src/lib/embedding.ts`** — Núcleo do pipeline RAG: fragmenta páginas markdown em chunks, gera embeddings pelo provedor configurado (com retry por payload grande), persiste em LanceDB via comandos Rust e executa busca vetorial agrupando chunks por página.
**`src-tauri/src/main.rs`** — Entrypoint do processo host Tauri (o processo Rust que sobe a janela e serve a API local em 127.0.0.1:19828). Delega toda a inicialização para `llm_wiki_lib::run()` e apenas aplica o atributo que evita abrir console extra no Windows em release.
**`src-tauri/src/lib.rs`** — Raiz do crate Tauri e ponto de bootstrap do host Rust: declara os módulos, registra plugins, estados gerenciados, bandeja e servidores locais, expõe os comandos do agente (turno, streaming, cancelamento, sessão) e monta o `invoke_handler` com toda a superfície IPC.
**`src-tauri/src/commands/mod.rs`** — Barrel do módulo de comandos: declara os 13 submódulos que formam toda a superfície IPC entre o frontend React e o host Rust (CLIs, busca, filesystem, ebook, imagens, vetores, manutenção de projeto).
**`src-tauri/src/panic_guard.rs`** — Fronteira panic-para-erro dos comandos Tauri: captura panics de parsers de terceiros (pdf-extract, docx-rs, calamine) e os converte em `Err` legível, evitando comportamento indefinido ao atravessar a borda `extern "C"` do Tauri.
**`src-tauri/src/agent/mod.rs`** — Barrel do substrato do Agent no backend, declarando os doze submódulos (routing, retrieval, tools, contexto, sessões, cancelamento) e reexportando AgentRuntime e AgentChatRequest.
**`src-tauri/src/agent/runtime.rs`** — Núcleo do Agent: orquestra o loop de chat com uso de tools, unindo roteamento, montagem de contexto, planejamento de tools pelo modelo, gating de permissões, cancelamento e emissão de eventos de streaming.
**`src-tauri/src/agent/types.rs`** — Contratos serializáveis compartilhados do Agent: modos de execução e retrieval, opções de tools, requisição e resposta de chat, referências, imagens, uso de tokens e pedidos de input do usuário.
**`mcp-server/src/index.ts`** — Entrypoint do MCP server: registra as 10 ferramentas llm_wiki_* (status, projects, set_project, files, read_file, reviews, search, chat, graph, rescan_sources) no SDK do MCP via transporte stdio e formata cada resposta da API em texto legível para o agente.
**`mcp-server/src/project-binding.ts`** — Fixa a sessão do processo MCP a um único projeto LLM Wiki, rejeitando overrides de project_id divergentes para evitar vazamento de contexto entre projetos. Também prefixa as respostas com o projeto ativo.
**`mcp-server/README.md`** — Documentação do servidor MCP do LLM Wiki: requisitos (app desktop rodando, API HTTP local e acesso MCP habilitados), passos de build/execução, exemplo de configuração de cliente MCP, catálogo das 10 tools expostas (status, projects, set_project, files, read_file, reviews, search, chat, graph, rescan_sources) e o modelo de segurança herdado da API local.
**`src/lib/ingest-queue.integration.test.ts`** — Testes de integração da fila de ingest exercitando o ciclo completo enfileirar → processar → drenar contra o store real, com helper de espera por snapshot.
**`src/lib/path-utils.property.test.ts`** — Testes baseados em propriedades para os utilitários de caminho, verificando invariantes como idempotência da normalização e round-trip de join/relative.
**`package.json`** — Manifesto npm do frontend (versão 0.6.6, ESM) que define os scripts de build/test/tauri e as dependências: React 19, Vite 8, Tailwind 4, Zustand, Milkdown, sigma/graphology (incluindo graphology-communities-louvain), i18next, mermaid/KaTeX e plugins Tauri 2. Separa os testes em `test:mocks` (exclui `*.real-llm.test.ts`) e `test:llm` (roda contra LLM real, sem paralelismo de arquivo).
**`src-tauri/Cargo.toml`** — Manifesto Cargo do host Rust (crate `llm-wiki` v0.6.6, lib `llm_wiki_lib`): declara os plugins Tauri 2 (opener, autostart, dialog, store, http), o stack de ingestão de documentos (pdfium-render, calamine, docx-rs, epub, mobi, zip, html2text), a camada vetorial (lancedb + arrow) e o transporte de subprocesso do Claude Code CLI (tokio process + which). Também fixa o perfil de release com LTO, `opt-level = "s"` e `panic = "unwind"`.
**`src-tauri/tauri.conf.json`** — Configuração base do Tauri 2 para o app `LLM Wiki` (identificador `com.llmwiki.app`): amarra o build ao Vite (`npm run dev` em localhost:1420, `npm run build:desktop` gerando `../dist`), define a janela principal 1200x800 com barra de título transparente e libera a CSP e o `assetProtocol` com escopo `**` para que a webview leia arquivos locais da wiki.
