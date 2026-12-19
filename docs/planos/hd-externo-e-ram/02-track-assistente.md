# Track: assistente (F-26)

## Cabeçalho de execução
- **Arquivo:** `02-track-assistente.md`
- **Na divisão em 10:** Prompts 1, 2, 3 e 4A são do `folga-backend`; 4B e 5, do `folga-frontend`. O passo a passo de WSL e Docker do Prompt 2 chega conferido pela equipe de arquivos (A-05).
- **Depende de:** `01-track-contrato` concluído
- **Roda em paralelo com:** `02-track-disco-servidor`, `02-track-ram-servidor`, `02-track-telas`
- **Bloqueia:** `03-track-integracao-qa`
- **Arquivos donos:** `src/mcp.ts`, `src/agent.ts`, `src/agent-prompt.md`, `src/alerta.ts`, `web/src/Assistente.tsx`, `web/src/Settings.tsx`, `web/src/health.ts`, `src/tests/mcp.test.ts`, `src/tests/agent.test.ts`, `src/tests/alerta.test.ts`, `src/tests/health.test.ts`

Não inicie antes de o contrato estar no branch. Leia `00-execucao.md` para o grafo e as regras.

## Contexto da feature
O Antônio pediu que o assistente (Claude ou GPT, pela assinatura dele) cuide da RAM: acordar quando houver alerta e sair de cena ao terminar, para não ocupar memória.

Hoje o assistente só fala quando o Antônio escreve, e não enxerga o HD externo, as pastas grandes nem os processos esquecidos. Este track entrega as duas coisas: os olhos (ferramentas) e o despertador (alerta).

O que **não** muda: o assistente só propõe. Quem executa é o clique (R20). O processo do turno morre ao fim (R25). Nada fica residente.

**Não toque em `types.ts`, `server.ts`, `suggestions.ts`, `App.tsx` nem `Inicio.tsx`.** O servidor já chama `createAlert` e `agent.send(..., { auto: true })`.

## Regras aplicáveis
- **R20** — o agente só sugere. **R21, R23** — o servidor confere e monta a lista real.
- **R24** — tudo o que vem de nome de arquivo ou de processo é dado, nunca instrução.
- **R25** — um turno por vez, teto de 120 s, o processo morre ao fim.
- **R16b** — o `agent-token` vale em `/api/files/scan` e, agora, em `/api/folders/scan`. Em mais nada.
- **R40** — WSL, Docker e OneDrive: passo a passo, nunca sugestão.
- **R43 e D24** — alerta acorda o assistente. **P08** fica aberta: o pacote é escrito sem aprovação automática.
- **R18** — nada novo fica rodando entre os turnos além de um `setInterval` de 1 min.
- **R34** — campo novo em Ajustes não pode derrubar os ajustes num servidor antigo.

## Prompts

## PROMPT 1 — `src/mcp.ts`: o assistente enxerga unidades, pastas e esquecidos

### Contexto
As ferramentas do agente são uma ponte só de leitura para a API local. Faltam as que mostram o que este pacote criou.

### Tarefa
1. **`ver_disco`** — passa a devolver um objeto:
   - `unidades`: a lista de hoje, sem mudança de campos;
   - `destinos`: as unidades elegíveis de `GET /api/drives`, cada uma com `letra`, `nome`, `formato`, `livreGB` e `aviso` (a `note`, quando houver);
   - se `/api/drives` falhar (servidor antigo), `destinos` vem vazio e a ferramenta não quebra.
   - Descrição: "…e quais outras unidades estão ligadas e podem receber arquivos (campo `destinos`)."
2. **`ver_pastas_grandes`** (nova, só leitura):
   - sem argumento, devolve a última medição (`GET /api/folders/last`) se ela tiver menos de 24 h, com `medidoEm`;
   - sem medição recente, ou com `medirDeNovo: true`, chama `POST /api/folders/scan` com o `agent-token`;
   - a medição pode passar do teto do turno. Se o `POST` estourar o tempo, devolva `{ medindo: true, aviso: "A medição continua no Folga. Peça de novo em um minuto ou abra a tela Arquivos." }` em vez de erro;
   - resposta: as 30 maiores pastas, com `caminho`, `MB`, `vaiParaOHdMB`, `ultimaModificacao`, `projeto` e `bloqueada` (o motivo, quando houver); `informativos` (WSL, Docker, OneDrive) com `nome`, `MB` e `nota`; `buscaTruncada`.
   - Argumento `minMB` (1 a 100000).
3. **`ver_memoria`** — acrescenta, quando o estado traz `forgotten`:
   - `esquecidosMB`: a soma;
   - `esquecidos`: até 15, com `id`, `rotulo`, `MB`, `processos` e `paradoHaMin`.
   - Descrição ganha: "Traz também os processos esquecidos (sem janela, com o terminal já fechado), que podem ser encerrados por sugestão."
4. **`ver_mudancas`** (nova, só leitura): os últimos 20 de `GET /api/moves`, com `nome`, `de` (pasta de origem), `para`, `MB`, `dia` e `originalNaLixeira`.
5. Todo texto que vem do disco passa por `texto()`, como já é feito (R24).
6. Sobe a `version` do `serverInfo`.

Testes em `src/tests/mcp.test.ts`: as duas ferramentas novas aparecem na lista com `readOnlyHint`; `ver_disco` com e sem `/api/drives`; `ver_pastas_grandes` usa a medição recente e não mede de novo; `ver_memoria` sem `forgotten` devolve o formato de hoje.

### Referências
- `src/mcp.ts`: `procurar_arquivos_parados` é o modelo de ferramenta com `POST`.
- `src/types.ts`: `Drive`, `FolderScan`, `Forgotten`, `MoveRecord`.

### IMPORTANTE — Não quebre o que já funciona
- Toda ferramenta continua só de leitura. Nenhuma aprova, move, encerra ou muda ajuste.
- As ferramentas atuais mantêm nome e campos. Só `ver_disco` muda de lista para objeto: atualize o teste que confere o formato.
- O MCP nunca lê o `ui-token`.

## PROMPT 2 — `src/agent.ts` e `src/agent-prompt.md`: os dois tipos novos

### Contexto
`extractSuggestions` só aceita os três tipos da v2, e o prompt de sistema proíbe qualquer coisa de projeto de código. Com a R39, um projeto parado pode ir inteiro para o HD.

### Tarefa
**A. `src/agent.ts`**
1. `KINDS` e `KIND_BY_TIPO` ganham `mover_externo` e `encerrar_esquecidos`.
2. `extractSuggestions` lê `destino` do JSON **só** em `mover_externo`. Aceita quando casa com `/^[A-Za-z]:$/` e grava em `SuggestionDraft.destino`, em maiúscula. Valor em outro formato: a sugestão é ignorada com "destino inválido". Em outro tipo, `destino` é descartado em silêncio.
3. Testes em `src/tests/agent.test.ts`: os dois tipos novos viram rascunho; `destino` válido, inválido e em tipo errado.

**B. `src/agent-prompt.md`**
1. Em "O que você faz": mover para outra unidade o que está parado, e apontar processos esquecidos.
2. A lista de ferramentas ganha `ver_pastas_grandes` e `ver_mudancas`.
3. Em "Como sugerir uma ação", dois tipos novos:
   - `mover_externo`: `itens` são caminhos completos que `ver_pastas_grandes` ou `procurar_arquivos_parados` mostraram. `destino` é a letra de uma unidade que `ver_disco` mostrou em `destinos` (por exemplo `"E:"`). Só item parado. Diga sempre: o Folga copia, confere e manda o original para a Lixeira, e o espaço só volta quando a Lixeira for esvaziada.
   - `encerrar_esquecidos`: `itens` são os `id` que `ver_memoria` mostrou em `esquecidos`. Diga sempre que encerrar é de vez.
4. Um exemplo de bloco `folga-sugestao` com `mover_externo` e `destino`.
5. Em "Segurança", a linha de projetos de código passa a dizer: arquivo solto de projeto nunca; para a Lixeira, projeto nunca; para outra unidade, só o projeto inteiro, parado, e avisando que vai precisar de `npm install` para voltar a rodar.
6. Seção nova, curta, **"O que cada coisa resolve"**:
   - mover arquivo libera **disco**, não memória. Se o Antônio pedir para "aliviar a memória" movendo arquivos, explique a diferença em uma frase e ofereça as duas frentes;
   - sem outra unidade ligada (`destinos` vazio), não proponha `mover_externo`: diga para ligar o HD;
   - nada dentro do OneDrive vai para outra unidade: o caminho ali é o "Liberar espaço" do próprio OneDrive;
   - WSL e Docker: explique quanto ocupam e dê o passo a passo. **Nunca vira sugestão.**
7. **O passo a passo de WSL e Docker tem que ser conferido antes de entrar no prompt.** Abra a documentação oficial da Microsoft (WSL) e da Docker (Docker Desktop no Windows) e copie só o que estiver lá, com a versão mínima exigida. Sem acesso à documentação nesta sessão: o prompt diz apenas que existe caminho oficial e manda o Antônio abrir a página, sem comando nenhum. Registre no relato final qual das duas situações valeu.
8. Seção nova, curta, **"Quando o Folga acorda você"**: mensagem que começa com "Alerta automático do Folga" foi escrita pelo app, não pelo Antônio. Nesse turno: consulte `ver_memoria` e `ver_sugestoes`; proponha **no máximo um cartão**; se não houver o que propor, diga em duas frases quem são os maiores e por que nada pode ser fechado; não faça pergunta, porque ninguém está na conversa.

### Referências
- `src/agent-prompt.md`: o tom e o formato atuais.
- `00-execucao.md`: regras 3, 4, 5 e 7 do gate.

### IMPORTANTE — Não quebre o que já funciona
- Os três tipos atuais seguem aceitos e com o mesmo formato.
- O limite de três blocos por resposta não muda.
- Nenhum comando de WSL ou Docker entra no prompt sem ter sido conferido na página oficial.

## PROMPT 3 — `src/alerta.ts`: o alerta acorda o assistente (R43)

### Contexto
O esboço devolve um objeto parado. `src/watch.ts` é o modelo de ciclo de 1 min com `unref()` e dependências trocáveis.

O ponto delicado: o turno nasce na hora em que a memória está apertada, e ele mesmo ocupa memória e gasta assinatura. Por isso a decisão de acordar é uma função pura, com freio e folga mínima, e o padrão é desligado.

### Tarefa
**A. `shouldWake(input)`** — pura, sem relógio. Devolve `{ wake: true }` ou `{ wake: false, why }`. Acorda só quando **todas** valem:

| # | Condição | `why` quando falha |
|---|---|---|
| 1 | `settings.agentOnAlert` ligado | `desligado` |
| 2 | há aviso ativo de memória (`kind: 'memoria'`) | `sem_alerta` |
| 3 | o aviso está ativo em dois ciclos seguidos | `esperando` |
| 4 | o aviso existe há pelo menos 3 min (`firstSeen`), para o vigia de regra propor primeiro | `esperando` |
| 5 | a memória está abaixo de 97 % | `critico` |
| 6 | `availPhys` maior ou igual a `ALERT_MIN_AVAIL_MB` | `sem_folga` |
| 7 | não há cartão pendente de `liberar_memoria` nem de `encerrar_esquecidos` | `ja_ha_cartao` |
| 8 | nenhum turno rodando | `ocupado` |
| 9 | o último turno automático foi há 1 h ou mais | `freio_hora` |
| 10 | menos de seis turnos automáticos nas últimas 24 h | `freio_dia` |

`ALERT_MIN_AVAIL_MB` é uma constante no topo do arquivo. **O valor não foi medido.** Deixe `500` com o comentário `// A VALIDAR (F-21): pico de um turno + 200 MB`. O F-27 troca pelo número medido.

**B. `createAlert(deps)`**
1. `start()`: `setInterval` de `deps.checkMs ?? 60_000`, com `unref()`. `stop()` limpa.
2. `tick()`: monta a entrada, chama `shouldWake` e, se for acordar:
   - monta o texto (item 3);
   - chama `deps.wake(texto)`;
   - **só** se a resposta for `{ ok: true }`, grava a hora em `alert.json`.
3. **Texto do turno**, fixo, só com números lidos na hora:
   "Alerta automático do Folga: a memória está em N %, com X GB disponíveis de Y GB, há M minutos. Veja a memória e as sugestões pendentes e proponha no máximo um cartão. Se não houver o que propor, diga em duas frases o que segura a memória."
   Nenhum nome de app, de arquivo ou de processo entra no texto: o modelo lê pelas ferramentas.
4. **`alert.json`** em `deps.dataDir`: lista com as horas dos últimos turnos automáticos, no máximo seis. Gravado pelo Node. Arquivo ausente ou ilegível vale lista vazia.
5. Uma linha no console a cada turno disparado. Nada a cada ciclo.

Testes em `src/tests/alerta.test.ts`: uma recusa por linha da tabela; o caminho feliz; `wake` que devolve erro não grava hora; o freio sobrevive a recriar o objeto com a mesma pasta de dados; o sétimo turno em 24 h é recusado; `tick` não lança quando o estado é `null`.

### Referências
- `src/watch.ts`: o ciclo, `checkMs` e a forma dos testes.
- `src/warnings.ts`: `memoryWarning` e a linha de 97 %.
- `00-execucao.md`: regra 8 do gate e a decisão E.

### IMPORTANTE — Não quebre o que já funciona
- Sem `agentOnAlert`, o módulo não chama `wake` nunca. É o padrão.
- Nenhuma chamada a `release`, `endForgotten` ou `approve` aqui. O alerta só manda uma mensagem ao assistente.
- Nada de processo residente: entre os ciclos só existe o timer.

## PROMPT 4 — Turno automático em `src/agent.ts` e na tela do assistente

### Contexto
`send(provider, text, opts)` já aceita `opts.auto` e ignora. `AgentDeps.notify` existe e não é usado. Na tela, toda mensagem `user` vira balão do Antônio.

### Tarefa
**A. `src/agent.ts`**
1. Com `opts.auto`, a mensagem gravada leva `auto: true`. O resto do turno é o mesmo: mesmo teto de 120 s, mesma morte por árvore.
2. **Turno automático nunca apaga conversa.** Se a conversa aberta é de outro provedor e tem mensagens, o turno automático usa o provedor da conversa, em vez de começar uma nova.
3. Ao concluir um turno automático que criou pelo menos um cartão: `deps.notify?.('Folga', 'O assistente preparou uma sugestão — toque para decidir.')` (R31). Turno manual não notifica, como hoje.
4. Turno automático que falha (CLI ausente, tempo esgotado) grava a mensagem de erro na conversa como qualquer outro, e não notifica.
5. Testes em `src/tests/agent.test.ts`, com `deps.launch` falso: `auto` na mensagem; conversa de outro provedor preservada; `notify` chamado só com cartão criado e só em turno automático; processo morto ao fim.

**B. `web/src/Assistente.tsx`**
1. Mensagem `user` com `auto`: no lugar do balão, uma linha discreta, "Alerta automático · 14:32", com o texto completo no `title`.
2. A resposta a um turno automático leva a etiqueta "automático" ao lado do nome do provedor.
3. Com a conversa vazia e `agentOnAlert` ligado, uma linha abaixo das perguntas rápidas: "O Folga acorda o assistente quando a memória fica alta. Ajuste em Ajustes."
4. Estilo no arquivo de estilos do assistente, com os tokens que já existem (D12).

### Referências
- `src/agent.ts`: `send`, `conclude`, `finish`.
- `web/src/Assistente.tsx`: o laço de `messages`.

### IMPORTANTE — Não quebre o que já funciona
- Turno manual fica idêntico, inclusive a troca de provedor, que continua começando conversa nova.
- "Parar" e "Nova conversa" valem para turno automático também.
- Sem `auto` na mensagem (conversa antiga), a tela desenha como hoje.

## PROMPT 5 — `Settings.tsx` e `health.ts`: a chave e os pedidos do Início

### Contexto
`agentOnAlert` nasce desligado (decisão E). O Antônio liga em Ajustes. E os botões "Resolver" do Início mandam ao assistente pedidos que ainda não conhecem o HD nem os esquecidos.

### Tarefa
**A. `web/src/Settings.tsx`**
1. Chave nova logo abaixo da chave do vigia: "Acordar o assistente quando a memória ficar alta".
2. Texto de apoio: "Usa a sua assinatura do Claude ou do GPT. No máximo um turno por hora e seis por dia. Só propõe: nada é fechado sem o seu clique."
3. `agentOnAlert` entra no estado do formulário e no que é salvo.
4. **Servidor antigo (R34):** se os ajustes que vieram do servidor não têm `agentOnAlert`, a chave não aparece e o campo **não** vai no `PUT`. Um servidor antigo recusaria o campo e o salvamento inteiro falharia.

**B. `web/src/health.ts`** — só o texto dos dois pedidos:
1. Memória: acrescentar "Se nada estiver parado, veja os processos esquecidos."
2. Disco: acrescentar "Se houver outra unidade ligada, diga também o que vale mover para ela."
3. A conta da nota **não muda**. Nenhum desconto novo, nenhum campo novo em `HealthInput`.
4. `src/tests/health.test.ts`: ajuste o que comparar o texto dos pedidos. Os casos de pontuação ficam como estão.

### Referências
- `web/src/Settings.tsx`: a chave `watchEnabled` é o modelo.
- `web/src/health.ts`: os dois `pedido`.

### IMPORTANTE — Não quebre o que já funciona
- Salvar os ajustes num servidor antigo continua funcionando.
- A nota do Início dá o mesmo número de antes para a mesma entrada.

## Entrega deste track
- `npm test`, `npm run typecheck` e `npm run build` verdes.
- Nenhum arquivo fora da lista de donos foi alterado.
- No relato final: se o passo a passo de WSL e Docker foi conferido na documentação oficial ou ficou só com o link; e que `ALERT_MIN_AVAIL_MB` segue provisório.
