Após toda a instalação do SPFBL e preenchimento de TODOS os campos do spfbl.conf, 

habilite o server com o comando:


~# spfbl dnsbl add dnsbl.domain.tld "blocked using dnsbl.domain.tld"



atenção agora, no **DNS do Domínio**, você deve inserir os valores:

$ORIGIN domain.tld.

host      A      ip-do-host

dnsbl     NS     host.domain.tld.

dnsbl     CNAME  host.domain.tld.


obs. troque "ip-do-host" pelo ip de onde esta rodando o serviço do SPFBL.

aguarde a propagação



você tambem pode definir o TTL do resultado da consulta adicionando o valor de tempo (em segundos) na linha NS

no Firewall abra a porta - INPUT / UDP / 53 - para as consultas.


