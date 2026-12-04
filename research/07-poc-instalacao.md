# PoC OpenClaw na VPS — 2026-12-03
OpenClaw 2026.12.1 instalado em `/opt/jarvis`, com imagem Docker de versão fixa.
Contêiner UID 1001 sem privilégios, limite de 2 GiB/1 CPU, sem `docker.sock`.
Gateway publicado somente em `127.0.0.1:18789`; firewall e outros serviços não foram alterados.
Login ChatGPT por código de dispositivo terminou com sucesso; 1 perfil OpenAI OAuth e 0 chaves de API.
Modelo padrão `openai/gpt-6.2-sol` respondeu por texto: `OK-JARVIS`.
`talk.realtime.model` está em `gpt-live-1.1-codex`; a voz ainda não foi testada.
Como modelo de chat comum, GPT-Live retorna: `Unknown model: openai/gpt-live-1.1-codex.`
O agente principal conversa no contêiner; sandbox interno em `non-main`, execução e escrita por ferramentas negadas.

## Resultado do teste de voz (2026-12-03)
- Login da conta ChatGPT do workspace 3 feito pelo dono por código de dispositivo, autenticado por OAuth da assinatura, sem chave de API (custo de API R$ 0).
- OpenClaw 2026.12.1 em contêiner isolado na VPS: usuário não-root, limites de 2 GiB/1 CPU, Gateway só em loopback (`127.0.0.1:18789`), auth por token.
- Conversa por texto respondeu `OK-JARVIS`.
- Acesso à tela de voz feito do PC do dono por túnel SSH (porta 18789), com auth por token do gateway.
- Voz bidirecional: o dono falou pelo navegador e o JARVIS respondeu falando.
- Observação: `gpt-live-1.1-codex` como modelo de chat comum dá `Unknown model`; a voz só funciona pelo Talk/WebRTC, não como chat.
- Ainda não testados: corte de 30 min, renovação de token em 48 h, uso pelo iPhone em rede móvel.

## Acesso HTTPS para iPhone (2026-12-03)
- Gateway acessível em `https://<DOMINIO-JARVIS>`, com autenticação por token preservada.
- `/` e `/chat` responderam HTTP 200 com TLS válido; WebSocket respondeu 101 em `wss://<DOMINIO-JARVIS>`.
- O bloco de `fatura-lab.duckdns.org` voltou ao laboratório (`127.0.0.1:8080` e `/files/*`); com o serviço parado, respondeu HTTP 502.
- Pareamento do app iOS por código temporário do `openclaw qr`; conexão real pelo iPhone em rede móvel ainda precisa de teste.

## Acesso pelo iPhone (2026-12-03)
- Validado pelo dono: app OpenClaw instalado no iPhone (iOS 26.6.1), só o app. Conexão em modo remoto, com o host público HTTPS provisório do dom?nio provis?rio, porta 443, criptografia ligada e token do Gateway. O aparelho foi aprovado manualmente no Gateway.
- Voz: o dono falou pelo 4G e o JARVIS respondeu. Fica assim provisoriamente cumprido o teste de rede móvel pendente acima.
- Lições do setup:
  - O app tentou primeiro um IP interno do contêiner no modo "Home Network". É preciso escolher modo remoto, host público, porta 443 e criptografia.
  - O pedido de aprovação do aparelho é renovado a cada poucos segundos. O comando de aprovação precisa apontar para o Gateway local: `--url ws://127.0.0.1:18789 --token <token do Gateway>`. O token real não fica registrado aqui.
- Pendentes: domínio definitivo próprio; rotacionar o token do Gateway (ele foi exibido no chat durante o setup); corte de 30 min e renovação de login em 48 h; segundo plano e tela bloqueada.
- Decisão registrada em `planning/DECISIONS.md` como D-24.
