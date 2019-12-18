**Windows 7**

Windows 7


Mapa da Biblioteca Técnica do Windows 7
https://technet.microsoft.com/pt-br/library/dd349342(v=ws.10).aspx

Virtualização Windows 7
https://technet.microsoft.com/pt-br/windows/gg276319

Baixar ISO Windows 7
http://www.microsoft.com/en-us/software-recovery

Baixar Windows USB/DVD Download Tool
http://wudt.codeplex.com/releases/view/37074

Restauração imagem de fábrica Dell
http://pt.community.dell.com/support-forums/software/f/114/t/31075

Restauração de fábrica Windows 7 com dellDataSafe - Download
http://pt.community.dell.com/support-forums/software/f/114/t/30283


Restauração - fora e por dentro 
http://www.dell.com/support/article/us/en/19/SLN85604/PT

http://pt.community.dell.com/support-forums/software/f/114/t/31075?dgc=SM&cid=287393&lid=5529657


Reparar Windows 7
http://pt.community.dell.com/support-forums/software/f/114/t/30283

Essa copia do Windows não é original
https://support.microsoft.com/pt-br/kb/2008385


Voltar Windows 7 a um ponto anteriro
http://pt.community.dell.com/support-forums/software/f/114/t/31075?dgc=SM&cid=287393&lid=5529657

Ciclo de vida de suporte.
https://support.microsoft.com/pt-br/help/4057281/windows-7-support-will-end-on-january-14-2020





Bat coletar chave do Windows 7
http://www.techtudo.com.br/dicas-e-tutoriais/noticia/2015/04/como-descobrir-chave-de-registro-do-windows-7.html


Windows Update

Windows Update fica preso/congela em "Verificando se há atualizações..."
http://answers.microsoft.com/pt-br/windows/forum/windows_7-update/windows-update-fica-presocongela-em-verificando-se/c6bb3fbf-edf3-45a4-aaf3-45f9412e0453?auth=1

Solução:
Baixe a ferramenta de terceiro para localizar as atualizações.
http://www.wsusoffline.net/

Tutoria da ferramenta
http://blogdicasdeti.blogspot.com/2013/11/wsusoffline.html

Obs: A ferramenta tambem pode ser usada no Office todas as versões

Solução Official Microsoft:
Recebemos algum feedback da Comunidade (fóruns) e nossas equipes de Tier 2 sobre uma questão emergente, onde os clientes estão descrevendo um tempo de espera muito longa para baixar e instalar atualizações para o Windows 7. 

Apenas como um lembrete – questões do Windows Update independentemente da versão do Windows são suportados como "No Charge". Portanto, o consult outcome deve ser DIA - "No Charge". 

Uma solução potencial para ajudar a reduzir a duração do processo é baixar e instalar as seguintes atualizações manualmente:
◦KB3138612
◦KB3145739 

Para todos os agentes – por favor, evite um escalonamento para estas questões e faça o seguinte:
1.Ajude o cliente em instalar as atualizações que são mencionadas acima. Definir a expectativa, que o download e a instalação de atualizações podem ser demoradas, especialmente se for uma nova instalação.
2.Fazer não escalar – a menos que o cliente é a persistência na obtenção de um acompanhamento a ligar.
3.Código do resultado da consulta como diâmetro - nenhuma carga
4.Código, o código de questão para questão emergente código azul 
5.Certifique-se de que documentar adequadamente. 

Se você tiver uma solução melhor, por favor, compartilhe via o comentário. Se encontrarmos uma solução melhor para isto, vamos compartilhar mais rapidamente possível.

--------------------------------------------------------------------------------

Possível solução #1 (Obrigado tpr_maa_mavij)
1. boot em modo de segurança
2. Execute um script para o technet para redefinir o componente de atualização do Windows. Por favor, note que você pode conseguir o mesmo procedimento com menos tempo através do manifesto do atual Windows Update MSDT.
3. Reinicie o mod Normal
4. instalar KB3135445

Potencial solução #2 (Obrigado v-6johzi)
1. Reinicie o PC
2. instalar KBKB3102810
3. Reinicie o PC

Potencial solução #3 (Obrigado David Gutierrez)
Baixar e instalar as seguintes atualizações manualmente: KB3102810, KB3083324 e KB3075851  

=====================================================================================================





===============================================================================


Pacotes de linguagem e outros
http://www.froggie.sk/download.html

http://answers.microsoft.com/pt-br/windows/forum/windows_7-windows_install/mudar-idioma-do-windows-7-para-portugu%C3%AAs/2f7f9c5a-68e3-4f84-84e1-ad1631009577


Ferramenta do Windows Update
http://go.microsoft.com/?linkid=9830262

DEMORA PARA ENCONTRAR ATUALIZAÇÃO

Desativar a atualização automática, em seguida, reinicie o PC -isto é apenas temporário, para que o cliente do Windows Update não baixar a atualização em simultâneo com todos os pacotes que o cliente vai baixar nos próximos passos.

2.Baixe e instale KB3020369 (abril de 2016 manutenção de pilha). Você precisa ter certeza de que você identificar a arquitetura da versão do Windows 7. 32 bits vs 64 bits. Há um pacote de download diferente para cada arquitetura:

32 bits: https://download.Microsoft.com/download/C/0/8/C0823F43-BFE9-4147-9B0A-35769CBBE6B0/Windows6.1-KB3020369-x86.msu

64 bits: https://download.Microsoft.com/download/5/D/0/5D0821EB-A92D-4CA2-9020-EC41D56B074F/Windows6.1-KB3020369-x64.msu

3.Baixe e instale KB3172605 (julho de 2016 cumulativo). 

32 bits: https://download.Microsoft.com/download/C/D/5/CD5DE7B2-E857-4BD4-AA9C-6B30C3E1735A/Windows6.1-KB3172605-x86.msu

64 bits: https://download.Microsoft.com/download/5/6/0/560504D4-F91A-4DEB-867F-C713F7821374/Windows6.1-KB3172605-x64.msu

4.Iniciar o download do pacote de conveniência para o Windows 7. Este é um pacote que você vai economizar muito tempo e esforço para o cliente. Se o pacote de conveniência não é usado, o cliente precisará processar 200 + atualizações através do Windows update para levá-los até à data. O cliente pode baixar o pacote a partir deste link:
http://Catalog.Update.Microsoft.com/v7/site/Search.aspx?q=kb3125574

Este é um pacote grande – então você não deve precisar de ficar no telefone/chat com o cliente durante o processo de download

5.Fornece ao cliente as instruções para instalar o pacote de conveniência. Deveria ser simples – o cliente só precisa dobrar sobre o pacote e siga as instruções de instalação.

6.Importante: Fornece aos clientes com as instruções para re-habilitar atualizações automáticas para fins de segurança. 



=============================================================================================================
=============================================================================================================
Solução de problemas problemas de atualização do Windows no Windows

Segunda-feira, 31 de outubro de 2016

 

Quando a solução de problemas do Windows Update, mais do que muitas vezes, precisamos tomar várias medidas, manualmente solucionar problemas e resolver o problema. Tal, são demorados. Gostaríamos de pedir para executar que o Automated WU solucionadores de problemas listados abaixo, em vez de executar etapas manuais, quando WU de enfrentar problemas e tentar ajudar os clientes. Estas soluções de problemas irão ajudá-lo a poupar tempo quando trabalhar em WU emite. Por favor, escolha a versão adequada de solução de problemas de acordo com a versão do sistema operacional Windows. 

Windows 7 e 8. x - https://aka.ms/win7-8.x_diagwu

Windows 10 (TH1, TH2 e RS1) - https://aka.ms/win10.x_diagwu

============================================================================
 Script Center (Varios script em powerShell)
https://gallery.technet.microsoft.com/ScriptCenter/


Estalação Manuala de atualizações
https://gallery.technet.microsoft.com/scriptcenter/VB-Script-to-Check-and-620579cd

Resetar Windows Update
https://gallery.technet.microsoft.com/scriptcenter/Reset-WindowsUpdateps1-e0c5eb78

Resetar Agent do Windows Update
https://gallery.technet.microsoft.com/scriptcenter/Reset-Windows-Update-Agent-d824badc


============================================================================
Midias do WIndows 7
Boa noite
 
Sobre a SR que lhe falei, segue abaixo os links para download da ISO Do Win 7 (será necessário acessar a máquina do cliente remotamente e baixá-la de acordo com a arquitetura de hardware):
 
https://1drv.ms/u/s!Aj16ylXb0hi2jEZJNuqMj31QGZTy
Através desta ISO é possível instalar as seguintes edições (x86):
Windows 7 ULTIMATE
Windows 7 PROFESSIONAL
Windows 7 HOMEPREMIUM
Windows 7 HOMEBASIC
Windows 7 STARTER
 
https://1drv.ms/u/s!Aj16ylXb0hi2jEe9h60zSdlggNmT
Através desta ISO é possível instalar as seguintes edições (x64):
-Windows 7 ULTIMATE
-Windows 7 PROFESSIONAL
-Windows 7 HOMEPREMIUM
-Windows 7 HOMEBASIC
 
Atenciosamente,
Fábio N Cavalcante
Support Analyst Specialist
Teleperformance Brasil
São Paulo, SP, Brasil
fabio.nogueira@teleperformance.com
 
 
 
   teleperformance.com.br |    facebook.com/teleperformancebrasil  |    twitter.com/teleperformance  |    youtube.com/teleperformance
 
 
The information contained in this communication is privileged and confidential.  The content is intended only for the use of the individual or entity named above. If the reader of this message is not the intended recipient, you are hereby notified that any dissemination, distribution or copying of this communication is strictly prohibited.  If you have received this communication in error, please notify me immediately by telephone or e-mail, and delete this message from your systems Please consider the environmental impact of needlessly printing this e-mail.
 
 


 Tutorial - Voltar Windows a uma data anterior
https://www.dell.com/community/Sistemas-Microsoft/Tutorial-Windows-7-Restaura%C3%A7%C3%A3o-do-Windows-7-%C3%A0-um-ponto-anterior/m-p/5489581

 
Melhorar o desepenho do sistema.
https://www.techtudo.com.br/dicas-e-tutoriais/noticia/2011/04/aprenda-otimizar-o-desempenho-do-seu-windows-7.html

Fim do suporte ao Windows 7
https://www.microsoft.com/en-us/microsoft-365/windows/end-of-windows-7-support



**Windows 7 - Update**

Erro:
"O Windows Update não pode procurar atualizações no momento porque o serviço não está em exeução"
A: Acessamos o painel de controle e executamos a Solução de problemas > Windows Update.
R: Ok, Windows encontrou atualizações.
- Cliente vai realizar as instalações.

Ferramenta de reparação do Windows Update - Varias Opções.
https://gallery.technet.microsoft.com/scriptcenter/2d191bcd-3308-4edd-9de2-88dff796b0bc 

