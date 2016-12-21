# Integração com Zimbra   SPFBL

Para utilizar o serviço SPFBL pelo Zimbra, basta adicionar as seguintes linhas no arquivo master.cf.in: 

Localizando o caminho do arquivo:

```
postconf -n | grep config_directory
```
### Passo 1 - Adicionando a policy :

Arquivo master.cf.in
```
policy-spfbl  unix  -       n       n       -       -       spawn
   user=nobody argv=/usr/bin/perl /caminho/do/script/spfblpostfix.pl
```

### Passo 2 -  Edite o arquivo smtpd_recipient_restrictions.cf e adicione a seguinte linha:

Arquivo smtpd_recipient_restrictions.cf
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
