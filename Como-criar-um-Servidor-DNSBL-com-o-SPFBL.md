## Configuração
Após toda a instalação do SPFBL e preenchimento de TODOS os campos do spfbl.conf.

1) habilite o server com o comando:


`~# spfbl dnsbl add dnsbl.domain.tld http://dnsbl.domain.tld`

 ou

`~# echo "DNSBL ADD dnsbl.domain.tld http://dnsbl.domain.tld" | nc spfbl.domain.tld 9875`


## No seu servidor DNS Autoritativo
***Atenção***: Agora, no **DNS do Domínio**, você deve inserir os valores:

>$ORIGIN domain.tld.
> 
> host  IN    A      ip-do-host
> 
> dnsbl IN    NS     host.domain.tld.

***Obs.*** Troque "ip-do-host" pelo ip de onde esta rodando o serviço do SPFBL.


### Exemplo:
> spfbl  IN   A      198.51.100.10
>
> dnsbl  IN   NS     spfbl.example.com


Aguarde a propagação



Você tambem pode definir o TTL do resultado da consulta adicionando o valor de tempo (em segundos) na linha NS

## Firewall
No Firewall abra a porta - INPUT / UDP / 53 - para as consultas.


