# AGENTS.md

## 1. Scopo e Ambito

Questo file contiene solo istruzioni sulla struttura del progetto e richiami ai moduli condivisi in shared/.

## 2. Regole di Collaborazione

Vedi shared/regole-collaborazione.md

## 3. Workflow Operativo

Vedi shared/workflow-operativo.md

## 4. Struttura del Progetto e Organizzazione dei Moduli

Il repository è attualmente inizializzato con Git e con un `.gitignore` orientato a Visual Studio/.NET.

Al momento non sono presenti sorgenti applicativi, test o file di build.

Quando verrà aggiunto codice, mantieni nella root solo file di livello repository, ad esempio `README.md`, `.gitignore`, file `.sln` e configurazione CI.

Struttura consigliata per il lavoro .NET futuro:

- `src/` per progetti di produzione, raggruppati per servizio o applicazione.
- `tests/` per progetti di test automatici che rispecchiano la struttura di `src/`.
- `docs/` per note architetturali, documentazione API e guide operative.
- `assets/` solo per asset statici del progetto che devono essere versionati.

Esempio: `src/LLM.Wiki.Api/` e `tests/LLM.Wiki.Api.Tests/`.

## 5. Comandi di Build, Test e Sviluppo

Non è ancora presente un sistema di build nel repository.

Aggiungi o aggiorna questa sezione quando viene introdotto un file `.sln`, un progetto `.csproj` o un manifest di package.

Comandi previsti per progetti .NET futuri:

- `dotnet build` compila tutti i progetti .NET dalla solution o dalla directory corrente.
- `dotnet test` esegue tutti i progetti di test .NET rilevati.
- `dotnet run --project src/<ProjectName>` avvia un'app locale quando applicabile.

Non documentare comandi che non sono supportati da file versionati nel repository.

## 6. Stile del Codice e Convenzioni di Naming

Per progetti C#, usa indentazione a quattro spazi, nullable reference types dove pratico e nomi chiari che descrivano il comportamento di dominio.

Usa `PascalCase` per tipi e membri pubblici, `camelCase` per variabili locali e parametri, e il suffisso `Async` per i metodi asincroni.

Mantieni i namespace allineati alla struttura delle cartelle.

Preferisci classi piccole e testabili rispetto a oggetti utility troppo ampi.

Se viene aggiunto codice frontend, usa TypeScript fortemente tipizzato e nomi espliciti per componenti, servizi e modelli.

## 7. Linee Guida per i Test

Colloca i test sotto `tests/`.

Nomina i progetti di test con suffisso `.Tests`.

Preferisci xUnit per i test .NET, salvo adozione esplicita di un framework diverso nel repository.

Usa nomi di test descrittivi che indichino scenario e risultato atteso, ad esempio `GetPage_WhenPageExists_ReturnsContent`.

Esegui l'intera suite di test prima di aprire una pull request, quando esistono progetti di test.

## 8. Linee Guida per Commit e Pull Request

La cronologia attuale contiene solo un commit di inizializzazione, quindi non esiste ancora una convenzione rigida.

Usa messaggi di commit brevi e imperativi, ad esempio `Add wiki API skeleton` o `Configure test project`.

Le pull request devono includere un riepilogo breve, i passaggi di validazione, issue collegate quando rilevanti e screenshot o esempi API per modifiche visibili all'utente.

## 9. Suggerimenti su Sicurezza e Configurazione

Vedi shared/sicurezza-configurazione.md

## 10. Flusso di Collaborazione

Vedi shared/flusso-collaborazione.md

## 11. Decisione Iniziale per Task Non Banali

All'inizio di ogni task non banale, l'agente deve analizzare il prompt dell'utente e classificare il task per complessità, numero di layer coinvolti, rischio tecnico, durata stimata e necessità di lavoro per fasi.

L'agente deve presentare sempre questa domanda e fermarsi finché l'utente non risponde con `A`, `B`, `C` oppure `D`:

- `A. Applica Modalità piano`
- `B. Applica Modalità piano e la skill [dotnet-task-decomposition](C:\Users\Paolo\.codex\skills\custom\dotnet-task-decomposition\SKILL.md)`
- `C. Applica la skill [dotnet-task-decomposition](C:\Users\Paolo\.codex\skills\custom\dotnet-task-decomposition\SKILL.md)`
- `D. Nessuna delle due`

L'agente deve marcare con `(raccomandata)` una sola opzione, determinata dinamicamente caso per caso.

Raccomanda `A` se il task è ampio o ambiguo e richiede soprattutto pianificazione conversazionale, ma non richiede ancora necessariamente `PRD` e `PLAN` nel repository.

Raccomanda `B` se il task è grande, rischioso, multi-fase, multi-layer o multi-sessione e richiede sia governance conversazionale sia disciplina documentale ed esecutiva nel repository.

Raccomanda `C` se il task è complesso ma abbastanza definito da poter partire subito con `PRD`, `PLAN`, esecuzione per fasi e regole della skill.

Raccomanda `D` se il task è piccolo, locale, chiaro e non richiede né pianificazione strutturata né decomposizione documentale.

Se l'utente sceglie `A` o `B`, l'agente deve fermarsi, chiedere all'utente di attivare il toggle UI `Modalità piano` di Codex e attendere che l'utente prema Invio.

Se l'utente sceglie `C`, l'agente deve applicare la skill `dotnet-task-decomposition` senza richiedere l'attivazione della `Modalità piano`.

Se l'utente sceglie `D`, l'agente non deve usare né `Modalità piano` né la skill `dotnet-task-decomposition`.

È vietato saltare la domanda iniziale sui task non banali, attivare implicitamente `Modalità piano`, applicare implicitamente la skill `dotnet-task-decomposition`, continuare dopo la scelta `A` o `B` senza conferma dell'utente dopo l'attivazione del toggle UI, o reinterpretare la scelta dell'utente in modo diverso da `A`, `B`, `C`, `D`.

## Precedenza delle Istruzioni

1. `shared/workflow-operativo.md` prevale per aspetti operativi.
2. Gli altri file `shared/*.md` prevalgono per le regole condivise non operative.
3. `AGENTS.md` contiene solo istruzioni sulla struttura del progetto che non contraddicono i moduli condivisi.
