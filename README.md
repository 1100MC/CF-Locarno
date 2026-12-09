# CrossFit Locarno – App membri

Web app per il box: calendario e prenotazioni (max 10 + lista d'attesa first come first served), WOD del giorno con RX/Scaled, registrazione risultati, classifica giornaliera RX/Scaled (filtro uomini/donne), PR di sollevamento (1/3/5RM) con grafici, posizione nel box e confronto con altri atleti, benchmark (Fran, Grace, Cindy…) con record del box, abbonamenti e pagamenti, pannello coach/proprietaria.

## Contenuto

| File | Cosa contiene |
|---|---|
| `index.html` | L'app completa (versione demo: dati nel browser) |
| `manifest.webmanifest`, `sw.js`, `icons/` | Installazione sul telefono (PWA) e funzionamento offline |
| `supabase/schema.sql` | Database di produzione: tabelle, sicurezza (RLS), prenotazione transazionale e lista d'attesa |

## Novità v5 (decisioni di Simona)

- Annullamento fino a 120′ prima; prenotazioni aperte 7 giorni; 10 posti.
- Presenze segnate dal coach: chi è assente senza annullare paga CHF 5 oppure (impostazione) perde la prossima iscrizione (prenotazioni sospese 48 h).
- Annuale anche a rate (3×450, 4×350, 12×120): rata scaduta → prenotazioni bloccate finché non è pagata.
- Pagamenti: TWINT, Apple Pay, Google Pay, bonifico con QR-fattura.
- Classifiche: nome + iniziale del cognome, solo RX e Scaled.
- Registrazione: "Sono già un atleta" / "Prima volta CrossFit"; al primo accesso chi è nuovo può prenotare la lezione di prova gratuita.
- Download: Simona esporta tutto in Excel (scheda Esporta); ogni atleta scarica i propri risultati in Excel, le fatture PDF e l'attestato per la cassa malati.
- Cassa malati: dal 1.1.2027 le conferme di abbonamento vanno emesse con la tariffa 595 (XML 5.0, numeri RCC e GLN): l'attestato PDF vale per gli abbonamenti fino al 31.12.2026.

## Pubblicare online in 5 minuti (installabile sul telefono)

Il file `crossfit-locarno-online.zip` contiene solo ciò che va online (index.html, manifest, service worker, icone).

- Prova lampo, senza account: trascina lo ZIP su Cloudflare Drop (resta online 1 ora, poi va "rivendicato" con un account gratuito).
- Per una settimana o più: account Cloudflare gratuito → Workers & Pages → Create application → Pages → Upload assets → nome progetto `cf-locarno` → trascina lo ZIP → Deploy. Indirizzo: `https://cf-locarno.pages.dev`.
- Per aggiornare: stesso progetto → Create deployment → trascina il nuovo ZIP.

Serve HTTPS: solo così il telefono offre "Installa app" e l'app funziona anche offline.

## Provare la demo

Doppio clic su `index.html`, oppure pubblicala così com'è (è un unico file).

Account demo:

| Ruolo | Email | Password |
|---|---|---|
| Atleta | luca@example.ch | crossfit |
| Atleta con abbonamento scaduto | anna@example.ch | crossfit |
| Coach | marco@crossfitlocarno.ch | coach |
| Proprietaria | simona@crossfitlocarno.ch | CoachLocarno! |

"Ripristina dati demo" (in Account o in Impostazioni) riporta tutto allo stato iniziale.

## Regole implementate

- Senza login: si vedono calendario e WOD, non si prenota.
- Senza abbonamento valido (scaduto, ingressi finiti, QR in verifica, sospeso): niente prenotazioni.
- Classe piena → lista d'attesa. Quando qualcuno annulla o il coach aumenta i posti, il primo in lista viene iscritto e avvisato; se nel frattempo il suo abbonamento è scaduto viene saltato.
- Annullamento fino a 60′ prima (modificabile). Gli ingressi a carnet vengono scalati alla prenotazione e restituiti all'annullamento.
- Classifica: For Time → tempo più basso; chi è fuori time cap va dopo chi ha finito, ordinato per ripetizioni. AMRAP → round+rep. Carico → kg. Ripetizioni → totale.
- Voucher (scheda Voucher della proprietaria): giorni gratuiti, ingressi gratuiti o sconto %; limite di utilizzi, scadenza, una volta per persona. Si inseriscono alla registrazione, nell'abbonamento o nell'account. Demo: PROVA7, AMICO2, NATALE20.
- TWINT / PostFinance / carta attivano subito l'abbonamento; la QR-fattura lo lascia "in verifica" finché la proprietaria conferma il bonifico.

## Prossimi passi verso la produzione (piani gratuiti)

1. Account gratuiti: GitHub, Supabase, Cloudflare.
2. Supabase → SQL Editor → eseguire `supabase/schema.sql`.
3. Sostituire l'oggetto `api` in `index.html` con le chiamate Supabase (`supabase.rpc('book_class', …)`, `from('results').upsert(…)`, ecc.).
4. Pubblicare su Cloudflare Pages e collegare `app.crossfitlocarno.com` (record CNAME).
5. Pagamenti: Stripe Checkout (TWINT + carte, nessun canone) o TWINT diretto; webhook → Edge Function che segna il pagamento come `paid` e attiva l'abbonamento.
6. Job notturno (pg_cron) che genera le classi dei prossimi giorni dall'orario settimanale ed esporta un backup.
