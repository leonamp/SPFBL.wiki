O SPFBL, por padrão, ao identificar um email com má reputação irá marcar o email com a FLAG *'SPAM'*, para você poder em seu MTA tratá-la da forma desejada (colocar em quarentena, pasta de SPAM, análise manual, etc.).

Para alterar este parâmetro, utilize o comando abaixo (via socket). Ele irá fazer a mensagem ser descartada diretamente no SPFBL.

`echo "CLIENT SET **<cidr>** ACTION RED REJECT" | nc localhost 9875`

Substitua *'cidr'* pelo bloco de IPs de seu cliente, exemplo:

`111.222.333.444/32`