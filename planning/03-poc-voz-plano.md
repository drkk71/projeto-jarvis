# JARVIS — Plano da PoC 1: validar o plano A de voz

Autor: ATLAS · Data: 2026-12-02 · **Este documento é só um plano. Nada foi instalado, nenhum login foi feito, a VPS não foi tocada.** Execução somente após autorização expressa do dono.

Marcas: [DECIDIDO] · [PROPOSTA] · [HIPÓTESE A TESTAR]. Pontos de teste: `research/03` §6.

## 1. Objetivo

Provar, com aparelho real, que **GPT-Live pela assinatura ChatGPT via OpenClaw (`gpt-live-1.1-codex`)** dá conversa falada utilizável, sem cobrança de API, e descobrir os limites. Hoje só está confirmado o que o OpenClaw documenta; o que a OpenAI cobre para terceiros **não** está confirmado (research/03, veredito PARCIAL). [DECIDIDO: plano A é o primeiro teste real]

## 2. Onde rodar primeiro

| | PC (isolado) | VPS (Docker, usuário dedicado) |
|---|---|---|
| Prós | Token OAuth fica **local**, o que casa com o texto dos termos SIWC (research/01 §1.2). Não toca a VPS nem as outras apps. Fácil de apagar. Login de navegador é natural | É o destino final: mede RAM/CPU reais, prova "PC desligado", testa latência real |
| Contras | O Gateway fica no PC do dono (superfície de ataque no PC); não prova PC desligado nem a VPS; precisa de ambiente isolado | Token remoto: **conflito de texto** com SIWC (research/01 §1.2-1.3); exige acesso à VPS e instalação; login por OAuth em servidor sem navegador exige transferência do arquivo ou device-auth (research/01 §1.4); outras apps rodam ali |
| Risco | Baixo | Médio |

**Recomendação [PROPOSTA]: em duas etapas.**
- **Etapa 1 no PC**, em ambiente isolado (container ou usuário Windows separado), com **ferramentas desligadas** (só conversa), versão fixa do OpenClaw. Cobre os pontos 1, 2, 3, 4 (celular → Gateway no PC) e 5 parcial.
- **Etapa 2 na VPS**, somente se a Etapa 1 passar e o dono autorizar: container dedicado, repete os pontos 3, 4, 5 e mede recursos. Faz parte da Phase 01. Antes dela, resolver o risco de termos (ponto 6).

## 3. Passos (alto nível)

**Etapa 0, preparação (sem login, sem instalação).**
1. Dono responde às decisões de `DECISIONS.md`: conta GPT do teste, iPhone/Android, local. (dono)
2. Ler a versão atual da doc e dos advisories do OpenClaw; fixar a versão. (SCOUT/VECTOR)
3. Preparar o roteiro de medição e as planilhas de resultado (tempo, uso, erros). (SENTINEL)

**Etapa 1, PC.**
4. Criar o ambiente isolado; instalar o OpenClaw com versão fixa; sandbox e aprovações ligados; **sem nenhuma chave de API** no ambiente; Gateway só em loopback. (FORGE/VECTOR)
5. Dono faz o login ChatGPT (`openclaw models auth login --provider openai`) com a conta escolhida. O agente nunca vê senha, cookie nem token; nada de token em log. (dono)
6. Selecionar `talk.realtime.model = gpt-live-1.1-codex`. Anotar o erro exato se recusar (plano/conta). (FORGE)
7. Tailscale no PC e no celular; instalar o cliente no celular; conversar. (dono + SENTINEL)
8. Rodar os 6 pontos de teste (seção 4). (SENTINEL, dono)
9. Auditoria independente dos resultados e da configuração. (AEGIS)

**Etapa 2, VPS (só após autorização).**
10. Auditoria de leitura da VPS (apps, portas, RAM, disco). (FORGE, leitura)
11. Container dedicado, usuário dedicado, limites de RAM/CPU, porta só no Tailscale. (FORGE)
12. Login (transferência segura do token ou device-auth, conforme research/01 §1.4) e repetir pontos 3-5; medir RAM/CPU. (dono + SENTINEL)
13. Parecer do AEGIS e decisão do dono: A, B ou C.

## 4. Os 6 pontos de research/03 §6

| # | Ponto | Como medir | Passa | Falha |
|---|---|---|---|---|
| 1 | **Cobrança** | Antes/depois de ≥ 10 min de voz: painel de API da OpenAI e uso no ChatGPT | API sem variação (US$ 0,00). Consumo registrado (ou ausência) no ChatGPT | Qualquer cobrança de API; não é possível distinguir |
| 2 | **Plano Business** | Abrir sessão com a conta do plano Business. A doc só cita Plus (3 h), Pro (ilimitado) e Enterprise (cobrança por uso) (research/03 §3.2); **Business não aparece** | Sessão abre e conversa ≥ 10 min | Erro de plano/elegibilidade (registrar texto exato) |
| 3 | **Corte de 30 min** | Conversa contínua ≥ 35 min; registrar o momento e a mensagem do corte; religar | Corta perto de 30 min; religa em ≤ 15 s sem novo login | Religar exige reinstalar ou novo login |
| 4 | **Celular** | iPhone e/ou Android do dono (só o que ele tiver), Wi-Fi e 4G/5G, tela bloqueada, app em segundo plano, 10 turnos, interrupção | Áudio nos dois sentidos; latência mediana ≤ 2 s; interrupção ≤ 1 s | Sem áudio, ou mediana > 3 s, ou morre ao bloquear a tela |
| 5 | **Renovação do token** | Observar por ≥ 48 h (ou até a expiração real); registrar o momento da renovação | Renova sozinho; sem novo login | Pede login a cada < 7 dias (inviável para 24 h) |
| 6 | **Termos** | Ler as páginas SIWC não lidas ("Accounts and sessions", "Errors and recovery"); enviar à OpenAI a pergunta por escrito sobre uso de `chatgpt.com/backend-api/codex/realtime` por serviço pessoal 24h (**exige autorização do dono**) | Resposta que permite, ou sem proibição e sem bloqueio durante o teste | Resposta que proíbe, bloqueio ou aviso da conta |

Limiares são [PROPOSTA] e podem ser ajustados pelo dono. Prazo da PoC: **5 dias úteis** ou 3 rodadas de correção, o que vier primeiro. [PROPOSTA]

## 5. Gatilho para cair no plano B

Qualquer um destes, confirmado e registrado:
1. Cobrança de API que não pode ser evitada (o modelo `gpt-live-1.1-codex` exige chave, ou o plano Business não abre sessão).
2. A OpenAI bloqueia o endpoint, avisa a conta ou responde proibindo.
3. Latência mediana > 3 s ou áudio inutilizável nos aparelhos do dono, após os ajustes do prazo.
4. Token exige novo login com frequência incompatível com uso diário (< 7 dias).
5. Prazo esgotado sem passar nos pontos 1, 3 e 4.

Plano B: STT/TTS nativos do celular + cérebro pela assinatura (research/01 §2.5). O TTS nativo sem provedor pago é **[HIPÓTESE A TESTAR]**; se também falhar, voltar ao dono: plano C com teto ou ficar só com texto. Plano C (API paga) **nunca** é ativado sem autorização.

**Resultado parcial aceitável:** funciona mas corta aos 30 min → seguir com a mitigação da arquitetura (resumo de sessão + religar, `01` §7).

## 6. O que precisa de autorização do dono

Instalação do OpenClaw (PC e depois VPS) · login na conta ChatGPT e **qual conta** (não usar a franquia da equipe sem decidir) · Tailscale no PC e celular · instalar o app no celular · acesso de leitura à VPS e depois criação de container/usuário · enviar pergunta/formulário à OpenAI (é saída de informação sobre o uso) · tempo do dono (cerca de 2 a 3 horas, em 3 momentos: login/celular, teste de 35 min, teste na VPS) · qualquer chave de API: **nenhuma** será usada. Nada começa antes do "sim" por escrito.

## 7. Esforço e quem executa [PROPOSTA]

Regras: só Claude conta 2 e Codex workspace 3. Política de esforço: Luna e Haiku em high, Sol e Opus em medium (high só se necessário). Máximo 2 ajudantes simultâneos.

| Papel | Modelo | Tarefa | Estimativa |
|---|---|---|---|
| FORGE | Sol, medium | Etapa 1 e 2: ambiente, config, container | 2 a 3 sessões |
| VECTOR | Luna, high | Scripts de medição e coleta de logs sem segredo | 1 sessão |
| SENTINEL | Luna, high | Roteiro e execução dos testes, planilha de resultados | 2 sessões |
| AEGIS | Sol, medium (high se achar risco) | Auditoria da config e do resultado; não repete o teste do dono | 1 a 2 sessões |
| SCOUT | Haiku, high | Termos não lidos, versão e advisories | 1 sessão |
| NEXUS | Opus, medium | Decisão A/B/C com o dono | — |

Calendário: cerca de 2 dias de trabalho de agentes na Etapa 1, mais 48 h de espera para o ponto 5, mais 1 a 2 dias na Etapa 2. A estimativa é grosseira; não há telemetria de cota. Se uma das duas contas esgotar: parar e avisar o dono.

## 8. Saída da PoC

Relatório curto: tabela dos 6 pontos (passou/falhou/medida), erros exatos, RAM/CPU (Etapa 2), custo observado, parecer do AEGIS e recomendação A/B/C. Sem tokens, cookies ou senhas em nenhum arquivo.
