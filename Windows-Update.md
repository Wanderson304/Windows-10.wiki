**Windows Update**

[Resolver erros de atualização do Windows 10](https://docs.microsoft.com/pt-br/windows/deployment/upgrade/resolve-windows-10-upgrade-errors)<br>
[**Serviços do Windows Update**](https://answers.microsoft.com/pt-br/windows/forum/all/reativar-servi%C3%A7o-do-windows-update/e30fe53a-3775-4761-b47f-a9142999951c) <br>

Alterar inicialização dos serviços do Windows Update para Automático<br>
Executar os comandos abaixo via CMD <br>

sc config wuauserv start= auto <br>
sc config bits start= auto <br>
sc config DcomLaunch start = auto <br>


Windows Update

Atualizações desfaz
http://answers.microsoft.com/pt-br/windows/forum/windows8_1-windows_install/n%C3%A3o-foi-poss%C3%ADvel-concluir-as/c4ae9a28-7c43-44ab-8eea-0b985f580896?auth=1

Windows Update - Varias Soluções
https://support.microsoft.com/pt-br/gp/windows-update-issues/pt-br

Manualamnete Redefinir (top)
https://support.microsoft.com/pt-br/kb/971058

Redefinir Windows Update
https://support.microsoft.com/pt-br/kb/971058/pt-br

Windows Update 8.1 3 soluções básicas
http://www.baboo.com.br/windows/windows-81/3-solucoes-para-problemas-com-o-windows-8-1-update-1/

Serviços do Windows Update Parado
https://support.microsoft.com/en-us/kb/2730071/pt-br

Serviço do Windows UPDATE NÃO ESTA EM EXECUÇÃO (Redefinir Windows Update)
http://answers.microsoft.com/pt-br/windows/forum/windows_other-windows_update/n%C3%A3o-consigo-verificar-atualiza%C3%A7%C3%B5es/e220e47e-9916-4837-a26f-56acd5692279

Remover insentivo de Upgrade
http://answers.microsoft.com/pt-br/windows/forum/windows_8-performance/eliminar-solicita%C3%A7%C3%A3o-de-upgrade-para-o/883d39fe-575c-4ec5-a882-867da3be3b1c

Instaações falham no Windows 7 KB947821 necessario instalar ferramenta de preparação;
https://www.microsoft.com/pt-br/download/details.aspx?id=3132&usg=ALkJrhgw7sUC5FyVrprr8_jEaGU3Cp_TcQ

Código de erro do Windows Update;
http://windows.microsoft.com/pt-br/windows/search#p=1&prd=windows-8&q=Erro+do+Windows+Update&s=WOL

Consertar Windows Update Manualmente;
http://answers.microsoft.com/pt-br/windows/forum/windows_8-windows_update/falha-nas-atualiza%C3%A7%C3%B5es-do-windows-update/cda16319-3ac5-4cf3-a0d3-a7cab1871a18

Windows Update em 0% 
http://answers.microsoft.com/pt-br/windows/forum/windows_7-windows_update/meu-windows-update-n%C3%A3o-quer-baixar-as/f5275e27-685e-4a6d-b157-e2918ffde1c5

Erro no Windows Update, Código: 80240FFF 
http://answers.microsoft.com/pt-br/windows/forum/windows_8-windows_update/erro-no-windows-update-c%C3%B3digo-80240fff/f1ea8b9e-ad91-41cc-8749-6d15e75bfd86

Resolvido - Windows 


Ferramenta d epreparação para atualizaç~ão Win 7
https://www.microsoft.com/pt-br/download/details.aspx?id=20858

Comando DISM REPARAÇÃO DO SISTEMA wINDOWS 
https://support.microsoft.com/pt-br/kb/947821

SP1 NÃO INSTALA
https://support.microsoft.com/pt-br/kb/2527001/pt-br

http://windows.microsoft.com/pt-br/windows7/learn-how-to-install-windows-7-service-pack-1-sp1

Erro 80070002 do Windows Update
http://windows.microsoft.com/pt-br/windows/windows-update-error-80070002#1TC=windows-7

Erro 0x80073701 ao instalar SP1
https://support.microsoft.com/en-us/kb/2700530/pt-br

Erro: 0x80070490
https://support.microsoft.com/pt-pt/kb/958044

Erro: 0x800F0922

Solução 01 Terceiros
http://www.solvusoft.com/pt-br/errors/erros-de-tempo-de-execu%C3%A7%C3%A3o/microsoft-corporation/windows-update/0x800f0922-windows-update-error-0x800f0922/

Centro de Soluções TOP 
https://support.microsoft.com/pt-br/gp/windows-update-issues/pt-br


aTUALIZAÇÃO EM 0%

http://answers.microsoft.com/pt-br/windows/forum/windows_7-update/meu-windows-update-n%C3%A3o-quer-baixar-as/f5275e27-685e-4a6d-b157-e2918ffde1c5

Windows Update

 Erro 800F0922 de reversão

http://www.solvusoft.com/pt-br/errors/erros-de-tempo-de-execu%C3%A7%C3%A3o/microsoft-corporation/windows-update/800f0922-windows-update-error-800f0922/

Erro 80070422, 80244019 ou 8DDD0018 do Windows Update

http://windows.microsoft.com/pt-br/windows-live/essentials-error-0x80070643-or-0x800706d9-enable-windows-firewall

Erro: 


Loop Windows 7
http://www.tambotech.com.br/suporte/windows-seven/removendo-o-update-kb2823324-do-windows-7/

Ferramentas de diagnostico:

Windows 7 e 8. x - https://aka.ms/win7-8.x_diagwu

Windows 10 (TH1, TH2 e RS1) - https://aka.ms/win10.x_diagwu

Diagnóstico do Windows Update https://aka.ms/wudiag (Já funcionou)

Redefinir os componentes do WIndows Update.
http://go.microsoft.com/?linkid=9830262

Redefinir Windows Update manualemnte
https://support.microsoft.com/pt-br/help/971058/how-do-i-reset-windows-update-components



============================================================================

Erro: 0xc1900200/0xc1900201

Solução:
- De acordo com a T2 Marina o problema é devido a partição C:/ não está como ativa.
A: Tronamos a partição C:/ como ativa em gerenciador de Disco e no CMD em modo ADM criamos a partição de boot dentro do disco C:/
BcdBoot C:\Windows /s C:\ 
Reniciamos a máquina.

A: Tentamos realizar a atualização
R: Ok, conseguimos baixar a atualização.

Desabilitar Windows Update.
http://www.techtudo.com.br/dicas-e-tutoriais/noticia/2015/10/como-desativar-o-windows-update-no-windows-10.html

=====================================================================================================

Erro: Aguardando inicialização KB4056892

Solução:

Abre o CMD em modo ADM e execute os comandos abaixo:

SC config wuauserv start= auto
SC config bits start= auto
SC config cryptsvc start= auto
SC config trustedinstaller start= auto

========================================================================================================

Erro de espaço em disco: Issus.
https://support.microsoft.com/pt-br/help/4013876/freeing-up-space-to-install-the-latest-windows-10-update

Erro do Windows Update 0x80070005
https://answers.microsoft.com/pt-br/windows/forum/all/erro-do-windows-update-0x80070005/ddb9d9a2-c63d-49a9-87f7-370903e5a655


Windows Update - Windows 10


Ocultar atualização Windows 10
http://answers.microsoft.com/pt-br/windows/forum/windows_10-windows_install/cancelar-ou-ocultar-atualiza%C3%A7%C3%A3o-do/866c0d46-1fe8-4068-bdee-4d373ada3f9e?auth=1   não esqueça de ocultar as atualizações caso elas voltem no WIndows Update.

Ferramenta para ocutar atualização
http://download.microsoft.com/download/F/2/2/F22D5FDB-59CD-4275-8C95-1BE17BF70B21/wushowhide.diagcab

================================================================================================

Bat para registrar o WIndows Update:

Na barra de pesquisa, digite Notepad e clique sobre o resultado;
2.Copie e cole os comandos abaixo:

REGSVR32 WUPS2.DLL /S  

REGSVR32 WUPS.DLL /S  

REGSVR32 WUAUENG.DLL /S  

REGSVR32 WUAPI.DLL /S  

REGSVR32 WUCLTUX.DLL /S  

REGSVR32 WUWEBV.DLL /S  

REGSVR32 JSCRIPT.DLL /S 

REGSVR32 MSXML3.DLL /S 



        3.  Clique em Salvar Como;

        4.  Altere o Tipo do arquivo para Todos os Arquivos;

        5.  Em Nome do arquivo, digite register.bat;

        6.  Clique em Salvar;

        7.  Clique sobre o arquivo salvo com o botão direito do mouse e escolha Executar como administrador;

=============================================================================================


Procedimentos para reset de redes, reset do WIndows Update

https://answers.microsoft.com/pt-br/insider/forum/insider_wintp-insider_update/erro-0x80080008-no-windows-update/de83de69-1d64-4421-bea4-cb78c2a0e379




Erro: wdf01000.sys 
https://windowsreport.com/fix-error-wdf01000-sys/

Windows Update - Windows 10

Erro: 0x80070643 while installing Windows Update KB3122947 on 

Para sistemas de 64 bits :

dism / online / add- pacote /packagepath:C:\Windows\SoftwareDistribution\Download\c4a1b8896ce9fbfea96c1ee6890d52a5\windows10.0-kb3122947-x64.cab


Para sistemas de 32 bits :

dism / online / add- pacote /packagepath:C:\Windows\SoftwareDistribution\Download\b0a5da1b24245bc4237166e09bae92da\windows10.0-kb3122947-

==============================================================================

Desabitar Windows Update
http://www.techtudo.com.br/dicas-e-tutoriais/noticia/2015/10/como-desativar-o-windows-update-no-windows-10.html


Baixar Windows Update Offi-line
http://www.wsusoffline.net/

Issues - Atualizar Windows 10
KB3068431
https://vkbexternal.partners.extranet.microsoft.com/VKBWebService/ViewContent.aspx?scid=KB;EN-US;3068431 

Erro 80070422, 80244019 ou 8DDD0018 do Windows Update
http://windows.microsoft.com/pt-br/windows-live/essentials-error-0x80070643-or-0x800706d9-enable-windows-firewall

Vários problemas
https://sway.com/NesOP6uv8RrKRjfS

Tela presta após tenta ataulizar. (Muito bom Shift + 11)
http://answers.microsoft.com/pt-br/windows/forum/windows_10-windows_install/tela-preta-ap%C3%B3s-atualiza%C3%A7%C3%A3o-do/e16ba507-08b0-4e2d-ac9e-a6534766a62a

Menu iniciar não funciona 

http://answers.microsoft.com/pt-br/windows/forum/windows_10-start/meu-menu-iniciar-do-windows-10-n%c3%a3o-abre/03f22922-8d3b-47dd-a53c-8ade8ebbd2d8


DRIVER_IRQL_NOT_LESS_OR_EQUAL 
http://www.solvusoft.com/pt-br/errors/erros-de-tela-azul/microsoft-corporation/windows-operating-system/bug-check-0xd1-driver-irql-not-less-or-equal/


http://answers.microsoft.com/pt-br/windows/forum/windows_10-networking/protocolo-de-rede-ausente/e2194b71-34cd-4abf-90ac-75af4a03b159

Conexão com a internet - Varias soluções  - Dell
http://www.dell.com/support/article/us/en/19/SLN209336/PT


Dados perdidos após a atualizaão: Seguir os passos:




instruções especiais de manuseio de caso:

Se você é encontrar um incidente onde o cliente descrever os sintomas de uma perda de dados após uma atualização para o Windows 10, e que já confirmou que não é devido a um perfil temporário, por favor, execute o seguinte manifesto MSDT antes de começar qualquer tipo de solução de problemas:
1.Go https://supportdiagnostics.partners.extranet.microsoft.com/ para o catálogo do manifesto MSDT
2.Localize personalizado Coletor de Dados em "Windows Consumidor / Coleta de Dados"
imagem

3.Generate uma chave de acesso para que você possa obter o cliente para executar o script
4. Quando o cliente executa o manifesto, certifique-se de pedir ao cliente para alternar a caixa de seleção ao lado de "Windows 10 desaparecidos / arquivos perdidos Coleção" (como mostrado abaixo)
5.Continue na solução de problemas como sugerido no post anterior.

 


clip_image002


por nenhuma presença informationKim Nhac Le às 09h55 no processo de manipulação especiais, Anúncio: Processo e Política de Mudança, LOB: TS, LOB: L & R, Idioma: APGC, Idioma: EMEA, Idioma: Inglês Global, Idioma: Português Global, Língua : global de Espanhol, Língua japonesa, coleta de log, o Windows

menu de 3LikeCommentOpen

===============================================

Issus - Atualização Windows 10 Build 1511

Não instala 

http://answers.microsoft.com/pt-br/windows/forum/windows_10-windows_install/problemas-na-atualiza%C3%A7%C3%A3o-1511-kb3120677/e997abde-550e-4ed3-a4de-d5eb7238776b?auth=1

Travamento na atualização:

http://answers.microsoft.com/pt-br/windows/forum/windows_10-windows_install/erro-ao-atualizar-o-windows-10-pro-64-bits-para-a/7c2bf177-a78c-4b29-af7e-f76b05bcee09?auth=1

Auto - Escalação : Falta / arquivos perdidos após a atualização para Windows 10 Construir 1511
http://windows.microsoft.com/pt-br/windows-10/find-lost-files-after-the-update-to-windows-10

by No presence informationJimmy Gonzales at 2:34 PM





1/6 Update: Auto-Escalate to Tier 3 enabled         

Please escalate all data loss cases to T3 once you have completed the following steps to collect log information and Machine ID

Log Collection

We want to collect log files from these locations.

◦C:\$windows.~BT\Sources\Panther\*.*
◦C:\$windows.~ws\sources\panther\*.*
◦C:\Windows\Panther\*.*

*Miglog.xml is a required log file we need that is located in the Panther folder

We also need MSinfo32.
1.Run MSinfo32.exe
2.File and then Save
3.Save on desktop
4.Upload log file with the MSDT Custom Data Collector: 


You can find it under Consumer Windows / Data Collection. When you run it you must click Yes to choose files to send. Browse to desktop and select Log file. Once that is added, complete the MSDT upload. 

Machine ID
◦From an elevated command prompt, type: reg query HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\SQMClient /v MachineId > %userprofile%\desktop\MachineID.txt 



 
**Updated public facing content CLICK HERE** 

The below steps have successfully resolved issues with missing data post Windows 10 1151 upgrade. These steps are provided in order of effectiveness so please start at the top of the list. 

Thanks to the TS team at CVG Mega Mall for helping to put this together.

1. Check if customer has been signed in with a temporary profile. 
◦How to identify if you are signed in with a temporary profile:  
◾Go to Action center on your desktop & see this notice

clip_image001
◾Go to Settings --> Sync my settings.   See message in red "You are logged in with a temporary profile"

clip_image002
◦restart machine/sign in with different profile.    

**NOTE:  backup any data created/saved while logged into the temporary profile as it will be deleted when you sign out.  


 
2.  Check for the files using Cortana Search or File Explorer

· Make sure to unhide all files and folders before searching: Show hidden files

· Use Boolean filters: Tips for finding files

· Use wildcard: Example, *.doc, *.mp3, *.jpg 

3. Check the files on other locations

· Check the files in Windows.Old/User folder ( Go to C:\Windows.old and C:\User.  (ensure sign in as an administrator))

· Check the files in AppData and Temp folders (Windows + R and type %appdata% and %temp%)

· Check the files in OneDrive folders, make sure PC is connected to the Internet

· Check the files in other drive if available (D:, E:)

· Check the files in Recycle Bin 

4. Run Search and Indexing troubleshooter to diagnose and fix common problems with search and indexing and then try to search the files again

· Link: Search and Indexing troubleshooter 

5. Increase the Virtual Memory and restart PC

· Go to Control Panel > System > Advanced System Settings > Advanced tab > Performance > Settings… > Advanced > Virtual memory > Change

· Uncheck the box “Automatically manage paging file size for all drives”.

· Under Drive column, click the required drive that has the paging file you want to alter.

· Click on the Custom size radio button

· Initial size: Copy the Recommended 

· Maximum size: Use the formula: 1024 x PC’s current RAM x 2

o Example: If customer has 4 GB RAM, the formula is

1024 x 4 GB RAM x 2 = 8192

· Click Set and then click OK

· Restart PC

· If the files are recovered, try to undo the changes and restart PC.

· Link: Change the size of virtual memory

6. Restore files from backup and previous version

· Link: Recover lost or deleted files

· Create a file with original lost file name: Make exactly the same file using the same name of lost file. Click on “Properties”, select “Previous Version” and choose the right file version to restore. It is necessary to remember all the names of the files that have been lost. This will not allow you to restore media files like audio or videos. But if you want to restore the file in document format then you can easily restore them.


