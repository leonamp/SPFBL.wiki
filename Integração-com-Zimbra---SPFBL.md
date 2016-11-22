Para utilizar o serviço SPFBL pelo Zimbra, basta adicionar as seguintes linhas no arquivo: 

"/opt/zimbra/postfix/conf/master.cf.in"
```
policy-spfbl  unix  -       n       n       -       -       spawn
   user=nobody argv=/usr/bin/perl /caminho/do/script/spfblpostfix.pl
```

Em seguida, edite o arquivo e adicione a seguinte linha:

"/opt/zimbra/conf/zmconfigd/smtpd_recipient_restrictions.cf"
```
check_policy_service unix:private/policy-spfbl
```

Após adicionar as linhas, renicie o serviço:
```
zmconfigdctl restart
zmmtactl stop
zmmtactl start
```

O script pode ser obtido na pasta "./client" deste projeto, basta alterar o IP do servidor SPFBL dentro dele.
