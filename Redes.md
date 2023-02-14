**Configuração e Solução de Problemas**

[Windows desativa o adaptador de rede](https://www.youtube.com/watch?v=EkuWxtV6A3s) <br>
[Solução de problemas avançada para problemas de TCP/IP ](https://docs.microsoft.com/pt-br/windows/client-management/troubleshoot-tcpip) <br>
[Setar IP fix no Windows 10](https://br.atsit.in/archives/74536) <br>
[Dominando o PING - Do Zero ao Avançado - Novo Curso Academia de Talentos FiberSchool!](https://www.youtube.com/watch?v=40UKo-mFeFo) <br>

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

1-) Temos o problema conhecido de alguns provedores como a OI (principal ofensora de nossos problemas com ativação). <br>
Desconfiem disso ao lidar com ativações. Tentem usar os endereços da própria OI (fornecido em outros e-mails), DNS da  Google, da Cisco (OpenDNS) ou ainda da Level. Seguem abaixo: <br>
Google = 8.8.8.8//8.8.4.4 <br>
OpenDNS = 208.67.222.222 // 208.67.220.220 <br>
Level 3 = 4.2.2.1 // 4.2.2.2 // 4.2.2.3 // 4.2.2.4 <br>

**Wxibir proxy ativo** <br>
netsh winhttp show proxy <br>

**Remover proxy** <br>
netsh winhttp reset proxy  <br>

**Exibir históricos de IPs do hots** <br>
srp -a <br>

**Habilitar greciamento remoto para uso de log** <br>
cmd:   Winrm qc <br>