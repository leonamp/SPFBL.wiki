Sempre que o status <receive> do peer for RETAIN, o SPFBL vai criar uma lista separada para aquele peer e guardar todos os identificadores que receber dele.

Quando os peers tiverem identificadores retidos, a lista deles poderão ser vistas através deste comando:
```
user:~# spfbl.sh retention show (<peer>|all)
```
Exemplo:
```
user:~# spfbl.sh retention show all
<peer1_hostame>:.br.netunoserver.net.br
<peer1_hostame>:.carrosvermelhos.top
<peer1_hostame>:.rdns-3.k7mail.com.br
<peer1_hostame>:@carrosvermelhos.top
<peer2_hostame>:.cloud2fun.com.br
<peer2_hostame>:.cloudmask.com.br
<peer2_hostame>:.cloversend.com.br
<peer2_hostame>:.email-a.first.cloudmask.com.br
<peer2_hostame>:.email.cloversend.com.br
<peer2_hostame>:.first.cloudmask.com.br
<peer2_hostame>:.marisa.email.cloversend.com.br
<peer2_hostame>:@cloud2fun.com.br
<peer2_hostame>:@email-a.first.cloudmask.com.br
<peer3_hostame>:.br.netunoserver.net.br
<peer3_hostame>:.carrosvermelhos.top
<peer3_hostame>:.rdns-3.k7mail.com.br
<peer3_hostame>:@carrosvermelhos.top
```

Para liberar todas as retenções, fazendo com que o SPFBL considere todos para BLOCK, utilie este comando:
```
user:~# spfbl.sh retention release (all|<identificador>)
```
Exemplo:
```
user:~# spfbl.sh retention release all
<peer1_hostame>:.br.netunoserver.net.br => ADDED
<peer1_hostame>:.carrosvermelhos.top => EXISTS
<peer1_hostame>:.rdns-3.k7mail.com.br => ADDED
<peer1_hostame>:@carrosvermelhos.top => EXISTS
<peer2_hostame>:.cloud2fun.com.br => EXISTS
<peer2_hostame>:.cloudmask.com.br => EXISTS
<peer2_hostame>:.cloversend.com.br => EXISTS
<peer2_hostame>:.email-a.first.cloudmask.com.br => EXISTS
<peer2_hostame>:.email.cloversend.com.br => EXISTS
<peer2_hostame>:.first.cloudmask.com.br => EXISTS
<peer2_hostame>:.marisa.email.cloversend.com.br => EXISTS
<peer2_hostame>:@cloud2fun.com.br => EXISTS
<peer2_hostame>:@email-a.first.cloudmask.com.br => ADDED
<peer3_hostame>:.br.netunoserver.net.br => EXISTS
<peer3_hostame>:.carrosvermelhos.top => EXISTS
<peer3_hostame>:.rdns-3.k7mail.com.br => EXISTS
<peer3_hostame>:@carrosvermelhos.top => EXISTS
```

Para rejeitar os identificadores retidos, utilize este comando:
```
user:~# spfbl.sh retention reject (ALL|<identificador>)
```