# Track: contrato (F-22) — do lead

## Cabeçalho de execução
- **Arquivo:** `01-track-contrato.md`
- **Na divisão em 10:** quem escreve é o `folga-backend`; quem confere é o `folga-coordenador`. Onde este brief diz "lead", leia `folga-coordenador`.
- **Depende de:** nada
- **Roda em paralelo com:** `01-track-medicao`
- **Bloqueia:** todos os `02-*`

Leia `00-execucao.md` antes. Este track faz o papel que o `track-database` faz em projeto com banco: é a única coisa que trava todo o resto.

## Contexto
Na v2 o lead escreveu `src/types.ts`, as rotas e os esboços antes de as trilhas começarem, e as trilhas não mexeram neles. Aqui é igual. Ao fim deste track:
- a lei está escrita (R37 a R43, ADR 0007 e 0008);
- os tipos, as rotas e a ligação em `suggestions.ts` e `server.ts` existem e têm teste;
- cada módulo novo existe como esboço com a assinatura final, devolvendo "ainda não disponível";
- `npm test`, `npm run typecheck` e `npm run build` estão verdes.

Depois disto, cada track `02-*` só preenche os próprios arquivos.

## Regras aplicáveis
Todas as do manifesto. Este track é quem as escreve.

## Prompts

## PROMPT 1 — A lei: regras, decisões e ADRs

### Contexto
`.claude/requirements.md` vai até a R36. `.claude/project.md` vai até a D21 e a P07. `.claude/adr/` vai até o 0006. As regras novas foram validadas com o Antônio em 2026-12-19 e estão em `00-execucao.md`, seção "Regras de negócio validadas no gate".

### Tarefa
1. **`.claude/requirements.md`** — acrescentar, no formato das regras que já estão lá (número, nome, frase, sub-itens, motivo):
   - uma seção nova **"Mover para outra unidade (v4)"** com a **R37** (copiar, conferir, Lixeira), a **R38** (destino) e a **R39** (o que pode ir, com a emenda à R21 e à R28 só para `mover_externo`) e a **R40** (WSL, Docker e OneDrive: medir e guiar);
   - uma seção nova **"Esquecidos (v4)"** com a **R41** (o que é esquecido) e a **R42** (encerrar);
   - na seção "Vigia", a **R43** (alerta acorda o assistente);
   - na **R16b**, a emenda: o `agent-token` vale também em `POST /api/folders/scan`;
   - na **R21** e na **R28**, uma linha: "Para `mover_externo` vale a R39."
   - A **R38**, que o manifesto só cita, é: destino é unidade com letra, local (fixa ou removível), pronta, diferente da unidade de todo item do cartão, com espaço livre maior ou igual ao que será copiado mais 1 GB. Unidade de rede fica de fora. O caminho é `<letra>:\Folga\<letra de origem>\<caminho original>`. Em FAT32, arquivo de 4 GB ou mais é recusado com o motivo. A unidade é escolhida a cada cartão e conferida de novo na aprovação pelo número de série: outra unidade na mesma letra recusa o cartão.
2. **`.claude/project.md`** — acrescentar a seção "Decisões da v4 (2026-12-19)":
   - **D22** — o HD externo resolve o disco, não a RAM; mover é cartão com clique; decisões A, B, C e F do manifesto.
   - **D23** — esquecidos: exceção ao ADR 0003, limitada a `node`, `python`, `deno` e `bun`; decisão D do manifesto.
   - **D24** — emenda à D21: o vigia continua sendo de regra; o modelo entra só com alerta, com freio, e nasce desligado (decisão E).
   - Em "Perguntas abertas", a **P08**, com a recomendação.
3. **`.claude/adr/0007-mover-para-outra-unidade.md`** — contexto (C: com 9 % livre, HD ligado, R22), decisão (R37 a R39), alternativas recusadas (apagar o original de vez; mover direto sem conferir; guardar o destino em Ajustes; automatizar WSL e Docker) e consequências (o espaço só volta ao esvaziar a Lixeira; o HD vira a única cópia; projeto precisa de `npm install`).
4. **`.claude/adr/0008-encerrar-processos-esquecidos.md`** — emenda ao 0003. Contexto: processo sem janela não recebe `WM_CLOSE`, e em 2026-10-19 havia 1,4 GB assim. Decisão: R41 e R42. Por que não fere o 0003: a frase "nenhum caminho do código apaga trabalho do usuário sem uma escolha explícita dele" continua verdadeira. Consequências: é encerramento à força; a lista de nomes é curta de propósito.
5. No **ADR 0003**, uma linha no fim: "Emendado pelo ADR 0008 (2026-12-19)."

### Referências
- `00-execucao.md`: o texto validado. Não reescreva a regra com outras palavras: copie o conteúdo e ajuste só o formato.
- `.claude/requirements.md`, R29, R30 e R36: o tom e o nível de detalhe esperados.

### IMPORTANTE — Não quebre o que já funciona
- Não remova nem renumere regra existente.
- Não escreva em `state.md` nem em `roadmap.md`: são do `99-track-docs`.
- Onde o manifesto diz **[A VALIDAR]**, a regra também diz. Não invente o número.

## PROMPT 2 — Tipos (`src/types.ts`)

### Contexto
`src/types.ts` é o contrato entre sonda, servidor e interface.

### Tarefa
Acrescentar ao fim do arquivo, e alterar os tipos existentes só onde indicado:

```ts
// ======================= v4: outra unidade, esquecidos, alerta =======================

// Unidades de destino (R38)
export type Drive = {
  letter: string;                    // 'E:'
  label: string;                     // nome do volume; pode ser ''
  fileSystem: string;                // 'NTFS', 'exFAT', 'FAT32'...; '' = não está pronta
  kind: 'fixa' | 'removivel' | 'rede' | 'outra';
  total: number; free: number;
  serial: string;                    // número de série do volume
  system: boolean;                   // é a unidade do Windows
  eligible: boolean;                 // pode ser destino
  note?: string;                     // por que não pode, ou aviso ('FAT32: arquivo de 4 GB ou mais não cabe')
};

// O que vai para outra unidade (R39)
export type MoveItem = {
  path: string; kind: 'arquivo' | 'pasta';
  bytes: number;                     // o que ocupa hoje
  copyBytes: number;                 // o que será copiado
  files: number;                     // arquivos que serão copiados
  largestFile: number;               // para o limite de 4 GB do FAT32
  lastModified: number;              // arquivo mais novo entre os que serão copiados
  project: boolean;                  // pasta com marcador de projeto (D20)
};
export type FolderCandidate = MoveItem & {
  name: string;
  blocked?: string;                  // não pode ir, e por quê
};
// R40: só informação, nunca vira sugestão
export type HeavyInfo = { id: 'wsl' | 'docker' | 'onedrive'; label: string; bytes: number; note: string };
export type FolderScan = {
  t: number; durationMs: number; base: string; scanned: number; truncated: boolean;
  minBytes: number;
  folders: FolderCandidate[];        // maiores primeiro, no máximo 200
  info: HeavyInfo[];
};
export type MoveProgress = { files: number; totalFiles: number; bytes: number; totalBytes: number };
export type MoveOutcome = {
  path: string; to: string;
  result: 'movido' | 'original_ficou' | 'falhou';   // original_ficou = copiado e conferido, original em uso
  bytes: number; files: number;
  why?: string;                      // curto e sem caminho (R17)
};
export type MoveRecord = {
  t: number; from: string; to: string; kind: 'arquivo' | 'pasta';
  bytes: number; files: number;
  drive: string; serial: string; label: string;
  original: 'lixeira' | 'ficou';
};

// Esquecidos (R41)
export type Forgotten = {
  id: string;                        // `${pid}:${startedAt}` da raiz órfã: confere pid reaproveitado no clique
  pids: number[];                    // só os que seriam encerrados (node, python, deno, bun)
  label: string;                     // 'node · bin\vite.js'; nunca a linha de comando inteira
  bytes: number;                     // working set privado da árvore (R02)
  procs: number;                     // processos na árvore
  startedAt: number;                 // início da raiz
  quietSince: number;                // parada desde
};
```

Alterações em tipos existentes:
- `ProbeProcess`: `startedAt?: number;` — criação do processo em epoch ms; ausente = sonda antiga.
- `MemoryState`: `forgotten?: Forgotten[];` — maiores primeiro, no máximo 50; ausente = servidor antigo.
- `Settings`: `agentOnAlert: boolean;` — R43. Em `DEFAULT_SETTINGS`: `agentOnAlert: false`.
- `SuggestionKind`: acrescentar `'mover_externo' | 'encerrar_esquecidos'`.
- `SuggestionItem`: `lastModified?: number;` — só `mover_externo`: a aprovação recusa se ficou mais novo.
- `Suggestion`: `dest?: { letter: string; label: string; serial: string };` e `progress?: MoveProgress;` — `progress` só existe enquanto a cópia roda e nunca é gravado.
- `SuggestionDraft`: `destino?: string;` — letra da unidade, `'E:'`.
- `ChatMessage`: `auto?: boolean;` — escrita pelo Folga por causa de um alerta (R43).

### Referências
- `.claude/fluxo-infraestrutura.md`, seção "Contrato".

### IMPORTANTE — Não quebre o que já funciona
- Todo campo novo em tipo existente é opcional, menos `Settings.agentOnAlert`, que tem padrão.
- Não renomeie nem remova nada.
- O typecheck vai quebrar em `web/src/SuggestionCard.tsx` (`WHAT`). O Prompt 5 conserta.

## PROMPT 3 — Esboços dos módulos e utilitários exportados

### Contexto
Os tracks `02-*` rodam em paralelo e não podem tocar em `server.ts` nem em `suggestions.ts`. Para isso, cada módulo novo já nasce aqui com a assinatura final.

### Tarefa
1. **`src/files.ts`** — só acrescentar `export` em `inside`, `walk`, `newBudget`, o tipo `Budget`, `run`, `runPS`, `PS`, `U8`, `lc`, `exists` e `PROJECT_MARKERS`. Nenhuma outra mudança.
2. **`src/drives.ts`** (esboço; dono depois: F-23):
```ts
import type { Drive } from './types.ts';
export type DrivesDeps = {
  query?: () => Promise<string>;   // testes: a saída do PowerShell
  systemDrive?: string;            // testes
  now?: () => number;
};
export function createDrives(_deps: DrivesDeps = {}) {
  return {
    /** Todas as unidades com letra. `fresh` ignora o cache (usado na aprovação). */
    async list(_opts: { fresh?: boolean } = {}): Promise<Drive[]> { return []; },
  };
}
export type Drives = ReturnType<typeof createDrives>;
```
3. **`src/pastas.ts`** (esboço; dono depois: F-23):
```ts
import type { FolderScan, MoveItem, Settings } from './types.ts';
export type FoldersDeps = {
  getSettings: () => Settings;
  profile?: string;                // testes: no lugar de %USERPROFILE%
  oneDrive?: string[];             // testes: raízes do OneDrive
  localAppData?: string;           // testes: onde procurar .vhdx
  maxEntries?: number; maxMs?: number; now?: () => number;
};
export type InspectError = { erro: string };
export function createFolders(_deps: FoldersDeps) {
  return {
    async scan(_opts: { minMB?: number } = {}): Promise<FolderScan> { throw new Error('ainda não disponível'); },
    last(): FolderScan | null { return null; },
    /** R21, R39: cada caminho de novo pelo disco. Arquivo ou pasta. */
    async inspect(paths: string[]): Promise<Array<MoveItem | InspectError>> {
      return paths.map(() => ({ erro: 'ainda não disponível' }));
    },
  };
}
export type Folders = ReturnType<typeof createFolders>;
```
4. **`src/mover.ts`** (esboço; dono depois: F-23):
```ts
import type { Drive, MoveItem, MoveOutcome, MoveProgress, MoveRecord } from './types.ts';
export type MoverDeps = {
  dataDir: string;
  sendToTrash?: (path: string, kind: 'arquivo' | 'pasta') => Promise<void>;   // testes: Lixeira falsa
  destRoot?: (drive: Drive) => string;                                         // testes: pasta temporária no lugar de E:\
  now?: () => number;
};
export function createMover(_deps: MoverDeps) {
  return {
    /** Para onde este caminho vai nesta unidade (R38). */
    destinationOf(path: string, _drive: Drive): string { return path; },
    /** R37. Nunca lança: cada item sai com um resultado. */
    async run(items: MoveItem[], _drive: Drive, _onProgress: (p: MoveProgress) => void): Promise<MoveOutcome[]> {
      return items.map(i => ({ path: i.path, to: '', result: 'falhou' as const, bytes: 0, files: 0, why: 'ainda não disponível' }));
    },
    async history(_limit: number): Promise<MoveRecord[]> { return []; },
  };
}
export type Mover = ReturnType<typeof createMover>;
```
5. **`src/esquecidos.ts`** (esboço; dono depois: F-24):
```ts
import type { Forgotten, ProbeSnapshot, Settings } from './types.ts';
export const FORGOTTEN_NAMES: readonly string[] = ['node', 'python', 'deno', 'bun'];
export type ForgottenHistory = {
  cpu: Record<number, { t: number; cpuTimeMs: number }>;
  quietSince: Record<string, number>;
};
export const emptyForgottenHistory = (): ForgottenHistory => ({ cpu: {}, quietSince: {} });
export type ForgottenContext = { selfPids: readonly number[]; userSession: number; startedAt: number; now: number };
/** R41. Função pura. */
export function findForgotten(
  _snap: ProbeSnapshot, hist: ForgottenHistory, _settings: Settings, _ctx: ForgottenContext,
): { forgotten: Forgotten[]; history: ForgottenHistory } {
  return { forgotten: [], history: hist };
}
/** Rótulo curto a partir da linha de comando, sem expor a linha inteira (R41). */
export function labelFromCommandLine(name: string, _commandLine: string): string { return name; }
export type LabelsDeps = { lookup?: (pids: number[]) => Promise<Record<number, string>> };
export function createForgottenLabels(_deps: LabelsDeps = {}) {
  return {
    /** Troca o rótulo pelo que estiver no cache e agenda a consulta dos que faltam. Nunca espera. */
    apply(list: Forgotten[]): Forgotten[] { return list; },
  };
}
```
6. **`src/alerta.ts`** (esboço; dono depois: F-26):
```ts
import type { MemoryState, Settings, Suggestion, Warning } from './types.ts';
export type AlertDeps = {
  getState: () => MemoryState | null;
  getSettings: () => Settings;
  warnings: () => Warning[];
  listSuggestions: () => Suggestion[];
  agentBusy: () => boolean;
  wake: (text: string) => Promise<unknown>;
  dataDir: string;    // alert.json: as horas dos últimos turnos automáticos. O freio sobrevive a reinício.
  now?: () => number;
  checkMs?: number;   // testes encurtam o ciclo
};
export function createAlert(_deps: AlertDeps) {
  return { start(): void {}, stop(): void {}, async tick(): Promise<void> {} };
}
```
7. **`src/release.ts`** — acrescentar a `ReleaseDeps` o campo `getProcesses?: () => readonly ProbeProcess[]` e, no objeto devolvido por `createReleaser`, o esboço:
```ts
/** R42: encerra árvores esquecidas pelo id. Esboço; o F-24 implementa. */
async endForgotten(_ids: string[]): Promise<ReleaseResponse | ReleaseError> {
  return { erro: 'ainda não disponível', status: 501 };
},
```
8. **`src/agent.ts`** — só a assinatura: `send(provider, text, opts?: { auto?: boolean })`. O terceiro parâmetro é ignorado por enquanto. O F-26 implementa. `AgentDeps` ganha `notify?: (title: string, body: string) => void`, também sem uso por enquanto (R31 no turno automático).

### Referências
- `src/files.ts`, `src/watch.ts`, `src/release.ts`: a forma `createX(deps)` com dependências trocáveis em teste.

### IMPORTANTE — Não quebre o que já funciona
- Em `files.ts`, `release.ts` e `agent.ts` este prompt só acrescenta. Nenhuma linha de lógica muda.
- Não mexa em `allowedRoots()` nem em `inspect()` de `files.ts`.
- Os esboços têm que passar no typecheck sem `any`.

## PROMPT 4 — `src/suggestions.ts`: `switch` e os dois tipos novos

### Contexto
Hoje `add()` e `approve()` escolhem o caminho por `if` em cadeia, e o último ramo é a limpeza rápida. Com um tipo novo no `SuggestionKind`, um esquecimento faria "mover para o HD" **apagar temporários**. Este prompt fecha isso antes de qualquer tipo novo funcionar.

### Tarefa
1. **`switch` nos dois lugares**, com `default` que recusa: em `add()`, `err('tipo de sugestão inválido')`; em `approve()`, `{ status: 'falhou', result: 'Nada foi feito: tipo de sugestão desconhecido.' }`. Acrescente um teste que monta uma sugestão com tipo desconhecido no `suggestions.json` e confere que aprovar não chama `quickClean`.
2. **`KINDS`** ganha os dois tipos.
3. **`SuggestionsDeps`** ganha:
```ts
drives: Pick<Drives, 'list'>;
folders: Pick<Folders, 'inspect'>;
mover: Pick<Mover, 'run' | 'destinationOf'>;
endForgotten: (ids: string[]) => Promise<ReleaseResponse | ReleaseError>;
getSettings: () => Settings;
```
4. **`buildMove(given, destino, source)`** — monta os itens de `mover_externo`. Ordem das conferências, cada uma com a própria mensagem:
   1. de 1 a 100 itens;
   2. `destino`, se veio, casa com `/^[A-Za-z]:$/`;
   3. unidades com `drives.list({ fresh: true })`. Se `destino` veio, tem que ser uma elegível. Se não veio: exatamente uma elegível é ela; nenhuma é "nenhuma unidade de destino está ligada" (409); mais de uma é "escolha a unidade de destino";
   4. `folders.inspect(given)`: um item com erro recusa tudo, com "o item N foi recusado: …", sem repetir o caminho (R17);
   5. nenhum item dentro de outro;
   6. nenhum item na unidade de destino;
   7. em FAT32, `largestFile` abaixo de 4 GiB;
   8. `drive.free` maior ou igual à soma de `copyBytes` mais 1 GiB;
   9. se `source !== 'folga'`: todo item parado, `now − lastModified ≥ staleDays` (R39).
   - Cada item: `id` é o caminho, `label` é o nome, `bytes` é `copyBytes`, `lastModified`, e `detail` no formato `para <destino> · N arquivos`, com ` · X ficam de fora (node_modules e ambientes virtuais)` quando `bytes > copyBytes`.
   - A sugestão leva `dest: { letter, label, serial }`.
   - As conferências 2 a 9 moram numa função **exportada do módulo**, fora de `createSuggestions`: `checkMove(given, destino, source, deps)`, com `deps: { drives, folders, getSettings, now }`. Ela devolve `{ items, drive }` ou o erro. `buildMove` faz a conferência 1 e chama `checkMove`. O `scripts/mover-lote.ts` (F-23) usa a mesma função: uma regra só para o cartão e para o lote da equipe de arquivos.
5. **`runMove(s)`** — aprovação:
   1. `folders.inspect` de novo. Item com erro: `falhou`, "Nada foi copiado: o item N mudou desde a sugestão (…)."
   2. Item com `copyBytes` diferente de `bytes` do cartão ou `lastModified` mais novo: `falhou`, "Nada foi copiado: <nome> mudou depois da sugestão."
   3. `drives.list({ fresh: true })`: a letra de `s.dest` tem que estar lá, elegível e **com o mesmo `serial`**. Senão: "Nada foi copiado: a unidade de destino não está ligada ou mudou."
   4. Espaço de novo.
   5. `mover.run(items, drive, onProgress)`. O `onProgress` grava `s.progress` e publica no máximo uma vez por segundo. Ao fim, apaga `s.progress`.
   6. Resultado em uma frase, pelo que saiu: quantos itens e quantos GB "copiados e conferidos em <letra>\Folga"; "Os originais estão na Lixeira: esvazie para o espaço voltar."; quantos ficaram no lugar por estarem em uso; quantos não foram copiados e o motivo do primeiro. `feita` se pelo menos um saiu como `movido` ou `original_ficou`; senão `falhou`.
6. **`progress` nunca vem do disco:** ao carregar `suggestions.json`, apague `progress` de cada item. `persist()` também não o grava.
7. **`buildForgotten(ids, source)`** — cada id tem que estar em `getState().forgotten`. Senão: "um dos processos não está mais esquecido". Item: `id`, `label`, `bytes`, e `detail` no formato `sem janela · terminal já fechou · parado há <tempo>`. De 1 a 50 itens.
8. **`runForgotten(s)`** — chama `deps.endForgotten(ids)`. Erro: `falhou`, "Nada foi encerrado: <erro>." Sucesso: "N de M processos encerrados", com " · liberou X" quando `availAfter − availBefore` for positivo.
9. **Testes** em `src/tests/suggestions.test.ts`, com dependências falsas: cada recusa de `buildMove` (uma por conferência), o caminho feliz, a unidade trocada na mesma letra, o item que mudou, a publicação de progresso, `progress` fora do arquivo, e os dois caminhos de esquecidos.

### Referências
- `src/suggestions.ts`: `buildFiles`, `runFiles` e `buildApps` são o modelo. As mensagens seguem o mesmo tom.
- `.claude/requirements.md`: R17, R20, R21, R23.

### IMPORTANTE — Não quebre o que já funciona
- `buildFiles`, `buildApps`, `buildClean`, `runFiles`, `runApps` e `runClean` não mudam de comportamento. Os testes atuais passam sem alteração.
- Nenhuma mensagem de erro leva caminho (R17).
- `approve()` continua sendo o único lugar que executa (R20).

## PROMPT 5 — `src/server.ts`, `web/src/api.ts` e o mínimo da interface

### Contexto
Falta ligar os esboços ao servidor e dar as rotas às telas.

### Tarefa
1. **Montagem em `src/server.ts`:**
   - `const drives = createDrives();`
   - `const folders = createFolders({ getSettings: () => settings });`
   - `const mover = createMover({ dataDir: DATA_DIR });`
   - `createReleaser` recebe `getProcesses: () => lastSnap?.processes ?? []`.
   - `createSuggestions` recebe `drives`, `folders`, `mover`, `getSettings` e `endForgotten: async ids => { const r = await releaser.endForgotten(ids); if (lastSnap) onSnapshot(lastSnap); return r; }`.
   - Em `onSnapshot`: `findForgotten` com o mesmo contexto do `classify`. O histórico só avança em leitura nova (`fresh`), como o do `classify`. `state.forgotten` é `labels.apply(lista)`, cortada em 50.
   - `createAlert`, ligado como abaixo, e `alert.start()` junto do `watch.start()`:
```ts
const alert = createAlert({
  getState: () => state, getSettings: () => settings, warnings: () => warnings.list(),
  listSuggestions: () => suggestions.list(), agentBusy: () => agent.conversation().busy,
  wake: text => agent.send(settings.agentProvider, text, { auto: true }),
  dataDir: DATA_DIR,
  checkMs: Number(process.env.FOLGA_ALERT_MS) || undefined,
});
```
   - `createAgent` recebe `notify: (title, body) => notify.toast(title, body)`. Se hoje o agente é montado antes do `createNotify`, suba a linha do `createNotify`.
2. **Rotas:**

| Rota | O quê |
|---|---|
| `GET /api/drives` | `Drive[]` |
| `POST /api/folders/scan` `{ minMB? }` | `FolderScan`. `minMB` de 1 a 100000, como em `/api/files/scan`. |
| `GET /api/folders/last` | `FolderScan` ou `null` |
| `GET /api/moves?limit=100` | `MoveRecord[]`, mais novo primeiro. `limit` de 1 a 500. |

3. **`agent-token`:** a condição que hoje aceita o token do agente só em `/api/files/scan` passa a aceitar também `/api/folders/scan`. Em nenhuma outra rota.
4. **Ajustes:** `agentOnAlert` entra em `BOOLS`. Em `loadSettings`, os campos que não existem em `DEFAULT_SETTINGS` são **descartados antes** de chamar `mergeSettings`. O PUT continua recusando campo desconhecido.
5. **`web/src/api.ts`:** `getDrives`, `scanFolders(opts)`, `getFoldersLast`, `getMoves(limit)`.
6. **`web/src/SuggestionCard.tsx`:** só as duas entradas que faltam em `WHAT`, para o typecheck passar:
   - `mover_externo`: `['item', 'itens']`, "Copia para a outra unidade, confere e só então manda o original para a Lixeira."
   - `encerrar_esquecidos`: `['processo', 'processos']`, "Encerra de vez: processo sem janela não tem como pedir para salvar."
7. **Testes** em `src/tests/http.test.ts`: `POST /api/folders/scan` sem token dá 403; com o `agent-token` passa da checagem; o `agent-token` segue recusado em `POST /api/suggestions`; `GET /api/drives` responde lista; `PUT /api/settings` aceita `agentOnAlert` e recusa campo desconhecido. Para a leitura do disco com campo a mais, siga o jeito com que o arquivo já testa o `settings.json` gravado antes de subir.
8. **`.claude/fluxo-infraestrutura.md`:** acrescentar as quatro rotas à tabela da API e os tipos novos ao resumo do contrato.
9. Rodar e deixar verdes:

```bash
npm test
```

```bash
npm run typecheck
```

```bash
npm run build
```

### Referências
- `src/server.ts`: a montagem de `files`, `suggestions`, `watch` e a tabela de rotas.
- `.claude/requirements.md`: R15, R16, R16b, R16c, R17, R34.

### IMPORTANTE — Não quebre o que já funciona
- Nenhuma rota existente muda de forma.
- `warnings.disk()` e `GET /api/disk` continuam devolvendo só a unidade do sistema e a do perfil.
- Com os esboços, o comportamento visível é o de hoje: nenhuma unidade, nenhum esquecido, alerta parado.
- Em `SuggestionCard.tsx`, só as duas entradas. O resto é do F-25.

## Entrega deste track
- `npm test`, `npm run typecheck` e `npm run build` verdes.
- Um commit por prompt.
- Aviso aos quatro tracks `02-*`: o contrato está no branch.
