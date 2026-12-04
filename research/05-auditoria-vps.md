# Auditoria da VPS — 2026-12-03 (somente leitura)

Fonte: entrega h-z6 (auditoria de leitura feita pelo pane pane-1133). Nada foi alterado na VPS nem no repositório pela auditoria.

## Pontos que o dono precisa esclarecer antes de instalar

**(a) Serviço "c2" e processo root na porta pública 9000.** O serviço systemd "c2" (`/opt/c2`, Gunicorn em 127.0.0.1:8080) está ativo. Há também um processo Python executado como root, em `/opt/serve`, escutando publicamente na porta 9000; as portas 9000 e 9001 estão liberadas no firewall (UFW) para qualquer origem. Pergunta ao dono: esses serviços são seus? Se ele não reconhecer, tratar como possível comprometimento antes de qualquer instalação. Esta auditoria não prova comprometimento; apenas não identificou a finalidade desses serviços.

**(b) Container "openbot" parado.** O contêiner `openbot-openbot-1` saiu há 5 dias. Confirmar com o dono se ele deve ficar parado ou se é de outro projeto antes de qualquer mudança.

**(c) Nexus Finance parado e backup falhando.** Os contêineres `nexus-finance` e `nexus-caddy` pararam há 3 dias. O backup automático (`nexus-backup.service`) falhou na última execução. Permissões excessivas: a pasta principal, vários subdiretórios e scripts têm modo 777; muitos arquivos de código têm modo 666; o `.env`, os dados SQLite e os backups têm modo 644, o que indica leitura por outros usuários locais. Nenhum conteúdo sensível foi lido.

Nada disso foi alterado.

---

## Resposta
A VPS Debian 13 está acessível por SSH com a chave local existente, sem senha. Tem 2 vCPU, 7,8 GiB de RAM (7,1 GiB disponíveis), sem swap, e 85 GiB livres no disco raiz. Nexus Finance existe em /opt/nexus-finance, mas seus dois contêineres estão parados há três dias; o backup automático falhou na última execução. Um serviço C2 está ativo, e outro processo Python executado como root escuta publicamente na porta 9000.

## O que roda
- `cat /etc/os-release`, `uname -a`: Debian GNU/Linux 13.8, kernel 6.12.118.
- `systemctl list-units --type=service --state=running`: c2, caddy, docker, containerd, ssh e serviços básicos do sistema ativos. `systemctl show c2`: ativo, unidade /etc/systemd/system/c2.service.
- `ps -p 182910,182701,182699,182711 -o pid,user,comm` e `readlink /proc/*/cwd`: Python root em /opt/serve; Gunicorn c2 em /opt/c2; Caddy com usuário caddy. A finalidade de C2 e dos arquivos em /opt/serve não foi verificada; não presumir que sejam maliciosos.
- `docker ps -a`: openbot-openbot-1 saiu há 5 dias; nexus-finance e nexus-caddy saíram há 3 dias; nenhum contêiner em execução. `docker images`: três imagens presentes. Volumes Nexus e Openbot presentes.
- `find /opt /home /root /etc/systemd/system -maxdepth 3 -iname '*openclaw*'`: nenhum caminho encontrado. `command -v tailscale`: ausente. Python 3.13.5, Docker 29.10.1, Caddy 2.11.9; Node, Nginx e Apache não encontrados no PATH.
- `ls -la /etc/caddy`: apenas Caddyfile e Caddyfile.bak; não há diretórios de sites habilitados para Caddy/Nginx/Apache.

## Portas e firewall
- `ss -tlnpu`: TCP 22, 80, 443, 9000 e 5355 escutam em interfaces públicas; UDP 443 e 5355 também. Caddy ocupa 80/443; SSH ocupa 22; Python root ocupa 9000. Gunicorn em 127.0.0.1:8080 e administração do Caddy em 127.0.0.1:2019 são locais.
- `ufw status`: ativo; libera 22, 80, 443, 9000 e 9001 para qualquer origem em IPv4 e IPv6. 9001 não tinha processo escutando no snapshot. `iptables -S`: política INPUT DROP, regras UFW e Docker.
- IP público mascarado.

## Nexus e riscos observados
- `find / -maxdepth 4 ... -iname '*nexus*'`: /opt/nexus-finance, dados SQLite, backups e timer systemd de backup existem.
- `systemctl list-timers --all`: nexus-backup.timer disparou em 2026-12-03 03:00 UTC e está aguardando próxima execução. `systemctl show nexus-backup.service`: Result=exit-code, ActiveState=failed. Último arquivo de backup visto por nome é de 2026-11-29; conteúdo e integridade não examinados.
- `find /opt/nexus-finance -maxdepth 2 -printf '%m %u %g %p'`: a pasta principal, vários subdiretórios e scripts têm modo 777; muitos arquivos de código têm modo 666. O arquivo .env, dados SQLite e backups têm modo 644, portanto seus metadados indicam leitura por outros usuários locais. Nenhum conteúdo sensível foi lido.
- Porta 9000 aberta ao público e processo root associado ampliam o risco. A identidade e a finalidade do serviço C2 e dos executáveis em /opt/serve precisam ser confirmadas com o dono antes de colocar outro serviço na mesma VPS. A falha do backup Nexus precisa ser tratada antes de confiar nessa rotina de recuperação. Essas observações não provam comprometimento.

## Recomendação para o compartimento JARVIS (proposta; nada instalado)
Criar uma pasta própria, por exemplo /opt/jarvis, pertencente a um usuário dedicado sem privilégios; manter dados e configuração fora de /opt/nexus-finance e /opt/c2. Executar o OpenClaw em contêiner com versão fixa e UID não-root, rede e volumes próprios, sem montagem do Docker socket nem inclusão do usuário no grupo docker. Começar com limite de 0,75 CPU e 2 GiB RAM, ajustar com métricas reais; deixar margem para os serviços existentes em 2 vCPU/7,8 GiB. Evitar portas novas públicas: o acesso deve usar somente o caminho privado aprovado após a decisão sobre Tailscale no iPhone. Confirmar primeiro a finalidade da porta 9000/C2 e o estado do backup, pois o isolamento de contêiner não elimina risco de uma VPS já exposta.

**Status:** a instalação do compartimento (b) fica suspensa até o dono esclarecer os pontos (a), (b) e (c) acima.

## Decisão registrada
D-22 em `planning/DECISIONS.md`: "2026-12-03: dono autorizou a PoC de voz na VPS por completo: (a) auditoria de leitura, (b) compartimento isolado + OpenClaw versão fixa, (c) login ChatGPT workspace 3 feito pelo próprio dono, (d) Tailscale na VPS e iPhone + app OpenClaw no iPhone (forma de acesso do iPhone ainda em discussão). Resolve P-02 exceto a pergunta à OpenAI, que segue pendente."

## Limites
Auditoria pontual de metadados e estado em 2026-12-03; não houve teste externo das portas, leitura de conteúdo de segredos, inspeção de logs/configurações sensíveis, validação de backups ou mudança na VPS.
