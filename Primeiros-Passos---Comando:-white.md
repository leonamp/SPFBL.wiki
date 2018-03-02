É possível adicionar remetentes na lista branca.

Para visualizar a lista branca:
```
user:~# spfbl.sh white show
EMPTY
```
Se você administra um servidor e definiu usuários postmaster@domain.tld para seus clientes, use o comando abaixo para listar a lista desses usuários:
```
user:~# spfbl.sh white show all
EMPTY
```

Para adicionar um remetente:
```
user:~# spfbl.sh white add <remetente>
ADDED
```

Para remover um remetente:
```
user:~# spfbl.sh white drop <remetente>
DROPED
```

Os elementos que podem ser adicionados nesta lista são:
* .tld[&gt;&lt;recipient&gt;]
* .domain.ltd[&gt;&lt;recipient&gt;]
* .sub.domain.tld[&gt;&lt;recipient&gt;]
* @domain.tld[;&lt;qualifier&gt;][&gt;&lt;recipient&gt;]
* @sub.domain.tld[;&lt;qualifier&gt;][&gt;&lt;recipient&gt;]
* sender@[;&lt;qualifier&gt;][&gt;&lt;recipient&gt;]
* sender@domain.tld[;&lt;qualifier&gt;][&gt;&lt;recipient&gt;]
* IP[&gt;&lt;recipient&gt;]
* CNPJ[&gt;&lt;recipient&gt;]
* CPF[&gt;&lt;recipient&gt;]
* CIDR=&lt;cidr&gt;
* REGEX=&lt;java regex&gt;
* WHOIS/&lt;field&gt;[/&lt;field&gt;...]=&lt;value&gt;

Internamente esta lista aceita somente identificação de remetentes com qualificador. Portanto se nenhum qualificador for definido, a lista acatará o qualificador padrão PASS.

Quando o SPF retorna FAIL, o fluxo SPFBL rejeita imediatamente a mensagem pois isso é um padrão SPF. Porém existem alguns casos específicos onde o administrador do domínio do remetente utiliza "-all" e não coloca todos os IPs de envio, resultando em falso FAIL. Neste caso, é possível resolver o problema, sem depender do tal administrador, adicionado o token "@domain.tld;zone.domain.tld" ou "@domain.tld;IP" nesta lista, onde o primeiro se refere à zona DNS do IP de origem na qual o remetente é considerado válido na liberação.

Existe uma forma de incluir remetentes na whitelist onde o próprio SPFBL descobre se melhor incluir o remetente pelo domínio ou pelo endereço completo.

Esta forma de inclusão, com operador "sender" invés de "add", o SPFBL verifica se o domínio deste remetente é um provedor de caixa postal e inclui o endereço completo se for, ou inclui o domínio se for email corporativo:
```
user:~# spfbl white sender leandro@spfbl.net
ADDED @spfbl.net
user:~# spfbl white sender user@gmail.com
ADDED user@gmail.com
```