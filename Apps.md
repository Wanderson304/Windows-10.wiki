
**Apps**

[Os 10 melhores editores de vídeos](https://www.apowersoft.com.br/editores-video-gratis-pc.html) <br>
[Solução para instalação ou remoção de App](https://support.microsoft.com/pt-br/help/17588/windows-fix-problems-that-block-programs-being-installed-or-removed) <br> 


Loja - Erros - App

Remover App nativos:

3D Builder: Get-AppxPackage *3dbuilder* | Remove-AppxPackage

Alarmes e relógios: Get-AppxPackage *windowsalarms* | Remove-AppxPackage

Calculadora: Get-AppxPackage *windowscalculator* | Remove-AppxPackage

Calendário e e-mail: Get-AppxPackage *windowscommunicationsapps* | Remove-AppxPackage

Câmera: Get-AppxPackage *windowscamera* | Remove-AppxPackage

Groove Música: Get-AppxPackage *zunemusic* | Remove-AppxPackage

Mapas: Get-AppxPackage *windowsmaps* | Remove-AppxPackage

Microsoft Solitaire Collection: Get-AppxPackage *solitairecollection* | Remove-AppxPackage

Dinheiro: Get-AppxPackage *bingfinance* | Remove-AppxPackage

Filmes e TV: Get-AppxPackage *zunevideo* | Remove-AppxPackage

Notícias: Get-AppxPackage *bingnews* | Remove-AppxPackage

OneNote: Get-AppxPackage *onenote* | Remove-AppxPackage

Pessoas: Get-AppxPackage *people* | Remove-AppxPackage

Fotos: Get-AppxPackage *photos* | Remove-AppxPackage

Esportes: Get-AppxPackage *bingsports* | Remove-AppxPackage

Gravador de Voz: Get-AppxPackage *soundrecorder* | Remove-AppxPackage

Clima: Get-AppxPackage *bingweather* | Remove-AppxPackage

Xbox: Get-AppxPackage *xboxapp* | Remove-AppxPackage

Adquira o Office: Get-AppxPackage *officehub* | Remove-AppxPackage

Adquira o Skype: Get-AppxPackage *skypeapp* | Remove-AppxPackage

Ferramenta de correção da loja:
http://aka.ms/diag_apps10

Windows update - Loja erro

Nome: 	Aymar Miranda Lima
E-mail: 	haymarlimafio@hotmail.com
Telefone: 31 3421-8314
SR: 1292361169
Cliente informação que estava sendo atendido porem ligação caiu, deseja continuar atendimento;

Link de ajuda:
http://windows.microsoft.com/pt-br/windows-8/why-can-t-find-update-store
Feito acesso remoto: 361995844
Plano de ação:

Entrar em Iniciar > CMD (em modo elevado) 
 
secedit /configure /cfg %windir%\inf\defltbase.inf /db defltbase.sdb /verbose 
 
-Reiniciar o Sistema e verificar a instalação dos updates novamente 
 
--- 
-Atualizar todos os drivers do equipamento e verificar a instalação dos updates 
 
--- 
-Entrar em https://supportdiagnostics.partners.extranet.microsoft.com/ 
 
-Localizar "Consumer Windows/Windows 8 [32]" / "Windows Update" /  
 
-Clicar em Add 
 
-Clicar agora em Next > e na próxima tela digitar o número do chamado em Incident Number, iniciando com SRX: 
 
Ex: SRX1234567890 
 
-Clicar em Send Diagnostics e anotar o número apresentado em passkey 
 
-Com o cliente, acessar o menu iniciar > MSDT 
 
-Digitar o número do Passkey gerado anteriormente, e aguardar execução do MSDT 
 
-Reiniciar o Sistema e verificar o acesso e instalação dos updates novamente 
 
--- 
-Entrar em Iniciar > CMD (em modo elevado) 
 
SFC /Scannow [para verificar a integridade dos arquivos de sistema) 
 
-Reiniciar e verificar o acesso ao Windows Update 
 
--- 
Inicie o computador em modo de segurança 
 
Pressione a tecla Win + X 
 
Selecione o prompt de comando em modo elevado 
 
Execute os seguintes comandos 
 
 
fsutil resource setautoreset true c:\ 
 
cd %windir%\system32\config\txr  
attrib -r -s -h * 
del * 
 
Cd c:\windows\System32\SMI\Store\Machine 
 
Attrib –a –h –s *.TM* 
Del *.TM* 
 
Reinicie o computador e verifique as atualizações 
 
***** 
 
Caso o problema persista, indicar ao cliente realizar o backup dos dados para realizar a o inplace (inserir a mídia e instalar selecionando a opção "Atualizar"

Atendente anterior executuo procedimento acima. 
A KB 2917499 jáestá instalada  falata instalar a KB 2871389 para poder atualizar para Windows 8.1
Iniciamos a instalação da KB 2871389, erro “ As atualizações não foram instaladas” 
Reiniciamos á máquina e fomos até a loja, O Windows 8.1  estava disponível, Iniciamos o Download, ok, começou a baixar.
Acordo concluído;


Loja não abre

http://forum.clubedohardware.com.br/topic/1127212-loja-do-windows-10-n%C3%A3o-abre-mais/

Fix IT DA loja
http://go.microsoft.com/fwlink/p/?LinkId=268423

Aplicativos da loja fecham sozinhos após alguns segundos:
http://answers.microsoft.com/pt-br/windows/forum/apps_windows_10-weather/aplicativos-fechando-sozinho-no-windows-10-pro/e28bae06-c3f4-49b0-a7c1-b8b4943a8953

Fixit de diagnostico
https://support.microsoft.com/pt-br/instantanswers/69e76f90-d54c-44cf-9851-c2d1542790db




