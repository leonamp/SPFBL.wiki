Para instalar o serviço, basta copiar os arquivos "./dist/SPFBL.jar" e "./run/spfbl.conf" do projeto em "/opt/spfbl/".

Copie também e as pastas "./lib" e "./data/" do projeto em "/opt/spfbl/".

Crie a pasta "/var/log/spfbl", se esta não existir, com permissões de leitura e escrita para o usuário que rodará o serviço.

O script client "./client/spfbl.sh" deve ser copiado na pasta "/usr/local/bin" com permissão de execução.

Quando todos os arquivos e pastas estiverem copiados, configure o serviço editando o arquivo "/opt/spfbl/spfbl.conf".

Após a configuração, rode o serviço utilizando o seguinte comando na mesma pasta:

```
user:~# java -jar /opt/spfbl/SPFBL.jar &
```

Caso seja necessário iniciar o serviço com DNSBL, é importante lembrar que o sistema operacional pode requerer permissão especial:

```
user:~# sudo java -jar /opt/spfbl/SPFBL.jar &
```

O serviço necessita da JVM versão 6 instalada, ou superior, para funcionar corretamente.

Nós disponibilizamos aqui uma lista de bloqueios atualizada pela rede SPFBL via P2P para um inicio de instalação:

<https://github.com/leonamp/SPFBL/raw/master/doc/block.txt>

Esta lista de bloqueios pode ser usada por conta e risco do novo administrador do serviço SPFBL, sendo que este administrdaor deve inserir a lista no SPFBL através de script próprio.

### Como parar o serviço SPFBL

Este este comando pode ser usado para parar o SPFBL:
```
user:~# spfbl.sh shutdown
```

O script de inicio e parada do SPFBL na inicialização do sistema operacional está sendo desenvolvido.