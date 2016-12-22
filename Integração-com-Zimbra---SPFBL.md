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

na versão 7x
edit /opt/zimbra/conf/postfix_recipient_restrictions.cf

na versão 8x
edit /opt/zimbra/conf/zmconfigd/smtpd_recipient_restrictions.cf

fonte:
https://wiki.zimbra.com/wiki/Improving_Anti-spam_system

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
