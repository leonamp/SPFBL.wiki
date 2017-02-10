## Configuração
1) Verifique o preenchimento dos endereços de email e url no arquivo spfbl.conf 
(/opt/spfbl/spfbl.conf):

`````` hostname=
 http_port=
 admin_email=
 smtp_auth=true
 smtp_starttls=true
 smtp_host=
 smpt_port=
 smtp_user=
 smtp_password=
 recaptcha_key_site=
 recaptcha_key_secret=
````


2) Libere o acesso web via linha de comando (ssh):

`~# spfbl client add 127.0.0.1/32 localhost SPFBL admin@example.com`

`~# spfbl user add admin@example.com admin`

3) Acesse a interface web pelo navegador:

*http://spfbl.example.com:port/admin@example.com*


## Cadastro por Domínio

***ATENÇÃO: *** **À partir da v2.4.2-TESTING é possível acompanhar no Painel de Controle POR DOMÍNIO**

1) Crie um usuario *postmaster@** para CADA UM dos domínios:

`~# spfbl user add postmaster@example.org postmaster`

2) O acesso ao Painel de Controle segue a mesma variável:

*http://spfbl.example.com:port/postmaster@example.org*

3) Pegue no seu e-mail registrado o QRCODE

***você pode utilizar o FreeOTP no celular ou OATH Toolkit em linha de comando***
- Para instalar o OATH em variantes do Debian

`~# sudo apt-get install oathtool libpam-oath`

- Para gerar a chave em linha de comando:

`oathtool -d 6 xxxxxxxxxxxxxxxx`

***Obs.*** *certifique-se que o horário do seu computador ou celular estão sincronizados com o do servidor*



4) Você ja tem acesso ao Painel de Controle

Serão listados os 1.000 últimos registros do pool ou domínio, dependendo do usuário que foi logado no sistema.


## Liberações e Bloqueios via WEB

1) Para efetuar bloqueios ou liberações, clique na linha do registro desejado e em seguida nos botões na parte superior para Permitir ou Bloquear o remetente.

## Ordem de gerência dos bloqueios

O SPFBL segue uma ordem para definir quem gerencia as listas de bloqueio, podendo ser por domínio ou por MTA, no futuro está previsto a administração individual por usuário.

1) Usuário *postmaster@domain.tld* devidamente cadastrado com o comando "spfbl.sh user add postmaster@domain.tld nome"
2) O Usuário cadastrado para o MTA com os comandos "spfbl client add 127.0.0.1/32 localhost SPFBL admin@example.com" e "spfbl user add admin@example.com admin"

***ATENÇÃO:*** Uma vez delegado o usuário *postmaster@domain.tld*, todas as mensagens deste domínio passam a ser exclusivamente administrados por *postmaster@domain.tld*, não estando mais disponível para o nível MTA no WEB.

Boa sorte!
