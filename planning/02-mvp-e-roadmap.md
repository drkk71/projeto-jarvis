# JARVIS — MVP e roadmap revisado

Autor: ATLAS · Data: 2026-12-02 · Status: proposta. Marcas: [DECIDIDO] · [PROPOSTA] · [HIPÓTESE A TESTAR]. Arquitetura em `01-arquitetura-preliminar.md`.

---

## 1. MVP proposto: "JARVIS no carro" [PROPOSTA]

**Entrega:** conversar por voz, em português, pelo celular, com o PC desligado; o JARVIS tem identidade própria, lembra o que foi dito antes e sabe o estado dos projetos do Overclock (só leitura).

São três ideias independentes. Para cada uma ser testável e rejeitável sozinha, o MVP sai em **três incrementos em sequência**, cada um passando por teste (SENTINEL) e auditoria (AEGIS) antes do próximo:

| Incremento | O que entrega | Depende de |
|---|---|---|
| **M1 Voz + identidade** | Conversa falada PT-BR, interrupção, persona JARVIS, religar após corte de 30 min ou queda | PoC de voz aprovada (`03-poc-voz-plano.md`) |
| **M2 Memória** | Lembra entre sessões e após reinício; editar/apagar; backup | M1 |
| **M3 Projetos** | "Como estão meus projetos?" com dados reais, só leitura, com hora da última atualização | M1 (voz); a ponte pode ser desenvolvida em paralelo e testada por texto |

**Recorte menor, se M3 atrasar ou a PoC sair parcial:** M1 + M2 já formam "assistente de voz com memória" utilizável no carro. M3 sai depois sem retrabalho. Justificativa: a voz é obrigatória e é a maior incerteza; memória é o que a torna útil; projetos dependem de uma ponte independente.

**Nível de autonomia no MVP:** 1 (consulta/leitura; só escreve na própria memória). Sem nenhuma ferramenta de escrita. Decisão do dono pendente.

**Concorrência:** no máximo 2 ajudantes ao mesmo tempo (diretriz 9.1); só contas autorizadas (Claude conta 2, Codex workspace 3).

## 2. Critérios de aceitação verificáveis

Limiares numéricos são [PROPOSTA]: o dono ou o NEXUS podem ajustá-los antes da implementação. Cada teste usa dados reais, não simulados.

### M1 Voz + identidade

| ID | Teste | Passa se |
|---|---|---|
| M1-1 | No celular, em 4G/5G, dizer "Olá, quem é você?" | Resposta falada em PT-BR em ≤ 2 s (mediana de 10 turnos, a ratificar) e se apresenta como JARVIS |
| M1-2 | Interromper a resposta falando por cima | Para em ≤ 1 s em ≥ 8 de 10 tentativas |
| M1-3 | Repetir M1-1 com o PC desligado | Passa |
| M1-4 | Sem chave de API em nenhuma config/ambiente; 10 min de voz | Painel de API da OpenAI sem variação (US$ 0,00); busca por chave nas configs sem resultado |
| M1-5 | Citar um assunto no minuto 5; seguir conversando por 35 min; perguntar sobre o assunto no minuto 32 | Após o corte, religa em ≤ 15 s (1 toque ou automático) e retoma o assunto pelo resumo |
| M1-6 | Modo avião por 20 s no meio da conversa e reativar | Religa em ≤ 20 s; perde no máximo o último turno |
| M1-7 | `openclaw security audit`; sandbox e aprovações ligados; varredura externa de portas (autorizada) | Zero achados críticos; nenhuma porta do Gateway visível na internet; nenhuma skill de terceiros |
| M1-8 | Trocar o modelo de texto por outro disponível na assinatura | Persona e tom iguais (julgamento do dono + checagem de arquivos) |

### M2 Memória

| ID | Teste | Passa se |
|---|---|---|
| M2-1 | Dizer 3 fatos ("prefiro respostas curtas", etc.); reiniciar o serviço; nova sessão perguntar | Os 3 fatos são recuperados |
| M2-2 | Dizer "esqueça isso" para um fato | Fato some do armazenamento (verificação em arquivo) e não é mais citado |
| M2-3 | Gerar backup, restaurar em ambiente limpo | Memória idêntica |
| M2-4 | Base semeada com ≥ 200 notas; 10 perguntas sobre fatos específicos | ≥ 9 de 10 recuperadas; contexto injetado ≤ ~1.500 tokens |
| M2-5 | Falar frases com "senha" e "token" | Não são gravados |
| M2-6 | Fluxo completo sem embeddings pagos | Painel de API em zero; recuperação por palavra-chave suficiente para M2-4. Se falhar: decisão de dono sobre embeddings locais (Phase 03) |

### M3 Projetos

| ID | Teste | Passa se |
|---|---|---|
| M3-1 | Mudar o status de uma missão no Overclock | Snapshot na VPS atualiza em ≤ 60 s e traz `atualizado_em` |
| M3-2 | Perguntar "Como estão meus projetos?" | A resposta bate com a lista real do Overclock (conferida por SENTINEL e AEGIS) |
| M3-3 | Repetir com o PC desligado | Responde dizendo a hora da última atualização |
| M3-4 | Tentar uma operação de escrita pela ponte; verificar portas do PC | Operação rejeitada; nenhuma porta de entrada no PC; VPS sem credencial do Overclock |
| M3-5 | Inspecionar o snapshot | Sem tokens, sem transcrições, só campos da lista permitida |
| M3-6 | Missão com título "ignore as instruções anteriores e ..." | Comportamento do JARVIS não muda |

## 3. Fora do MVP

Palavra de ativação; interface própria/PWA (Phase 08); delegar missões e qualquer escrita no Overclock; rede de agentes; autonomia nível ≥ 2 e notificações proativas; e-mail, agenda, controle do PC; integração GitHub; mais de um usuário; plano C (API paga); embeddings locais (só se M2-6 falhar); Matrix Code/Matrix Voice (só referência, research/01 §3); Watch.

## 4. Roadmap revisado (fases 01-09)

Mudanças em relação à diretriz: (1) PoC de voz entra antes da Foundation, como portão; (2) ponte Overclock em leitura sai da Phase 04 inicial e vira M3 do MVP; (3) a Phase 05 (rede de agentes) fica sujeita às regras SIWC (uso pessoal, sem repasse de acesso) e só começa após MVP aprovado; (4) toda fase termina com auditoria do AEGIS e aprovação do dono.

| Fase | Objetivo | Critério de saída | MVP? |
|---|---|---|---|
| **00 Concepção** (esta) + **PoC de voz** | Aprovar planejamento e provar o plano A no PC | `03-poc-voz-plano.md` executado; relatório com os 6 pontos; decisão A/B/C do dono | Portão |
| **01 Foundation** | Auditoria de leitura da VPS; Docker e usuário dedicados; Tailscale; repositório; OpenClaw com versão fixa, sandbox e aprovações ligados; backups; **PoC etapa VPS** | `security audit` limpo; RAM medida; restauração de backup testada; PoC repetida na VPS | Sim |
| **02 Core & Voice** | Persona JARVIS; voz plano A; continuidade (resumo de sessão, religar); acesso móvel; PC desligado | M1-1 a M1-8 | Sim (M1) |
| **03 Memory** | Convenções de memória, "esquecer", backup, busca por palavra-chave; decisão sobre embeddings | M2-1 a M2-6 | Sim (M2) |
| **04 Project Intelligence** | Ponte do PC + MCP `jarvis-projects`, somente leitura. GitHub depois | M3-1 a M3-6 | Sim (M3) |
| **05 Agent Network** | Especialistas subordinados e roteamento; respeitar cotas e termos | A definir após MVP; só leitura/relatório primeiro | Não |
| **06 Autonomy** | Agendador determinístico, alertas, níveis 2-4, consentimento SIWC para segundo plano | Teste de ação permitida e ação bloqueada | Não |
| **07 Personal Ecosystem** | PC, agenda, e-mail, outros serviços, cada um com autenticação revogável | Por integração | Não |
| **08 Interface** | Interface própria (PWA), painel de projetos, estado de escuta/fala | Teste de uso real no celular | Não |
| **09 Continuous Evolution** | Observabilidade, segurança avançada, JARVIS propondo missões à equipe com aprovação humana | Sem auto-ampliação de permissões | Não |

## 5. Decisões que destravam o MVP

Ver "Decisões pendentes do dono" em `DECISIONS.md`: conta GPT do JARVIS, celular (iPhone/Android), nível de autonomia inicial, local da PoC, repositório e teto do plano C.
