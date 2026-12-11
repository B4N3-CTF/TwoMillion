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

In seguito al reindirizzamento HTTP è stata configurata la risoluzione locale del dominio `2million.htb` attraverso il file `/etc/hosts`. L'applicazione web è risultata raggiungibile tramite il nome host, senza ricorrere a un server DNS esterno.

### Prima interazione con l'applicazione web

Una volta configurata la risoluzione locale del dominio, è stata visualizzata la pagina iniziale di `2million.htb` tramite browser. L'interfaccia riprende la veste grafica di Hack The Box.

![Homepage di 2million.htb](images/homepage-landing.png)

*Pagina iniziale dell'applicazione web.*
