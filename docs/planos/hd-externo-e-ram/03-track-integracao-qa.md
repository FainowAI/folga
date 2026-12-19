# Track: integração e QA ao vivo (F-27) — do lead, com o Antônio

## Cabeçalho de execução
- **Arquivo:** `03-track-integracao-qa.md`
- **Na divisão em 10:** Prompts 1, 3 e 4A são do `folga-coordenador`. O Prompt 2 é o A-13 e o A-14 da equipe de arquivos. O Prompt 4B são os lotes A-16 (`equipe-arquivos.md`).
- **Depende de:** os quatro `02-*` concluídos e o checkpoint do `01-track-medicao` fechado
- **Roda em paralelo com:** nenhuma
- **Bloqueia:** `99-track-docs`
- **Arquivos donos:** `web/src/App.tsx` (só a prop `ask` de Arquivos), `scripts/qa-live.ts`, `scripts/qa-orfao.mjs`, a constante `ALERT_MIN_AVAIL_MB` em `src/alerta.ts` e o que a integração pedir
- **Onde roda:** no PC do Antônio, com o HD externo ligado. Sessão na nuvem não serve para este track.

Não inicie antes de as dependências terminarem. Leia `00-execucao.md` para o grafo e as regras.

## Contexto da feature
Os quatro tracks entregaram código com testes verdes contra pastas temporárias, sonda falsa e CLI falso. Falta a prova no mundo real: um HD USB de verdade, a Lixeira de verdade, processos de verdade e a assinatura de verdade.

A ordem importa. **Nenhum arquivo real do Antônio é tocado antes de a pasta de teste passar.**

## Regras aplicáveis
- Todas as R37 a R43. A R18 (pegada de até 120 MB em segundo plano).
- Armadilhas de Windows do `CLAUDE.md`: matar por árvore e conferir o PID dono da porta; `npm run build` troca o `dist` sob o servidor no ar, então **reinicie o servidor depois do build**.
- Instância de teste sempre isolada: porta 4781 e `FOLGA_DATA_DIR` temporário. Os dados do Antônio em `%LOCALAPPDATA%\Folga\` não entram em teste.
- **Na instância isolada, Auto Care desligado.** Ela usa a sonda real: com o Auto Care ligado, fecharia apps de verdade.
- Saída com caminhos do Antônio fica fora do git.

## Prompts

## PROMPT 1 — Juntar, conferir e reiniciar

### Contexto
Quatro tracks mexeram em arquivos separados. Antes de qualquer teste ao vivo, o conjunto tem que fechar.

### Tarefa
1. Conferir que cada track ficou nos arquivos donos (`git log --stat` por track, contra a tabela do manifesto). Arquivo fora da lista: entender por quê antes de seguir.
2. Ligar o que ficou esperando o lead:
   - `web/src/App.tsx`: passar a prop `ask` para `Arquivos`, para o link "Pedir o passo a passo ao assistente" abrir o assistente com o pedido pronto;
   - `ALERT_MIN_AVAIL_MB` em `src/alerta.ts`: trocar o valor provisório pelo pico medido no F-21 mais 200 MB, arredondado para cima em 100. Apagar o comentário `A VALIDAR`.
3. Rodar e deixar verdes:

```bash
npm test
```

```bash
npm run typecheck
```

```bash
npm run build
```

4. `node scripts/probe-smoke.mjs`: a sonda real devolve `startedAt`.
5. Reiniciar o servidor do Antônio: achar o PID dono da porta 4780, encerrar pela árvore, subir com `node scripts/launch.mjs --no-window` e conferir que o dono da porta é o processo novo.
6. Conferir que os ajustes do Antônio sobreviveram: Auto Care ligado em 80 %, listas intactas, `agentOnAlert` desligado.
7. Abrir a janela e passar por Início, Memória, Arquivos, Assistente e Ajustes. Nada quebrado, nada vazio que antes tinha dado.

### Referências
- `00-execucao.md`: a tabela de sub-agentes.
- `.claude/state.md`, entrada de 2026-10-19: a armadilha do `dist` trocado sob o servidor.

### IMPORTANTE — Não quebre o que já funciona
- Não apague `settings.json`, `log.jsonl` nem `suggestions.json` do Antônio.
- Se um teste falhar, o conserto é do dono do arquivo. O lead não reescreve módulo de track.

## PROMPT 2 — Disco ao vivo, com pasta de teste

### Contexto
`scripts/qa-mover.ts` (do F-23) cria uma pasta de teste fora do perfil, move para o HD real pelo motor de verdade e confere hash, Lixeira e registro.

### Tarefa
Rodar, anotar e só seguir quando cada linha passar:

| # | Prova | Passa quando |
|---|---|---|
| 1 | `GET /api/drives` com o HD ligado | o HD aparece elegível, com letra, formato e espaço certos. C: não aparece como destino. |
| 2 | `qa-mover.ts` no HD real | todo arquivo com o mesmo SHA-256 no destino; `node_modules` de teste ausente no destino; originais na Lixeira; linhas em `moves.jsonl`. Anotar a taxa em MB/s. |
| 3 | Caminho com acento e nome longo | copiado e conferido. |
| 4 | Desligar o HD no meio de uma cópia de teste grande | item `falhou`; **o original intacto**; nenhum arquivo com nome final no HD, só `.folga-parcial`. |
| 5 | Religar e aprovar de novo | termina. Sem arquivo duplicado. |
| 6 | Arquivo aberto em outro programa na hora da Lixeira | resultado "copiado, original ficou". Tentar de novo só manda para a Lixeira. |
| 7 | Pasta maior que o teto da Lixeira | o Windows pergunta se apaga de vez. Respondendo **Não**, o resultado é "original ficou" e nada é apagado. Para testar sem pasta gigante: baixar o teto da Lixeira de C: nas Propriedades, testar, e **voltar o valor de antes**. |
| 8 | Cartão pela tela Arquivos, com a pasta de teste | lista real no cartão, andamento durante a cópia, resultado em "copiados e conferidos". Fechar e reabrir a janela no meio: o andamento continua. |
| 9 | Trocar o HD por outra unidade na mesma letra, com cartão pendente | aprovar recusa: "a unidade de destino não está ligada ou mudou". Se não houver segunda unidade, registrar como não testado. |
| 10 | FAT32 | só se o HD for FAT32: arquivo de 4 GB ou mais é recusado com o motivo. |

Ao fim: apagar a pasta de teste do HD e esvaziar da Lixeira **só os itens de teste**.

### Referências
- `02-track-disco-servidor.md`, Prompt 4.
- `00-execucao.md`: Dimensão 3.

### IMPORTANTE — Não quebre o que já funciona
- Nenhum arquivo real do Antônio entra neste prompt.
- Linha que falhar volta para o F-23 com a evidência. Não seguir para o Prompt 4 com linha vermelha na 2, na 4 ou na 7.

## PROMPT 3 — RAM ao vivo: esquecidos e alerta

### Contexto
As duas frentes de RAM mexem com processo de verdade e com assinatura de verdade. As duas são provadas em instância isolada antes de valerem no servidor do Antônio.

### Tarefa
**A. Esquecidos**
1. Criar `scripts/qa-orfao.mjs`: lança `C:\Windows\System32\cmd.exe /c node -e "…"` destacado, sem janela, com o `node` segurando cerca de 150 MB e parado, e sai. Imprime os dois PIDs. Com `--limpar <pid>`, encerra pela árvore. `spawn` com caminho absoluto e `shell: false`.
2. Subir a instância isolada (4781, pasta de dados temporária, Auto Care **desligado**, "parado há" no mínimo que os Ajustes aceitam).
3. Provas:

| # | Prova | Passa quando |
|---|---|---|
| 1 | Órfão de teste, depois do tempo de parado | aparece em "Esquecidos" com rótulo legível e sem linha de comando. |
| 2 | Antes do tempo de parado | não aparece. |
| 3 | Terminal aberto de verdade rodando `node` | **não** aparece: tem dono vivo e janela. |
| 4 | Os processos do Claude Code e dos agentes em uso | **não** aparecem. Se aparecer algum, parar tudo: é falha da R41. |
| 5 | Cartão, confirmação em dois passos, aprovar | o `node` de teste some; o `cmd` não foi tocado pelo Folga; o registro ganha uma linha `encerrado`; o cartão mostra quanto voltou. |
| 6 | Órfão que volta a usar CPU antes do clique | aprovar recusa o cartão inteiro. |
| 7 | `ver_memoria` pelo assistente | traz `esquecidos` com o mesmo id da tela. |

4. Rodar `node scripts/esquecidos-smoke.mjs` no servidor real e levar a lista ao Antônio **antes** de qualquer cartão de verdade. Ele confere se algo ali é dele e está em uso.

**B. Alerta acorda o assistente**
1. Na instância isolada: `FOLGA_ALERT_MS=5000`, `agentOnAlert` ligado, Auto Care desligado.
2. Provas:

| # | Prova | Passa quando |
|---|---|---|
| 1 | Memória acima da linha, vigia propôs cartão | o assistente **não** acorda (`ja_ha_cartao`). |
| 2 | Mesmo cenário, cartão ignorado ou vigia desligado | um turno automático, marcado "automático" na conversa. |
| 3 | Fim do turno | cinco segundos depois, zero processo do turno vivo. |
| 4 | Resultado do turno | no máximo um cartão, ou duas frases dizendo por que não há o que propor. Nenhuma pergunta. |
| 5 | Cartão criado | aviso do Windows. Nada foi fechado sem clique. |
| 6 | Minutos seguintes | nenhum segundo turno. `alert.json` tem uma hora. |
| 7 | Reiniciar a instância | o freio continua valendo. |
| 8 | Conversa aberta com o outro provedor | o turno automático não apaga a conversa. |
| 9 | `agentOnAlert` desligado | nenhum turno, nunca. |
| 10 | Os dois provedores | repetir a prova 2 com Claude e com GPT. |

3. Anotar o pico de memória do turno e quanto de assinatura um turno gastou, se o provedor mostrar.

### Referências
- `02-track-ram-servidor.md` e `02-track-assistente.md`.
- `scripts/qa-live.ts`: o modelo de roteiro ao vivo.

### IMPORTANTE — Não quebre o que já funciona
- O órfão de teste pesa 150 MB de propósito: a máquina está em 93 %. Não aumentar.
- Instância isolada sempre com Auto Care desligado.
- Encerrar a instância isolada pela árvore e conferir o dono da porta 4781 ao fim.
- `agentOnAlert` do Antônio só é ligado por ele, em Ajustes, depois de ver as provas.

## PROMPT 4 — Pegada e a primeira mudança de verdade

### Contexto
Com tudo provado, falta medir o custo do que foi acrescentado e fazer o que o Antônio pediu: tirar peso de C: e ver a nota mudar.

### Tarefa
**A. Pegada (R18)**

```bash
node scripts/footprint.mjs --minutes 10
```

Passa com média de até 120 MB, com o servidor novo, a janela fechada e nenhum turno rodando. Acima disso: achar quem cresceu antes de seguir.

**B. A primeira mudança real**

Na divisão em 10, a primeira mudança real é o primeiro lote da equipe de arquivos (A-16.1), pelos sete passos de `equipe-arquivos.md`. O roteiro abaixo vale quando a mudança for pela tela.
1. Anotar o antes: nota do Início, % de memória, GB livres em C:, GB livres no HD.
2. O Antônio abre Arquivos, toca em "Medir pastas" e escolhe o que vai. Sugestão do lead, a partir do mapa do F-21: itens parados que somem **pelo menos 10 GB**, para C: passar de 10 % livre com margem. Com 30 GB, C: passa de 15 % e o vigia para de propor limpeza.
3. O Antônio lê o cartão e aprova. O lead não clica por ele.
4. Conferir no HD: os itens estão em `<letra>:\Folga\C\…` e abrem.
5. **O Antônio esvazia a Lixeira.** Sem isso o espaço não volta.
6. Anotar o depois, com os mesmos quatro números.

**C. O que esperar da nota**

| Situação depois | Nota |
|---|---|
| C: acima de 10 % livre, memória ainda acima da linha do Auto Care | 80 (Bom) |
| C: acima de 10 % e memória abaixo da linha | 100 |
| C: ainda abaixo de 10 % | 65: mover mais, ou a Lixeira não foi esvaziada |

A memória só cai se os esquecidos ou os apps parados somarem cerca de 2 GB. Se não somarem, o que segura a RAM é o que está em uso e protegido: a tela Memória diz quem é, e isso não se resolve movendo arquivo.

**D. Relato para o Antônio**, curto: antes e depois, o que foi movido e para onde, quanto de RAM voltou com os esquecidos, o pico de um turno automático, e o que ficou sem testar.

### Referências
- `scripts/footprint.mjs`.
- `web/src/health.ts`: a conta da nota.
- `00-execucao.md`: "Riscos que o Antônio precisa conhecer".

### IMPORTANTE — Não quebre o que já funciona
- Antes do item B.3, lembrar o Antônio do risco 1: depois de esvaziar a Lixeira, o HD é a única cópia.
- Nada de mover para "bater a meta". Vai o que ele escolher.
- Nenhum número entra no relato sem ter sido lido na tela ou no script.

## Entrega deste track
- As tabelas dos Prompts 2 e 3 preenchidas, com "passou", "falhou" ou "não testado" em cada linha.
- Os quatro números de antes e de depois.
- A pegada medida.
- A lista do que volta para os tracks, se houver.
