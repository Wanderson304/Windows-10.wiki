**Instalação**

Windows 10 - Instação

Erro comuns de instalção 
https://answers.microsoft.com/pt-br/windows/forum/windows_10-windows_install/erros-comuns-durante-a/f6e23d14-8308-4b7c-aec5-a6a1241d3e94

Soluções de instalação:
https://answers.microsoft.com/en-us/windows/forum/windows_10-windows_install-winpc/how-to-perform-a-repair-upgrade-using-the-windows/35160fbe-9352-4e70-9887-f40096ec3085

[Formatar HD usando Disck part](http://www.webinteratividade.com/wordpress/?p=300) <br>

[Formatar HD usando Disck part II](https://answers.microsoft.com/pt-br/windows/forum/all/formatando-o-hd-pelo-cmd-na-instala%C3%A7%C3%A3o/625dee5c-c731-4cce-a4be-7820e154cd45) <br>

[Diferença MBR e GPT](https://pplware.sapo.pt/gadgets/hardware/qual-a-diferena-entre-mbr-e-gpt/)

[Converter MBR em GPT](https://msdn.microsoft.com/pt-br/library/windows/hardware/dn938372(v=vs.85).aspx)

[Converter MBR para GPT](https://www.dell.com/support/kbdoc/pt-br/000137854/como-converter-o-disco-r%C3%ADgido-de-mbr-para-gpt) <br>

[Instalção midia do Windows USB/DVD](https://technet.microsoft.com/pt-br/magazine/hh536221.aspx) <br>

[Instalação - Formatar HP](http://h30487.www3.hp.com/t5/Software-para-desktops/Nao-inicializa-o-CD-para-formatar/td-p/338128) <br>

[COM MSATA](http://h30487.www3.hp.com/t5/Dicas-dos-Experts-para-notebooks/Instalar-o-Windows-7-em-mSATA-N%C3%A3o-consegue-instalar-o/td-p/331072) <br>

[Tornar Pen Drive Bootavel](https://www.techtudo.com.br/dicas-e-tutoriais/2019/03/como-criar-um-pen-drive-bootavel-pelo-cmd.ghtml) <br>

**Inplace mundando a edição:** <br>

Exemplo de alteração para Windows 10 Home Single Language: <br>
 
- Navegue até HKLM\Software\Microsoft\Windows NT\CurrentVersion; <br>
- No painel ao lado direito da tela, encontre o valor ProductName, dê um duplo clique sobre o mesmo e altere os dados  <br>deste valor para Windows 10 Home Single Language; <br>
- Encontre o valor EditionID, dê um duplo clique sobre o mesmo e altere os dados deste valor para CoreSingleLanguage; <br>
 
OBS.: Em sistemas x64, siga também o passo abaixo: <br>
 
- Navegue até HKLM\Software\Wow6432Node\Microsoft\Windows NT\CurrentVersion;  <br>
- No painel ao lado direito da tela, encontre o valor ProductName, dê um duplo clique sobre o mesmo e altere os dados  deste valor para Windows 10 Home Single Language;<br>
- Encontre o valor EditionID, dê um duplo clique sobre o mesmo e altere os dados deste valor para CoreSingleLanguage; <br>
 
- Em seguida, executar o arquivo Setup.exe dentro do arquivo ISO baixado. <br>
 
OBS.: Caso o procedimento seja efetuado com sucesso, será apresentada a edição correta do Windows na tela de confirmação da instalação.<br>
 
Valores para Windows 8: <br>
 
ProductName: Windows 8 Single Language   <br>
EditionID: CoreSingleLanguage <br>
 
ProductName: Windows 8   <br>
EditionID: Core <br>
 
ProductName: Windows 8 Pro <br>
EditionID: Professional <br>
 
Valores para Windows 8.1: <br>
 
ProductName: Windows 8.1 Single Language   <br>
EditionID: CoreSingleLanguage <br>
  
ProductName: Windows 8.1   <br>
EditionID: Core <br>
 
ProductName: Windows 8.1 Pro <br>
EditionID: Professional <br>
 
Valores para Windows 10: <br>
 
ProductName: Windows 10 Home Single Language   <br>
EditionID: CoreSingleLanguage <br>
 
ProductName: Windows 10 Home   <br>
EditionID: Core <br>
 
ProductName: Windows 10 Pro <br>
EditionID: Professional <br>

Mudar edição sem midia.  <br>

use o aka.ms/noinplace <br>
