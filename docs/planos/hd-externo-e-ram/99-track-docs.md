# Track: documentação (F-28)

## Cabeçalho de execução
- **Arquivo:** `99-track-docs.md`
- **Na divisão em 10:** `folga-coordenador`, com os números que o `arquivos-gerente` entregar.
- **Depende de:** `03-track-integracao-qa` concluído
- **Roda em paralelo com:** nenhuma
- **Bloqueia:** nada
- **Arquivos donos:** `.claude/*` e `CLAUDE.md`

Não inicie antes de o QA terminar. Este track escreve o que **foi feito e medido**, não o que foi planejado. Onde o resultado divergiu do plano, vale o resultado.

## PROMPT FINAL — Atualizar a documentação `.claude/`

### Contexto
A v4 do Folga entregou três frentes: mover para outra unidade (`mover_externo`), processos esquecidos (`encerrar_esquecidos`) e o alerta que acorda o assistente. O F-22 já gravou as regras R37 a R43, as decisões D22 a D24, a P08 e os ADR 0007 e 0008. Falta a memória do projeto contar como tudo funciona e o que o QA mediu.

Fontes: o relato do F-27 (tabelas de prova, antes e depois, pegada), os relatos finais dos quatro tracks `02-*` e o código no branch.

### Tarefa
1. **CRIAR `.claude/fluxo-disco-externo.md`**, no formato dos outros `fluxo-*.md`:
   - visão geral em três frases: o que o HD resolve (disco) e o que não resolve (RAM);
   - a jornada: escolher destino, medir pastas, marcar, cartão, aprovar, andamento, resultado, esvaziar a Lixeira;
   - o motor, passo a passo: `.folga-parcial`, `fsync`, reler e comparar SHA-256, conferir a origem, renomear, Lixeira, `moves.jsonl`;
   - o que pode ir e o que não pode (R39), com a tabela de limites: perfil sem `AppData` e sem pasta com ponto; as seis pastas conhecidas; link e junção; OneDrive; projeto como unidade; `node_modules` e ambientes virtuais fora da cópia;
   - destino: `<letra>:\Folga\<letra de origem>\<caminho original>`, unidade conferida por serial;
   - WSL, Docker e OneDrive: só informação e passo a passo (R40);
   - arquivos envolvidos, rotas, tipos e dados (`moves.jsonl`);
   - casos de borda, cada um com o que o QA viu: HD desligado no meio, sem espaço, FAT32, arquivo em uso, pasta maior que a Lixeira, unidade trocada na mesma letra, servidor reiniciado no meio;
   - o que ficou de fora de propósito: trazer de volta, cancelar no meio, proposta do vigia.

2. **ATUALIZAR `.claude/fluxo-memoria.md`**:
   - grupo "Esquecidos": a definição da R41, o que é encerrado e o que nunca é (R42), a confirmação em dois passos, a conferência por pid e hora de início, a medição e o registro;
   - o vigia propõe esquecidos só quando não há app parado;
   - seção "Alerta acorda o assistente" (R43): a tabela de condições de `shouldWake`, o freio, a folga mínima **com o número medido**, o texto do turno, e que nada fica residente;
   - casos de borda vistos no QA.

3. **ATUALIZAR `.claude/fluxo-infraestrutura.md`**:
   - a árvore de arquivos, com `drives.ts`, `pastas.ts`, `mover.ts`, `esquecidos.ts`, `alerta.ts` e os scripts novos;
   - o contrato de tipos, conferido contra `src/types.ts` como ficou;
   - a tabela da API, conferida contra `src/server.ts`;
   - `agent-token`: vale em `/api/files/scan` e `/api/folders/scan`;
   - dados em `%LOCALAPPDATA%\Folga\`: `moves.jsonl` e `alert.json`;
   - `settings.json`: campo desconhecido é ignorado na leitura e recusado no `PUT`;
   - a sonda manda `startedAt`;
   - armadilhas novas que o QA achar, em "Armadilhas de Windows".

4. **ATUALIZAR `.claude/requirements.md`**:
   - conferir R37 a R43 contra o que foi implementado. Onde o código ficou diferente da regra escrita no F-22, corrigir a regra e marcar "Atualizado pela v4 em <data>";
   - não remover nenhuma regra existente.

5. **ATUALIZAR `.claude/project.md`**:
   - a P08 segue aberta, a menos que o Antônio tenha respondido. Registrar a resposta se houver;
   - as decisões derivadas A a F do manifesto: as que o Antônio confirmou viram D##; as que ele mudou, registrar a mudança.

6. **ATUALIZAR `.claude/roadmap.md`**:
   - a tabela "v4 (planejado)" vira "v4", com F-21 a F-28 e a data de conclusão;
   - em "Depois", o que ficou de fora: trazer de volta, cancelar cópia no meio, vigia propor mudança, e o que o QA apontar.

7. **ATUALIZAR `.claude/state.md`** — entrada nova no topo:
   - o que foi feito, em poucas linhas;
   - **os números medidos**: antes e depois (nota, % de memória, GB livres em C:, GB livres no HD), taxa de cópia em MB/s, pegada em segundo plano, pico de um turno automático, quanto de RAM voltou com os esquecidos;
   - o que não foi testado e por quê;
   - pendências que dependem de um clique do Antônio (ligar `agentOnAlert`, esvaziar a Lixeira, responder a P08);
   - notas para a próxima sessão.

8. **ATUALIZAR `CLAUDE.md`**, sem deixá-lo comprido:
   - em "Leia conforme a tarefa": a linha de `.claude/fluxo-disco-externo.md`;
   - em "Comandos": `node scripts/disco-mapa.mjs`, `node scripts/esquecidos-smoke.mjs` e `node scripts/qa-mover.ts`;
   - em "Regras que não se quebram", três linhas:
     - mover é copiar, conferir e só então Lixeira; nunca sobrescreve; "copiados", nunca "liberados" (R37);
     - encerrar à força só existe para esquecidos, por cartão, e nunca pelo Auto Care (R42, ADR 0008);
     - o alerta só acorda o assistente; o turno propõe e morre (R43).

9. Apagar a pasta `docs/planos/hd-externo-e-ram/` **só se** os cartões F-21 a F-28 estiverem no kanban com o conteúdo dos briefs. Senão, ela fica.

### IMPORTANTE
- Não remova documentação de outros fluxos.
- Arquivo que já existe é atualizado, preservando o que continua válido.
- Português brasileiro, frase curta, paths e nomes exatos.
- Nenhum número sem medição. O que não foi medido entra como "não medido", com o motivo.
- Nenhum caminho pessoal do Antônio além do que os docs já usam como exemplo.
