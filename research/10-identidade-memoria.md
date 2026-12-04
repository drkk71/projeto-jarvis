# Identidade e memória do JARVIS — 2026-12-03
- Fontes portáteis em `/opt/jarvis/identity/`; cópias de `SOUL.md`, `IDENTITY.md`, `USER.md` e `AGENTS.md` no workspace principal. Backup anterior em `/opt/jarvis/backups/identity-memory-20261203T134526Z/`.
- JARVIS fala PT-BR, chama o dono de Drk, responde curto para voz e opera em autonomia nível 1. Execução e ações externas seguem negadas; só `memory/` é gravável pelo agente.
- Memória Markdown com busca local por palavras (`provider: none`, FTS); transcrições fora do índice; dreaming automático desligado. Sandbox interno desativado porque faltava Docker dentro do contêiner, mantendo as restrições de ferramentas e do contêiner.
- Teste identidade: “Sou o JARVIS, seu assistente pessoal de IA, Drk. Tô aqui pra conversar, tirar dúvidas e te ajudar a organizar ideias.”
- Teste memória após reinício e sessão nova: “Drk, seu café favorito é espresso duplo.”
- Teste esquecimento: “Pronto, Drk. Apaguei essa lembrança e confirmei que ela não aparece mais na busca da memória.” Nova sessão: “Não sei, Drk. Consultei minha memória e não encontrei seu café favorito.” O arquivo de memória ficou vazio; histórico de conversa pode reter a frase, mas não é indexado.
- HTTPS público: HTTP 200 e validação TLS 0. No iPhone, testar por voz apresentação, guardar uma preferência nova, fechar/reabrir conversa, lembrar e esquecer; conferir a resposta após abrir outra conversa.
