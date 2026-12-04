# JARVIS — Verificação: voz GPT-Live (`gpt-live-1.1-codex`) pela assinatura ChatGPT

Data: 2026-12-02. Escopo somente leitura. Nada foi instalado, nenhum login feito, nenhuma credencial usada, nada alterado no projeto além deste arquivo.

Método:
- Repositório `openclaw/openclaw` lido por `gh api` (só GET) no commit `7939428fb38b16bd982208632de51b2ee5fa1989`: `docs/nodes/talk.md`, `docs/providers/openai/voice-and-speech.md`, `extensions/openai/*.ts`. Trechos citados são literais do arquivo.
- Páginas públicas (`docs.openclaw.ai`, `developers.openai.com`, `help.openai.com`) lidas por agente de leitura web. Como essas fontes não estão na lista pré-aprovada, as citações foram limitadas a 125 caracteres e vêm marcadas como "via agente de leitura". Conferir manualmente antes de depender de um número.
- Pesquisa anterior (`research/01-lacunas-openai-openclaw.md`, seções 1.1, 2.5, 4) lida antes; não repetida, só confirmada onde o ponto da afirmação depende dela.

Legenda: **[DOCUMENTADO + fonte + trecho]** · **[CÓDIGO + arquivo:linha]** · **[NÃO VERIFICADO]** · **[HIPÓTESE]**

---

## Veredito: PARCIAL

- **Confirmado (documentado pelo OpenClaw, com código):** o nome `gpt-live-1.1-codex` existe; ele é selecionado em `talk.realtime.model`; usa login ChatGPT (OAuth); não cai para chave de API; a conexão usa WebRTC controlado pelo Gateway.
- **Não confirmado pela OpenAI:** o nome `gpt-live-1.1-codex` não aparece em nenhuma página oficial lida. A OpenAI usa o nome `gpt-live-1.1` na API, cobrado por minuto com chave de projeto. Nenhuma página oficial diz que voz de terceiros usa a cota da assinatura.
- **Não provado em aparelho:** o próprio OpenClaw marca áudio em tempo real com assinatura como "verificação pendente" no iOS, Android e Apple Watch.

Resposta curta à afirmação do dono: a parte "o OpenClaw documenta o modelo e o login por assinatura, sem fallback para chave de API" está **confirmada**. A parte "voz em tempo real pela cota da assinatura, sem cobrança de API" **não está confirmada**: é o que só um teste real pode resolver.

---

## 1. Afirmação, parte por parte

| Parte da afirmação | Status | Base |
|---|---|---|
| OpenClaw documenta `gpt-live-1.1-codex` no Talk Mode | **CONFIRMADO** | talk.md:139-141; voice-and-speech (via agente) |
| Autenticado por OAuth da conta ChatGPT | **CONFIRMADO** | talk.md:141; voice-and-speech:335, 339 |
| Comando `openclaw models auth login --provider openai` | **CONFIRMADO** (comando citado para o perfil OAuth em geral) | voice-and-speech:335 |
| `talk.realtime.model = gpt-live-1.1-codex` | **CONFIRMADO** | talk.md:139-140 |
| Áudio bidirecional por WebRTC | **CONFIRMADO** para a rota Codex (WebRTC controlado pelo Gateway); "bidirecional" é a natureza do WebRTC, não um termo literal | talk.md:136; voice-and-speech:341-342 |
| SEM fallback para chave de API | **CONFIRMADO só para `gpt-live-1.1-codex`**. Para `gpt-live-1-codex` (sem "1.1") existe fallback para chave de API | talk.md:141 e talk.md:133 (ver seção 5) |
| Voz em tempo real pela cota da ASSINATURA | **NÃO VERIFICADO** na OpenAI. OpenClaw descreve o login como "ChatGPT subscription", mas não diz quem paga nem qual cota | ver seções 3 e 4 |
| Sem cobrança de API | **NÃO VERIFICADO**. Sem prova oficial; ver seção 3 | — |

---

## 2. OpenClaw: o que a documentação e o código dizem

### 2.1 Docs (repositório, commit 7939428)

- **[DOCUMENTADO + docs/nodes/talk.md:139-141]** "To request GPT-Live-1.1 on the Codex route, select `gpt-live-1.1-codex` in **Settings → Talk** or set `talk.realtime.model` to that value. This selector requires ChatGPT sign-in and does not fall back to a Platform API key."
- **[DOCUMENTADO + docs/providers/openai/voice-and-speech.md:338-340]** "Select `gpt-live-1.1-codex` to request GPT-Live 1.1. It uses the same Codex WebRTC route and voices, but requires ChatGPT sign-in. It does not fall back to a Platform API key."
- **[DOCUMENTADO + talk.md:130-137]** "The public API requires a Platform key; the Codex route prefers an OpenClaw ChatGPT OAuth profile and falls back to Platform API-key authentication." (rota `gpt-live-1-codex`, sem o ".1")
- **[DOCUMENTADO + voice-and-speech.md:335-336]** "Create the OAuth profile with `openclaw models auth login --provider openai`."
- **[DOCUMENTADO + talk.md:149]** "Runtime bounds: 8 concurrent sessions per Gateway and a 30-minute session TTL."
- **[DOCUMENTADO + voice-and-speech.md:70]** "OAuth support does not imply included or unlimited transcription." (sobre transcrição, mas mostra que o próprio OpenClaw não promete cota incluída)

### 2.2 Plataformas (talk.md tabela, linhas 168-180)

- iOS client-owned Talk: "Implemented; GPT-Live device live verification pending" — [DOCUMENTADO]
- Apple Watch standalone: "Gateway-controlled WebRTC implemented; physical Watch verification pending" — [DOCUMENTADO]
- Android realtime: "Gateway-advertised released routes use relay; Android live audio verification pending" — [DOCUMENTADO]
- talk.md:16: "Subscription-authenticated Android live audio verification remains pending." — [DOCUMENTADO]
- voice-and-speech: "Android's client-side gate stays closed until the Gateway relay path has live proof from an Android device." — [DOCUMENTADO, via agente de leitura]
- macOS: a página não lista GPT-Live para macOS. [NÃO VERIFICADO]
- Web/PWA: "Browser Talk" é WebRTC no navegador com controle do Gateway (talk.md, tabela). Para `gpt-live-1-codex` a rota é "Codex route: OAuth-first" — [DOCUMENTADO]. Para o `1.1-codex` não há linha específica.

### 2.3 Gateway e VPS

- O caminho de voz passa sempre pelo **Gateway** do OpenClaw: "Gateway-owned WebRTC" (talk.md:135-136), "Gateway broker" (voice-and-speech), "Both credential types stay in the Gateway." — [DOCUMENTADO]
- Se o Gateway roda em VPS ou no celular: **NÃO VERIFICADO**. As páginas não dizem. Só dizem que os apps móveis conectam ao "connected Gateway". [DOCUMENTADO, por ausência]
- Planos ChatGPT exigidos: **NÃO VERIFICADO**. A página do OpenClaw não cita Plus, Pro, Business, plano ou cobrança. A única exigência escrita é "requires ChatGPT sign-in".

### 2.4 Código (`extensions/openai/`)

- **[CÓDIGO + realtime-quicksilver.ts:8]** `const OPENAI_GPT_LIVE_OAUTH_ONLY_MODEL = "gpt-live-1.1-codex";` e lista de modelos Codex: `gpt-live-1-codex` e `gpt-live-1.1-codex`.
- **[CÓDIGO + realtime-quicksilver.ts:24-28]** `requiresOpenAIGptLiveSubscriptionAuth(model)` devolve verdadeiro só para `gpt-live-1.1-codex`. Este é o ponto que desliga o fallback.
- **[CÓDIGO + realtime-voice-provider-factory.ts:236-238]** Se `gpt-live-1.1-codex` cai em rota de voz direta (sem Gateway relay), o código lança erro: "gpt-live-1.1-codex requires the ChatGPT voice route in Talk or a Gateway relay". Ou seja, o modelo só roda pelo caminho do Gateway.
- **[CÓDIGO + realtime-quicksilver-redaction.ts:9]** Mensagem de erro: "gpt-live-1.1-codex requires ChatGPT sign-in. Connect a ChatGPT account in OpenClaw or select a different voice model. A Platform API key cannot be used for this model."
- **[CÓDIGO + realtime-quicksilver-wire.ts:27-29]** Duas URLs de criação de chamada:
  - `https://api.openai.com/v1/live` (rota pública, com chave de API);
  - `https://chatgpt.com/backend-api/codex/realtime/calls?intent=quicksilver&architecture=avas` (rota por assinatura, OAuth).
- **[CÓDIGO + realtime-quicksilver-wire.ts:411-441]** Na rota OAuth, a criação de chamada é um POST JSON para a URL do `chatgpt.com`. Cabeçalhos: `Authorization: Bearer <token OAuth>` e `chatgpt-account-id`. O comentário diz: "ChatGPT call creation uses Codex's backend JSON contract; Platform uses multipart."
- **[CÓDIGO + realtime-quicksilver-wire.ts:507]** O sideband (canal de controle) fica em `wss://api.openai.com/v1/live/<callId>`, mesmo na rota OAuth. Como o sideband é autenticado: **NÃO VERIFICADO**.
- **Achado:** a rota por assinatura usa um endpoint `chatgpt.com/backend-api/codex/...` que **não aparece em nenhuma documentação oficial da OpenAI lida** (seção 3). É uma rota interna do Codex, usada pelo OpenClaw. [HIPÓTESE: OpenAI não a documenta para terceiros]
- Ocorrências exatas de `gpt-live-1.1-codex` no código: 9 resultados na busca de código do GitHub, todos no próprio openclaw. [DOCUMENTADO, `gh api search/code`]

---

## 3. Lado OpenAI

### 3.1 O nome `gpt-live-1.1-codex` em documentação oficial

- **Não aparece** em `developers.openai.com/api/docs/guides/live`, `developers.openai.com/api/docs/pricing`, `developers.openai.com/siwc/token-sharing-open-source`, `.../preview-limitations`, nem em `help.openai.com/.../20001274-chatgpt-voice`. [DOCUMENTADO, via agente de leitura; "gpt-live-1-codex" também não aparece]
- O nome que a OpenAI usa na API é **`gpt-live-1.1`**:
  - "Set the session model to gpt-live-1.1" — [DOCUMENTADO, developers.openai.com/api/docs/guides/live, via agente]
  - "gpt-live-1.1 | $0.05 / minute | $0.02 / minute" — [DOCUMENTADO, developers.openai.com/api/docs/pricing, via agente]
  - "GPT-Live bills voice sessions per second." — [DOCUMENTADO, mesma página]
  - "GPT-Live bills voice sessions by duration and charges separately for backend model and tool usage." — [DOCUMENTADO, guia Live, via agente]
  - "a trusted server with an OpenAI project API key. Keep the key on the server." — [DOCUMENTADO, guia Live, via agente]

### 3.2 O que a OpenAI diz sobre voz no plano ChatGPT

- "Live is powered by GPT-Live-1.1 and GPT-Live-1.1 Quip, depending on your plan." — [DOCUMENTADO, help.openai.com/en/articles/20001274-chatgpt-voice, via agente]
- Tabela de uso (via agente, texto literal):
  - "Plus | 3 hours with GPT-Live-1.1" — [DOCUMENTADO]
  - "Pro ($200/month) | Unlimited GPT-Live-1.1*" — [DOCUMENTADO; o asterisco e as condições não foram lidos]
  - "Enterprise on usage-based USD pricing | $0.05 per minute" — [DOCUMENTADO]
- Isso são cotas do **app ChatGPT** (consumo próprio), não de um app de terceiro. [DOCUMENTADO por leitura; a ausência de regra para terceiros é [NÃO VERIFICADO]]
- "Live does not support video or screen sharing." — [DOCUMENTADO, mesma página]
- "spoken approval is not supported." — [DOCUMENTADO, mesma página]
- Free: a pesquisa 01 dizia "Limited access to GPT-Live-1.1 Quip". **Não reverificado nesta rodada.**
- Aposentadoria: "Both Advanced and Standard voice are retiring on December 11, 2026." — [DOCUMENTADO, mesma página]

### 3.3 Documentação de plano para apps de terceiros

- Nenhuma página oficial lida diz que voz GPT-Live de app de terceiro é coberta pela assinatura. [NÃO VERIFICADO — ausência em todas as páginas lidas]
- "ChatGPT plan usage is an optional capability within Sign in with ChatGPT." — [DOCUMENTADO, developers.openai.com/siwc/token-sharing-open-source, via agente]
- "If you're interested in offering it in a paid or remotely hosted app, complete the interest form." — [DOCUMENTADO, mesma página]

---

## 4. Contradição com a limitação "SIWC sem entrada de áudio"

- **[DOCUMENTADO + developers.openai.com/siwc/token-sharing-open-source/preview-limitations, via agente]** "Audio/video input, the Files upload API, and the transcription API are not supported by this flow."
- Pela pesquisa 01 (seção 1.1), o SIWC documentado usa `/v1/responses`. Ele não usa o endpoint de voz.
- O OpenClaw usa **outro** caminho para voz por assinatura (`chatgpt.com/backend-api/codex/realtime/calls`, seção 2.4). Esse caminho não é o SIWC documentado.
- **Leitura:** não há contradição de texto direto, porque são caminhos diferentes. Mas a OpenAI documenta que o caminho de assinatura para terceiros **não tem áudio**, e o OpenClaw usa um caminho de áudio por assinatura que a OpenAI não documenta. [HIPÓTESE: a rota de áudio é uso interno do Codex e pode não ser permitida para terceiros]
- Condições de uso do SIWC (pesquisa 01, seção 1.2) continuam valendo para quem usa esse login: uso só do dono, sem "unrelated requests", sem compartilhamento, armazenamento local do token. [DOCUMENTADO na pesquisa 01]

---

## 5. Pontos que a afirmação original não diz (e que mudam a leitura)

1. **Dois modelos, duas regras.** `gpt-live-1-codex` (sem ".1") tem fallback para chave de API. Só `gpt-live-1.1-codex` é "sem fallback". [DOCUMENTADO talk.md:130-141]
2. **Sessão limitada.** "a 30-minute session TTL" e "8 concurrent sessions per Gateway" [DOCUMENTADO talk.md:149]. Para o JARVIS "24h": a voz não é contínua por padrão. Não há reconexão automática: "An unexpected GPT-Live connection loss also ends the call with an error; automatic reconnection is not supported." [DOCUMENTADO, talk-realtime-sessions, via agente]
3. **"Sem cobrança de API" não é o mesmo que "cota ilimitada".** O OpenClaw diz que OAuth "does not imply included or unlimited" (voice-and-speech:70, sobre transcrição). [DOCUMENTADO]
4. **Verificação de aparelho pendente.** iOS, Android e Watch ainda não têm prova de áudio ao vivo com assinatura. [DOCUMENTADO talk.md:16, 174-175]
5. **Gateway obrigatório.** O caminho sempre passa pelo Gateway do OpenClaw, que guarda o token OAuth. Isso conflita com a regra do SIWC de armazenamento local (pesquisa 01, 1.2). [DOCUMENTADO + HIPÓTESE sobre o conflito]

---

## 6. O que só um teste real resolve

Um teste com conta própria, sem chave de API, cobrindo:

1. **Cobrança:** antes e depois de 10 min de conversa, checar (a) o painel de uso do ChatGPT (cota Plus de 3 h), (b) o painel de API (zero cobrança esperada). Resultado esperado se a afirmação for verdadeira: consumo só no painel do ChatGPT.
2. **Plano mínimo:** testar Plus e Pro (e Free, se a conta permitir). Registrar se a sessão abre e o erro exato se não abrir.
3. **Limite de sessão:** medir o corte dos 30 min e o erro devolvido. Testar se reabrir funciona sem reinstalar.
4. **Dispositivo:** conectar iPhone e Android a um Gateway em PC e em VPS; registrar latência e se o áudio sai nos dois sentidos.
5. **Token:** medir o tempo até expirar o OAuth e se o refresh acontece sem intervenção.
6. **Termos:** pedir confirmação escrita à OpenAI sobre uso de `chatgpt.com/backend-api/codex/realtime` por um serviço pessoal 24h.

Sem esses seis pontos, nenhuma parte de "sem cobrança de API" e "24h" pode ser tratada como fato.

---

## 7. Não verificado / não coberto

- Conteúdo do asterisco em "Pro: Unlimited GPT-Live-1.1*" e os "abuse guardrails".
- Limites reais de minutos por plano para o caminho OAuth do OpenClaw.
- Como o sideband `wss://api.openai.com/v1/live/<callId>` é autenticado na rota OAuth.
- Se o modelo `gpt-live-1.1-codex` é enviado como campo de sessão no corpo da chamada (vi que o modelo entra na sessão, mas não rastreei o campo exato).
- Requisitos de RAM/CPU do Gateway e se roda no celular.
- Páginas não lidas: "Accounts and sessions", "Errors and recovery" e o formulário de interesse do SIWC.
- Preço de standby e de sessão de voz do OAuth: não há número oficial para o caminho por assinatura.
- macOS e Web/PWA para GPT-Live: não listados nas páginas lidas.
