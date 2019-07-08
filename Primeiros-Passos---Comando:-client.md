Você deve criar os hosts que efetuarão a consulta no serviço SPFBL

Os tipos de consulta são: DNSBL | SPFBL | ADMIN

##### Atenção:

Mesmo quando a consulta for em localhost você deve cadastrar o client

Syntax: spfbl.sh client add cidr domain option email

Exemplo:

```
~# spfbl.sh client add 127.0.0.1/32 localhost SPFBL admin@domain.tld
```
