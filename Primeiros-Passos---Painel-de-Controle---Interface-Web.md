= Verifique o preenchimento dos endereços de email e url no arquivo spfbl.conf 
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


= Libere o acesso web via linha de comando (ssh):

`~# spfbl client add 127.0.0.1/32 localhost SPFBL admin@example.com`

`~# spfbl user add admin@example.com admin`

= Acesse a interface web pelo navegador:

*http://spfbl.example.com:port/admin@example.com*




= À partir da v2.4.2-TESTING é possível acompanhar no Painel de Controle POR DOMÍNIO

crie um usuario *postmaster@** para CADA UM dos domínios:

`~# spfbl user add postmaster@example.org postmaster`

= o acesso ao Painel de Controle segue a mesma variável:

*http://spfbl.example.com:port/postmaster@example.org*

= Pegue no email seu email registrado o QRCODE

você pode utilizar o FreeOTP no celular ou OATH Toolkit em linha de comando

`~# sudo apt-get install oathtool libpam-oath`

= Para gerar a chave em linha de comando:

`oathtool -d 6 xxxxxxxxxxxxxxxx`

obs. certifique-se que o horário do seu computador ou celular estão sincronizados com o do servidor

= Você ja tem acesso ao Painel de Controle

Serão listados os 1.000 últimos registros do pool ou domínio, dependendo do usuário que foi logado no sistema.

= Para efetuar bloqueios ou liberações, clique na linha do registro desejado e em seguida nos botões na parte superior para Permitir ou Bloquear o remetente.

Boa sorte!
