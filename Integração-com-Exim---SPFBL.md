Para integrar o SPFBL no Exim, basta adicionar as seguintes linhas em suas respectivas seções:
```
acl_check_mail:

  # Define SPFBL flags
  accept
    set acl_c_whitelisted = false
    set acl_c_spamflag = false


acl_check_rcpt:

  # Use SPFBL to perform SPF check.
  warn
    set acl_c_spfbl = ${run{/usr/local/bin/spfbl.sh query "$sender_host_address" "$sender_address" "$sender_helo_name" "$local_part@$domain"}{ERROR: $value}{$value}}
    set acl_c_spfreceived = $runrc
    set acl_c_spfblticket = ${sg{$acl_c_spfbl}{(PASS |SOFTFAIL |NEUTRAL |NONE |FAIL |LISTED |BLOCKED |FLAG |WHITE )}{}}
  deny
    message = 5.7.1 SPFBL $sender_host_address is not allowed to send mail from $sender_address.
    log_message = SPFBL check failed.
    condition = ${if eq {$acl_c_spfreceived}{3}{true}{false}}
  defer
    message = 4.7.1 SPFBL transient error occurred when checking SPF record.
    log_message = SPFBL check error.
    condition = ${if eq {$acl_c_spfreceived}{6}{true}{false}}
  deny
    message = 4.7.1 SPFBL one or more SPF records from $sender_host_address could not be interpreted.
    log_message = SPFBL check unknown.
    condition = ${if eq {$acl_c_spfreceived}{7}{true}{false}}
  deny
    message = 5.7.1 SPFBL sender has non-existent internet domain.
    log_message = SPFBL check nxdomain.
    condition = ${if eq {$acl_c_spfreceived}{13}{true}{false}}
  deny
    message = 5.7.1 SPFBL invalid sender indentification.
    log_message = SPFBL check invalid.
    condition = ${if eq {$acl_c_spfreceived}{14}{true}{false}}
  defer
    message = 4.7.2 SPFBL LISTED $acl_c_spfblticket
    log_message = SPFBL check listed.
    condition = ${if eq {$acl_c_spfreceived}{8}{true}{false}}
    condition = ${if match {$acl_c_spfblticket}{^http://}{true}{false}}
  defer
    message = 4.7.2 SPFBL temporarily blocked on this server.
    log_message = SPFBL check listed.
    condition = ${if eq {$acl_c_spfreceived}{8}{true}{false}}
  deny
    message = 5.7.1 SPFBL BLOCKED $acl_c_spfblticket
    log_message = SPFBL check blocked.
    condition = ${if eq {$acl_c_spfreceived}{10}{true}{false}}
    condition = ${if match {$acl_c_spfblticket}{^http://}{true}{false}}
  deny
    message = 5.7.1 SPFBL permanently blocked.
    log_message = SPFBL check blocked.
    condition = ${if eq {$acl_c_spfreceived}{10}{true}{false}}
  deny
    message = 5.1.1 SPFBL the email account that you tried to reach does not exist.
    log_message = SPFBL check inexistent.
    condition = ${if eq {$acl_c_spfreceived}{19}{true}{false}}
  discard
    log_message = SPFBL check spamtrap.
    condition = ${if eq {$acl_c_spfreceived}{11}{true}{false}}
  defer
    message = 4.7.1 SPFBL greylisted message.
    log_message = SPFBL check greylisting.
    condition = ${if eq {$acl_c_spfreceived}{12}{true}{false}}
  defer
    message = 4.3.1 SPFBL temporarily out of service.
    log_message = SPFBL check timeout.
    condition = ${if eq {$acl_c_spfreceived}{9}{true}{false}}
  warn
    condition = ${if eq {$acl_c_spfreceived}{16}{true}{false}}
    set acl_c_spamflag = true
  warn
    add_header = Received-SPFBL: $acl_c_spfbl
  warn
    set acl_c_spfblticket = ${sg{$acl_c_spfblticket}{http://.+/([0-9a-zA-Z_-]+)\\n}{\$1}}
  warn
    condition = ${if eq {$acl_c_spfreceived}{17}{true}{false}}
    set acl_c_whitelisted = true


acl_check_mime:

  # Accept if SPFBL ticket in undefined
  accept
    condition = ${if def:acl_c_spfblticket {no}{yes}}

  # Decode MIME
  warn
    decode = $mime_filename

  # Reject HTML redirect
  deny
    message = 5.7.1 SPFBL the attachment has a HTML redirect command.
    condition = ${if eq{$mime_content_type}{text/html}{true}{false}}
    mime_regex = <meta[^>]+http-equiv *= *"?refresh"?[^>]+>
    log_message = ${run{/usr/local/bin/spfbl.sh malware $acl_c_spfblticket "$mime_filename"}{SPFBL check redirect}{SPFBL ERROR: $value}}.
 
  # Reject JavaScript redirect
  deny
    message = 5.7.1 SPFBL the attachment has a JavaScript redirect command.
    condition = ${if eq{$mime_content_type}{text/html}{true}{false}}
    mime_regex = <script[^>]+language *= *"?JavaScript"?[^>]+>
    mime_regex = window\\.location(\\.href *=|\\.replace\\()?
    log_message = ${run{/usr/local/bin/spfbl.sh malware $acl_c_spfblticket "$mime_filename"}{SPFBL check redirect}{SPFBL ERROR: $value}}.
 
  # Reject known executable file extensions.
  deny
    message = 5.7.1 SPFBL this message was executable attachment.
    condition = ${if match {$mime_filename}{\\.(com|vbs|vbe|bat|pif|scr|prf|lnk|exe|shs|arj|hta|jar|ace|js)\$}{true}{false}}
    log_message = ${run{/usr/local/bin/spfbl.sh malware $acl_c_spfblticket "$mime_filename"}{SPFBL check executable}{SPFBL ERROR: $value}}.
    
  # Accept if sender is whitelisted in SPFBL
  accept
    condition = $acl_c_whitelisted

  # Check HTML links
  deny
    message = 5.7.1 SPFBL this message was blacklisted links.
    condition = ${if eq{$mime_content_type}{text/html}{true}{false}}
    set acl_c_hreflist = ${perl{geturldomainlist}}
    condition = ${if eq {${run{/usr/local/bin/spfbl.sh link $acl_c_spfblticket "$acl_c_hreflist"}{$runrc}{$runrc}}}{1}{true}{false}}
    log_message = SPFBL check blacklinked.

  # accept otherwise
  accept


acl_check_data:

  # Deny if From or Reply-To is blocked in SPFBL.
  deny
    condition = ${if eq {${address:$h_From:}${address:$h_Reply-To:}}{}{false}{true}}
    condition = ${if eq {${run{/usr/local/bin/spfbl.sh from $acl_c_spfblticket From:${address:$h_From:} ReplyTo:${address:$h_Reply-To:} List-Unsubscribe:$h_List-Unsubscribe:}{$runrc}{$runrc}}}{1}{true}{false}}
    message = 5.7.1 SPFBL from or reply-to permanently blocked on this server.
    log_message = SPFBL check blocked.
  warn
    condition = ${if eq {$runrc}{17}{true}{false}}
    set acl_c_whitelisted = true

  # Deny if the message contains malware. Before enabling this check, you
  # must install a virus scanner and set the av_scanner option in the
  # main configuration.
  #
  # exim4-daemon-heavy must be used for this section to work.
  #
  deny
    condition = ${if < {$message_size}{16m}{true}{false}}
    malware = *
    message = 5.7.1 SPFBL this message was detected as possible malware.
    log_message = ${if def:acl_c_spfblticket {${run{/usr/local/bin/spfbl.sh malware $acl_c_spfblticket "$malware_name"}{SPFBL check malware}{SPFBL ERROR: $value}}}{malware}}.

  # accept otherwise
  warn
    log_message = SPFBL check whitelisted.
    condition = $acl_c_whitelisted
  warn
    log_message = SPFBL check flag.
    condition = $acl_c_spamflag
  accept
    add_header = X-Spam-Flag: ${if eq {$acl_c_spamflag}{true}{YES}{NO}}
```

A função "geturldomainlist" pode ser obtida dentro do arquivo "./run/exim.pl" deste projeto.

Recomendamos a implementação do "clamav-unofficial-sigs" para tornar o Clamav mais efetivo:

<a href="https://github.com/extremeshok/clamav-unofficial-sigs">https://github.com/extremeshok/clamav-unofficial-sigs</a>

Para que o Exim faça o roteamento para a pasta ".Junk" do destinatário, é necessário fazer uma pequena alteração no "directory" do transporte "maildir_home" da seção "transports":
```
begin transports
...
maildir_home:
  ...
  directory = $home/Maildir${if eq {$h_X-Spam-Flag:}{YES}{/.Junk}{}}
  ...
```
#### À partir da v.2.4.2 adicionar:
```
  # Deny if From or Reply-To is blocked in SPFBL.
  deny
    condition = ${if def:acl_c_spfblticket {true}{false}}
    condition = ${if eq {${run{/usr/local/bin/spfbl header \
                               $acl_c_spfblticket \
                               'From:${address:$h_From:}' \
                               'Reply-To:${address:$h_Reply-To:}' \
                               'Message-ID:$h_Message-ID:' \
                               'Subject:$h_Subject:' \
                               'List-Unsubscribe:${tr{$h_List-Unsubscribe:}{\n}{ }}'\
                          }{$runrc}{$runrc}}}{1}{true}{false}}
    message = 5.7.1 SPFBL from, reply-to or list-unsubscribe blocked on this server.
    log_message = SPFBL check blocked.
```
Para passar o comando WHITE SENDER na saída, usar essas ACLs no final da seção acl_check_data:
```
  # accept otherwise
  warn
    authenticated = *
    condition = ${if eq {$h_In-Reply-To:}{}{false}{true}}
    log_message = ${run{/usr/local/bin/spfbl white sender "In-Reply-To:$h_In-Reply-To:"}{SPFBL white sender}{SPFBL ERROR: $value}}.
  warn
    authenticated = *
    condition = ${if eq {$h_In-Reply-To:}{}{true}{false}}
    condition = ${if eq {${address:$h_To:}}{}{false}{true}}
    log_message = ${run{/usr/local/bin/spfbl white sender "${address:$h_To:}"}{SPFBL white sender}{SPFBL ERROR: $value}}.
  accept
    authenticated = *
```
Essas ultimas linhas acima fazem o WHITE SENDER para os dois casos: nova mensagem ou resposta de uma mensagem recebida.
