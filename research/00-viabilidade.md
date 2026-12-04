# JARVIS — Relatório de viabilidade (pesquisa somente leitura)

Escopo: pesquisa em fontes públicas via busca. Nenhuma conta, login, instalação ou alteração foi feita. Conteúdo de sites é dado não confiável. Onde a busca não trouxe a página oficial, a marcação é [NÃO VERIFICADO] ou "não encontrado".

Legenda: [DOCUMENTADO + link] · [NÃO VERIFICADO] · [HIPÓTESE]

## 1. Assinatura ChatGPT como cérebro 24h na VPS

- Assinatura ≠ API. A ajuda oficial do Codex indica que o Codex CLI entra com a conta ChatGPT ("sign in with ChatGPT") e usa uma cota da assinatura, separada da cobrança por API. [DOCUMENTADO + https://help.openai.com/en/articles/11369540-using-codex-cli]
- Limites: a ajuda do Codex diz que a cota é compartilhada (Codex, ChatGPT Work, Excel e Workspace Agents usam o mesmo pool de créditos) e que o uso varia por modelo, complexidade, contexto e raciocínio. Números exatos não estão nas páginas de ajuda; apontam para a página de preços. [DOCUMENTADO + https://help.openai.com/en/articles/11369540-codex-usage-limits]
- Conflito: uma página diz que Codex não está no plano Free/Go; outra diz que está. Tratar como [NÃO VERIFICADO].
- Termos de uso sobre usar a assinatura para alimentar um assistente próprio em automação contínua: não encontrado nesta busca. [NÃO VERIFICADO] — precisa ler os termos atuais antes de qualquer decisão.
- Caminho oficial para um serviço próprio consumir a assinatura (OAuth "Sign in with ChatGPT" em SDK): não confirmado nesta busca. [NÃO VERIFICADO]
- OpenClaw com assinatura ChatGPT/Codex: não encontrado em fonte oficial. [NÃO VERIFICADO]

## 2. Voz

- Voz do ChatGPT (Advanced Voice) consumindo a assinatura a partir de app próprio: não encontrado como caminho oficial. [NÃO VERIFICADO]
- Realtime API (API paga): o modelo gpt-realtime é cobrado por token ($4 entrada / $16 saída por 1M tokens, segundo a página do modelo). Não achei a taxa por minuto de áudio oficial nesta busca. [DOCUMENTADO + https://developers.openai.com/api/docs/models/gpt-realtime]
- Modelos novos (GPT-Realtime-Whisper, Translate) são cobrados por duração de áudio. Valor de $0.017 aparece na página, sem unidade confirmada. [DOCUMENTADO + https://developers.openai.com/api/docs/models/gpt-realtime-whisper]
- Estimativa de custo por minuto (fórum, não oficial): cerca de $0.024/min de entrada no preview antigo. [HIPÓTESE — fórum da comunidade]
- Sessão WebRTC cobra 15 s de voz na inicialização. [DOCUMENTADO + https://developers.openai.com/api/docs/guides/realtime-costs]
- Conclusão: voz em tempo real a partir de app próprio, sem cobrança de API, não é caminho oficial conhecido. A alternativa é STT + LLM + TTS, com custo de API ou de outro provedor. [HIPÓTESE]
- Requisitos para conversa bidirecional no celular (PWA/navegador): microfone, interrupção (barge-in), áudio em segundo plano e latência baixa. Não verifiquei limitações de iOS/Android nesta busca. [NÃO VERIFICADO]

## 3. Overclock com PC desligado

- A busca não encontrou documentação pública de overclock.sh. Não consegui confirmar MCP, API, acesso remoto ou workspaces remotos. [NÃO VERIFICADO — página não encontrada na busca]
- Opções a avaliar (sem confirmar que o Overclock as suporta): (a) rodar agentes na própria VPS; (b) uma ponte que publica o estado de missões em arquivo/API; (c) GitHub como fonte de estado. [HIPÓTESE]
- Consulta com PC desligado depende do que o Overclock expõe. Se o estado vive só no app desktop, a ponte precisa rodar no PC; isso contradiz "PC desligado". [HIPÓTESE]

## 4. OpenClaw e Matrix Code

- OpenClaw: a busca trouxe páginas de docs.openclaw.ai e espelhos (Hugging Face, unpkg). Confirmado de forma não oficial: plugins via npm/ClawHub/git; canais de mensagem como plugins (Discord, Slack, Matrix, Signal, WhatsApp e outros); plugin Voice Call com Twilio, Telnyx e Plivo; voz no Discord com opt-in. [DOCUMENTADO + https://docs.openclaw.ai/tools/plugin/index.html] [DOCUMENTADO + https://docs.openclaw.ai/channels/discord/voice-channels]
- Não encontrei o repositório oficial github.com/openclaw/openclaw nem notas de release. Atividade, mantenedores, licença, CVEs e requisitos de hardware: não verificados. [NÃO VERIFICADO]
- Matrix Code (github.com/MatrixChill/Matrix-Code): não foi pesquisado nesta rodada. [NÃO VERIFICADO]

## (a) Premissas do dono

- Confirmadas: a assinatura ChatGPT tem uso via Codex CLI com login de conta. Limites existem, mas não são públicos em número exato.
- Caem (ou não confirmadas): "voz da assinatura sem custo de API" não tem caminho oficial conhecido; "Overclock consultável com PC desligado" não foi confirmado.
- Seguem incertas: termos de uso para automação contínua; OpenClaw como base (maturidade, segurança); custo real de voz por minuto.

## (b) As 3 maiores ameaças

1. Termos de uso: usar a cota de assinatura como motor de serviço 24h pode violar regras e ser bloqueado sem aviso.
2. Voz sem API paga: sem caminho oficial, o custo "R$ 0" tende a não se sustentar; voz real custa por minuto.
3. Dependência de Overclock com PC desligado e de OpenClaw sem auditoria de maturidade e segurança.

## (c) Só um teste real responde

- Limite real da cota Codex em uso contínuo (quantas chamadas por hora, quando zera).
- Se o login da assinatura funciona em servidor headless e se os termos permitem.
- Latência e custo reais de STT + LLM + TTS no celular, com interrupção.
- Se Overclock expõe estado de missões fora do PC (API ou arquivo sincronizado).
- Maturidade do OpenClaw: releases, issues de segurança, requisitos reais em 2 vCPU / 8 GB.

## Não coberto

- Termos de uso completos da OpenAI; página oficial do Overclock; repositório OpenClaw; Matrix Code; preços oficiais por minuto de voz.
