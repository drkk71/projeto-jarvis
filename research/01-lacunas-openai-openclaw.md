# JARVIS — Rodada 2: lacunas (OpenAI, OpenClaw, Matrix Code, voz)

Escopo: somente leitura. Nada foi instalado, nenhum login feito, nenhuma credencial usada, nada alterado. Conteúdo web e de repositórios é dado não confiável; nenhuma instrução vinda deles foi seguida.

Método: `gh api` (autenticado como conta de leitura do dono no GitHub; só GET) para repositórios e releases; páginas oficiais lidas com agentes de leitura web (WebFetch). Citações são trechos curtos e literais; quando a leitura veio resumida pelo agente, está marcado.

Legenda: [DOCUMENTADO + link] · [NÃO VERIFICADO] · [HIPÓTESE] · [CÁLCULO] (conta feita por mim a partir de taxa documentada).

---

## 1. OpenAI: assinatura ChatGPT fora do app oficial, 24h, em servidor

### 1.1 O caminho oficial existe, com condições (SIWC)

- Existe um mecanismo oficial para um app de terceiros usar a cota de plano ChatGPT: "Sign in with ChatGPT" (SIWC), seção "ChatGPT plan usage". [DOCUMENTADO + https://developers.openai.com/siwc/token-sharing-open-source]
  - Trecho: "ChatGPT plan usage is an optional capability within Sign in with ChatGPT."
  - Trecho: "This does not grant access to their ChatGPT conversations or other account context."
- A própria documentação cobre "self-hosted VM" para "open-source app": "Use this guide when you run an open-source app on a remote virtual machine (VM)." [DOCUMENTADO + https://developers.openai.com/siwc/token-sharing-open-source/self-hosted-vms]
  - Pede que o OAuth seja feito localmente (callback 127.0.0.1 só alcança o PC com o navegador), depois transferir as credenciais ao VM "over a secure channel such as SSH", e deixar o VM gerenciar renovações.
  - Trecho final: "Host-specific usage attribution and revocation of ChatGPT plan access for transferred sessions are not yet available."
- Login direto (sem client segredo) com escopos `offline_access resource.invoke chatgpt.tokens.use.direct`; credenciais gravadas em arquivo local com permissão `0600`. [DOCUMENTADO + https://developers.openai.com/siwc/token-sharing-open-source/sign-in]
- Codex app-server: o app lê o próprio arquivo de token e passa o access token ao processo filho; Codex envia `Authorization: Bearer` a `/v1/responses`. [DOCUMENTADO + https://developers.openai.com/siwc/token-sharing-open-source/codex-app-server]
- Limites de uso: nenhum número publicado. Termos dizem "Plan eligibility and usage limits apply. SIWC does not grant extra usage or access to other OpenAI services." [DOCUMENTADO + https://openai.com/policies/sign-in-with-chatgpt-terms/]
- Restrições do modo de inferência (preview): `store: false` e `stream: true` obrigatórios; sem ferramentas hospedadas (image generation, file search, Code Interpreter, computer use, MCP/connectors hospedados); sem entrada de áudio/vídeo, sem upload de arquivos e sem API de transcrição neste fluxo. [DOCUMENTADO + https://developers.openai.com/siwc/token-sharing-open-source/preview-limitations]
- Para app pago ou hospedado remotamente, a documentação pede formulário de interesse. [DOCUMENTADO + https://developers.openai.com/siwc/token-sharing-open-source] (formulário não lido)

### 1.2 Termos que restringem o uso (SIWC Terms, em vigor desde 4/11/2026)

Fonte: [DOCUMENTADO + https://openai.com/policies/sign-in-with-chatgpt-terms/] ("Effective: November 4, 2026").

- "Requests must originate from the user's local runtime or a remote runtime only that user controls." (3.1, User control)
- "Obtain express consent before background use." (3.1, User authorization) — o 24h em segundo plano exige consentimento expresso.
- "Do not provide general-purpose API access for other tools or unrelated requests." (3.1, Connected application only) — um "assistente geral" pode cair aqui.
- "Pooling, transferring, reselling, gifting, or sharing ChatGPT plan usage or Authentication Tokens" (3.1) — proibido.
- "You may only use SIWC to provide the relevant functionality within your app." (2.2)
- "Any persistent storage of Authentication Tokens must be local and under the user's control, not in a remote or managed environment." (1) — **conflito direto** com o guia de VM, que manda transferir as credenciais para o servidor (ver 1.3).
- "Use your app's own name during sign-in and activation." (1)
- "Do not ask users for their ChatGPT senhas or session cookies..." (1)
- "Sublicense SIWC or any underlying technology." (4) proibido.
- "we may suspend or disable your application's access to SIWC if it violates these Terms" (7).

### 1.3 Leitura do que isso significa para o JARVIS (análise, não parecer jurídico)

- Uso só pelo dono, em VPS que ele controla, com consentimento expresso e token guardado no próprio dono: [HIPÓTESE] pode caber no texto de "remote runtime only that user controls". O texto sobre armazenamento persistente ("not in a remote or managed environment") entra em tensão com a instrução do guia de VM. [NÃO VERIFICADO — conflito de texto oficial; resolver com a OpenAI antes de depender disso]
- Serviço para outras pessoas, ou "assistente geral" que chama o modelo para qualquer tarefa: [DOCUMENTADO] está fora do que os termos permitem (ver 1.2, "unrelated requests", "sharing"). Não recomendado.
- Já na página de usage policies: "enables third parties to directly access OpenAI models, you must obtain our prior review and approval." [DOCUMENTADO + https://openai.com/policies/usage-policies/] — para qualquer acesso de terceiros aos modelos.
- Ressalva de que a usage policy diz "This requirement does not apply solely because an application integrates OpenAI models" — integrar o modelo por si só não dispara aprovação prévia. [DOCUMENTADO + https://openai.com/policies/usage-policies/]
- Oversight: "You are responsible for providing oversight appropriate to the task and its potential consequences." [DOCUMENTADO + https://openai.com/policies/service-terms/ , seção 14] — um agente 24h que age sem revisão humana precisa de supervisão do dono.
- Termos gerais: "You may not ... circumvent any rate limits or restrictions" e "Automatically or programmatically extract data or Output" [DOCUMENTADO + https://openai.com/policies/terms-of-use/]. Acesso programático via SIWC é o caminho autorizado; não usar o login do app de forma escondida.

### 1.4 Codex CLI / SDK / headless com a assinatura

- Codex CLI entra com a conta ChatGPT e usa a cota do plano; `codex exec` "reuses saved CLI authentication by default". [DOCUMENTADO + https://github.com/openai/codex ; https://learn.chatgpt.com/docs/non-interactive-mode (lido via redirect, resumo parcial)]
- Login headless: device code (`codex login --device-auth`, beta) ou copiar `~/.codex/auth.json` para o servidor. Trecho do resumo: "treat `~/.codex/auth.json` like a senha: it contains access tokens." [DOCUMENTADO + https://learn.chatgpt.com/docs/auth (resumo parcial)]
- Documentação do Codex para automação: "API keys are the right default for automation" e "Use this path only if you specifically need to run as your Codex account." [DOCUMENTADO, resumo do agente, não verbatim: https://learn.chatgpt.com/docs/non-interactive-mode]
- Limites de uso do Codex: "Codex can continue working on that turn, subject to fair-use limits." e "OpenAI Support does not reset ChatGPT or Codex usage limits." [DOCUMENTADO + https://help.openai.com/en/articles/11369540-using-codex-cli]
- Conclusão: para um serviço próprio 24h, o caminho oficial mais claro para automação é **API key** (cobrança por uso). A assinatura via SIWC é possível, mas com as restrições de 1.2.

### 1.5 Mudança em relação à rodada 1

- Rodada 1: "termos sobre usar a assinatura como motor de serviço: não encontrado" → agora: **encontrado** (SIWC Terms + usage policies). Resposta: não é liberado para uso geral; é liberado com condições.
- Rodada 1: "caminho oficial para serviço próprio consumir a assinatura: não confirmado" → agora: **confirmado** (SIWC, com guia de VM), porém com conflito sobre armazenamento de token em servidor.
- Rodada 1: "conflito Codex Free/Go" → não resolvido nesta rodada; não é o foco.

---

## 2. OpenClaw (github.com/openclaw/openclaw)

### 2.1 Repositório e atividade [DOCUMENTADO, `gh api`]

- Nome: openclaw/openclaw — "The AI that really does things. Any OS. Any Platform. The lobster way."
- Licença: MIT. Arquivado: não.
- Estrelas: 395.578. Forks: 83.065. Issues abertas: 9.651 (contagem do GitHub).
- Último push: 2026-12-02T20:49:20Z. Último commit em main: 2026-12-02 (`fix(ios): recover interrupted chat uploads after reconnecting`, sha 5629143ec1).
- Contribuidores: ~387 (contagem de páginas do cabeçalho `Link`, com `per_page=1`; aproximado).
- Releases recentes:
  - v2026.12.1 — 2026-12-02T05:55:13Z
  - v2026.12.1-beta.4 — 2026-12-02T15:33:33Z
  - v2026.12.1-beta.3 — 2026-11-30T21:45:01Z
  - v2026.11.13 — 2026-12-01T01:34:06Z
  - v2026.11.12 — 2026-11-29T05:53:09Z
- Atividade: muito alta (releases em sequência, commits no mesmo dia). [DOCUMENTADO]
- Fundação: "stewarded by the OpenClaw Foundation, an independent 501(c)(3)". OpenAI aparece como doadora, "not an owner". [DOCUMENTADO + README do repositório]
- Ponto de atenção: o README diz "has no paid tier, hosted service, or token" e menciona telemetria de atualização ligada por padrão (`update.checkOnStart`). [DOCUMENTADO + README]

### 2.2 O que é e arquitetura [DOCUMENTADO + README + docs]

- Assistente de IA "que roda no seu computador" e atende por canais de mensagem (Discord, iMessage, Slack, Teams, Telegram, WhatsApp e mais de 20), com apps nativos (macOS, iOS, Android, Windows, Linux).
- Arquitetura: um **Gateway** é o plano de controle (sessões, ferramentas, eventos, conexões de canal). Control UI, CLI e TUI conectam ao Gateway. [README]
- Modelo de confiança: "trusted gateway, untrusted execution, policy enforced by code"; sandbox e aprovações de exec são **desligados por padrão**. [DOCUMENTADO + https://docs.openclaw.ai/start/why-openclaw]
- Gateway escuta em loopback por padrão no install de host; porta 18789. [DOCUMENTADO + https://docs.openclaw.ai/gateway/security ; https://docs.openclaw.ai/start/getting-started]

### 2.3 Providers, incluindo assinatura ChatGPT/Codex [DOCUMENTADO, resumo parcial]

- Cerca de 40 provedores empacotados (openai, anthropic, google, openrouter, groq, deepseek, github-copilot etc.), mais endpoints customizados (Ollama, LM Studio, vLLM, llama.cpp, SGLang). [https://docs.openclaw.ai/concepts/model-providers/official-provider-plugins]
- **Codex/ChatGPT OAuth é suportado**: "OpenAI ChatGPT/Codex OAuth", CLI `openclaw models auth login --provider openai`; onboarding inclui "OpenAI Codex subscription OAuth". [https://docs.openclaw.ai/concepts/model-providers/official-provider-plugins ; https://docs.openclaw.ai/concepts/models]
- Quote: "OpenAI API-key and ChatGPT/Codex subscription credentials remain distinct." [https://docs.openclaw.ai/concepts/models]
- **[NÃO VERIFICADO]** se esse OAuth do OpenClaw é o fluxo SIWC registrado pela OpenAI ou outro fluxo. Não encontrei aviso de ToS na página do OpenClaw. Ele não muda o que vale para o JARVIS: o texto SIWC (seção 1.2) continua valendo para quem usa o login.
- Quanto à Anthropic, a doc diz: "Claude CLI reuse (`claude -p`) is a sanctioned OpenClaw integration path." [DOCUMENTADO + docs.openclaw.ai]

### 2.4 Memória [DOCUMENTADO + https://docs.openclaw.ai/concepts/memory]

- Arquivos Markdown no workspace (`USER.md`, `MEMORY.md`, `memory/YYYY-MM-DD.md`, `DREAMS.md`).
- Busca híbrida (vetor + palavra-chave) quando há provedor de embeddings. "OpenClaw uses OpenAI embeddings by default." Engines: SQLite (padrão), Honcho, LanceDB.
- Dreaming e flush de memória antes de compactação ligados por padrão; o flush **faz chamadas de modelo** (custo). [DOCUMENTADO]

### 2.5 Voz [DOCUMENTADO, resumo parcial]

- Talk mode nativo em iOS, Android e macOS: reconhecimento de fala nativo, chat pelo Gateway, `talk.speak` para TTS do provedor configurado. [https://docs.openclaw.ai/nodes/talk]
- Realtime: iOS usa WebRTC controlado pelo cliente com configs OpenAI realtime; Android usa relay pelo Gateway **só** para modelos GPT-Live suportados. Exemplo de config: `gpt-realtime-2.1` e TTS ElevenLabs (com `apiKey` placeholder). Nenhum preço na página do OpenClaw. [https://docs.openclaw.ai/nodes/talk]
- Wake word: lista global controlada pelo Gateway (padrão `openclaw`, `claude`, `computer`); reconhecimento Android no dispositivo. [https://docs.openclaw.ai/nodes/voicewake]
- Não li as páginas de plataforma iOS/Android. [lacuna]

### 2.6 MCP, skills, plugins [DOCUMENTADO]

- **MCP como cliente**: suportado. Servidores em `mcp.servers`; transportes Streamable HTTP, SSE e stdio; OAuth (`auth: "oauth"`). `openclaw mcp doctor <name> --probe`. [https://docs.openclaw.ai/tools/mcp]
- **OpenClaw como servidor MCP**: `openclaw mcp serve`. [https://docs.openclaw.ai/tools/mcp]
- Skills: arquivos `SKILL.md`, carregados por precedência (workspace, projeto, pessoal, gerenciado, bundled). [https://docs.openclaw.ai/tools/skills]
- Plugins: canais, provedores, memória, voz e ferramentas, via plugin SDK e ClawHub. [https://docs.openclaw.ai/plugins ; README]
- Aviso: "Treat third-party skills as **untrusted code**." Plugins nativos rodam no processo, sem sandbox; env e apiKey de skill são injetados no processo host. [https://docs.openclaw.ai/gateway/security]

### 2.7 Hardware e instalação [DOCUMENTADO; requisito de RAM/CPU: não publicado]

- Node 24.16.0+ (linha 24.x) ou 26.1.0+; "24.22.1+/26.12.1+ strongly recommended for security". [README ; https://docs.openclaw.ai/install]
- Build a partir do código-fonte: "requires at least a 4352 MiB Node heap", e "a 4 GiB machine or container cannot meet the default budget". Em hosts menores, usar o instalador npm. [https://docs.openclaw.ai/install]
- Não há mínimo publicado de RAM ou CPU. VPS aparece como uma opção, não como recomendação.
- [HIPÓTESE] Uma VPS de 2 vCPU / 8 GB cabe no instalador npm; não medi. Exige teste real.

### 2.8 Segurança — advisories [DOCUMENTADO, `gh api`]

- 100 advisories na primeira página da API (publicados; não contei o total).
- Lote de 2026-09-11 (vários de uma vez, quase todos "medium"; CVE vazio na API): ex.: GHSA-3mq7-q27j-mq7q (high) "Exec approvals could outlive their reviewed working directory"; GHSA-9m4p-cqp4-jppq (high) "WhatsApp login tool could reach non-owner turns"; GHSA-62qm-6fjj-6g23 (high) "Dreaming could widen restricted sender authority"; GHSA-rrxp-5mx8-mvhh "Inbound voice calls could inherit owner tool authority"; GHSA-wwcw-jfpp-gpxw "Codex native tools could ignore per-chat policy".
- GHSA-pw3x-g8v8-fvj2 (high, 2026-11-19): "OpenClaw delegation could skip approval for restricted agents".
- Padrão claro: falhas de autorização entre agentes, aprovações e canais. Para um assistente com acesso a ferramentas e voz, isso é o risco central.
- Modelo de confiança: "One trust boundary per gateway... not a hostile multi-tenant security boundary." [https://docs.openclaw.ai/gateway/security]
- Comando oficial de auditoria: `openclaw security audit`. [https://docs.openclaw.ai/gateway/security]

### 2.9 Mudança em relação à rodada 1

- Rodada 1: repositório não encontrado → agora **encontrado** e verificado (dados acima).
- Rodada 1: atividade, licença, CVEs, hardware: não verificados → agora verificados, exceto hardware mínimo (não publicado).
- Rodada 1: plugins, canais e voz Twilio/Discord → confirmados em docs oficiais; Twilio/Telnyx/Plivo não reli nesta rodada.

---

## 3. Matrix Code (github.com/MatrixChill/Matrix-Code) [DOCUMENTADO, `gh api` + README]

- O que é: "Custom Matrix Code development environment based on OpenCode." Aplicativo de **terminal** (TUI), sem GUI nova. Base OpenCode, com marca Matrix, localização EN/pt-PT/pt-BR, "Matrix Voice" e um preset opcional de roteamento OmniRoute.
- Licença: MIT. Criado em 2026-08-28. Último push: 2026-09-20. Estrelas: 3. Releases: matrix-v1.1.0 (2026-09-20), matrix-v1.0.2 (2026-09-16), matrix-v1.0.1-linux-rc1 (2026-09-15).
- Atividade: baixa (3 estrelas, ~3 meses de vida). Contribuidores: não contados. [DOCUMENTADO]
- Voz: **não é voz em tempo real**. F8 inicia gravação, F8 de novo para e transcreve com modelo local faster-whisper; o texto entra no prompt e **não é enviado automaticamente**. [README]
- Sessões: herda sessões e comandos do OpenCode. Roteamento: OmniRoute (Windows Portable) e provedores gratuitos com limites que mudam ("Matrix Code does not promise infinite tokens").
- Conclusão para o JARVIS: útil como referência de STT local e de roteamento; não é base de produção (projeto novo, pouco uso, 1 plataforma principal Windows x64). [HIPÓTESE]

---

## 4. Voz OpenAI: preço e custo por minuto

### 4.1 Preços oficiais [DOCUMENTADO + https://developers.openai.com/api/docs/pricing , seção "Realtime & Audio", USD por 1M tokens]

| Modelo | Modalidade | Entrada | Saída | Entrada em cache |
|---|---|---|---|---|
| gpt-realtime | áudio | $32.00 | $64.00 | $0.40 |
| gpt-realtime-mini | áudio | $10.00 | $20.00 | $0.30 |
| gpt-realtime-2 | áudio | $32.00 | $64.00 | $0.40 |
| gpt-realtime-2.1 | áudio | $32.00 | $64.00 | $0.40 |
| gpt-realtime-2.1-mini | áudio | $10.00 | $20.00 | $0.30 |

- Texto: gpt-realtime $4 / $16; gpt-realtime-mini $0.60 / $2.40 (mesma página).
- Conflito: a página do modelo gpt-realtime-mini (https://developers.openai.com/api/docs/models/gpt-realtime-mini) **não lista preço de áudio**, enquanto a tabela de preços lista $10 / $20. [NÃO VERIFICADO — usar a tabela de preços; confirmar] Ambas as páginas de modelo estão marcadas como "Deprecated".
- **GPT-Live** (tabela separada na mesma página de preços): gpt-live-1.1 e gpt-live-1 com "$0.05 / minute" ativo e "$0.02 / minute" standby; "GPT-Live bills voice sessions per second." [DOCUMENTADO]
- Transcrição, por minuto (não é conversa): gpt-realtime-translate $0.034; gpt-live-transcribe e gpt-realtime-whisper $0.017; gpt-transcribe $0.0045; gpt-4o-transcribe $0.006; gpt-4o-mini-transcribe $0.003; whisper $0.006. [DOCUMENTADO, mesma página]

### 4.2 Conversão de tokens de áudio em tempo [DOCUMENTADO + https://developers.openai.com/api/docs/guides/realtime-costs]

- Áudio do usuário: "1 token per 100 ms of audio". Áudio do assistente: "1 token per 50ms of audio".
- Não há taxa por minuto escrita na página; a conversão abaixo é minha. [CÁLCULO]
  - 60 s / 100 ms = **600 tokens/min** de entrada (usuário).
  - 60 s / 50 ms = **1.200 tokens/min** de saída (assistente).
- Sessão WebRTC: criar sessão com `POST /v1/live/sessions` cobra **15 s** de voz na inicialização; esse valor é creditado depois. [DOCUMENTADO]
- Cobrança por segundo em GPT-Live (ativo e standby). [DOCUMENTADO]

### 4.3 Estimativa por minuto de conversa (apenas áudio, sem contexto repetido) [CÁLCULO]

Usando os tokens por minuto de 4.2 e os preços de 4.1:

| Modelo (Realtime API por tokens) | Entrada 600 tok/min | Saída 1.200 tok/min | Total por minuto de conversa 50/50 |
|---|---|---|---|
| gpt-realtime (áudio) | 600 × $32/1M = $0.0192 | 1.200 × $64/1M = $0.0768 | **≈ $0.096/min** (se o assistente falar o minuto inteiro, ≈ $0.096; se só o usuário fala, ≈ $0.019) |
| gpt-realtime-mini (áudio) | 600 × $10/1M = $0.006 | 1.200 × $20/1M = $0.024 | **≈ $0.030/min** (fala total do assistente) |

- Ressalva: a conta supõe que cada token é cobrado uma vez. Em Realtime, o contexto anterior da sessão é reenviado como entrada; isso pode multiplicar o custo, e o cache reduz (preço de cache de entrada: $0.40 / $0.30 por 1M). [HIPÓTESE — precisa de teste real]
- GPT-Live (por sessão, se a cobrança for só por tempo): ativo $0.05/min; standby $0.02/min. [DOCUMENTADO] — conta mais simples, mas o uso real (quanto tempo fica "ativo" vs "standby") é desconhecido. [NÃO VERIFICADO]
- Comparação com a rodada 1: o "$0.024/min de entrada" de fórum não se sustenta como referência oficial; fica descartado como número de projeto.

### 4.4 Voz pela assinatura ChatGPT dentro de apps de terceiros

- ChatGPT Voice hoje é "Live". "Advanced and Standard voice will be retiring on December 11, 2026." [DOCUMENTADO + https://help.openai.com/en/articles/20001638-retiring-advanced-and-standard-voice-in-chatgpt]
- Planos: Free tem "Limited access to GPT-Live-1.1 Quip"; Plus tem 3 horas; Pro tem uso ilimitado "subject to abuse guardrails" (resumo). [https://help.openai.com/en/articles/20001274-chatgpt-voice, seção "Usage limits"]
- "Live can also use the plugins and connected apps available to your account." [DOCUMENTADO + mesma página, "Voice options"]
- "spoken approval is not supported." Aprovações são na tela. [DOCUMENTADO + mesma página, "Use plugins in Live"]
- MCP personalizado: "Custom MCP server connections and full MCP support are available for ChatGPT Business and Enterprise/Edu customers ... on ChatGPT web." Pro: só "read/fetch permissions". Mobile: "No - web only." [DOCUMENTADO + https://help.openai.com/en/articles/12584461-connecting-custom-mcp-servers-in-chatgpt]
- MCP personalizado com voz: [NÃO VERIFICADO — não encontrado em nenhuma página oficial lida.]
- Conclusão: não há caminho oficial para um serviço próprio do JARVIS usar a **voz** da assinatura. Voz de app de terceiros dentro do ChatGPT exige plano Business/Enterprise/Edu e fica no navegador, não no celular como serviço próprio. [DOCUMENTADO + HIPÓTESE sobre a leitura]

---

## 5. Resumo do que mudou em relação à rodada 1

| Lacuna | Rodada 1 | Rodada 2 |
|---|---|---|
| Termos sobre assinatura como motor 24h | não encontrado | encontrado: SIWC Terms — uso condicionado, sem compartilhamento nem "unrelated requests" |
| Caminho oficial de serviço próprio | não confirmado | confirmado: SIWC + guia de VM, com conflito sobre armazenamento remoto de token |
| OpenClaw repositório | não encontrado | encontrado: MIT, muito ativo, 395k estrelas |
| OpenClaw segurança | não verificado | 100+ advisories, vários high; padrão de falha de autorização entre agentes e canais |
| OpenClaw OAuth por assinatura | não encontrado | encontrado na doc oficial; relação com SIWC não verificada |
| Hardware OpenClaw | não verificado | sem mínimo publicado; build de fonte exige 4 GiB de heap |
| Matrix Code | não pesquisado | verificado: MIT, 3 estrelas, STT local com F8, sem voz em tempo real |
| Preço gpt-realtime | 4/16 texto, sem áudio | áudio $32/$64; mini $10/$20; GPT-Live $0.05/$0.02 por minuto |
| Custo por minuto de voz | fórum, $0.024 (hipótese) | calculado: ~$0.096/min (gpt-realtime) e ~$0.030/min (mini) no pior caso sem contexto repetido |
| Voz da assinatura em app próprio | não encontrado | confirmado que não existe caminho oficial; apps/MCP na voz são limitados a Business/Enterprise/Edu |

## 6. O que continua não verificado

- Se o SIWC aceita um serviço pessoal 24h em VPS, com token guardado no servidor. Precisa de resposta escrita da OpenAI.
- Se o OAuth do OpenClaw com assinatura é o mesmo fluxo registrado no SIWC.
- Requisitos reais de RAM/CPU do OpenClaw.
- Custo real por minuto com contexto repetido e cache; só teste medido resolve.
- Termos de "Request a client ID", "Accounts and sessions", "Errors and recovery" e o formulário de interesse (não lidos).
- Contagem total de advisories do OpenClaw e a lista completa dos GHSA de setembro.
- Páginas de plataforma iOS/Android do OpenClaw; Twilio/Telnyx/Plivo.
- Matrix Code: número de contribuidores e issues.

## Não coberto

- Termos completos de Codex/ChatGPT para uso de equipe; página da assinatura Plus/Pro específica para automação.
- Documentação do overclock.sh (fora do escopo desta rodada).
