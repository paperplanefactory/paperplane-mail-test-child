=== PaperPlane Mail Test Child ===
Contributors: paperplanefactory
Requires at least: 5.9
Tested up to: 7.1
Requires PHP: 8.0
Stable tag: 1.4.17
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Exposes a REST endpoint for automated mail function testing. Install on each site to monitor.

== Description ==

Part of the PaperPlane mail monitoring system. Install this plugin on each client site to be monitored.

The central site (running the PaperPlane Mail Test plugin) periodically calls the endpoint, verifies that `wp_mail()` works correctly, and sends an alert if something goes wrong.

== Changelog ==

= 1.4.17 =
* Security: il limite di 20 verifiche ogni 5 minuti e il controllo sulle richieste ripetute valgono anche per le richieste simultanee
* Security: destinatario e token della mail di test vengono letti solo dai dati firmati; i valori aggiunti all'URL sono ignorati

= 1.4.16 =
* Security: il limite delle chiamate autenticate (protezione open relay) ora è unico per sito invece che per IP, e scende da 100 a 20 ogni 5 minuti. Chi avesse rubato la chiave di un sito non può più aggirarlo usando molti indirizzi IP. Le verifiche normali della dashboard restano ben sotto il limite

= 1.4.15 =
* Errori con un codice proprio del child, così la dashboard (main 1.3.0 o successivo) mostra la causa esatta: chiave errata (`pp_mt_unauthorized`), chiave non ancora generata (`pp_mt_not_configured`), troppe verifiche in poco tempo (`pp_mt_rate_limited`, HTTP 429). Prima tutti questi casi davano il generico `rest_forbidden` di WordPress, uguale a quello di un tema o plugin che blocca la REST API
* Se l'invio della mail di test fallisce, la risposta contiene anche l'errore reale di WordPress (per esempio "SMTP Error: Could not authenticate."), mostrato dalla dashboard come dettaglio del KO

= 1.4.14 =
* Nuovo avviso in tutto wp-admin "la configurazione non è completa" finché la chiave segreta non è stata generata e salvata nel database: prima, subito dopo l'attivazione, nessun messaggio invitava ad aprire la pagina del plugin
* La chiave viene generata al caricamento della pagina del plugin, prima degli avvisi; una chiave appena generata viene sempre mostrata
* Nella pagina del plugin non vengono ripetuti gli avvisi sullo stato della chiave, già spiegati dalla pagina stessa

= 1.4.13 =
* Accessibilità WCAG 2.2 AA (verificata con axe-core, 0 violazioni): messaggio di copia non riuscita e "Copied!" annunciati agli screen reader, chiave in un campo di sola lettura selezionabile da tastiera, contrasto del testo di errore
* Compatibilità: Tested up to 7.1, Requires PHP 8.0 (anche nell'header del plugin)

= 1.4.12 =
* Security: rimosso il vecchio formato con la chiave in chiaro (`pp_secret` nel body o `Authorization: Bearer`). Sono accettate solo le richieste firmate del main 1.1.10 o successivo, quindi una richiesta intercettata in passato non è più riutilizzabile

= 1.4.11 =
* Security: verifica delle richieste firmate dal main (≥ 1.1.10): firma HMAC-SHA256 con la chiave, timestamp entro 5 minuti, nonce monouso. Rifiuta le richieste ripetute (replay) e quelle manomesse (destinatari o token modificati)
* Transizione: le richieste con la chiave in chiaro (main ≤ 1.1.9) sono ancora accettate e verranno rimosse in una versione successiva

= 1.4.10 =
* Chiavi di sicurezza WordPress cambiate: se la chiave salvata non è più decifrabile, la pagina Strumenti e la bacheca mostrano un errore con il pulsante "Genera nuova chiave", e l'endpoint risponde `pp_mt_key_unreadable` (HTTP 500) così il main mostra la causa reale
* README: rotazione della chiave e salt WordPress

= 1.4.9 =
* Pagina Strumenti: le sezioni "1. Secret key" e "2. Assistance site data" sono unite in un'unica sezione "Configurazione" (URL sito, chiave segreta)
* Pagina Strumenti: la chiave compare una sola volta. Il secondo pulsante "Copia" della vecchia sezione 2 copiava la chiave senza segnarla come copiata, aggirando il flusso "copia una volta sola"; ora si copia solo con "Copia chiave"
* Rimosso il supporto alla costante `PP_MAIL_TEST_SECRET` in `wp-config.php` e il relativo flusso di configurazione (chiave suggerita, "Verifica configurazione"): la chiave è solo quella cifrata nel database. Se la costante è ancora definita viene ignorata e un avviso in bacheca chiede di rimuoverla
* Security: una chiave valida non viene più bloccata dal limite brute force. Chi condivide l'IP del main (stesso server, hosting condiviso, proxy/CDN) poteva bloccarlo con 20 chiavi errate, causando check KO e falsi alert

= 1.4.8 =
* Release: ogni release include `paperplane-mail-test-child.zip` (cartella a nome fisso `paperplane-mail-test-child/`), generato automaticamente da una GitHub Action
* Aggiornamenti: Plugin Update Checker usa lo zip allegato alla release invece dello zip sorgente di GitHub
* README: installare da `paperplane-mail-test-child.zip`, non da "Source code (zip)"

= 1.4.7 =
* Security: `pp_secret` accettato solo come stringa (un array generava un PHP warning che esponeva il path del server)
* Security: massimo 10 destinatari per chiamata in `test_email` (il relay limit conta le chiamate, non i destinatari)
* Security: `pp_check_token` troncato a 32 caratteri
* Security: la disinstallazione elimina anche i transient del plugin (chiave suggerita del flusso legacy, contatori rate limit)
* README: aggiunta la sezione su cosa il plugin non verifica (deliverability, SPF/DKIM/DMARC…)

= 1.4.6 =
* Security: rate limit sulle chiamate autenticate (max 100 per 5 min per IP) come protezione open relay
* Security: rimosso `sanitize_text_field()` sul token in `pp_mt_auth()` prima di `hash_equals()` (non modificare il valore confrontato)
* Nota documentata: rate limiting inefficace dietro reverse proxy (REMOTE_ADDR = IP del proxy)

= 1.4.5 =
* Aggiunta dichiarazione `args` in `register_rest_route` con `sanitize_callback` per `test_email` e `pp_check_token` (best practice WordPress REST API)

= 1.4.4 =
* Ogni email di test include un token univoco per call: header X-PP-Check-Token (immune ai plugin di template) e plus addressing sul destinatario (check+token@dominio.it)

= 1.4.3 =
* Aggiunto rate limiting sull'endpoint REST: max 20 tentativi falliti per IP in 5 minuti (risposta 401, contatore azzerato al primo tentativo riuscito)

= 1.4.2 =
* Nuovo flusso di gestione della chiave segreta: mostrata una sola volta alla generazione, nascosta definitivamente dopo il click su "Copia chiave"
* Admin notice su tutta la dashboard finché la chiave non viene copiata
* Fallback manuale se la clipboard API non è disponibile
* `uninstall.php`: aggiunta pulizia di `pp_mt_key_copied`

= 1.4.1 =
* Fix: il bottone "Rigenera chiave" nello stato wpconfig_active ora genera correttamente una nuova chiave suggerita
* Fix: rimossa assegnazione ridondante della variabile `$auth` in `pp_mt_auth()`
* Aggiunto `uninstall.php`: rimuove l'opzione `pp_mt_secret_key` da `wp_options` alla disinstallazione, con supporto multisite

= 1.4.0 =
* Supporto multisite: la chiave segreta viene generata automaticamente e salvata cifrata (AES-256-CBC) in `wp_options` per ogni sito
* In una rete multisite ogni sottosito ha la propria chiave univoca
* Retrocompatibilità: la costante `PP_MAIL_TEST_SECRET` in `wp-config.php` ha ancora la priorità
* Nuova UI: mostra/nascondi chiave, copia, rigenera

= 1.3.6 =
* Soggetto email aggiornato al formato `[PaperPlane Mail Test child site]`

= 1.3.5 =
* Fix: la chiave in wp-config.php già configurata non richiede più una nuova verifica dopo l'aggiornamento del plugin

= 1.3.4 =
* Chiave mostrata solo durante la configurazione iniziale; nascosta dopo la verifica
* Pulsante per rigenerare la chiave suggerita
* Nota all'attivazione: copia la chiave prima di chiudere la pagina
