<h3><img src="images/twomillion-title.svg" alt="TwoMillion" width="205" height="44"></h3>
<p><strong>Facile · Linux</strong></p>
<br clear="all">

[Hack The Box](https://app.hackthebox.com/machines/TwoMillion) · B4N3-CTF

Il writeup documenta il percorso seguito durante il laboratorio TwoMillion di Hack The Box, con particolare attenzione alle evidenze raccolte e agli aspetti di sicurezza emersi durante l'analisi.

Il documento è in fase di compilazione.

## Ricognizione iniziale

La prima fase di ricognizione è stata condotta l'11 dicembre 2026 tra le 18:33:28 e le 18:34:32 UTC. L'attività è rimasta circoscritta all'indirizzo `10.129.244.199`, indicato come autorizzato nel campo `machine_enforcement.in_scope` del file `/workspace/plan/roe.json`.

La scansione iniziale con Nmap ha interessato le 1000 porte TCP più comuni, con identificazione leggera dei servizi. È stata successivamente effettuata una verifica limitata alle due porte risultate aperte.

L'host è risultato raggiungibile con una latenza di circa 88 ms. Delle 1000 porte esaminate, 998 hanno restituito una risposta di reset e sono state classificate come chiuse.

| Porta | Stato | Servizio | Identificazione |
| --- | --- | --- | --- |
| 22/tcp | Open | SSH | OpenSSH 8.9p1 Ubuntu 3ubuntu0.1 |
| 80/tcp | Open | HTTP | nginx |

### Servizio SSH

Una singola connessione TCP ha confermato il banner identificato da Nmap.

```text
SSH-2.0-OpenSSH_8.9p1 Ubuntu-3ubuntu0.1
```

La versione rilevata è stata registrata come evidenza senza attribuire al servizio vulnerabilità non verificate.

### Servizio HTTP

Una richiesta GET alla pagina principale dell'indirizzo IP ha restituito una risposta HTTP 301 con un reindirizzamento verso il nome `2million.htb`.

```http
HTTP 301
Server: nginx
Location: http://2million.htb/
```

Il corpo della risposta aveva una dimensione di 162 byte. Il nome di dominio è stato registrato come valore letterale dell'intestazione ricevuta, senza risolverlo o seguire il reindirizzamento.

### Evidenze raccolte

I seguenti artefatti sono indicati nel resoconto della ricognizione. I percorsi si riferiscono all'ambiente di acquisizione.

| Artefatto | Contenuto |
| --- | --- |
| `recon/nmap-top1000.txt` | Risultati della scansione iniziale |
| `recon/nmap-top1000.xml` | Risultati in formato XML |
| `recon/nmap-console.txt` | Output della console |
| `recon/nmap-services.txt` | Verifica dei servizi sulle porte 22 e 80 |
| `recon/nmap-services-console.txt` | Output della verifica |
| `recon/ssh-banner.txt` | Banner SSH originale |
| `recon/http-root.body` | Corpo della risposta HTTP |
| `recon/http-root.headers.json` | Metadati della risposta HTTP |
| `recon/http-root-summary.txt` | Sintesi della risposta |

L'importazione del file XML nel grafo tramite `kg_ingest(nmap_xml)` ha registrato un host, due servizi e un entrypoint, per un totale di quattro record e due archi. La revisione associata è `rev-twomillion-1797014067`.

### Limiti della ricognizione

Non sono state esaminate le porte TCP al di fuori delle prime 1000 né le porte UDP. L'analisi HTTP è rimasta limitata alla pagina principale e non sono state eseguite autenticazioni, enumerazioni estese, verifiche di vulnerabilità o tentativi di sfruttamento.

Il metodo specialistico previsto non era disponibile a causa di un errore di connessione del relativo servizio. L'attività è stata quindi condotta mediante una scansione limitata e acquisizioni essenziali.

La fase si è conclusa alle 18:34:32 UTC senza che fossero accertate vulnerabilità.
