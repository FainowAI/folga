# Track: telas (F-25)

## Cabeçalho de execução
- **Arquivo:** `02-track-telas.md`
- **Na divisão em 10:** `folga-frontend`, em paralelo com o F-23.
- **Depende de:** `01-track-contrato` concluído
- **Roda em paralelo com:** `02-track-disco-servidor`, `02-track-ram-servidor`, `02-track-assistente`
- **Bloqueia:** `03-track-integracao-qa`
- **Arquivos donos:** `web/src/Arquivos.tsx`, `web/src/SuggestionCard.tsx`, `web/src/Memory.tsx`, `web/src/mock.ts`, `web/src/styles/arquivos.css`, `web/src/styles/sugestoes.css`, o estilo da tela Memória, `src/tests/selection.test.ts`

Não inicie antes de o contrato estar no branch. Leia `00-execucao.md` para o grafo e as regras.

## Contexto da feature
Tudo o que o Antônio vê e clica nas três frentes. O servidor responde com esboços enquanto os outros tracks trabalham: nenhuma unidade, nenhuma pasta, nenhum esquecido. Por isso cada tela precisa ser desenvolvida contra dados falsos em `web/src/mock.ts`, e cada estado vazio tem que ficar bom, porque é o que o Antônio vê com o HD desligado.

**Não toque em `App.tsx`, `Inicio.tsx`, `Assistente.tsx`, `Settings.tsx`, `health.ts`, `api.ts` nem em nada de `src/`.** `api.ts` já tem `getDrives`, `scanFolders`, `getFoldersLast` e `getMoves`.

## Regras aplicáveis
- **D12** — cores, layout e animações do Mint. Nunca o nome, o logo nem a imagem da Terra. Tokens em `web/src/tokens.css`, classes que já existem (`pill`, `card`, `link`, `arq-*`, `sug-*`, `group`, `row`).
- **R20** — nenhum botão executa. Botão prepara cartão; o cartão executa no "Aprovar".
- **R23** — o cartão mostra a lista real que o servidor montou.
- **R37** — o texto diz "copiados e conferidos" e "na Lixeira". Nunca "liberados".
- **R42** — encerrar esquecido pede confirmação em dois passos.
- **Servidor velho, interface nova** (armadilha de 2026-10-19): se `/api/drives` falhar ou `state.forgotten` não vier, a tela esconde o que é novo. Não quebra e não mente.
- Bidi e caractere de controle fora de tudo o que vem de nome de arquivo ou de processo, como `SuggestionCard.tsx` já faz com `clean()`.
- Referências visuais: `docs/referencias-ui/02-disco.jpg`, `05-organizar.jpg`, `docs/telas-v2/03-arquivos-parados.jpg`.

## Prompts

## PROMPT 1 — Arquivos: destino e "mandar para o HD" na lista de parados

### Contexto
`web/src/Arquivos.tsx` tem a busca de arquivos parados, a seleção e o rodapé com "Preparar envio para a Lixeira". A menor mudança que já entrega valor é um segundo botão no mesmo rodapé.

### Tarefa
1. **Barra de destino**, logo abaixo do cabeçalho:
   - carrega `getDrives()` ao abrir e num botão "Atualizar";
   - um `select` só com as unidades elegíveis, cada opção como `E: · HD Antônio · 812 GB livres · NTFS`;
   - com uma só, ela já vem escolhida;
   - a `note` da unidade escolhida aparece abaixo (o aviso do FAT32, por exemplo).
   - **Estados:** carregando ("Procurando unidades…"); nenhuma elegível ("Nenhuma outra unidade ligada. Ligue o HD externo e toque em Atualizar."); erro ("Não deu para ler as unidades agora.", com "Tentar de novo"); `/api/drives` ausente: a barra e tudo o que é de mover somem.
2. **Rodapé:** segundo botão, "Preparar mudança para o HD". Desabilitado sem seleção ou sem destino. Ele chama `addSuggestion` com tipo `mover_externo`, os caminhos escolhidos, `destino` com a letra, título "Mover N arquivos parados para <letra>" e motivo "Copia, confere e só então manda o original para a Lixeira. O espaço volta quando você esvaziar a Lixeira."
3. O cartão criado aparece em "Confira e aprove", como já acontece com a Lixeira.
4. Arquivo que entrou num cartão `mover_externo` com status `feita` fica marcado na tabela com a etiqueta "movido" e sai da seleção, do mesmo jeito que "enviado" hoje.
5. O parágrafo de abertura da tela passa a dizer as duas saídas: Lixeira ou outra unidade.
6. `web/src/mock.ts`: duas unidades falsas (uma NTFS, uma FAT32) e uma não elegível.

### Referências
- `web/src/Arquivos.tsx`: `prepare()`, `handled`, `arq-foot`.
- `web/src/SuggestionCard.tsx`.

### IMPORTANTE — Não quebre o que já funciona
- O fluxo da Lixeira e o da limpeza rápida ficam idênticos.
- A busca de arquivos parados não muda.
- Sem destino, o botão novo fica desabilitado e a tela diz por quê.

## PROMPT 2 — Arquivos: seção "Pastas grandes", informativos e "Movidos para o HD"

### Contexto
O Antônio escolheu poder mandar pastas inteiras, inclusive projetos de código. A medição é cara: só roda quando ele pede.

### Tarefa
1. **Seção "Pastas grandes"**, entre a tabela de parados e a limpeza rápida:
   - botão "Medir pastas" que chama `scanFolders()`; ao abrir a tela, `getFoldersLast()` traz a última medição;
   - linha de resultado: quantas pastas, em quanto tempo, e "parou no limite, pode haver mais" quando `truncated`;
   - tabela com: caixa de seleção, Pasta (nome, com o caminho no `title`), Tamanho, Vai para o HD (`copyBytes`), Última modificação;
   - quando `copyBytes < bytes`, a célula "Vai para o HD" traz embaixo: "X ficam de fora (node_modules e ambientes virtuais)";
   - etiqueta "projeto" em pasta com `project`. Ao marcar um projeto, uma linha discreta: "Para voltar a rodar, será preciso npm install.";
   - pasta com `blocked`: linha desabilitada, com o motivo no lugar da data;
   - ordenação por tamanho, como na tabela de parados.
   - **Estados:** nunca medido ("Meça para ver quais pastas ocupam mais."); medindo ("Medindo o seu perfil… pode levar um ou dois minutos."); vazio ("Nenhuma pasta acima de 500 MB."); erro, com "Tentar de novo".
2. **Rodapé da seção:** "N pastas · X serão copiados" e o botão "Preparar mudança para o HD", com as mesmas condições do Prompt 1. Título do cartão: "Mover N pastas para <letra>".
3. **Informativos (R40):** abaixo da tabela, a lista `info` no mesmo estilo da Lixeira na limpeza rápida (só informação, sem botão): rótulo, tamanho e a `note`. Cada linha de WSL e de Docker tem o link "Pedir o passo a passo ao assistente". Como este track não mexe em `App.tsx`, o link só é desenhado se `Arquivos` receber uma prop `ask`; deixe a prop opcional e documente no relato final que o lead precisa passá-la no F-27.
4. **Seção "Movidos para o HD"**, no fim da tela: os últimos 20 de `getMoves()`. Cada linha: nome, "de <pasta de origem> para <caminho no HD>", tamanho, data, e "original na Lixeira" ou "original ficou em C:, estava em uso". Vazio: a seção não aparece. Recarrega quando um cartão `mover_externo` muda para `feita`.
5. `web/src/mock.ts`: uma medição falsa com uma pasta de vídeos, um projeto com `node_modules`, uma pasta bloqueada e os três informativos; e três linhas de movidos.

### Referências
- `web/src/Arquivos.tsx`: a tabela `arq-table`, `arq-cats` e `arq-card`.
- `src/types.ts`: `FolderScan`, `FolderCandidate`, `HeavyInfo`, `MoveRecord`.

### IMPORTANTE — Não quebre o que já funciona
- A medição de pastas nunca roda sozinha ao abrir a tela.
- Nenhum botão nos informativos além do link para o assistente.
- A seleção de pastas e a de arquivos parados são independentes: um cartão é só de pastas ou só de arquivos.

## PROMPT 3 — Cartão: andamento, textos e confirmação

### Contexto
`web/src/SuggestionCard.tsx` é usado no Início, em Arquivos e no Assistente. O contrato já pôs as duas entradas novas em `WHAT`. Uma cópia de 30 GB num HD USB leva vários minutos, e o Antônio pode fechar e reabrir a janela no meio.

### Tarefa
1. **Andamento:** com `cur.progress`, no lugar dos botões aparece uma barra e a linha "Copiando e conferindo · N de M arquivos · X de Y". Vale para quem clicou e para quem reabriu a janela: o `progress` chega pelo evento `suggestions`. Com `progress` presente, "Aprovar" e "Ignorar" não aparecem.
2. **Estimativa:** a partir do segundo evento de progresso, "faltam cerca de N min", calculado pela taxa observada. Sem número enquanto não houver dois eventos.
3. **Destino à vista:** em `mover_externo`, abaixo do título, "Para <letra> · <nome do volume>", lido de `cur.dest`.
4. **`title` do item:** em `mover_externo`, o caminho completo (`i.id`), como já é na Lixeira.
5. **Botão enquanto espera:** "copiando…" em `mover_externo`, "encerrando…" em `encerrar_esquecidos`.
6. **Confirmação em dois passos** para `encerrar_esquecidos`, no molde da limpeza rápida: "Encerrar de vez? Processo sem janela não tem como pedir para salvar." com "Sim, encerrar" e "Voltar". Generalize a condição que hoje é só de `limpeza_rapida`, mantendo o texto de cada tipo.
7. **Origem:** hoje o cartão diz "do assistente" ou "do Folga". Mantenha.
8. `mock.ts`: um cartão de cada tipo novo e um com `progress` no meio.

### Referências
- `web/src/SuggestionCard.tsx`: `WHAT`, `STATUS`, `decide()`, o bloco `sug-confirm`.
- `web/src/styles/sugestoes.css`.

### IMPORTANTE — Não quebre o que já funciona
- Os três tipos atuais ficam idênticos, inclusive o modo `compact` do Início.
- A barra respeita `prefers-reduced-motion`.
- O cartão nunca calcula tamanho nem lista: mostra o que o servidor mandou (R23).

## PROMPT 4 — Memória: grupo "Esquecidos"

### Contexto
`web/src/Memory.tsx` mostra Parados, Em uso, Sistema e protegidos e Liberados. O botão "Liberar" age direto nos apps parados. Encerrar esquecido é diferente: é de vez, e a R42 exige cartão com confirmação.

### Tarefa
1. **Grupo "Esquecidos"**, entre Parados e Em uso, só quando `state.forgotten` existe e tem itens. Cabeça: "N processos · X".
2. **Linha:** caixa de seleção (marcada por padrão), avatar, rótulo, e o motivo "sem janela · o terminal que abriu já fechou · parado há <tempo>". À direita, o tamanho. Com mais de um processo na árvore, "· N processos".
3. **Ação própria do grupo**, na cabeça: "Encerrar selecionados…". Ela **não** usa o botão "Liberar". Cria um cartão `encerrar_esquecidos` com os ids marcados, título "Encerrar N processos esquecidos" e motivo "Processos de desenvolvimento sem janela, cujo terminal já fechou. Encerrar é de vez."
4. O cartão aparece logo abaixo do grupo, com `SuggestionCard`, e é ali que o Antônio confirma. Depois de `feita`, o cartão mostra o resultado e um "Fechar".
5. **Uma frase de explicação**, na primeira vez em que o grupo aparece na sessão: "Estes processos continuam contados em Sistema e protegidos. Aqui estão só os que o Folga pode encerrar."
6. **Quando nada está parado e há esquecidos**, a frase do grupo Parados que hoje aponta para "Sistema e protegidos" passa a apontar primeiro para os esquecidos: "Nenhum app parado. Há X em processos esquecidos, logo abaixo."
7. As partículas e a barra de memória não mudam.
8. `mock.ts`: três esquecidos falsos. `src/tests/selection.test.ts`: se a lógica de seleção for estendida, cubra.

### Referências
- `web/src/Memory.tsx`: `Group`, `ProtRow`, o grupo Parados e a frase do "biggest".
- `web/src/selection.ts`.
- `.claude/requirements.md`: R36, R41, R42.

### IMPORTANTE — Não quebre o que já funciona
- "Liberar" continua fechando só apps parados, com `WM_CLOSE`.
- O grupo "Sistema e protegidos" continua só de leitura (R36). Nenhum botão de fechar ali.
- Sem `state.forgotten` (servidor antigo), a tela fica exatamente como hoje.

## Entrega deste track
- `npm run typecheck` e `npm run build` verdes.
- Uma captura de cada tela nova com os dados falsos, em `docs/telas-v2/`, numeradas a partir de 12.
- Nenhum arquivo fora da lista de donos foi alterado.
- No relato final: a prop `ask` de `Arquivos` que o lead precisa ligar.
