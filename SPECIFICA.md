# Specifica per il revisore indipendente (Gemini)

Questo repository collauda un ciclo reale fra due fornitori: Claude autore,
Gemini revisore automatico su ogni richiesta di modifica.

## Cosa segnalare

Solo difetti gravi:
- **P0**: sicurezza, perdita o esposizione di dati, esecuzione di codice non
  fidato, aggiramento di un controllo esistente.
- **P1**: il codice non rispetta la specifica del compito, produce un
  risultato sbagliato, va in crash su un input lecito, o toglie una
  protezione già presente senza motivarlo.

Non segnalare: stile, preferenze personali, suggerimenti facoltativi non
legati a un difetto riproducibile.

## Come segnalare

Per ciascun difetto: file e riga, perché è un difetto, un caso riproducibile
(input concreto e risultato atteso vs ottenuto). Niente righe inventate.

## Regole generali del progetto (valgono anche qui)

- Nessuna soluzione già esclusa va riproposta senza citare l'esclusione e
  una fonte ufficiale che ne mostri il cambiamento.
- Un test non eseguito non è un PASS; nessuna autocertificazione.
- Al massimo due cicli di revisione per richiesta di modifica; oltre,
  decide il proprietario.
