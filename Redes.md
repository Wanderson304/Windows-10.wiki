**Configuração e Solução de Problemas**

Redefinir configurações de redes.

ipconfig /release  [Enter] <br>
ipconfig /renew  [Enter] <br>
ipconfig /flushdns <br>
Netsh winsock reset   <br>
net localgroup administradores localservice /add   <br>
fsutil resource setautoreset true C:\    <br>
netsh int ip reset resetlog.txt    <br>
netsh winsock reset all <br>
netsh int 6to4 reset all   <br>
Netsh int ip reset all   <br>
netsh int ipv4 reset all   <br>
netsh int ipv6 reset all   <br>
netsh int httpstunnel reset all   <br>
netsh int isatap reset all   <br>
netsh int portproxy reset all  <br>
netsh int tcp reset all   <br>
netsh int teredo reset all   <br>
Netsh int ip reset   <br>
Netsh winsock reset  <br>

