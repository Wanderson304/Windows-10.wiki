
**Windows 10 - Anotações**

Windows 10

Hub de Feedback Windows 10
https://support.microsoft.com/pt-br/help/4021566/windows-10-send-feedback-to-microsoft-with-feedback-hub-app


Reservas

http://www.microsoft.com/pt-br/windows/windows-10-upgrade?OCID=win10_null_vanity_win10upgrade

Insider
https://insider.windows.com/Home/SetupPC?firstRegistration=True

Get do Windows 10 não aparece
http://pt.community.dell.com/support-forums/software/f/114/t/39392

Criar ISO Windows 10
https://www.microsoft.com/pt-br/software-download/windows10

Erros 

Erro INTERNAL_POWER_ERROR 
http://www.solvusoft.com/pt-br/errors/erros-de-tela-azul/microsoft-corporation/windows-operating-system/bug-check-0xa0-internal-power-error/

===================================================================
Introdução ao  WIndows 10
http://windows.microsoft.com/pt-pt/windows-10/getstarted-what-is-hello

Todos os topicos
http://windows.microsoft.com/pt-br/windows/support#1TC=windows-8
===================================================================

Perguntas frequentes
http://www.microsoft.com/pt-br/windows/windows-10-faq


Blog
http://blogs.windows.com/


O "10" aplicativo do Windows do Get não aparece no Windows 7 ou 8.1 
https://support.microsoft.com/pt-br/kb/3081048


===============================================================

Windows 10: Menu Iniciar, Cortana, Configurações, etc não responder

Temos relatórios / feedback que estamos vendo algumas questões onde os elementos mínimos modernas, como o menu Iniciar, Cortana, Microsoft Edge, Configurações, Notificações, etc são não-responsivos. Por favor, tente o seguinte:

Abra o Gerenciador de tarefas. Aqui vai uma dica: Pressione CTRL + Shift + ESC.
Clique em Arquivo> Executar nova tarefa
Certifique-se de que você tem uma marca de seleção ao lado de "Criar essa tarefa com privilégios administrativos"
Digite CMD
Digite os seguintes comandos no prompt 4 CMD:
dism online / limpeza-image / / restorehealth

sfc / scannow

powershell

escreva no CMD:
Get-AppXPackage -AllUsers | Where-Object {$ _ -como InstallLocation "* * systemApps".} | Foreach {Add-AppxPackage -DisableDevelopmentMode -Register "$ ($ _ InstallLocation.) \ AppXManifest.xml"}

Feche a janela do CMD
Verifique se o problema foi resolvido. Se não, reinicie o PC.

Procedimento criar novo perfil.
https://answers.microsoft.com/pt-br/windows/forum/windows_10-start-winpc/windows-10-o-windows-n%C3%A3o-p%C3%B4de-acessar-o/a9ab4ab4-7286-4bd9-9343-07b1d62345c6

Temos uma atualização pendente para o artigo sobre solução de problemas do Windows 10 Aplicativos e loja. Certifique-se de rever esse artigo para novas informações

============================

Complemento

Se você ver um problema em que os elementos do sistema operacional moderno, como o menu Iniciar, Cortana, Microsoft Edge, Configurações, Notificações, etc, são não-responsivos, use as seguintes etapas:

Abra uma janela CMD Administrador. Se você não consegue encontrar um caminho, utilize estes passos:
Pressione CTRL + Shift + Esc para abrir o Gerenciador de Tarefas.
Clique em Arquivo> Executar nova tarefa
Certifique-se de que você tem uma marca de seleção ao lado de "Criar essa tarefa com privilégios administrativos"
Digite CMD
Digite os seguintes comandos no prompt do CMD:
    dism online / limpeza-image / / restorehealth
    sfc / scannnow
Se qualquer comando não mostra um bom resultado, precisamos parar e reparar o Windows. Temos três opções:
Voltar: Se há outras questões importantes, ou se o cliente não tem certeza de usar o Windows 10, Voltar. O plano de lá será a de limpar a configuração para se preparar para uma atualização.
Reset: Se possível, remover software antivírus / Sec e executar um Reset (mantendo os dados e configurações). Os clientes terão de reinstalar aplicativos com esta opção.
In-Place Upgrade: Se o cliente não está disposto, podemos tentar desinstalar o Antivirus / Sec Software e tentar uma atualização no local. Devemos estabelecer expectativa.
Se os comandos acima tanto concluída e não mostram problemas restantes, execute os seguintes comandos:
powershell

Get-AppXPackage -AllUsers | Where-Object {$ _ -como InstallLocation "* * systemApps".} | Foreach {Add-AppxPackage -DisableDevelopmentMode -Register "$ ($ _ InstallLocation.) \ AppXManifest.xml"}

Verifique se esse comando correu, mostrou um indicador de progresso azul e, em seguida, retorna para o prompt.
Se você ver um erro vermelho, em seguida, o comando pode ter sido digitado ou colado de forma incorreta, ou pode haver um problema maior com o Windows 10. Tente novamente.
Verifique se o problema foi resolvido.
Se não, reiniciar o PC.In Neste caso, tente como uma nova conta de usuário administrador.
Se o novo usuário também falhar, vá até os passos para "3. Se o comando não mostra SEJA ... "acima. Nós precisamos reparar o Windows.
Temos uma atualização pendente para o artigo sobre solução de problemas do Windows 10 Aplicativos e loja. Certifique-se de rever esse artigo para novas informações 

Número1: Erro ao abrir documentos após a atualização para Windows 10
              Palavra: "Palavra vivida e erro ao abrir este arquivo"
              Excel: "Este arquivo está corrompido e não pode ser aberto"
Solução: Siga este KB: https://support.microsoft.com/en-us/kb/3086786


Issue2: Instalar preso em 90% com diálogo Retry
Solução: Supondo que o botão "Repetir" na caixa de diálogo de erro não teve sucesso, por favor reinicie a máquina. Executar um reparo rápido após a reinicialização para repetir a tarefa falhou


No.3: Erro "Algo deu errado" erro 3-4 "OR usuários perdem sua licença depois de Win 10.
Solução: Use o Fix It ferramenta para limpar o Office 2013 a partir da máquina - http://support.microsoft.com/kb/2739501, tente instalar novamente


Issue4: Apps não inicializar (deixando de funcionar) após a atualização para Win 10
Solução alternativa: Inicie um prompt de comando de administrador e execute os seguintes comandos:
> Icacls "% programfiles% \ Microsoft Office 15" / grant * S-1-15-2-1: (OI) (CI) RX
> Icacls "% programfiles% \ Arquivos comuns \ Microsoft Shared" / grant * S-1-15-2-1: (OI) (CI) RX
> Executar a desinstalação Fix-It: http://support.microsoft.com/kb/2739501 e instalar o Office 2013 novamente.


Issue5: Erro: "arquivo do Office precisa de atenção" para onedrive após a atualização para Win 10
Solução: para restaurar o acesso a pastas onedrive (Documentos & Imagens biblioteca):
ICACLS <pasta> / herança: e


Questão6: Outlook não é capaz de enviar / receber e-mails após atualizar para Win10
Solução: Use o Windows File System Checker para reparar arquivos corrompidos, https://support.microsoft.com/en-gb/kb/929833.


Issue7: Outlook trava no perfil de carga após a atualização para Windows 10.
Solução: Reparar o Office e / ou remover AntiVirus


Issue8: iCloud já não funciona no Outlook após a atualização para Windows 10
Solução alternativa: Remova iCloud do perfil de correio, reparar a instalação do iCloud e, em seguida, adicionar novamente a configuração do iCloud para o Outlook novamente através do Painel de Controle do iCloud.


Issue9: documentos do Office é aberto como "read-only"
Solução: Atribuir direitos de administrador para o usuário atual (abrir netplwiz -> selecione usuário com problemas -> Propriedades -> Escolha 

Menu Iniciar e Cortana não funcionam
http://answers.microsoft.com/pt-br/insider/forum/insider_wintp-insider_desktop/menu-iniciar-e-cortana-n%C3%A3o-funcionam/6b5265b3-ba4b-4373-a8cf-982423c579b2

Erros frequentes de atualização
http://answers.microsoft.com/pt-br/windows/wiki/windows_10-windows_install/erros-comuns-durante-a/f6e23d14-8308-4b7c-aec5-a6a1241d3e94

======================================================================================================
Melhorar o desempenho (Manutenção preventiva
https://www.todoespacoonline.com/w/2015/07/otimizar-desempenho-do-windows-1

10 dicas para melhorar o sistema e acelerar a inicialização do Windows 10
http://www.tecmundo.com.br/tutorial/89545-10-dicas-melhorar-sistema-acelerar-inicializacao-windows-10.htm

=======================================================================================================

Restaurar imagem de fábrica
http://optclean.com.br/como-restaurar-as-configuracoes-de-fabrica-do-windows-10/

Restaurar 
http://optclean.com.br/como-fazer-downgrade-do-windows-10-apos-30-dias/


Remover Get Windows 10
http://www.tecmundo.com.br/windows-10/81126-passo-passo-eliminar-icone-baixe-o-windows-10-pc.htm


Guia de soluções do Windows 10
http://answers.microsoft.com/pt-br/windows/wiki/windows_10-other_settings/guia-para-solu%C3%A7%C3%A3o-de-problemas-no/4909abfd-44a7-4b8a-954c-c688537a6636?tm=1440377413761

Guia para Solução de Problemas no Windows 10 - 2
https://answers.microsoft.com/pt-br/windows/wiki/windows_10-other_settings/guia-para-solu%C3%A7%C3%A3o-de-problemas-no/4909abfd-44a7-4b8a-954c-c688537a6636


Obter ajuda sobre erros de ativação do Windows 10
http://windows.microsoft.com/pt-br/windows-10/activation-errors-windows-10

Restaurar aos padrões de fábrica
http://www.google.com.br/url?sa=t&rct=j&q=&esrc=s&frm=1&source=web&cd=1&ved=0ahUKEwicrMv_y8jLAhVEk5AKHUGoC10QFggkMAA&url=http%3A%2F%2Fwww.techtudo.com.br%2Fdicas-e-tutoriais%2Fnoticia%2F2015%2F08%2Fcomo-restaurar-configuracoes-de-fabrica-do-windows-10.html&usg=AFQjCNHwdUO_yZb7Vu552Ok7eczoIR65vA


Erro de perfil temporario
http://www.baboo.com.br/tutorial/tutorial-de-windows/como-resolver-erro-de-perfil-temporario-no-windows-10/

===================================================================

Windows não permite renomear pastas
Voltar Windows 10 a um ponto anterior
https://www.youtube.com/watch?v=f4Hhnk042E4

Não consigo criar, renomear pasta Windows 10
http://answers.microsoft.com/pt-br/windows/forum/windows_10-files/n%C3%A3o-consigo-criar-renomear-pasta-windows-10/3d0674bf-a4da-48ad-8217-511d69ecdb23?auth=1

========================================================================

Go Back - Passo a passo
http://www.techtudo.com.br/dicas-e-tutoriais/noticia/2015/09/windows-10-sem-som-update-deixou-seu-pc-mudo-saiba-resolver.html

http://www.techtudo.com.br/dicas-e-tutoriais/noticia/2015/02/como-fazer-downgrade-do-windows-10-technical-preview.html


Ambiente de recuperação Windows 8.1 /10
http://www.baboo.com.br/windows/windows-81/ambiente-de-recuperacao-do-windows-8/


Como bootar o sistema em opções de recuperação
http://www.tecmundo.com.br/como-fazer/27735-windows-8-como-bootar-o-sistema-nas-opcoes-de-recuperacao.htm


Windows 10 não atualiza para 1511
http://answers.microsoft.com/pt-br/windows/forum/windows_10-windows_install/erro-ao-atualizar-o-windows-10-pro-64-bits-para-a/7c2bf177-a78c-4b29-af7e-f76b05bcee09?auth=1

Modo de reparo com Alt  + F10 
http://acer-br.custhelp.com/app/answers/detail/a_id/35240/~/como-restaurar-o-windows-usando-alt-%2B-f10-na-inicializa%C3%A7%C3%A3o
OBS: Seugure até o logo do fábricante, aguarde 12 segundos e solte. A tela de reparo irá aparecer ...

======================================================================================
Botão iniciar não funciona - Solução Microsoft
Tente utilizer este “Fix-it” como primeiro recurso, e veja se a dificuldade é corrigida J
 
Se puderem nos reportar sobre o uso deste fix-it estiver sendo efetivo, ou não, ficaremos eternamente gratos hahaha
 
Ahh, só mais uma coisa
Uma VKB com possíveis soluções para a questão do menu Iniciar::  


https://vkbexternal.partners.extranet.microsoft.com/VKBWebService/ViewContent.aspx?scid=KB;EN-US;3120882#1.4 
 
Valeu Time!!
 
=====================================================================================================


Windows 10 não icicia, fica apenas carregando
http://answers.microsoft.com/pt-br/insider/forum/insider_wintp-insider_desktop/windows-10-n%C3%A3o-inicia/988f1289-04ae-436b-be07-b86153c35d04


Tutorial criação de mídia:
http://answers.microsoft.com/pt-br/windows/forum/windows_10-windows_install/tutorial-como-gerar-a-iso-do-windows-10-single/e2cca83c-2a5d-4150-b0a3-d23388d259b7

Exceção de atualização
https://www.microsoft.com/en-us/accessibility/windows10upgrade

Corrigir falha de boot Windows 10:
http://www.thewindowsclub.com/repair-master-boot-record-mbr-windows


Soluções de erro ativação Windows 10 (top)

01
https://vkbexternal.partners.extranet.microsoft.com/VKBWebService/ViewContent.aspx?scid=KB;en-US;3105116

02
https://answers.microsoft.com/pt-br/windows/wiki/windows_10-other_settings/guia-para-solu%C3%A7%C3%A3o-de-problemas-no/4909abfd-44a7-4b8a-954c-c688537a6636

Dicas para melhorar o desempenho do Windows 10
https://support.microsoft.com/pt-br/help/4002019/windows-10-improve-pc-performance


Windows 10 Upgrade
https://www.microsoft.com/en-us/windows/windows-10-specifications

Centro de TI do Windows


Guia de sobrevivencia do Windows 10
https://social.technet.microsoft.com/wiki/pt-br/contents/articles/28860.windows-10-guia-de-sobrevivencia.aspx

Guia para Solução de Problemas no Windows 10
https://answers.microsoft.com/pt-br/windows/wiki/windows_10-other_settings/guia-para-solu%C3%A7%C3%A3o-de-problemas-no/4909abfd-44a7-4b8a-954c-c688537a6636


Erros comuns durante atualização e ativação do Win 10
https://answers.microsoft.com/pt-br/windows/wiki/windows_10-windows_install/erros-comuns-durante-a/f6e23d14-8308-4b7c-aec5-a6a1241d3e94


Alterar Edição do Windows via cmd
https://gallery.technet.microsoft.com/Alterar-verso-do-Windows-b818e036?redir=0


msconfig
https://support.microsoft.com/pt-br/help/929135/how-to-perform-a-clean-boot-in-windows


Erros conhecidos relacionados à atualização Windows 10 Spring Update (RS4)

Melhorar o desempenho do Windows - Official
https://support.microsoft.com/pt-br/help/4002019/windows-10-improve-pc-performance

Opções de restauração do Windows 10
https://answers.microsoft.com/pt-br/windows/forum/all/restaurar-sem-perder-nada/ce5cf137-2153-4ca0-92f4-15ec45dc9de9



Link de Exceção do Windows 10 
http://go.microsoft.com/fwlink/?LinkID=822784

changepk.exe
changepk.exe  /productkey 

Configurar conta MS em dispositivos.
https://account.microsoft.com/account/connect-devices?lang=pt-br


Erro ao abrir arquivos ou App
Computador\HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\Image File Execution Options

Apague as extenções dentro desta pasta.

Masete - Ativar modo seguro via CMD
https://support.hp.com/br-pt/document/c03531432


Iniciar seu computador no modo de segurança no Windows 10 
https://support.microsoft.com/pt-br/help/12376/windows-10-start-your-pc-in-safe-mode

Como executar uma inicialização simples no Windows 
https://support.microsoft.com/pt-br/help/929135/how-to-perform-a-clean-boot-in-windows

NoInplace
aka.ms/noinplace 

Restaurar o WIndows usando a midia
https://answers.microsoft.com/pt-br/windows/forum/all/windows-10-reparar-inicializa%C3%A7%C3%A3o/578e6061-6b7b-435e-8e72-1ee66abb28c5


**Windows 10 - 1607**

Erro:0xc0000018

"O aplicativo não pode ser inicializado corretamente (0xc0000018). Clique em OK para fechar o aplicativo"

http://www.baboo.com.br/tutorial/tutorial-windows-10/como-resolver-erro-0xc0000018-no-windows/

**Windows 10 - 1809**

Issus:

Prezados,

Você tem um cliente relatando uma falha na inicialização do aplicativo de configurações? Talvez a partir do menu iniciar ou de um aplicativo in-box. Eles podem descrever o comportamento como  "meu app de configurações trava ",  "Eu sou incapaz de abrir o aplicativo de configurações após a atualização para a versão 1809 ",  "configurações da Cortana falham ao iniciar ", ou  " asconfigurações de inicialização estão falhando".

 

Para resolver isso:
•Abra o Regedit
•Vá para HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows NT

Existe uma chave sob Windows NT chamado Terminal Services?

 Você pode criar essa chave clicando com o botão direito do mouse na chave do Windows NT e selecionando nova > Key (nenhum valor precisa ser definido, basta criar a chave)

 

