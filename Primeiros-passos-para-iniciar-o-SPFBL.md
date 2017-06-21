### Requisitos mínimos

Qualquer sistema operacional que suporte JVM 6 e que tenha pelo menos 2GB de memória física com 2GB de memória virtual.

### Instalação

Para instalar o serviço, basta copiar os arquivos "./dist/SPFBL.jar" e "./run/spfbl.conf" do projeto em "/opt/spfbl/".

Copie também e as pastas "./lib", "./data/" e "./web/" do projeto em "/opt/spfbl/".

Crie a pasta "/var/log/spfbl", se esta não existir, com permissões de leitura e escrita para o usuário que rodará o serviço.

O script client "./client/spfbl.sh" deve ser copiado na pasta "/usr/local/bin/" com permissão de execução.

Copie o arquivo "./run/spfbl-init.sh" na pasta "/etc/init.d/".

Quando todos os arquivos e pastas estiverem copiados, configure o serviço editando o arquivo "/opt/spfbl/spfbl.conf".

Após a configuração, rode o serviço utilizando os seguintes comandos:

```
user:~# chmod 755 /etc/init.d/spfbl-init.sh
user:~# update-rc.d spfbl-init.sh defaults
user:~# /etc/init.d/spfbl-init.sh start
```

Caso seja necessário iniciar o serviço com permissões especiais, utilize o "sudo" para rodar estes comandos. 

O serviço necessita da JVM versão 6 instalada, ou superior, para funcionar corretamente.

Nós disponibilizamos aqui uma lista de bloqueios atualizada pela rede SPFBL via P2P para um inicio de instalação:

<https://github.com/leonamp/SPFBL/raw/master/doc/block.txt>

Esta lista de bloqueios pode ser usada por conta e risco do novo administrador do serviço SPFBL, sendo que este administrdaor deve inserir a lista no SPFBL através de script próprio, onde cada linha do arquivo deve rodar este comando:

```
spfbl.sh superblock "<line>"
```
Atenção! Utilize aspas para delimitar cada registro pois alguns destes utilizam caracteres especiais do Bash.

### Como parar o serviço SPFBL

Este este comando pode ser usado para interromper o SPFBL:
```
user:~# /etc/init.d/spfbl-init.sh stop
```

### Programar gravação de cache

Para programar a gravação do cache em disco, adicione esta linha em seu crontab:
```
0 1	* * *	root	/usr/local/bin/spfbl store
```

Reinicie o cron após a alteração do crontab:
```
user:~# /etc/init.d/cron restart
```