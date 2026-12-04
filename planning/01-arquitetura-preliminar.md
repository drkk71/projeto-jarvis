# JARVIS — Arquitetura preliminar (Phase 00)

Autor: ATLAS · Data: 2026-12-02 · Status: proposta para aprovação do dono (via NEXUS). Nada aqui foi instalado ou testado.

Marcas: **[DECIDIDO]** decisão do dono (ver `DECISIONS.md`) · **[PROPOSTA]** minha recomendação, precisa de aprovação · **[HIPÓTESE A TESTAR]** depende de teste real (ver `03-poc-voz-plano.md`).
Fontes: `research/00..03`. Cito a seção quando uso um fato.

---

## 1. Princípio de desenho

O JARVIS é uma **camada própria** (identidade, memória curada, permissões, integrações, ponte Overclock) que roda **sobre** o OpenClaw. O OpenClaw é motor: gateway, sessões, voz, provedores de modelo, cliente MCP. O modelo e a voz são peças trocáveis. **[DECIDIDO]** (decisões 2, 3 e 4)

Regra para minimizar risco: **só configuração, skills próprias, servidor MCP próprio e arquivos de workspace. Zero fork do OpenClaw.** **[PROPOSTA]**

## 2. Visão em camadas

```mermaid
flowchart LR
  subgraph CEL[Celular]
    APP[Cliente de voz: app OpenClaw iOS/Android ou Browser Talk]
  end
  subgraph VPS[VPS Hostinger - container isolado do JARVIS]
    GW[OpenClaw Gateway]
    CORE[JARVIS Core: persona + políticas + skills]
    MEM[(Memória: Markdown + SQLite)]
    MCP[MCP jarvis-projects, somente leitura]
    SNAP[(Snapshot dos projetos)]
    OBS[Logs e custos]
  end
  subgraph PC[PC Windows do dono]
    OC[Overclock: MCP local 127.0.0.1]
    BR[Ponte JARVIS: lista fixa de leituras]
  end
  OAI[(OpenAI: login ChatGPT, GPT-Live)]
  APP <-->|Tailscale| GW
  GW <-->|WebRTC de voz| OAI
  GW --- CORE
  CORE --- MEM
  CORE --- MCP --- SNAP
  GW --- OBS
  OC --> BR -->|envio de saída, Tailscale| SNAP
```

Quem carrega o áudio (celular direto à OpenAI ou via Gateway) varia por plataforma na doc do OpenClaw (research/03 §2.2: iOS "client-owned", Android "relay pelo Gateway"). **[HIPÓTESE A TESTAR]** — o desenho acima mostra o caminho lógico.

## 3. Componentes: responsabilidade, interface e origem

| # | Componente | Responsabilidade | Interface | Origem | Marca |
|---|---|---|---|---|---|
| 1 | Cliente móvel | Captar/tocar áudio, iniciar e reiniciar a chamada | Gateway (WebRTC/WS) por Tailscale | OpenClaw pronto (apps iOS/Android e Browser Talk, research/01 §2.2, §2.5). Interface própria só na Phase 08 | [PROPOSTA] |
| 2 | Voz | Conversa falada em PT-BR com interrupção | Config `talk.realtime.model = gpt-live-1.1-codex` (research/03 §2.1) | OpenClaw pronto. JARVIS define a política: voz padrão, reconexão, resumo da sessão | [DECIDIDO] plano A |
| 3 | JARVIS Core / identidade | Quem é o JARVIS: persona, preferências, regras de comportamento, classificação (conversa, consulta, tarefa, ação sensível) | Arquivos versionados de workspace + skills `SKILL.md` (research/01 §2.6) | **Própria.** Nomes exatos dos arquivos que o OpenClaw injeta no prompt: confirmar | [PROPOSTA] / [HIPÓTESE A TESTAR] |
| 4 | OpenClaw Gateway | Sessões, ferramentas, provedores, cliente MCP, auth OAuth, canais | CLI, Control UI, WS (porta 18789, loopback por padrão, research/01 §2.2) | OpenClaw pronto | [DECIDIDO] motor |
| 5 | Memória | Lembrar fatos, preferências, decisões; recuperar só o relevante; editar, apagar, exportar | Arquivos Markdown (`USER.md`, `MEMORY.md`, `memory/AAAA-MM-DD.md`) + busca SQLite (research/01 §2.4) | Mecanismo: OpenClaw pronto. **Próprio:** convenções de conteúdo, curadoria, regras do que NÃO guardar, backup/restauração | [PROPOSTA] |
| 6 | Permissões e autonomia | Níveis 0-4; lista de ferramentas por nível; aprovações | Sandbox e aprovações de exec do OpenClaw (desligados por padrão, **ligar**; research/01 §2.2) | Mecanismo: OpenClaw. **Próprio:** a tabela de níveis e a lista de ferramentas permitidas | [PROPOSTA] |
| 7 | Integrações | Ferramentas externas | Cliente MCP (HTTP/SSE/stdio, research/01 §2.6) | OpenClaw pronto + servidores MCP próprios | [PROPOSTA] |
| 8 | Ponte Overclock | Publicar resumo do estado dos projetos para a VPS | PC: lê o MCP local (research/02 §1); envia por saída autenticada. VPS: servidor MCP `jarvis-projects` lê o snapshot | **Própria** | [DECIDIDO] decisão 5; detalhe [PROPOSTA] |
| 9 | Observabilidade e custos | Log de sessões, minutos de voz, erros, alerta de cobrança de API | Logs JSONL no container + checagem manual do painel de uso | OpenClaw (logs) + **própria** (contadores e alertas) | [PROPOSTA] |

### Níveis de autonomia (permissões)

| Nível | Pode | Ferramentas expostas | Confirmação | Fase |
|---|---|---|---|---|
| 0 | Só conversar | Nenhuma | — | MVP |
| 1 | Consultar e ler; gravar na **própria** memória | `jarvis-projects` (leitura), memória | — | **MVP (nível inicial proposto)** |
| 2 | Sugerir proativamente | + agendador determinístico | — | Phase 06 |
| 3 | Executar com confirmação | + ferramentas de escrita | **Na tela**, não por voz (research/01 §4.4: "spoken approval is not supported" no ChatGPT Voice; no OpenClaw não verificado) | Phase 06+ |
| 4 | Executar sozinho tarefas delimitadas | Lista fechada | Prévia, revogável | Phase 06+ |

[PROPOSTA] Segurança por construção: no nível 0-1, **ferramentas de escrita simplesmente não existem** no Gateway. Se houver falha de autorização do OpenClaw (padrão dos advisories), não há o que chamar. Nível inicial a decidir pelo dono (ver `DECISIONS.md`).

## 4. O que é OpenClaw e o que é JARVIS

| Pronto no OpenClaw | Camada própria do JARVIS |
|---|---|
| Gateway, sessões, Control UI/CLI | Persona, preferências, políticas (arquivos versionados) |
| Talk/voz e rota `gpt-live-1.1-codex` | Política de voz, reconexão, resumo de sessão |
| Login OAuth ChatGPT/Codex, ~40 provedores | Escolha e troca de modelo documentadas; teste de troca |
| Memória em Markdown + busca SQLite | Convenções, curadoria, "esquecer", backup e restauração |
| Sandbox, aprovações, `openclaw security audit` | Tabela de níveis, lista de ferramentas, política de atualização |
| Cliente MCP | Servidor MCP `jarvis-projects`, ponte Overclock |
| Logs | Contadores de custo/voz, alerta de cobrança de API |

## 5. Troca de modelo e de voz

- **Modelo (cérebro)** [DECIDIDO: cérebro trocável]. Troca = configuração do provedor no OpenClaw (research/01 §2.3). A identidade fica nos arquivos do JARVIS, não no modelo. Teste de aceitação: trocar para outro modelo disponível na assinatura e confirmar que a persona e a memória continuam. **[HIPÓTESE A TESTAR]**
- **Voz** [DECIDIDO: camada trocável]. Contrato que o JARVIS exige de qualquer voz: (a) áudio entra e sai; (b) a transcrição chega em texto; (c) evento de "sessão terminou"; (d) a persona vem do JARVIS Core. Planos:
  - **A** `gpt-live-1.1-codex` pela assinatura (research/03). [DECIDIDO]
  - **B** STT/TTS nativos do celular + cérebro pela assinatura. [DECIDIDO como reserva]. O Talk nativo do OpenClaw usa reconhecimento de fala do aparelho; o TTS passa por `talk.speak` do provedor configurado (research/01 §2.5), o que pode exigir provedor de TTS. Se o TTS nativo do celular é aceito sem chave: **[HIPÓTESE A TESTAR]**
  - **C** GPT-Live pago pela API (US$ 0,05/min ativo, US$ 0,02/min em espera, mais modelo e ferramentas cobrados à parte; research/01 §4.1, research/03 §3.1). Só com autorização e teto. [DECIDIDO]
- Se o OpenClaw expõe a transcrição da sessão GPT-Live para gravar na memória: **[HIPÓTESE A TESTAR]**. Sem isso, a continuidade entre sessões (seção 7) precisa de outro caminho.

## 6. Segurança

### 6.1 Modelo de ameaças resumido

Base: o OpenClaw é "trusted gateway, untrusted execution", sandbox e aprovações vêm **desligados** e há **100+ advisories**, vários "high", com padrão de **falha de autorização entre agentes, aprovações e canais** (research/01 §2.2, §2.8). Isso é o risco central para um assistente com voz e ferramentas.

| Ameaça | Mitigação | Marca |
|---|---|---|
| Gateway exposto à internet | Escuta só em loopback/Tailscale; nenhuma porta pública; teste de varredura externa (autorizado) | [PROPOSTA] |
| Falha de autorização (ex.: GHSA "delegation could skip approval", "inbound voice calls could inherit owner tool authority", research/01 §2.8) | Um dono, um aparelho, um agente; sem canais extras (WhatsApp, Discord, chamadas telefônicas); sem delegação multiagente no MVP; nível 0-1 sem ferramenta de escrita | [PROPOSTA] |
| Prompt injection por conteúdo externo (títulos de missão, resumos, web) | Todo conteúdo externo é dado, não instrução; a ponte filtra campos de texto simples e limita tamanho; nenhuma ferramenta com efeito colateral no nível 0-1; teste com título malicioso | [PROPOSTA] |
| Skills/plugins de terceiros (código não confiável, sem sandbox, research/01 §2.6) | Nenhum do ClawHub; só skills próprias revisadas pelo AEGIS | [DECIDIDO] decisão 3 |
| Vazamento do token OAuth (VPS comprometida) | Usuário dedicado, arquivo `0600`, container, sem senha SSH, sem outras chaves; ChatGPT não oferece revogação por host para sessões transferidas (research/01 §1.1) → o plano de resposta é encerrar **todas** as sessões da conta e trocar a senha | [PROPOSTA] |
| Ponte no PC vira porta de entrada | Só saída (PC → VPS); sem porta aberta no PC; lista fixa de leituras (nenhuma escrita); token próprio da ponte; a VPS valida o formato. `overclock_list` não é só leitura (research/02 §1): não entra na lista | [PROPOSTA] |
| Terceiro falando no carro/ambiente | Nível 0-1: voz não dispara efeito colateral; aprovação só na tela | [PROPOSTA] |
| Cobrança de API inesperada | **Nenhuma chave de API existe** no Gateway; `gpt-live-1.1-codex` não cai para chave (research/03 §2.1); checagem do painel de API (deve ficar em zero) | [DECIDIDO] meta R$ 0 + [PROPOSTA] guarda |
| Telemetria/atualização automática do OpenClaw (`update.checkOnStart`, research/01 §2.1) | Revisar e desligar se a config permitir; versão fixa | [HIPÓTESE A TESTAR] |
| Atualizações rápidas e quebra de segurança | Versão fixa (releases quase diárias, research/01 §2.1); atualizar só após ler advisories e rodar `openclaw security audit` | [DECIDIDO] auditoria + [PROPOSTA] política |
| Outras apps da VPS | Container e usuário dedicados; rede própria; não tocar no que existe | [DECIDIDO] decisão 6 |

### 6.2 Riscos de termos da OpenAI (SIWC) e mitigação

Fonte: research/01 §1.2-1.3 e research/03 §2.4, §4. [DECIDIDO: aparecer como risco com mitigação]

| Risco | Mitigação |
|---|---|
| "Armazenamento de token deve ser local e sob controle do usuário, não em ambiente remoto" **conflita** com o guia oficial de VM e com o Gateway na VPS | Provar primeiro no PC (token local). Para a VPS: pedir esclarecimento por escrito à OpenAI **antes de depender** (exige autorização do dono). Plano B pronto |
| "Consentimento expresso para uso em segundo plano" | Registrar o consentimento do dono em `DECISIONS.md`; sem tarefas em segundo plano até a Phase 06 |
| "Não dar acesso geral a outras ferramentas / pedidos não relacionados"; "não compartilhar" | Uso exclusivamente pessoal do dono; nenhum outro usuário; sem repassar a API a outras apps |
| A rota de voz por assinatura é `chatgpt.com/backend-api/codex/realtime/...`, **não documentada pela OpenAI para terceiros** (research/03 §2.4) | É o ponto mais frágil do plano A: pode ser bloqueada sem aviso. Mitigação: voz trocável, plano B, PoC com prazo, sem investir em interface própria antes da prova |
| Suspensão do acesso/da conta | Usar conta decidida pelo dono, separada das contas da equipe; evitar a conta mais crítica (decisão pendente) |

## 7. Limite de 30 min e quedas de conexão (carro)

Fatos: sessão GPT-Live tem TTL de 30 min e 8 sessões por Gateway; queda de conexão encerra a chamada e **não há reconexão automática** (research/03 §2.1, §5.2). iOS/Android/Watch ainda sem verificação em aparelho (research/03 §2.2).

Proposta [PROPOSTA], tudo a validar na PoC:
1. **Sessão descartável, memória durável.** O JARVIS nunca depende do estado da chamada. A cada turno (ou a cada poucos turnos) grava um resumo curto da conversa em arquivo de sessão; uma queda perde no máximo o último turno.
2. **Retomada.** Ao abrir nova chamada, o Core carrega o resumo (alvo ≤ ~500 tokens) e a intenção pendente. O JARVIS diz "retomando" e continua.
3. **Religar rápido.** Meta: nova chamada em ≤ 15 s por 1 toque (ou automática se o cliente permitir). Se o cliente não religar sozinho, é limitação do cliente: registrar na PoC e reavaliar (cliente próprio só na Phase 08).
4. **Aviso antes do corte** (ex.: aos 28 min), se o Core conseguir injetar fala: [HIPÓTESE A TESTAR].
5. **Operação no carro:** iniciar a chamada exige um toque (sem wake word no MVP); nenhuma ação que precise confirmar na tela (níveis 0-1). Comportamento em segundo plano/tela bloqueada em iOS/Android: [HIPÓTESE A TESTAR] (research/00 §2 deixou isso em aberto).

## 8. Memória e o problema dos embeddings

Fato: o OpenClaw usa **embeddings da OpenAI por padrão** (research/01 §2.4), o que pode exigir chave de API paga. Além disso, "dreaming" e o "flush de memória" estão ligados por padrão e **chamam o modelo** (consumo da cota).

| Opção | Custo | Qualidade | Recurso na VPS | Marca |
|---|---|---|---|---|
| 1. Só busca por palavra-chave (SQLite, sem embeddings) | R$ 0 | Boa para fatos explícitos, fraca para sinônimos | Mínimo | **Recomendada para o MVP** [PROPOSTA]; funcionamento sem provedor de embeddings: [HIPÓTESE A TESTAR] (a doc diz busca híbrida "quando há provedor") |
| 2. Embeddings locais pequenos (endpoint local, ex.: Ollama/llama.cpp, research/01 §2.3) | R$ 0 | Melhor | CPU/RAM em 2 vCPU/8 GB; a medir | Avaliar na Phase 03 [HIPÓTESE A TESTAR] |
| 3. Embeddings da API OpenAI | **Pago** | Melhor | Nenhum | **Só com autorização** (fere R$ 0) |

Regras [PROPOSTA]: guardar só o que importa (preferências, decisões, projetos); **não** guardar senhas, tokens, dados bancários ou pessoais de terceiros; comando falado "esqueça isso" apaga; backup cifrado diário do diretório de memória; teste de restauração. Desligar "dreaming" no início; medir o consumo do "flush".

## 9. Recursos da VPS (KVM2: 2 vCPU, 8 GB, 100 GB)

[PROPOSTA]; medir na etapa VPS da PoC:
- Sem LLM local pesado [DECIDIDO]. O Gateway é Node (≥ 24.16, instalador npm; **não** compilar da fonte, que exige heap de 4352 MiB, research/01 §2.7). Hardware mínimo oficial não existe → medir RAM ociosa e com chamada ativa.
- Container com limites de memória e CPU (ponto de partida: 3 GB e 1,5 CPU; ajustar pela medição) e rede própria. Critério de parada: sobrar menos de ~2 GB livres para as outras apps durante o teste.
- Auditoria de leitura da VPS (apps, portas, RAM, disco) **antes** de qualquer instalação, com autorização do dono.
- Se o Gateway faz relay do áudio (Android), medir CPU e banda numa chamada.

## 10. Riscos principais (resumo)

1. Rota de voz por assinatura não documentada e termos SIWC (token remoto, "uso geral") → plano B e consulta à OpenAI.
2. Cotas da assinatura sem número público e 30 min/sessão → medir na PoC; limitar uso.
3. Maturidade de segurança do OpenClaw (advisories de autorização) → ferramentas de escrita ausentes no MVP.
4. Aparelhos sem verificação ao vivo (iOS/Android) → PoC antes de investir.
5. Embeddings pagos por padrão → opção 1 no MVP.
6. Ponte depende do PC ligado → o snapshot mostra a hora da última atualização; PC desligado = estado não muda [DECIDIDO, decisão 5].
