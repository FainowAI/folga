# Track: disco, lado do servidor (F-23)

## Cabeçalho de execução
- **Arquivo:** `02-track-disco-servidor.md`
- **Na divisão em 10:** `folga-backend`, logo depois do contrato.
- **Depende de:** `01-track-contrato` concluído
- **Roda em paralelo com:** `02-track-ram-servidor`, `02-track-telas`, `02-track-assistente`
- **Bloqueia:** `03-track-integracao-qa`
- **Arquivos donos:** `src/drives.ts`, `src/pastas.ts`, `src/mover.ts`, `src/tests/drives.test.ts`, `src/tests/pastas.test.ts`, `src/tests/mover.test.ts`, `scripts/qa-mover.ts`, `scripts/mover-lote.ts`, `scripts/disco-mapa.mjs`
- **Prioridade:** este é o primeiro ticket do back-end depois do contrato. A equipe de arquivos (`equipe-arquivos.md`) só move coisa real quando ele estiver verificado.

Não inicie antes de o contrato estar no branch. Leia `00-execucao.md` para o grafo e as regras.

## Contexto da feature
O Antônio ligou um HD externo. C: está com 9 % livre. Este track entrega as três peças do servidor que deixam o Folga mover arquivo e pasta para outra unidade: saber quais unidades existem, medir e conferir pastas, e copiar, conferir e mandar o original para a Lixeira.

`suggestions.ts` e `server.ts` já chamam estes módulos pelos esboços. Você só preenche os três arquivos. **Não toque em `types.ts`, `server.ts`, `suggestions.ts` nem `files.ts`.** Se a assinatura não servir, pare e fale com o lead.

## Regras aplicáveis
- **R37** — copiar, conferir, e só então Lixeira. Nunca sobrescreve.
- **R38** — destino: unidade local, pronta, diferente da do item; caminho espelhado em `<letra>:\Folga\`.
- **R39** — o que pode ir: perfil sem `AppData` e sem pasta com ponto na raiz; projeto como unidade, sem `node_modules`, ambiente virtual e `__pycache__`; pasta com link é recusada; as seis pastas do Windows não vão inteiras.
- **R40** e decisão A — WSL, Docker e OneDrive só como informação.
- **R17** — mensagem de erro sem caminho. **R21** — tudo de novo pelo disco. **R22** — nada do usuário apagado de vez.
- Armadilhas de Windows: `spawn` com caminho absoluto e `shell: false`; nada de `fs.cpSync` recursivo; arquivo gravado pelo Node; dado para o PowerShell por stdin, nunca no texto do script.
- Teste nunca toca arquivo real do usuário nem a Lixeira de verdade. Pasta temporária com acento no nome, como em `files.test.ts`.

## Prompts

## PROMPT 1 — `src/drives.ts`: unidades de destino

### Contexto
`warnings.disk()` só lê a unidade do sistema e a do perfil, com `statfs`, e alimenta avisos e a nota. Não mexa nele. Este módulo é separado e existe só para escolher destino.

### Tarefa
Preencher `createDrives` mantendo a assinatura do esboço.

1. **Leitura:** um script fixo de PowerShell, pelo `runPS` exportado de `files.ts`, com `Get-CimInstance Win32_LogicalDisk` devolvendo letra, `DriveType`, sistema de arquivos, nome, total, livre e número de série, em JSON. `deps.query` troca essa chamada em teste.
2. **Tradução:** `DriveType` 2 é `removivel`, 3 é `fixa`, 4 é `rede`, o resto é `outra`. Trate a saída como lista **ou** objeto único (PowerShell 5.1 com uma unidade só). Saída vazia ou inválida devolve `[]`.
3. **Elegível (R38):** `fixa` ou `removivel`, com sistema de arquivos preenchido, total maior que zero, e que **não** seja a unidade do sistema. Para as demais, `note` diz por quê: "é a unidade do Windows", "é unidade de rede", "não está pronta".
4. **Aviso sem bloquear:** em FAT32, `note` é "FAT32: arquivo de 4 GB ou mais não cabe".
5. **Cache de 30 s**, com uma leitura por vez. `fresh: true` sempre lê de novo.
6. **Ordem:** elegíveis primeiro; entre elas, mais espaço livre primeiro.

Testes em `src/tests/drives.test.ts`: lista com três unidades; objeto único; unidade do sistema fora; rede fora; unidade sem sistema de arquivos fora; nota do FAT32; cache e `fresh`; saída vazia.

### Referências
- `src/files.ts`: `runPS`, `PS_TRASH` e o comentário sobre `@()` no PowerShell 5.1.
- `src/warnings.ts`, função `disk()`: o que **não** copiar daqui.

### IMPORTANTE — Não quebre o que já funciona
- Não altere `warnings.disk()` nem `GET /api/disk`.
- Nenhuma dependência nova.

## PROMPT 2 — `src/pastas.ts`: medir pastas e conferir itens

### Contexto
`files.ts` já passeia pastas com teto de entradas e de tempo (`walk`, `newBudget`), sem seguir link. A busca de arquivos parados fica como está. Este módulo mede **pastas** e é quem diz, pelo disco, se um caminho pode ir para outra unidade.

### Tarefa
Preencher `createFolders` mantendo a assinatura.

**A. Limites (R39).** Um caminho pode ir quando, ao mesmo tempo:
- o caminho real (`realpath`) está estritamente dentro do perfil (`deps.profile` ou `homedir()`);
- o primeiro segmento abaixo do perfil não é `AppData` nem começa com ponto;
- não está dentro de nenhuma raiz do OneDrive (`deps.oneDrive` ou as variáveis `OneDrive`, `OneDriveConsumer`, `OneDriveCommercial`);
- não é uma das seis pastas conhecidas nem uma raiz do OneDrive;
- é arquivo comum ou pasta, nunca link ou junção;
- se for **arquivo**, não está dentro de pasta de projeto (R28 segue valendo para arquivo solto);
- se for **pasta**, não tem link nem junção em nenhum nível e não passa de 100 mil arquivos a copiar.

Formato do caminho: as mesmas checagens de `inspect()` em `files.ts` (só letra de unidade, sem `\\`, sem segundo `:`, até 1024 caracteres, sem caractere de controle).

**B. O que conta numa pasta.**
- `bytes`: tudo.
- `copyBytes` e `files`: tudo menos o que estiver dentro de `node_modules`, de pasta que tem `pyvenv.cfg` e de `__pycache__`. Essa exclusão só vale quando a pasta é projeto ou está dentro de um.
- `lastModified` e `largestFile`: só entre os que serão copiados.
- `project`: a própria pasta tem marcador (`PROJECT_MARKERS`).

**C. `inspect(paths)`.** Devolve, por caminho, um `MoveItem` ou `{ erro }`. Mensagens curtas e sem caminho: "fora das pastas permitidas", "não existe mais", "é um atalho ou link", "tem atalhos ou links dentro", "está no OneDrive", "é uma pasta do Windows: escolha o que está dentro", "está dentro de um projeto de código", "tem arquivos demais".

**D. `scan({ minMB })`.**
- Passeia o perfil uma vez, somando por pasta até a profundidade 3, com o que está mais fundo somado ao ancestral. Guarde só os totais por pasta, nunca a lista de arquivos (R18).
- Pasta de projeto é candidata como unidade, e o que está dentro dela não é listado.
- Entram as pastas com `copyBytes ≥ minMB` (padrão 500 MB). As 200 maiores, maiores primeiro.
- Pasta que não pode ir entra mesmo assim, com `blocked` dizendo por quê. A tela mostra desabilitada.
- `info` (R40, decisão A): soma dos `.vhdx` em `%LOCALAPPDATA%\Packages` e `%LOCALAPPDATA%\wsl` como `wsl`; em `%LOCALAPPDATA%\Docker` como `docker`; e o espaço **em disco** das raízes do OneDrive como `onedrive`. Cada um com `note` de uma frase dizendo qual é o caminho certo ("O WSL move o próprio disco: peça o passo a passo ao assistente", "Use Liberar espaço no OneDrive").
- Teto: 2 milhões de entradas ou 120 s. Ao estourar, `truncated: true`.
- Uma medição por vez: a segunda espera a primeira, como em `files.scan`.
- `last()` devolve a última.

Testes em `src/tests/pastas.test.ts`, com perfil temporário: profundidades 1 a 3; `node_modules` fora de `copyBytes` e dentro de `bytes`; ambiente virtual e `__pycache__` fora; projeto como unidade; arquivo solto de projeto recusado; `AppData` e pasta com ponto ignoradas; as seis pastas bloqueadas; pasta com link bloqueada (pule o caso se o Windows não deixar criar link sem privilégio, como `files.test.ts` faz); OneDrive bloqueado e em `info`; `.vhdx` falso em `info`; teto com `truncated`; cada mensagem de `inspect`; caminho com acento.

### Referências
- `src/files.ts`: `walk`, `newBudget`, `inside`, `PROJECT_MARKERS`, `inspect()` e `inProject()`.
- `src/tests/files.test.ts`: a forma dos testes.
- Checkpoint do F-21: onde os `.vhdx` estão de verdade e se `st.blocks` distingue arquivo só na nuvem. Se o F-21 mostrar que não distingue, a linha `onedrive` usa o tamanho lógico e a `note` diz "pode incluir arquivos que estão só na nuvem".

### IMPORTANTE — Não quebre o que já funciona
- Não altere `files.ts`. A busca de arquivos parados e a Lixeira seguem com `allowedRoots()`.
- A medição nunca roda sozinha: só quando alguém pede.
- Nenhuma mensagem com caminho.

## PROMPT 3 — `src/mover.ts`: copiar, conferir, Lixeira

### Contexto
É o coração da R37. Este módulo recebe itens **já conferidos** por `pastas.inspect` e uma unidade **já conferida** por `suggestions.ts`. Mesmo assim, ele não confia: cada passo é desenhado para que uma falha deixe o original intacto.

### Tarefa
Preencher `createMover` mantendo a assinatura.

**`destinationOf(path, drive)`** — pura. `C:\Users\Antônio\Videos\aula.mp4` na unidade `E:` vira `E:\Folga\C\Users\Antônio\Videos\aula.mp4`. `deps.destRoot` troca `E:\` por uma pasta temporária em teste.

**`run(items, drive, onProgress)`** — um item por vez, arquivos em série (HD USB não ganha com paralelo). Para cada **arquivo** a copiar:
1. `lstat` da origem: guarda tamanho e `mtimeMs`.
2. Cria as pastas do destino.
3. Se o destino final já existe: mesmo tamanho **e** mesmo SHA-256 conta como copiado, e pula para o passo 8. Diferente: o item falha com "já existe outro arquivo com esse nome no destino". Nunca sobrescreve.
4. Copia por stream para `<destino>.folga-parcial`, calculando o SHA-256 da origem no caminho. Um `.folga-parcial` que já existia é sobrescrito.
5. `fsync` e fecha.
6. Relê o parcial inteiro e calcula o SHA-256. Tem que bater.
7. `lstat` da origem de novo: tamanho e `mtimeMs` iguais aos do passo 1. Se mudou, falha com "o arquivo mudou durante a cópia".
8. Renomeia o parcial para o nome final e aplica a data de modificação da origem.
9. Chama `onProgress` com os totais acumulados.

Falha em qualquer passo de 2 a 8: apaga o parcial se der, deixa o original onde está, e o item sai como `falhou`, com `why` curto e sem caminho. O que já foi copiado de uma pasta fica no destino.

Numa **pasta**: os mesmos passos para cada arquivo que entra (mesmas exclusões do Prompt 2). Um link ou junção achado no caminho falha a pasta inteira. Só entram na Lixeira pastas em que **todos** os arquivos passaram.

**Depois de tudo conferido, o original vai para a Lixeira:**
- Script fixo de PowerShell, com o caminho por stdin: `DeleteFile` para arquivo e `DeleteDirectory` para pasta, do `Microsoft.VisualBasic.FileIO.FileSystem`, com `AllDialogs` e `SendToRecycleBin`. É o mesmo desenho do `PS_RECYCLE`. `deps.sendToTrash` troca em teste.
- Confere pelo disco: se o original sumiu, `movido`. Se continua lá, `original_ficou`, com `why` "está em uso".

**Registro:** para `movido` e `original_ficou`, uma linha em `moves.jsonl` na pasta de dados, com `appendFile`.

**`history(limit)`** — lê `moves.jsonl`, mais novo primeiro. Arquivo ausente devolve `[]`. Linha quebrada é pulada.

**Nunca lança.** Qualquer exceção vira o resultado do item.

Testes em `src/tests/mover.test.ts`, com duas pastas temporárias fazendo de origem e de unidade:
- arquivo: copiado, hash igual, Lixeira falsa chamada, linha no registro;
- destino igual já existe: conta como copiado, sem copiar de novo;
- destino diferente já existe: falha, e o arquivo do destino fica como estava;
- origem muda durante a cópia: falha, original intacto, parcial apagado;
- erro de escrita no meio (destino removido): falha, original intacto;
- pasta de projeto: `node_modules` não copiado, o resto sim;
- pasta com link: falha inteira, original intacto;
- Lixeira que não leva: `original_ficou`, cópia no destino, linha no registro com `original: 'ficou'`;
- segunda tentativa depois de `original_ficou`: não copia de novo, só manda para a Lixeira;
- progresso que só cresce e termina no total;
- caminho com acento;
- `history` com linha quebrada no meio.

### Referências
- `src/files.ts`: `PS_RECYCLE`, `recycle()` e o comentário sobre `AllDialogs`.
- `.claude/adr/0007-mover-para-outra-unidade.md`.
- `.claude/requirements.md`: R37, R38, R17, R22.

### IMPORTANTE — Não quebre o que já funciona
- Em nenhum caminho deste arquivo há `unlink` ou `rm` em cima de um **original**. O único arquivo que este módulo apaga com `unlink` é o próprio `.folga-parcial`.
- Não use `fs.cpSync`, `fs.cp` nem `fs.rename` entre unidades.
- Não guarde arquivo inteiro na memória: stream do começo ao fim (R18).
- Limite conhecido, para deixar escrito em comentário: a releitura pode vir do cache do Windows. O `fsync` antes dela é o que o Node oferece.

## PROMPT 4 — Roteiro de QA ao vivo e o mapa usando o módulo real

### Contexto
O F-21 escreveu `scripts/disco-mapa.mjs` sem depender de `src/`. Agora que `drives.ts` e `pastas.ts` existem, o script não pode ser uma segunda implementação.

### Tarefa
1. **`scripts/disco-mapa.mjs`** passa a importar `createDrives` e `createFolders` e a imprimir o mesmo relatório a partir deles. O que o módulo não mede (arquivo de hibernação, paginação, Lixeira) continua no script.
2. **`scripts/qa-mover.ts`**, no molde de `scripts/qa-live.ts`: prova o motor numa unidade real **sem tocar em arquivo do Antônio**.
   - Recebe `--drive E:`. Recusa a unidade do sistema.
   - Cria `%USERPROFILE%\FolgaQA-<número>\` com: um arquivo pequeno com acento no nome, um arquivo de 200 MB, e um projeto falso com `package.json`, três arquivos e um `node_modules` com cem arquivos.
   - Passa pelos módulos reais: `drives.list`, `folders.inspect`, `mover.run` com a Lixeira de verdade.
   - Confere: o hash de cada arquivo no destino; `node_modules` ausente no destino; a pasta de teste fora do perfil; a contagem da Lixeira maior que antes; as linhas em `moves.jsonl` de uma pasta de dados temporária.
   - Imprime o tempo e a taxa em MB/s. É esse número que vira a estimativa de tempo na tela.
   - Ao fim, apaga `<letra>:\Folga\...\FolgaQA-<número>` do destino e avisa que a pasta de teste ficou na Lixeira.
3. **`scripts/mover-lote.ts`**: a porta da equipe de arquivos para o mesmo motor. Não é uma segunda implementação: só chama `checkMove` (de `suggestions.ts`) e `mover.run`.
   - `--lote <arquivo.json>`: `{ "destino": "E:", "itens": [{ "caminho": "…", "origem": "equipe" | "antonio" }] }`. De 1 a 100 itens.
   - Item `equipe` é conferido como proposta de máquina (`source: 'agente'`): só vale se estiver parado (R39). Item `antonio` é conferido como escolha dele (`source: 'folga'`).
   - **`--conferir`** (padrão): só confere e imprime, por item, o que seria copiado, quantos arquivos, o que fica de fora e o motivo de cada recusa. Não copia nada.
   - **`--executar`**: exige também `--aprovado-em <data e hora>`, que a equipe só preenche depois do OK do Antônio para aquele lote. Confere tudo de novo e chama `mover.run`. Grava em `moves.jsonl` da pasta de dados **real**, para a lista "Movidos para o HD" mostrar.
   - Uma execução por vez: um arquivo de trava na pasta de dados. Segunda execução ao mesmo tempo sai com erro.
   - Saída: um resultado por item (`movido`, `original_ficou`, `falhou`), os totais, a taxa em MB/s e quantos GB estão esperando na Lixeira. Grava o mesmo em `--saida <arquivo.json>`.
   - Sem `--executar`, nenhum arquivo é criado, movido ou apagado.
   - Teste em `src/tests/mover.test.ts` ou num arquivo próprio: `--conferir` não escreve nada; item `equipe` recente é recusado e o mesmo item como `antonio` passa; a trava recusa a segunda execução.

### Referências
- `scripts/qa-live.ts`, `scripts/qa-chrome.ts`: forma e tom.
- `equipe-arquivos.md`: quem usa o `mover-lote.ts` e em que ordem.

### IMPORTANTE — Não quebre o que já funciona
- O roteiro só mexe na pasta `FolgaQA-<número>` que ele mesmo criou.
- O `qa-mover.ts` não usa a porta 4780 nem a pasta de dados real.
- O `mover-lote.ts` não tem atalho: nenhuma opção pula `checkMove`, a conferência de hash ou a Lixeira.
- Quem escreve estes scripts não os roda contra arquivo real. Rodar é da equipe de arquivos, no PC, com o Antônio.

## Entrega deste track
- `npm test` e `npm run typecheck` verdes.
- Nenhum arquivo fora da lista de donos foi alterado.
- No relato final: o que ficou diferente do brief e por quê.
