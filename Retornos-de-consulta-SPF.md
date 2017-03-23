Nas consultas SPF, o SPFBL retorna os resultados:

<br> BLOCKED - remetente bloqueado
<br> FAIL - remetente não autorizado
<br> GREYLIST - entrega atrasada
<br> INTERRUPTED - timeout em consulta DNS
<br> INVALID - hostname e remetente são inválidos
<br> LAN - enviado dentro da mesma rede ou do mesmo domínio
<br> NEUTRAL - remetente neutro
<br> NONE - registro SPF inexistente
<br> PASS - êxito na consulta SPF
<br> SOFTFAIL - remetente autorizado em ~all ou ?all
<br> WHITE - remetente em whitelist

<br> Modo de escrita do SPF consultado:

<br> "+"	Pass
<br> "-"	Fail
<br> "~"	SoftFail
<br> "?"	Neutral

<br> Result	 / Explanation	 / Intended action
<br> Pass	 / The SPF record designates the host to be allowed to send	 / accept
<br> Fail	 / The SPF record has designated the host as NOT being allowed to send	 / reject
<br> SoftFail	 / The SPF record has designated the host as NOT being allowed to send but is in transition	 / accept but mark
<br> Neutral	 / The SPF record specifies explicitly that nothing can be said about validity	 / accept
<br> None	 / The domain does not have an SPF record or the SPF record does not evaluate to a result	 / accept
<br> PermError	 / A permanent error has occured (eg. badly formatted SPF record)	 / unspecified
<br> TempError	 / A transient error has occured	 / accept or reject

<br> fonte: http://www.openspf.org/SPF_Record_Syntax