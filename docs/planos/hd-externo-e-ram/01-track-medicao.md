# Track: medição (F-21)

## Cabeçalho de execução
- **Arquivo:** `01-track-medicao.md`
- **Na divisão em 10:** é a fase 1 da equipe de arquivos. Prompt 1 = A-01, Prompt 2 = A-02, Prompt 3 = A-03 (`equipe-arquivos.md`).
- **Depende de:** nada
- **Roda em paralelo com:** `01-track-contrato`
- **Bloqueia:** `03-track-integracao-qa` (pelo checkpoint com o Antônio)
- **Onde roda:** escrever os scripts, em qualquer sessão. **Rodar, só no PC do Antônio, com o HD ligado.**

Leia `00-execucao.md` antes.

## Contexto
Nenhum número deste plano sobre o PC do Antônio foi medido, fora o que a tela do Início mostra. Antes de construir, três medições só de leitura:
1. onde estão os 433 GB de C: e qual é o HD;
2. quanto da RAM está em processos esquecidos;
3. quanto pesa um turno do assistente.

Este track só lê. Nenhum script apaga, move, fecha ou encerra nada.

## Regras aplicáveis
- Agente despachado pelo kanban não roda PowerShell direto: o script é que chama (`CLAUDE.md`).
- `spawn` com caminho absoluto e `shell: false`. O perfil tem acento (`C:\Users\Antônio`).
- Nada interpolado em script de PowerShell: dado vai por stdin em JSON UTF-8, como em `src/files.ts` (`PS_RECYCLE`, `PS_TRASH`).
- Saída sem segredo: linha de comando de processo nunca é impressa inteira (R41).

## Prompts

## PROMPT 1 — Mapa do disco (`scripts/disco-mapa.mjs`)

### Contexto
Repo FainowAI/folga. Já existe `scripts/probe-smoke.mjs` como modelo de script que sobe PowerShell com caminho absoluto. `src/files.ts` tem o passeio com teto (`walk`) e a medição da Lixeira (`PS_TRASH`).

### Tarefa
Criar `scripts/disco-mapa.mjs`, independente de `src/` (ele roda antes do contrato existir). Sem argumentos, imprime um relatório e grava o mesmo conteúdo em JSON no caminho passado em `--json <arquivo>`, se houver.

1. **Unidades.** Um script fixo de PowerShell com `Get-CimInstance Win32_LogicalDisk`, devolvendo em JSON: letra, tipo (`DriveType`), sistema de arquivos, nome do volume, total, livre, número de série. Trate o caso de o PowerShell 5.1 devolver objeto em vez de lista quando só há uma unidade. Marque qual é a do sistema (`%SystemDrive%`).
2. **Perfil.** Passeio em `%USERPROFILE%` com `opendir` e `lstat`, sem seguir link nem junção. Soma por pasta até a profundidade 3, com o que está mais fundo somado ao ancestral. Para cada pasta guarde: bytes, arquivos, data do arquivo mais novo, se tem marcador de projeto (`.git`, `package.json`, `pyvenv.cfg`, `pyproject.toml`, `Cargo.toml`, `go.mod`), bytes dentro de `node_modules`, de pasta com `pyvenv.cfg` e de `__pycache__`, e se achou link ou junção dentro.
   - `AppData` e pastas da raiz que começam com ponto são somadas à parte, em duas linhas ("AppData" e "pastas com ponto"), sem detalhar.
   - Teto: 3 milhões de entradas ou 5 minutos. Ao estourar, diga isso no relatório.
3. **OneDrive.** Para cada raiz em `OneDrive`, `OneDriveConsumer` e `OneDriveCommercial`: bytes lógicos e bytes em disco (`st.blocks * 512`). Diga no relatório se os dois números diferem. Isso responde se `st.blocks` distingue arquivo só na nuvem.
4. **WSL e Docker.** Procure `*.vhdx` em `%LOCALAPPDATA%\Packages`, `%LOCALAPPDATA%\wsl` e `%LOCALAPPDATA%\Docker`, até a profundidade 6. Liste caminho e tamanho.
5. **Sistema, se der.** Tamanho de `hiberfil.sys` e `pagefile.sys` por listagem de diretório no PowerShell. Se não der, escreva "não lido". Nunca falhe por isso.
6. **Lixeira.** Bytes e itens, com o mesmo script de `PS_TRASH`.
7. **Relatório.** Nesta ordem:
   - unidades, com a do sistema marcada e cada candidata a destino com formato e espaço;
   - as 30 maiores pastas do perfil, com: caminho, tamanho, quanto seria copiado (sem `node_modules` e ambientes virtuais), última modificação, "projeto" e "tem link";
   - três somas: o que pode ir para o HD pela R39 (perfil, fora `AppData`, pastas com ponto, OneDrive e pastas com link); o que está parado há mais de 180 dias dentro disso; o que sai de C: só de `node_modules` e ambientes virtuais;
   - OneDrive, WSL, Docker, sistema e Lixeira;
   - a conta final: livre hoje, livre para 10 % (some o desconto da nota) e para 15 % (o vigia para de propor), e quantos GB faltam para cada um.

### Referências
- `scripts/probe-smoke.mjs`: forma de subir o PowerShell.
- `src/files.ts`: `walk`, `PROJECT_MARKERS`, `SKIP_DIRS`, `PS_TRASH`.
- `web/src/health.ts`: as linhas de 5 % e 10 %. `src/watch.ts`: a de 15 %.

### IMPORTANTE — Não quebre o que já funciona
- Só leitura. Nenhum `unlink`, `rename`, `rm` ou escrita fora do arquivo de `--json`.
- Não importe nada de `src/`. Não mexa em `package.json`.
- O relatório mostra caminhos do Antônio: ele é para o Antônio ler, não para colar em issue ou log público.

## PROMPT 2 — Esquecidos de hoje (`scripts/esquecidos-smoke.mjs`)

### Contexto
A R41 define "esquecido" (ver `00-execucao.md`, decisão 7). Em 2026-10-19 havia 1,4 GB em processos sem janela; a parte órfã nunca foi medida. A sonda ainda não manda a hora de início, então este script mede pelo PowerShell.

### Tarefa
Criar `scripts/esquecidos-smoke.mjs`, só de leitura.

1. Um script fixo de PowerShell lê `Win32_Process` (pid, pid do pai, nome, sessão, `CreationDate`, `CommandLine`) e o working set privado por processo (`Win32_PerfRawData_PerfProc_Process`, campo `WorkingSetPrivate`, casado por `IDProcess`). Devolve JSON.
2. No Node, ache as **raízes órfãs**: o pai não está na lista, ou o pai começou **depois** do filho (pid reaproveitado).
3. Para cada raiz, monte a árvore de descendentes. Fique só com as da sessão do usuário.
4. Não dá para saber "sem janela" nem "parado" por aqui. Diga isso no relatório: os números são um **teto**.
5. Relatório:
   - total de processos, de raízes órfãs e de bytes em árvores órfãs;
   - recorte dos nomes `node`, `python`, `deno` e `bun`: quantos processos e quantos MB (é o que a R42 deixaria encerrar);
   - as 20 maiores árvores: rótulo curto, processos, MB, idade da raiz;
   - quanto falta para a RAM cair abaixo da linha do Auto Care, lido de `GlobalMemoryStatusEx` ou de `Win32_OperatingSystem`.
6. **Rótulo curto:** executável mais as duas últimas partes do primeiro argumento que não começa com `-` nem `/`. Exemplo: `node C:\x\node_modules\vite\bin\vite.js --port 5173 --token=abc` vira `node · bin\vite.js`. Nunca imprima a linha de comando inteira.

### Referências
- `src/classify.ts`, comentário de `parentOf`: o caso real de pid reaproveitado.
- `00-execucao.md`, decisão 7.

### IMPORTANTE — Não quebre o que já funciona
- Só leitura. Não chame `Stop-Process`, `taskkill` nem a sonda com `kill`.
- A linha de comando pode ter token: ela fica na memória do script e não vai para a saída nem para arquivo.

## PROMPT 3 — Pegada de um turno do assistente (`scripts/turno-pegada.mjs`)

### Contexto
A R43 exige uma folga mínima de memória para acordar o assistente. Falta o número. `scripts/footprint.mjs` mede a pegada do servidor em segundo plano e serve de modelo.

### Tarefa
Criar `scripts/turno-pegada.mjs`. Ele sobe uma instância isolada do servidor (porta 4781, `FOLGA_DATA_DIR` temporário), manda **uma** mensagem curta ao assistente pelo `POST /api/agent/message` e, enquanto o turno roda, amostra a cada 500 ms o working set privado somado da árvore de processos do turno (CLI, filhos e o servidor MCP).

Saída: pico e média em MB, duração, e quantos processos sobraram 5 s depois do fim. Tem que ser zero.

Argumento `--provider claude|gpt`. Padrão: o `agentProvider` dos ajustes do Antônio.

Ao fim, encerra a instância isolada pela árvore e confere o dono da porta.

### Referências
- `scripts/footprint.mjs`, `scripts/spike-agent.mjs`.
- `.claude/fluxo-infraestrutura.md`, seção "Armadilhas de Windows".

### IMPORTANTE — Não quebre o que já funciona
- Nunca use a porta 4780 nem a pasta de dados real.
- Um turno gasta assinatura: o script faz **um** turno por execução.
- A mensagem de teste não pede sugestão: "Responda só: ok."

## Checkpoint com o Antônio (fecha este track)
Rodar no PC, com o HD ligado:

```bash
node scripts/disco-mapa.mjs --json diagnostico-disco.json
```

```bash
node scripts/esquecidos-smoke.mjs
```

```bash
node scripts/turno-pegada.mjs
```

Levar ao Antônio, em uma mensagem curta:
1. Qual unidade é o HD, o formato e o espaço livre. Se for FAT32, avisar do limite de 4 GB por arquivo.
2. Quantos GB podem ir para o HD pela R39 e as cinco maiores pastas.
3. Se o grosso estiver em OneDrive, WSL, Docker ou `AppData`: dizer que o HD não é a alavanca para isso e qual é.
4. Quantos MB estão em esquecidos, como teto.
5. O pico de um turno do assistente, para fechar a folga mínima da R43.

O `diagnostico-disco.json` fica fora do git: tem os caminhos do Antônio.
