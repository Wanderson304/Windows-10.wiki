**Configuração e Solução de Problemas**

Redefinir configurações de redes.

ipconfig /release   <br>
ipconfig /renew   <br>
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

[Comandos de reset](https://answers.microsoft.com/pt-br/insider/forum/insider_wintp-insider_update/build-10240-windows-update-n%C3%A3o-conecta-a/8131cad7-7046-4975-aeb4-9fb0e5349cdf)  <br>

- Realizar ping forçado usar o IPV4 <br>
  -- ping -4 [Site] <br>
