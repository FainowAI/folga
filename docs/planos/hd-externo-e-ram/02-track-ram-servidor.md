# Track: RAM, lado do servidor (F-24)

## Cabeçalho de execução
- **Arquivo:** `02-track-ram-servidor.md`
- **Na divisão em 10:** `folga-backend`, depois do F-23.
- **Depende de:** `01-track-contrato` concluído
- **Roda em paralelo com:** `02-track-disco-servidor`, `02-track-telas`, `02-track-assistente`
- **Bloqueia:** `03-track-integracao-qa`
- **Arquivos donos:** `probe/probe.cs`, `src/tests/fake-probe.mjs`, `src/esquecidos.ts`, `src/release.ts`, `src/watch.ts`, `src/tests/esquecidos.test.ts`, `src/tests/release.test.ts`, `src/tests/watch.test.ts`, `scripts/esquecidos-smoke.mjs`

Não inicie antes de o contrato estar no branch. Leia `00-execucao.md` para o grafo e as regras.

## Contexto da feature
A tela do Antônio mostra memória em 93 % e nenhum app parado. Em 2026-10-19, 1,4 GB estava em processos sem janela, quase todos `node`, `cmd` e `conhost`. Parte deles é de terminal ou de agente que já fechou: ninguém mais vai usar, e o Folga não tem como fechá-los do jeito normal, porque não há janela para receber `WM_CLOSE`.

Este track entrega: a hora de início de cada processo na sonda, a função que acha as árvores esquecidas, o encerramento com medição e registro, e a proposta do vigia.

**Não toque em `types.ts`, `server.ts` nem `suggestions.ts`.** Se a assinatura não servir, pare e fale com o lead.

## Regras aplicáveis
- **R41** — o que é esquecido. **R42** — encerrar: só por cartão, nunca pelo Auto Care, só `node`, `python`, `deno` e `bun`.
- **R05 inteira** — nada do "nunca fechar" é encerrado, nem `cmd`, nem `powershell`.
- **R08** — quanto voltou é o disponível depois menos o de antes. **R14** — vai para o registro.
- **ADR 0004** — nada de `EmptyWorkingSet`. **ADR 0008** — a exceção que este track implementa.
- **R18** — a leitura a cada 2 s não pode ficar mais cara. **R30** — os freios do vigia.
- Agente do kanban não roda PowerShell nem `csc.exe` direto: `node scripts/probe-smoke.mjs`.

## Prompts

## PROMPT 1 — Sonda: hora de início de cada processo

### Contexto
`probe/probe.cs` já chama `GetProcessTimes` para somar o tempo de CPU, e descarta a hora de criação. Sem ela não dá para saber se o pid do pai foi reaproveitado. O comentário de `parentOf` em `src/classify.ts` registra exatamente essa falta.

### Tarefa
1. Em `probe/probe.cs`, no laço que monta cada processo: converter a hora de criação (`FILETIME`) para epoch em milissegundos e acrescentar `"startedAt":<número>` ao JSON do processo. Quando a hora não puder ser lida (processo inacessível), **omita o campo**.
2. Em `src/tests/fake-probe.mjs`: todo processo falso ganha `startedAt`. Acrescente, ligada por `FAKE_ORPHAN_MB`, uma árvore órfã: um `cmd.exe` cujo `ppid` não existe na lista, com um `node.exe` filho do tamanho pedido, os dois sem janela e com `cpuTimeMs` parado. O comando `kill` já remove o processo e devolve a memória.
3. `scripts/probe-smoke.mjs` passa a conferir que pelo menos um processo veio com `startedAt` plausível (no passado, depois de 2020).

### Referências
- `probe/probe.cs`, por volta da linha 415: onde `GetProcessTimes` é chamado.
- `src/types.ts`: `ProbeProcess.startedAt?`.
- `.claude/adr/0002-sonda-nativa-csharp-com-csc.md` e a D10: a sonda roda pelo `Add-Type`.

### IMPORTANTE — Não quebre o que já funciona
- Campo novo só. Nenhum campo existente muda de nome ou de formato.
- Nenhuma chamada nova por processo: a hora já vem do `GetProcessTimes` que existe.
- A sonda continua compilando com o `csc.exe` do .NET Framework 4.x: sem sintaxe de C# moderno.

## PROMPT 2 — `src/esquecidos.ts`: achar as árvores esquecidas

### Contexto
O esboço já existe com a assinatura final. `src/classify.ts` é o modelo de função pura com histórico.

### Tarefa
**A. `findForgotten(snap, hist, settings, ctx)`** — pura, sem `node:*`, sem relógio.

1. **Órfão:** processo cujo pai não está na leitura, **ou** cujo pai tem `startedAt` maior que o dele (pid reaproveitado). Processo sem `startedAt` nunca é raiz e nunca entra em árvore.
2. **Raiz:** órfão da sessão do usuário, acessível, fora de `ctx.selfPids` e cujo nome não está em `SYSTEM_PROCESSES`.
3. **Árvore:** a raiz e os descendentes, seguindo `ppid` só quando o filho começou depois do pai. Guarda contra laço.
4. **Descarta a árvore** se algum processo dela tem janela visível, é de outra sessão, está em `selfPids` ou não é acessível.
5. **Parada:** some o delta de CPU de todos os pids da árvore desde a leitura anterior (`hist.cpu`), em % de um núcleo. Acima de `busyCpuPercent`: `quietSince[id]` vira `ctx.now`. Árvore nova: `quietSince[id]` começa em `max(ctx.startedAt, ctx.now)` na primeira vez em que é vista. É esquecida quando `ctx.now − quietSince[id] ≥ idleMinutes`.
6. **O que seria encerrado:** só os pids da árvore cujo nome, sem `.exe` e em minúsculas, está em `FORGOTTEN_NAMES` **e não** está em `settings.neverClose`. Árvore sem nenhum pid assim não aparece.
7. **Saída:** `id` é `${pid}:${startedAt}` da raiz; `label` é o nome do maior processo encerrável; `bytes` é a soma do working set privado da árvore; maiores primeiro.
8. O histórico devolvido só guarda pids e ids que ainda existem.

**B. `labelFromCommandLine(name, commandLine)`** — pura. Devolve o executável mais as duas últimas partes do primeiro argumento que não começa com `-` nem `/`, até 80 caracteres, sem caractere de controle. Sem argumento útil, devolve só o nome. Nunca devolve o que vem depois de `=`.

**C. `createForgottenLabels(deps)`** — cache por id.
- `apply(lista)`: troca o `label` pelo do cache quando houver e agenda a consulta dos ids que faltam. Nunca espera.
- A consulta é um script fixo de PowerShell (`Get-CimInstance Win32_Process`, `ProcessId` e `CommandLine`), com os pids por stdin, pelo `runPS` de `files.ts`. `deps.lookup` troca em teste.
- No máximo uma consulta a cada 30 s e uma por vez. Id que sumiu sai do cache.
- A linha de comando vira rótulo e é descartada. Ela não é guardada, não vai para o log e não sai do módulo.

Testes em `src/tests/esquecidos.test.ts`:
- pai ausente é órfão; pai vivo não é;
- pai com `startedAt` depois do filho é órfão (pid reaproveitado);
- janela em qualquer processo da árvore descarta a árvore;
- CPU acima da linha zera o tempo parado; abaixo, acumula;
- nada é esquecido antes de `idleMinutes` desde que o Folga subiu;
- `cmd` órfão com `node` filho: só o pid do `node` em `pids`;
- `node` no "nunca fechar" do usuário: a árvore some da lista;
- árvore só de `cmd` e `conhost`: não aparece;
- árvore do próprio Folga, de outra sessão e de sistema: não aparecem;
- sonda antiga, sem `startedAt`: lista vazia;
- `labelFromCommandLine`: `node C:\x\node_modules\vite\bin\vite.js --port 5173` vira `node · bin\vite.js`; `node server.js --token=segredo` não contém `segredo`; linha vazia devolve o nome;
- o cache de rótulos não consulta duas vezes o mesmo id e não espera.

### Referências
- `src/classify.ts`: `parentOf`, `NOT_A_PARENT` e o cálculo de CPU por pid.
- `src/protegidos.ts` e `src/tests/protegidos.test.ts`: forma de função pura com teste.
- `.claude/requirements.md`: R02, R04, R05, R41.

### IMPORTANTE — Não quebre o que já funciona
- Não altere `classify.ts` nem `protegidos.ts`. Os grupos da tela Memória seguem iguais: os esquecidos são uma lista à parte, e os mesmos processos continuam contados em "Sistema e protegidos".
- `findForgotten` roda a cada 2 s: sem PowerShell, sem disco, sem alocação por processo além do necessário (R18).
- A linha de comando crua nunca sai do módulo.

## PROMPT 3 — `src/release.ts`: encerrar com medição e registro

### Contexto
`release()` fecha apps com `WM_CLOSE`, mede e grava no registro. O esboço de `endForgotten` devolve 501. `suggestions.ts` já o chama no clique do cartão.

### Tarefa
Implementar `endForgotten(ids)` em `createReleaser`:

1. `busy` como em `release()`: uma operação por vez, 409 se ocupado. 503 sem estado.
2. **Conferir de novo (R42)**, para cada id:
   - está em `getState().forgotten`: segue;
   - não está, e o par pid + `startedAt` da raiz **não** existe mais em `getProcesses()`: já saiu, pula;
   - não está, mas o processo ainda existe: deixou de ser esquecido. **Recusa o pedido inteiro**, com 409 e "um dos processos voltou a ser usado".
3. Junta os `pids` das árvores que seguem. Confere que cada pid ainda existe com o mesmo nome. Manda `{ type: 'kill', pids }` para a sonda.
4. Espera `measureWaitMs` e a próxima leitura, como `release()` faz, e mede `availBefore` e `availAfter` (R08).
5. Resultado por árvore: `{ key: id, name: label, outcome }`, com `encerrado` quando nenhum dos pids segue vivo e `recusado` quando algum segue.
6. Grava uma linha em `log.jsonl` com `origin: 'manual'` (R14).
7. As árvores encerradas entram em `freed`, como os apps liberados.

Testes em `src/tests/release.test.ts`, com sonda falsa: caminho feliz com registro e medição; árvore que já saiu é pulada; árvore que voltou a ser usada recusa tudo e nada é encerrado; ocupado devolve 409; pid com outro nome não é encerrado.

### Referências
- `src/release.ts`: `release()`, `nextState()` e a gravação do registro.
- `.claude/adr/0008-encerrar-processos-esquecidos.md`.

### IMPORTANTE — Não quebre o que já funciona
- `release()` não muda. Os testes atuais passam sem alteração.
- O `kill` de `mayForceQuit` segue como está (P03).
- Nenhum caminho novo é chamado pelo Auto Care. Confira em `src/autocare.ts` e `src/server.ts`: o Auto Care só chama `release()`.

## PROMPT 4 — `src/watch.ts`: o vigia propõe os esquecidos

### Contexto
Hoje, com memória alta e nenhum app parado, `memoryPlan` devolve `null` e o vigia fica calado. É o caso da tela do Antônio.

### Tarefa
1. Nova função pura `forgottenPlan(state, settings)`: acima de `memoryLine(settings)`, pega os esquecidos, maiores primeiro, no máximo 10, e só se somarem `MEM_MIN_BYTES` (500 MB). Devolve ids, rótulos e bytes, ou `null`.
2. Nova função pura `forgottenDraft(plano, memLoad)`: tipo `encerrar_esquecidos`; título "Memória em N %: X em processos esquecidos"; motivo de duas frases dizendo que são processos sem janela cujo terminal já fechou, e que encerrar é de vez.
3. No ciclo de memória: **primeiro** os apps parados, como hoje. **Só se não houver plano de apps**, tenta o de esquecidos, com a mesma exigência de duas leituras seguidas e o próprio freio (`free('encerrar_esquecidos')`).
4. O aviso do Windows (R31) sai como nos outros.
5. `scripts/esquecidos-smoke.mjs` (do F-21) passa a usar a sonda real e `findForgotten`, como `scripts/qa-live.ts` faz com `release.ts`. Continua só de leitura.

Testes em `src/tests/watch.test.ts`: propõe esquecidos quando não há app parado; não propõe abaixo de 500 MB; com app parado, propõe os apps e não os esquecidos; freio de 1 h e de 6 h depois de "ignorar"; desligado por `watchEnabled`.

### Referências
- `src/watch.ts`: `memoryPlan`, `memoryDraft`, `free`.
- `.claude/requirements.md`: R30, R31, R42.

### IMPORTANTE — Não quebre o que já funciona
- Os testes atuais do vigia passam sem alteração.
- O vigia só propõe. Nenhuma chamada a `endForgotten` neste arquivo.
- Sem modelo de linguagem aqui (D21). Quem acorda o assistente é o `alerta.ts`, do F-26.

## Entrega deste track
- `npm test` e `npm run typecheck` verdes.
- Nenhum arquivo fora da lista de donos foi alterado.
- No relato final: o que ficou diferente do brief e por quê.
