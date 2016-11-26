É possível adicionar destinatários na lista spamtrap do SPFBL.

Sempre que o destinatário de uma consulta está na lista spamtrap, o SPFBL realiza a denúncia automática e manda o MTA descartar silencionsamente a mensagem.

Para visualizar a lista de spamtrap:
```
user:~# spfbl.sh trap show
EMPTY
```

Para adicionar um spamtrap:
```
user:~# spfbl.sh trap add <destinatário>
ADDED
```

Para remover um spamtrap:
```
user:~# spfbl.sh trap drop <destinatário>
DROPED
```

Os elementos que podem ser adicionados nesta lista são:
* .tld
* .domain.ltd
* .sub.domain.tld
* @domain.tld
* @sub.domain.tld
* recipient@domain.tld