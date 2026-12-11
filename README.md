<h3><img src="images/twomillion-title.svg" alt="TwoMillion" width="205" height="44"></h3>
<p><strong>Facile · Linux</strong></p>
<br clear="all">

[Hack The Box](https://app.hackthebox.com/machines/TwoMillion) · B4N3-CTF

Il writeup documenta il percorso seguito durante il laboratorio TwoMillion di Hack The Box, con particolare attenzione alle evidenze raccolte e agli aspetti di sicurezza emersi durante l'analisi.

## Attack surface

La ricognizione iniziale ha rilevato due servizi esposti sulla macchina `10.129.244.199`.

| Porta | Protocollo | Servizio | Versione |
| --- | --- | --- | --- |
| 22 | TCP | SSH | OpenSSH 8.9p1 Ubuntu 3ubuntu0.1 |
| 80 | TCP | HTTP | nginx |

Tra le 1000 porte TCP esaminate, le restanti 998 risultano chiuse. In questa fase non erano ancora state accertate vulnerabilità.

Il servizio HTTP restituisce un codice di stato 301 con reindirizzamento verso `http://2million.htb/`.

### Risoluzione del nome host

In seguito al reindirizzamento HTTP verso `2million.htb`, è stato necessario configurare la risoluzione locale del dominio attraverso il file `/etc/hosts`.

Questo file permette di associare manualmente un nome host a un indirizzo IP. Inserendo l'associazione tra `2million.htb` e l'indirizzo della macchina target, il sistema operativo può risolvere il dominio localmente senza interrogare un server DNS esterno.

Il browser può quindi stabilire una connessione con il server web e trasmettere il nome del dominio nell'intestazione HTTP `Host`. Tale intestazione consente a nginx di identificare il sito richiesto, nel caso in cui siano configurati più virtual host sullo stesso indirizzo IP. La presenza di più virtual host sulla macchina non è stata verificata.

La modifica ha permesso di raggiungere correttamente la pagina iniziale dell'applicazione.

### Prima interazione con l'applicazione web

Una volta configurata la risoluzione locale del dominio, è stata visualizzata la pagina iniziale di `2million.htb` tramite browser. L'interfaccia riprende la veste grafica di Hack The Box.

![Homepage di 2million.htb](images/homepage-landing.png)

*Pagina iniziale dell'applicazione web.*
