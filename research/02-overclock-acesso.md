# Acesso remoto ao estado do Overclock — JARVIS

Data da inspeção: 2026-12-02. Escopo: leitura dos arquivos locais em `C:\Users\j7\.overclock-app`, do workspace e das configurações MCP disponíveis nesta sessão. Nenhum processo foi iniciado/parado e nenhum valor de credencial é reproduzido.

## Resposta curta

[VERIFICADO no arquivo `C:\Users\j7\.overclock-app\mcp-config.sidecar.json`] O endpoint MCP configurado usa HTTP em `127.0.0.1:51737/mcp/claude` e exige cabeçalho Bearer. Isso indica acesso local, não um endpoint público para uma VPS; uma VPS não alcançaria esse endereço diretamente, e o PC precisa estar ligado para servir esse endereço.

[VERIFICADO no arquivo `C:\Users\j7\.overclock-app\missions.json`] Há estado de missões local em JSON, com campos como identificador, workspace, título, status e instância. [VERIFICADO no arquivo `C:\Users\j7\.overclock-app\messages.db`] Também há banco SQLite local de mensagens. Portanto, cópia/sincronização de um resumo ou repositório Git podem continuar disponíveis com o PC desligado, mas não refletem mudanças que ocorreram depois da última publicação.

## 1. MCP: transporte e leitura

- [VERIFICADO no arquivo `C:\Users\j7\.overclock-app\mcp-config.sidecar.json`] O servidor configurado chama-se `overclock`, tem tipo HTTP, URL em loopback `127.0.0.1`, porta `51737`, caminho `/mcp/claude` e autenticação por cabeçalho Bearer. O arquivo contém um valor de credencial, omitido deste relatório. A configuração aponta para loopback; não prova que não exista outra interface/endpoint em outro componente.
- [VERIFICADO na ferramenta MCP `overclock_mission`] O conjunto de ferramentas desta sessão expõe operações de missão, incluindo listagem e leitura; as operações de escrita também existem, portanto o cliente deve usar apenas as leituras.
- [VERIFICADO nas ferramentas MCP `pane_list`, `handoff_list` e `overclock_list`] Há leitura de panes/terminais, entregas (handoffs) e listas/configurações. `overclock_list` é uma interface ampla e pode também alterar algumas categorias; não deve ser tratada como exclusivamente de leitura.
- [HIPÓTESE] Não identifiquei nesta inspeção uma interface MCP pública documentada para a VPS. Um proxy reverso, túnel ou ponte poderia expor a interface, mas precisaria ser deliberadamente configurado e protegido; publicar o endpoint de loopback sem autenticação adequada seria inseguro.

## 2. Onde fica o estado; sincronização/API

- [VERIFICADO no arquivo `C:\Users\j7\.overclock-app\missions.json`] As missões são persistidas em JSON local. Os objetos observados incluem identificadores, `workspaceId`, títulos e status (`active`, `running`); o arquivo também contém instância e datas.
- [VERIFICADO no arquivo `C:\Users\j7\.overclock-app\messages.db`] Existe um banco local `.db` de 434.176 bytes no momento da inspeção; pelo nome e formato/extensão, é uma base SQLite. Não inspecionei seu conteúdo para evitar coletar conversas privadas.
- [VERIFICADO em `C:\Users\j7\.overclock-app`] Existem arquivos de entrega (`handoff-deliver.mjs` e `handoff-pending-pane-1112`) e o banco `messages.db`; portanto, o estado de entregas/conversas não deve ser presumido como conteúdo de Git. Não determinei o esquema completo nem a retenção de cada entrega.
- [VERIFICADO em `C:\Users\j7\.overclock-app\remote-bridge`] Há uma pasta com `phone-missions.json`, `remote-port` e `tls.json`. Não abri `tls.json`, que pode conter material sensível; a existência desses arquivos, sozinha, não estabelece protocolo, exposição externa, autenticação ou funcionamento. A pasta `remote-relay` também existe, mas não foi possível confirmar aqui uma API externa utilizável por VPS.
- [HIPÓTESE] Não encontrei evidência suficiente de sincronização automática das missões/entregas para nuvem, workspace remoto ou API hospedada. A evidência disponível aponta principalmente para estado local.

## 3. Caminhos para uma VPS

### (a) Ponte no PC que publica um resumo

[HIPÓTESE — opção viável] Um serviço no PC poderia ler missões/entregas pela interface MCP de leitura ou por uma exportação controlada e enviar à VPS somente um resumo mínimo, via conexão de saída autenticada e criptografada.

- Prós: usa a instalação e o estado reais; evita expor diretamente o MCP completo; pode filtrar conteúdo sensível.
- Contras: PC e ponte precisam estar ligados e conectados para publicar novidades; é preciso implementar autenticação, retries, controle de acesso e minimização de dados.
- PC desligado: a VPS conserva apenas o último resumo recebido; não vê alterações posteriores nem estado ao vivo.

### (b) Rodar Overclock/agentes na VPS

[HIPÓTESE — não comprovada] Só funcionaria se houver uma versão suportada para Linux, dependências, licenças/contas e configuração compatíveis. A instalação examinada é local Windows, e não localizei documentação embutida que comprove suporte Linux ou modo servidor. Uma instância separada na VPS teria seu próprio estado; não passaria automaticamente a conhecer missões deste PC.

- Prós: serviço disponível com o PC desligado, caso a aplicação e os provedores sejam suportados no servidor.
- Contras: não espelha automaticamente os dados locais; envolve configurar e proteger uma segunda instalação e validar suporte/licenças.
- PC desligado: sim para a instância VPS, não para o estado exclusivo deste PC sem sincronização.

### (c) GitHub como fonte

[HIPÓTESE — opção viável para estado deliberadamente versionado] A VPS pode ler arquivos que o projeto publique em um repositório remoto, por exemplo um resumo Markdown/JSON e links para entregas selecionadas.

- Prós: a VPS pode consultar o último commit com o PC desligado; histórico e revisão são simples.
- Contras: missões e handoffs não aparecem automaticamente no Git apenas por existirem no app; exigir publicação explícita/automação. Nunca versionar tokens, transcrições privadas ou arquivos de credenciais.
- PC desligado: lê o último estado enviado ao Git, sem atualização ao vivo.

### (d) Sincronização via armazenamento/API externa

[HIPÓTESE — opção viável se construída/configurada] Publicar um resumo para um serviço remoto (objeto JSON em storage ou API própria) dá acesso independente do PC após a publicação. Não encontrei prova de um serviço nativo já configurado para isso. Deve-se limitar campos, autenticar o escritor e a VPS, e evitar replicar conversas/segredos sem necessidade.

## Conclusão prática

[VERIFICADO no arquivo `C:\Users\j7\.overclock-app\mcp-config.sidecar.json`] O MCP visto nesta configuração é HTTP local com autenticação; não é, por si só, uma API acessível pela VPS. [VERIFICADO no arquivo `C:\Users\j7\.overclock-app\missions.json`] O estado principal observado inclui persistência local. Assim, para leitura com o PC desligado, a alternativa simples é publicar deliberadamente um resumo em GitHub ou storage remoto; para estado mais recente, uma ponte no PC deve enviar atualizações enquanto ele estiver ligado.

## Limites da inspeção

Não examinei valores de credenciais, conteúdo de conversas, banco SQLite, `tls.json`, ou conteúdo da pasta `remote-relay`. Não fiz uma varredura exaustiva de todos os arquivos de instalação/AppData nem confirmei conexões externas em execução. A ausência de documentação encontrada não prova que não exista suporte remoto em outro componente ou versão.
