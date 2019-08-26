**Configuração e Solução de Problemas**

Redefinir configurações de redes.

ipconfig /release  [Enter] <br>
ipconfig /renew  [Enter] <br>
ipconfig /flushdns [Enter] <br>
Netsh winsock reset  [Enter] <br>
net localgroup administradores localservice /add  [Enter] <br>
fsutil resource setautoreset true C:\   [Enter] <br>
netsh int ip reset resetlog.txt   [Enter] <br>
netsh winsock reset all  [Enter] <br>
netsh int 6to4 reset all  [Enter] <br>
Netsh int ip reset all  [Enter] <br>
netsh int ipv4 reset all  [Enter] <br>
netsh int ipv6 reset all  [Enter] <br>
netsh int httpstunnel reset all  [Enter] <br>
netsh int isatap reset all  [Enter] <br>
netsh int portproxy reset all  [Enter] <br>
netsh int tcp reset all  [Enter] <br>
netsh int teredo reset all  [Enter] <br>
Netsh int ip reset  [Enter] <br>
Netsh winsock reset  [Enter] <br>