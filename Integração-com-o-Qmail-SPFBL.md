Para utilizar o serviço SPFBL pelo Qmail é preciso ter o Qmail-SPP instalado.

http://qmail-spp.sourceforge.net/doc/

Copiar o script spfbl-qmail-spp.sh para /var/qmail/plugins/.

Adicionar o conteúdo abaixo na sessão [rcpt] do arquivo /var/qmail/control/smtpplugins.

<pre><code>
# plugins to execute on RCPT command
[rcpt]
:plugins/spfbl-qmail-spp.sh
</pre>


