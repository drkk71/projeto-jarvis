# Radar de projetos do JARVIS — 2026-12-03
- JARVIS agora trata o dono por João; "Drk" é apenas o apelido no app. Tom casual por padrão e formal em assuntos técnicos ou sérios.
- Fontes da identidade em `/opt/jarvis/identity/`; cópias protegidas no workspace. Backups em `/opt/jarvis/backups/radar-20261203T142043Z/` e `radar-20261203T142312Z/`.
- Fichas de Nexus Finance, JARVIS e Overclock em `workspace/projects/`, geradas pelo coletor de leitura no host a cada 10 minutos.
- O resumo também entra no contexto do agente antes do modelo, pois a sessão com execução negada não conseguia abrir as fichas diretamente.
- Coleta às 14h23 UTC: Nexus e Caddy parados; `nexus-backup.service` em falha; último backup de 29/11; JARVIS ativo e HTTPS 200. Overclock segue sem dados ao vivo.
- Teste de identidade: “Sou o JARVIS, seu assistente pessoal, João. Posso trocar ideia com você, consultar o status dos seus projetos e guardar o que você me pedir pra lembrar.”
- Teste de projetos: “João, o radar foi atualizado hoje às 14h23 UTC. O Nexus Finance é a prioridade: os dois contêineres estão parados e o serviço de backup falhou.” Também informou que o Overclock não tem dados ao vivo.
- Teste técnico: “No systemd, `Result=exit-code` indica que um processo do `nexus-backup.service` terminou com um código de saída não zero...” Resposta formal; HTTPS 200 após reiniciar somente o gateway.
- João deve testar por voz no iPhone “como estão meus projetos?”, conferir hora, prioridade do backup e duração menor que 60 segundos; depois perguntar quem é o JARVIS e uma questão técnica.
