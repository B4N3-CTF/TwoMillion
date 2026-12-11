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

Il reindirizzamento verso `2million.htb` ha reso necessaria una modifica al file `/etc/hosts`. Il dominio è stato associato all'indirizzo IP della macchina, così da permettere al sistema di risolverlo senza interrogare un server DNS esterno.

Quando il browser accede al dominio, utilizza l'indirizzo IP associato per stabilire la connessione e invia il nome host nell'intestazione HTTP `Host`. Questa informazione permette al server web di distinguere i siti eventualmente ospitati sullo stesso indirizzo IP. Nel caso in esame non è stata verificata la presenza di altri virtual host.

Dopo la modifica, la pagina iniziale del sito è risultata raggiungibile.

### Prima interazione con l'applicazione web

Una volta configurata la risoluzione locale del dominio, è stata visualizzata la pagina iniziale di `2million.htb` tramite browser. L'interfaccia riprende la veste grafica di Hack The Box.

![Homepage di 2million.htb](images/homepage-landing.png)

*Pagina iniziale dell'applicazione web.*
