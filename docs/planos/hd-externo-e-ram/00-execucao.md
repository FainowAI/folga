# Folga v4 — HD externo, RAM e assistente por alerta · Manifesto de execução

## Contexto
- **Repo:** FainowAI/folga · branch `claude/serene-davinci-qx7ppu`
- **Banco:** não há. Estado em arquivos JSON em `%LOCALAPPDATA%\Folga\` (ADR 0005).
- **Stack:** Node 24 (`node:http`, TypeScript rodando direto) + React 19/Vite 8 + sonda C# pelo `Add-Type`.
- **Data:** 2026-12-19
- **Modo de execução:** pacote de tracks paralelas, tocado por **10 sub-agentes em duas equipes** (seção "Sub-agentes: a divisão em 10"). Cada track é o brief de um ticket.
- **Metodologia:** feature-planner (a skill `/feature-builder` não existe nesta conta; esta é a equivalente).

## O que o HD resolve e o que ele não resolve
Leitura da tela do Início em 2026-12-19: nota 65 (Regular), memória 93 %, disco C: com 41,5 GB livres de 474,7 GB (8,7 %).

A nota 65 é 100 menos dois descontos, pela conta de `web/src/health.ts`:

| Problema | Desconto | Some quando | Falta |
|---|---|---|---|
| Pouco espaço em C: | −15 | C: passar de 10 % livre (47,5 GB) | cerca de **6 GB** |
| Memória alta | −20 | a RAM cair abaixo da linha do Auto Care (80 %) | cerca de **2,1 GB** de RAM |

- **O HD externo resolve o disco.** Com 6 GB a menos em C:, a nota vai de 65 para 80 (Bom). Com 30 GB a menos, C: passa de 15 % livre e o vigia para de propor limpeza.
- **O HD externo não baixa a RAM.** RAM é ocupada por app aberto, não por arquivo guardado. A única ligação entre os dois é o arquivo de paginação: com C: cheio ele não cresce, e o Windows fecha app por falta de memória. Liberar C: tira esse risco, mas não muda os 93 %.
- **A RAM tem frente própria**, sem HD: encerrar processos esquecidos e acordar o assistente quando houver alerta.

## Resumo
Três frentes, pedidas pelo Antônio em 2026-12-19:

1. **Disco — mover para o HD externo.** Novo tipo de cartão `mover_externo`: copia arquivo ou pasta inteira para outra unidade, confere a cópia e só então manda o original para a Lixeira. WSL, Docker e OneDrive entram como medição e passo a passo, sem botão.
2. **RAM — processos esquecidos.** Novo grupo na tela Memória e novo cartão `encerrar_esquecidos`: processos de desenvolvimento sem janela, parados e cujo terminal já fechou. Só encerra no clique.
3. **RAM — alerta acorda o assistente.** Com aviso de memória ativo, o Folga dispara um turno do assistente (Claude ou GPT, pela assinatura). Ele analisa, propõe cartões e o processo morre ao fim do turno. Nada fica residente.

## Plano geral (etapas)
| Etapa | O quê | Onde roda | Saída |
|---|---|---|---|
| 1. Medir | Mapa do disco, esquecidos de hoje, pegada de um turno do assistente. Só leitura. | PC do Antônio, HD ligado | Números reais. Decide o que vale mover. |
| 2. Ganho sem código | Limpeza rápida do Folga (já existe) e esvaziar a Lixeira. | PC do Antônio | Quanto de C: volta sem mover nada. |
| 3. Contrato | Regras, tipos, rotas e esboços dos módulos. | qualquer sessão | Tracks destravados. |
| 4. Construir | Quatro sub-agentes em paralelo. | qualquer sessão (testes com pastas temporárias e sonda falsa) | Código com testes verdes. |
| 5. Provar ao vivo | QA no HD real com pasta de teste, antes de qualquer arquivo real. | PC do Antônio, HD ligado | Evidência. |
| 6. Usar | Primeira mudança real, com o clique do Antônio. Esvaziar a Lixeira. Conferir a nota. | PC do Antônio | Nota do Início. |
| 7. Documentar | `.claude/` atualizada. | qualquer sessão | Memória do projeto em dia. |

## Grafo de execução
```mermaid
graph LR
    M[01-track-medicao · F-21] --> CK{Checkpoint com o Antônio}
    C[01-track-contrato · F-22] --> D[02-track-disco-servidor · F-23]
    C --> R[02-track-ram-servidor · F-24]
    C --> T[02-track-telas · F-25]
    C --> A[02-track-assistente · F-26]
    CK --> Q
    D --> Q[03-track-integracao-qa · F-27]
    R --> Q
    T --> Q
    A --> Q
    Q --> Z[99-track-docs · F-28]
```

## Tracks e donos de arquivo
| Camada | Track | Arquivo | Ticket | Arquivos donos | Precisa do PC |
|---|---|---|---|---|---|
| 01 | Medição | `01-track-medicao.md` | F-21 | `scripts/disco-mapa.mjs`, `scripts/esquecidos-smoke.mjs`, `scripts/turno-pegada.mjs` | para rodar, sim |
| 01 | Contrato (lead) | `01-track-contrato.md` | F-22 | `.claude/requirements.md`, `.claude/project.md`, `.claude/adr/0007*`, `0008*`, `src/types.ts`, `src/server.ts`, `src/suggestions.ts`, `web/src/api.ts`, esboços | não |
| 02 | Disco: servidor | `02-track-disco-servidor.md` | F-23 | `src/drives.ts`, `src/pastas.ts`, `src/mover.ts`, `scripts/qa-mover.ts`, `scripts/mover-lote.ts`, testes deles | não |
| 02 | RAM: servidor | `02-track-ram-servidor.md` | F-24 | `probe/probe.cs`, `src/tests/fake-probe.mjs`, `src/esquecidos.ts`, `src/release.ts`, `src/watch.ts`, testes deles | não |
| 02 | Telas | `02-track-telas.md` | F-25 | `web/src/Arquivos.tsx`, `SuggestionCard.tsx`, `Memory.tsx`, `mock.ts`, estilos | não |
| 02 | Assistente | `02-track-assistente.md` | F-26 | `src/mcp.ts`, `src/agent.ts`, `src/agent-prompt.md`, `src/alerta.ts`, `web/src/health.ts`, `Assistente.tsx`, `Settings.tsx`, testes deles | não |
| 03 | Integração e QA (lead + Antônio) | `03-track-integracao-qa.md` | F-27 | `web/src/App.tsx` (só a prop `ask` de Arquivos), `scripts/qa-live.ts`, `scripts/qa-orfao.mjs`, a folga mínima em `src/alerta.ts` | sim |
| 99 | Documentação | `99-track-docs.md` | F-28 | `.claude/*` | não |

Regra do projeto, igual à da v2: **track não mexe em arquivo de outro dono.** Tipos, rotas e `suggestions.ts` são do lead. Se um track precisar de mudança no contrato, para e pede ao lead.

## Sub-agentes: a divisão em 10
Pedido do Antônio em 2026-12-19: duas equipes. Uma toca o código do Folga. A outra toca os arquivos na máquina dele.

### Equipe Folga (3)
| Agente | Papel | Tickets | Arquivos |
|---|---|---|---|
| `folga-backend` | escreve o servidor | F-22 inteiro, F-23, F-24 e, do F-26, os Prompts 1, 2, 3 e 4A | `src/**`, `probe/**`, `scripts/qa-mover.ts`, `scripts/mover-lote.ts`. No F-22, também `web/src/api.ts`, as duas entradas de `WHAT`, `.claude/requirements.md`, `.claude/project.md` e os ADR. |
| `folga-frontend` | escreve as telas | F-25 inteiro e, do F-26, os Prompts 4B e 5 | `web/src/**`, menos `api.ts` e `App.tsx`. Mais `src/tests/selection.test.ts` e `src/tests/health.test.ts`. |
| `folga-coordenador` | confere e coordena os dois | conferência de cada entrega; do F-27, os Prompts 1, 3 e 4A; F-28 | não escreve módulo. Só `web/src/App.tsx` (prop `ask`), a folga mínima em `src/alerta.ts`, `scripts/qa-orfao.mjs` e, no F-28, `.claude/*`. |

**Ordem da equipe Folga:**
1. `folga-backend` faz o F-22. Enquanto isso, `folga-frontend` só lê os briefs e as telas atuais.
2. `folga-coordenador` confere o F-22. Passou: o contrato está valendo.
3. `folga-backend` faz o **F-23 primeiro**, porque ele destrava a equipe de arquivos. Em paralelo, `folga-frontend` faz o F-25.
4. `folga-backend` segue com o F-24 e depois com a parte de servidor do F-26. `folga-frontend` faz a parte de telas do F-26 depois do F-25.
5. `folga-coordenador` fecha: F-27 (Prompts 1, 3 e 4A) e F-28.

Com um agente só de back-end, F-23, F-24 e F-26 viram fila. O paralelismo cai de quatro janelas para duas.

**O que o coordenador confere em cada entrega:**
- só arquivos do dono foram alterados;
- `npm test`, `npm run typecheck` e `npm run build`, contra a linha de base medida no Windows antes de começar;
- cada item de cada prompt do brief, e a seção "IMPORTANTE";
- as regras: nenhum `unlink` em original, nenhum encerramento à força fora de `endForgotten`, nenhuma dependência nova, nenhuma mensagem de erro com caminho;
- um commit por ticket conferido. Sem push (`CLAUDE.md`): quem sobe é o Antônio.

O coordenador **devolve ao dono** o que falhar e não reescreve módulo. Na terceira devolução do mesmo ticket, para e chama o Antônio.

### Equipe Arquivos (7)
| Agente | Papel |
|---|---|
| `arquivos-gerente` | gerencia os tickets A-01 a A-16: ordem, fila de disco, lotes, OK do Antônio, evidência. Não move nada. |
| `arquivos-exec-1` a `arquivos-exec-6` | tocam os tickets: medir, classificar, provar e mover em lotes. |

Os tickets, as regras e os sete passos de um lote estão em `equipe-arquivos.md`. Resumo:

| Fase | Tickets | O quê | Depende de |
|---|---|---|---|
| 1. Medir | A-01 a A-06 | mapa do disco, HD, esquecidos, pegada de um turno, ganho sem mover. É o F-21, mais três medições. | nada |
| 2. Classificar | A-07 a A-12 | seis fatias do mapa, cada item com `vai`, `perguntar` ou `fica` | A-01 |
| 3. Provar | A-13, A-14 | pasta de teste no HD real. É o Prompt 2 do F-27. | F-23 conferido |
| 4. Mover | A-15, A-16.n | lotes pelo `scripts/mover-lote.ts`. É o Prompt 4B do F-27. | A-13, A-14 e o OK do Antônio por lote |

Esta equipe só roda no PC, com o HD ligado.

### Como as duas equipes se falam
```mermaid
graph LR
    subgraph Folga
        B1[backend · F-22] --> V{coordenador confere}
        V --> B2[backend · F-23]
        V --> FE1[frontend · F-25]
        B2 --> B3[backend · F-24]
        B3 --> B4[backend · F-26 servidor]
        FE1 --> FE2[frontend · F-26 telas]
        B4 --> Q[coordenador · F-27 e F-28]
        FE2 --> Q
    end
    subgraph Arquivos
        M[exec 1 a 6 · medir] --> CK{checkpoint com o Antônio}
        CK --> CL[exec 1 a 6 · classificar]
        CL --> P[provar no HD]
        P --> L[lotes, um por vez]
    end
    B2 -- motor conferido --> P
    M -- pico de um turno, passo a passo de WSL e Docker --> B4
    L -- antes e depois --> Q
```

- `arquivos-gerente` → `folga-coordenador`: o pico de um turno (A-03), o passo a passo conferido de WSL e Docker (A-05), a evidência da prova (A-13, A-14) e os números de antes e depois.
- `folga-coordenador` → `arquivos-gerente`: o aviso de que o F-23 passou na conferência. Antes disso, nenhum arquivo real é movido.

### Com menos agentes
A máquina está com a memória em 93 %. Se ela não aguentar dez de uma vez, a ordem de valor é: `folga-backend`, `arquivos-exec-1` (o mapa), `arquivos-gerente`, `folga-frontend`, `folga-coordenador`, e depois os outros executores.

## Instruções por janela
Vale para quem rodar por janelas, uma por track, sem a divisão em 10 acima.

**Camada 01, duas janelas em paralelo:**

| Janela | Arquivo | Conteúdo |
|---|---|---|
| 1 | `01-track-medicao.md` | Três scripts só de leitura. Rodar no PC e levar os números ao Antônio. |
| 2 | `01-track-contrato.md` | Regras R37 a R43, tipos, rotas, esboços. Termina com `npm test` e `npm run typecheck` verdes. |

**Quando `01-track-contrato.md` terminar, quatro janelas em paralelo:**

| Janela | Arquivo | Conteúdo |
|---|---|---|
| 3 | `02-track-disco-servidor.md` | Unidades, pastas grandes e o motor de copiar, conferir e mandar para a Lixeira. |
| 4 | `02-track-ram-servidor.md` | Hora de início na sonda, esquecidos, encerrar com registro, vigia. |
| 5 | `02-track-telas.md` | Arquivos (destino, pastas grandes, movidos), cartão com progresso, grupo Esquecidos. |
| 6 | `02-track-assistente.md` | Ferramentas MCP, tipos novos de sugestão, alerta acorda o assistente. |

Com menos janelas, a ordem de valor é: 3 e 5 (disco), depois 4, depois 6.

**Quando as quatro terminarem e o checkpoint da medição estiver fechado:** `03-track-integracao-qa.md`, no PC, com o HD ligado.

**Por último:** `99-track-docs.md`.

## Resumo das tracks
### 01-track-medicao (F-21)
- **Prompts:** 3 · **Depende de:** nada · **Paralelo com:** `01-track-contrato` · **Bloqueia:** `03-track-integracao-qa`
- **O que faz:** mede, sem alterar nada, onde estão os 433 GB de C:, qual é o HD, quanto da RAM está em esquecidos e quanto um turno do assistente pesa.

### 01-track-contrato (F-22)
- **Prompts:** 5 · **Depende de:** nada · **Paralelo com:** `01-track-medicao` · **Bloqueia:** todos os `02-*`
- **O que faz:** escreve a lei (R37 a R43, ADR 0007 e 0008), os tipos, as rotas e os esboços. Troca os `if` em cadeia de `suggestions.ts` por um `switch` que recusa tipo desconhecido.

### 02-track-disco-servidor (F-23)
- **Prompts:** 4 · **Depende de:** `01-track-contrato` · **Paralelo com:** os outros `02-*`
- **O que faz:** `drives.ts`, `pastas.ts`, `mover.ts` e o roteiro de QA do motor.

### 02-track-ram-servidor (F-24)
- **Prompts:** 4 · **Depende de:** `01-track-contrato` · **Paralelo com:** os outros `02-*`
- **O que faz:** `startedAt` na sonda, `esquecidos.ts`, `endForgotten` em `release.ts`, proposta do vigia.

### 02-track-telas (F-25)
- **Prompts:** 4 · **Depende de:** `01-track-contrato` · **Paralelo com:** os outros `02-*`
- **O que faz:** tudo o que o Antônio vê e clica.

### 02-track-assistente (F-26)
- **Prompts:** 5 · **Depende de:** `01-track-contrato` · **Paralelo com:** os outros `02-*`
- **O que faz:** o assistente enxerga unidades, pastas e esquecidos, propõe os tipos novos e acorda sozinho com alerta.

### 03-track-integracao-qa (F-27)
- **Prompts:** 4 · **Depende de:** todos os `02-*` e do checkpoint da medição
- **O que faz:** junta, reinicia o servidor, prova ao vivo no HD real e mede a pegada.

### 99-track-docs (F-28)
- **Prompts:** 1 (PROMPT FINAL) · **Depende de:** `03-track-integracao-qa`
- **O que faz:** atualiza `.claude/`.

## Fluxo de mover um item (R37)
```mermaid
sequenceDiagram
    participant U as Antônio
    participant T as Tela
    participant S as Servidor
    participant H as HD externo
    participant L as Lixeira
    U->>T: marca itens e escolhe o destino
    T->>S: POST /api/suggestions (mover_externo)
    S->>S: confere cada item e a unidade pelo disco
    S-->>T: cartão com a lista real
    U->>T: Aprovar
    T->>S: POST .../approve
    S->>S: confere tudo de novo (R21)
    loop cada arquivo
        S->>H: copia para nome.folga-parcial
        S->>H: relê e compara SHA-256
        S->>H: renomeia para o nome final
    end
    S->>L: original (só depois de tudo conferido)
    S-->>T: resultado: copiado, conferido, na Lixeira
```

```mermaid
stateDiagram-v2
    [*] --> Conferindo
    Conferindo --> Recusado: item ou unidade inválidos
    Conferindo --> Copiando
    Copiando --> Falhou: HD saiu, sem espaço, arquivo mudou
    Copiando --> Verificando
    Verificando --> Falhou: hash diferente
    Verificando --> NaLixeira: original saiu de C:
    Verificando --> CopiadoOriginalFicou: original em uso
    Falhou --> [*]: original intacto
    NaLixeira --> [*]
    CopiadoOriginalFicou --> [*]: tentar de novo só manda para a Lixeira
```

## Regras de negócio validadas no gate (Fase 0.B)
Respostas do Antônio em 2026-12-19. A numeração R37 a R43 é a que o `01-track-contrato` grava em `.claude/requirements.md`.

### Dimensão 1 — Regra de negócio exata
**1. Alcance**
- **Pergunta:** o plano cobre só o disco, ou disco e RAM?
- **Recomendação:** só o disco, com a RAM em plano à parte.
- **Decisão:** Ajustar → **disco e RAM**.
- **Regra final:** três frentes neste pacote. O HD só entra na de disco.

**2. O original depois da cópia**
- **Pergunta:** depois de copiar e conferir, o original vai para a Lixeira ou é apagado de vez?
- **Recomendação:** Lixeira, pela R22 que já existe.
- **Decisão:** Confirmar.
- **Regra final (R37):** mover é copiar, conferir e só então mandar o original para a Lixeira.
  - Conferir é: mesmo tamanho e mesmo SHA-256, com o destino relido depois do `fsync`; e o original com o mesmo tamanho e a mesma data de modificação de antes da cópia.
  - A cópia nasce como `nome.folga-parcial` e só ganha o nome final depois de conferida.
  - Nunca sobrescreve. Se já existe no destino um arquivo igual, conta como copiado. Se existe um diferente, o item é recusado.
  - O espaço em C: só volta quando o Antônio esvaziar a Lixeira. O resultado do cartão diz quantos GB estão esperando lá.
  - O resultado fala em "copiados e conferidos", nunca em "liberados": liberado é o que o disco mostrar depois (mesmo espírito da R08).

**3. O que pode ir**
- **Pergunta:** só arquivos parados, qualquer arquivo grande, ou pastas inteiras também?
- **Recomendação:** só arquivos parados das seis pastas.
- **Decisão:** Ajustar → **pastas inteiras também, inclusive projetos de código**.
- **Regra final (R39):** arquivo comum ou pasta inteira. Isto emenda a R21 e a R28 **só para o tipo `mover_externo`**; para a Lixeira e para a busca de arquivos parados as duas seguem como estão.
  - Um projeto de código vai como unidade (a pasta que tem o marcador da D20). Arquivo solto de dentro de projeto continua de fora.
  - Pasta com link ou junção dentro é recusada inteira, com o motivo.
  - As pastas conhecidas do Windows (Downloads, Área de Trabalho, Documentos, Imagens, Vídeos, Músicas) não vão inteiras: só o que está dentro delas.
  - Um cartão não aceita item dentro de outro item.
  - Proposta de máquina (assistente ou vigia) só vale para item parado: nada modificado dentro há `staleDays`. Na tela, o Antônio escolhe vendo a lista (mesma assimetria que `suggestions.ts` já aplica a apps).

**4. Projetos de código**
- **Pergunta:** copiar `node_modules` e ambientes virtuais Python?
- **Recomendação:** não copiar.
- **Decisão:** Confirmar.
- **Regra final (R39):** em pasta de projeto não são copiados `node_modules`, pasta com `pyvenv.cfg` e `__pycache__`. O cartão mostra quantos GB ficam de fora e avisa que se refazem (`npm install`, `python -m venv`). O original inteiro vai para a Lixeira.

**5. WSL e Docker**
- **Pergunta:** medir e guiar, automatizar ou deixar de fora?
- **Recomendação:** medir e guiar.
- **Decisão:** Confirmar.
- **Regra final (R40):** o Folga mostra quanto ocupam, como informação, sem botão (igual à Lixeira na D17). O assistente dá o passo a passo oficial e isso nunca vira sugestão. Os comandos têm que ser conferidos na documentação oficial antes de entrar no prompt.

**6. Limite de pastas**
- **Pergunta:** até onde o Folga procura pasta para mover?
- **Recomendação:** o perfil do usuário, sem `AppData`.
- **Decisão:** Confirmar.
- **Regra final (R39):** só dentro de `%USERPROFILE%`. Ficam de fora `AppData` e toda pasta da raiz do perfil cujo nome começa com ponto (`.ssh`, `.claude`, `.config`: chaves e configurações).

**7. Processos esquecidos**
- **Pergunta:** o Folga pode encerrar processo sem janela, ou só mostrar?
- **Recomendação:** encerrar com clique, com exceção escrita ao ADR 0003.
- **Decisão:** Confirmar.
- **Regra final (R41, R42):**
  - **Esquecida** é a árvore de processos que, ao mesmo tempo: é da sessão do usuário, acessível, fora da árvore do Folga e fora de `SYSTEM_PROCESSES`; tem raiz **órfã** (o pai não existe mais, ou o pid do pai foi reaproveitado por um processo que começou depois do filho); não tem janela visível em nenhum processo; e está **parada há `idleMinutes`**, contados desde que o Folga subiu ou desde a última leitura em que a árvore passou da linha de ocupado (R04), o que for mais recente.
  - Sem `startedAt` (sonda antiga), nada é esquecido. Falha para o lado seguro.
  - **Só são encerrados** os processos de nome `node`, `python`, `deno` ou `bun`. `cmd`, `powershell` e tudo o que estiver no "nunca fechar" não são tocados.
  - Só por cartão aprovado (R20), com confirmação em dois passos. **Nunca pelo Auto Care.** O vigia pode propor, com os freios da R30.
  - No clique, o servidor confere cada raiz de novo pelo par pid + hora de início. Árvore que já saiu conta como "já saiu". Árvore que deixou de ser esquecida recusa o cartão inteiro (R09, R21).
  - Mede `availPhys` 5 s depois (R08) e grava no registro (R14) com resultado `encerrado`.
  - O rótulo diz o que é sem mostrar a linha de comando: executável mais o nome do script ou pacote, até 80 caracteres. A linha de comando crua nunca vai para a tela nem para o modelo, porque pode ter token.

**8. Alerta acorda o assistente** (pedido no meio da sessão)
- **Pedido:** o assistente monitora pela assinatura do Claude ou do GPT, é ativado quando há alerta e desligado ao terminar, para não ocupar RAM.
- **Regra final (R43, emenda a D21):**
  - Ligado por `agentOnAlert` em Ajustes. Padrão **desligado** (decisão derivada, abaixo).
  - **Gatilho:** aviso de memória ativo (R26) em dois ciclos seguidos de 1 min e existindo há pelo menos 3 min, sem cartão pendente de `liberar_memoria` nem de `encerrar_esquecidos`. A regra vem primeiro, porque não gasta assinatura; o modelo entra quando a regra não resolveu.
  - **Freio:** um turno automático por hora, no máximo seis em 24 h, gravado em `alert.json` para valer depois de reinício. Nunca com outro turno rodando (R25). Turno automático nunca apaga a conversa aberta.
  - **Folga mínima:** não acorda com a memória em nível crítico (97 %) nem com menos de **[A VALIDAR] MB** disponíveis. O turno em si ocupa RAM, e ele nasce justo na hora do aperto. O número sai da medição do F-21.
  - **O turno:** mensagem montada pelo servidor com os números lidos na hora, marcada como automática na conversa. Provedor de `agentProvider`. Teto de 120 s e o processo morre ao fim (R25). Nada fica residente.
  - **R20 inteira:** o turno só propõe cartões, com aviso do Windows (R31). Fechar sozinho continua sendo só do Auto Care, por regra.

### Dimensão 2 — RBAC e permissões
Não se aplica como RBAC: o app é de um usuário só, na máquina dele. O que vale é a segurança local, que este pacote mantém e estende:
- Todo POST e PUT novo exige o `ui-token` (R16).
- **Emenda à R16b:** o `agent-token` passa a valer também em `POST /api/folders/scan`, que só lê. Continua sem aprovar, liberar ou mudar ajustes.
- Quem pode propor: tela, assistente e vigia. Quem executa: só o clique (R20).

### Dimensão 3 — Erros e exceções
Derivadas do que o código já faz (R21, R22, M4, M5). Não foram perguntadas uma a uma: **revisar**.
- Item ou unidade inválidos **antes de começar** recusam o cartão inteiro e nada é copiado (R21).
- Falha **durante** a cópia é por item: o parcial é apagado, o original fica intacto, os outros itens seguem.
- HD desconectado, sem espaço, arquivo mudando durante a cópia, hash diferente: item `falhou`, com motivo curto e sem caminho (R17).
- Original em uso na hora da Lixeira: `copiado, original ficou`. Tentar de novo acha a cópia igual no destino e só manda para a Lixeira.
- Espaço no destino conferido antes: livre maior ou igual à soma do que será copiado mais 1 GB.
- FAT32: arquivo de 4 GB ou mais é recusado com o motivo.
- Servidor reiniciado no meio: o cartão volta a `pendente`. Sobram só arquivos `.folga-parcial` no HD.
- Sem botão de cancelar na v1. Matar o servidor no meio deixa todos os originais intactos.

### Dimensão 4 — Dados históricos e legados
- `suggestions.json` antigo: os tipos novos só somam. `progress` nunca é lido do arquivo.
- `settings.json`: entra um campo, `agentOnAlert`. Um servidor **antigo** que leia esse arquivo recusa o campo e cai nos padrões (R34). O contrato passa a **ignorar campo desconhecido na leitura do disco** e seguir recusando no PUT, para isso não se repetir.
- Nenhum campo de destino em Ajustes: a unidade é escolhida a cada cartão. A letra muda de um dia para o outro, e assim não há ajuste para ficar velho.
- Interface nova sobre servidor velho (armadilha de 2026-10-19): sem `/api/drives` ou sem `forgotten` no estado, a tela esconde o que é novo em vez de quebrar.
- Arquivos já movidos à mão antes desta versão não entram em `moves.jsonl`.

### Decisões derivadas, para o Antônio revisar
| # | Decisão | Por quê |
|---|---|---|
| A | **OneDrive fica de fora** de `mover_externo` e entra como informação, junto de WSL e Docker. | Mover para fora do OneDrive apaga da nuvem, e arquivo só na nuvem seria baixado para ser copiado. O que libera C: ali é o "Liberar espaço" do próprio OneDrive. Se o mapa do F-21 mostrar que quase tudo está no OneDrive, rever. |
| B | Destino fixo: `<letra>:\Folga\<letra de origem>\<caminho original>`. | O caminho espelhado diz de onde o arquivo veio. Trazer de volta é arrastar. |
| C | Sem "Trazer de volta" na v1. `moves.jsonl` e a lista "Movidos para o HD" dizem onde cada coisa está. | Menor diff que resolve. |
| D | `cmd` e `powershell` órfãos não são encerrados. | A R05 fica inteira. Quando o `node` filho morre, o `cmd /c` que o esperava sai sozinho. |
| E | `agentOnAlert` nasce desligado. | Se os ajustes forem perdidos (R34), o Folga não gasta assinatura em silêncio. O QA liga em Ajustes. |
| F | O vigia não propõe `mover_externo` na v1. | Medir pastas é caro. Fica para depois do uso real. |
| G | A equipe de arquivos move pela linha de comando (`scripts/mover-lote.ts`), com o seu OK a cada lote, sem passar pelo cartão do app. | Você pediu agentes tocando os arquivos, e assim o disco alivia antes de as telas ficarem prontas. O motor, os limites da R39 e a Lixeira são os mesmos do cartão. A R20 continua valendo para o assistente de dentro do app. A alternativa é tudo pelo cartão, com o seu clique, depois do F-25. |

### Pergunta aberta
- **P08** — Cartão vindo de turno automático pode ser aprovado sozinho? **Recomendação: não.** A D19 registra que aprovação automática de ação do agente já foi barrada uma vez, e o que o modelo acrescenta à regra é julgamento, que é o que pede clique. O pacote é escrito com a R20 inteira. Se a resposta mudar, vira ticket novo com ADR próprio.

## Análise de impacto (Fase 2.5)
| Dependente | Impacto | Ação |
|---|---|---|
| `src/suggestions.ts`: `add()` e `approve()` escolhem por `if` em cadeia, e o último ramo é a limpeza rápida | **ALTO.** Um tipo novo cairia em "apagar temporários". | F-22 troca por `switch` com recusa no `default`, antes de qualquer tipo novo existir. Teste cobre. |
| `web/src/SuggestionCard.tsx`: `WHAT` é `Record` por tipo | MÉDIO. O typecheck quebra. | F-22 acrescenta as duas entradas. O resto do arquivo é da F-25. |
| `src/files.ts`: `allowedRoots()` e `inspect()` valem para a Lixeira | **ALTO se mexer.** Alargar ali alargaria a Lixeira. | Ninguém altera. `pastas.ts` tem os próprios limites (R39). F-22 só exporta os utilitários (`inside`, `walk`, `newBudget`, `run`, `runPS`). |
| `warnings.disk()`: alimenta avisos, saúde, vigia e `ver_disco` | **ALTO se mexer.** O HD apareceria como "Pouco espaço no disco E:". | Ninguém altera. Unidades de destino saem de `drives.ts`. |
| `src/server.ts`, checagem do `agent-token` | MÉDIO | F-22 estende para `/api/folders/scan`, com teste em `http.test.ts`. |
| `mergeSettings` recusa campo desconhecido também na leitura do disco | MÉDIO (R34) | F-22: ignora na leitura, recusa no PUT. Teste. |
| `ProbeProcess.startedAt` | BAIXO. Campo opcional, como `windowCount`. | F-24 na sonda e na sonda falsa. |
| `MemoryState.forgotten` no SSE a cada 2 s | BAIXO (R18) | No máximo 50 linhas. Rótulo por cache, nunca PowerShell por leitura. |
| `src/release.ts`: registro e medição | MÉDIO | F-24 acrescenta `endForgotten` sem tocar em `release()`. |
| `src/watch.ts`: `memoryPlan` | MÉDIO | F-24 acrescenta o plano de esquecidos só quando não há app parado. Os testes atuais seguem valendo. |
| `src/agent.ts`: `KINDS` e `KIND_BY_TIPO` | BAIXO | F-26. |
| Aprovar que dura minutos (cópia grande) | MÉDIO | `Suggestion.progress` pelo SSE `suggestions`, no máximo 1 por segundo. O cartão mostra andamento também para quem reabriu a janela. |
| Pegada (R18) | MÉDIO | Cópia e hash por stream. Medição de pastas só a pedido, nunca no ciclo do vigia. F-27 mede. |
| Lixeira menor que a pasta enviada | MÉDIO | O Windows pergunta se apaga de vez (`AllDialogs`). F-27 prova ao vivo. |

## Riscos que o Antônio precisa conhecer
1. **O HD passa a ser a única cópia** depois que a Lixeira for esvaziada. HD externo não é backup. O que for insubstituível merece uma segunda cópia.
2. **O espaço não volta na hora.** Volta ao esvaziar a Lixeira.
3. **Projeto movido precisa de `npm install`** para voltar a rodar.
4. **Encerrar esquecido é à força.** É a exceção ao ADR 0003, limitada a `node`, `python`, `deno` e `bun` órfãos, sem janela e parados.
5. **O turno automático gasta assinatura e RAM**, e é disparado na hora do aperto. Por isso o freio e a folga mínima.
6. **Dez agentes na mesma máquina, com a memória em 93 %, pesam no problema que o plano quer resolver.** Quanto cada um ocupa aí não foi medido. Por isso: comando pesado (`npm test`, `npm run build`, typecheck, varredura, cópia) é um por vez em cada equipe, e há uma ordem para rodar com menos agentes.
7. **Linha de base dos testes.** No contêiner Linux desta sessão, o typecheck passou e 14 de 17 suítes ficaram verdes. `files`, `http` e `suggestions` falharam recusando caminhos; a causa não foi confirmada. Antes do primeiro ticket, rodar `npm test` no Windows e anotar o resultado: é contra ele que o coordenador confere.

## A validar (nenhum número abaixo foi medido)
- Quanto dos 433 GB de C: está em pasta que pode ir. Mede o F-21.
- Letra, formato e espaço livre do HD. Mede o F-21.
- Quanto da RAM está em esquecidos hoje. O 1,4 GB sem janela é de 2026-10-19 e inclui processo com dono vivo.
- Pegada de um turno do assistente, para fechar a folga mínima da R43.
- Onde ficam os `.vhdx` de WSL e Docker nesta máquina, e os comandos oficiais de mudança.
- Se o `st.blocks` do Node distingue arquivo só na nuvem do OneDrive.

## Arquivos criados e editados
**Criados:** `src/drives.ts`, `src/pastas.ts`, `src/mover.ts`, `src/esquecidos.ts`, `src/alerta.ts`, os testes de cada um, `scripts/disco-mapa.mjs`, `scripts/esquecidos-smoke.mjs`, `scripts/turno-pegada.mjs`, `scripts/qa-mover.ts`, `scripts/mover-lote.ts`, `scripts/qa-orfao.mjs`, `.claude/adr/0007-mover-para-outra-unidade.md`, `.claude/adr/0008-encerrar-processos-esquecidos.md`, `.claude/fluxo-disco-externo.md`.

**Editados:** `src/types.ts`, `src/server.ts`, `src/suggestions.ts`, `src/files.ts` (só `export`), `src/release.ts`, `src/watch.ts`, `src/mcp.ts`, `src/agent.ts`, `src/agent-prompt.md`, `probe/probe.cs`, `src/tests/fake-probe.mjs`, `web/src/api.ts`, `Arquivos.tsx`, `SuggestionCard.tsx`, `Memory.tsx`, `Assistente.tsx`, `Settings.tsx`, `health.ts`, `mock.ts`, e os `.md` de `.claude/`.

**Dados novos em `%LOCALAPPDATA%\Folga\`:** `moves.jsonl` (o que foi movido e para onde) e `alert.json` (as horas dos últimos turnos automáticos, para o freio da R43 sobreviver a reinício). E a pasta `equipe-arquivos\`, com o mapa, as fatias, os lotes e o diário da equipe de arquivos: tem os caminhos do Antônio e fica fora do git.

**Dependência nova:** nenhuma.

## Quando o kanban receber os cartões
A regra do projeto é que o brief de cada ticket mora só no kanban. Ao criar os cartões F-21 a F-28 com o conteúdo destes arquivos, o kanban vira a fonte e esta pasta pode ser apagada.
