**Winget**

**Gerenciador de pacote winget de instalação autonoma**

[Doc Instalação automatizada com [[winget]]](https://learn.microsoft.com/pt-br/windows/package-manager/winget/) <br>
[Site Oficial](https://winget.run/) <br>
[Github Oficial](https://github.com/winget-run) <br>

Associado a [CMD-Prompt-de-Comando](https://github.com/Wanderson304/CMD-Prompt-de-Comando/wiki/1-Forma%C3%A7%C3%A3o) <br>
Associado a [Instalação de Softwares](https://github.com/Wanderson304/Windows-10/wiki/Instala%C3%A7%C3%A3o-de-Software) <br>

[Winget - Instalador de aplicativo do Windows](https://www.youtube.com/watch?v=lnq7JXYzTF0) <br>
[SEGREDO: Como ATUALIZAR Seus Programas Pelo CMD Com Comando WINGET no Windows 10/11 (Atualizado)](https://www.youtube.com/watch?v=NMiMg9nJx48) <br>
[Use WINGET and SCRIPTS to install programs on your Windows PC 2023](https://www.youtube.com/watch?v=gfmXpkV-8kE) <br>
[Windows Configuration Designer: Provisioning software using winget](https://www.youtube.com/watch?v=HZG-QpYn0kM) <br>

**Exemplo de script**

Crie um arquivo chamado instal-programs.bat e cole script abaixo<br>
Após isso você terá ums scritp de instalação usando WinGet <br>

echo ============= script termina aqui ============  

@echo off <br>
winget source update <br>
REM winget install -e --id Microsoft.Office <br>
winget install -e --id Adobe.Acrobat.Reader.64-bit <br>
winget install -e --id Mozilla.Firefox --force <br>
winget install -e --id Google.Chrome --force <br>
REM winget install -e --id Oracle.JavaRuntimeEnvironment <br>
winget install -e --id Microsoft.Teams <br>
winget install -e --id RARLab.WinRAR <br>
winget install -e --id Notepad++.Notepad++ <br>
winget uninstall NickeManarin.ScreenToGif <br>
winget install -e --id NickeManarin.ScreenToGif <br>
rem winget install -e --id TeamViewer.TeamViewer.Host <br>
REM winget install -e --id Fortinet.FortiClientVPN <br>
winget upgrade --all --force --accept-source-agreements --accept-package-agreements --silent <br>
net user infra [[rr@12745]](mailto:rr@12745) /add <br>
net localgroup Administradores infra /add
net user infra /active:yes <br>
net user infra /PasswordChg:Yes <br> 
WMIC USERACCOUNT WHERE Name='infra' SET PasswordExpires=FALSE <br>
net user guest /active:no <br>
net user user /active:no <br>
net user convidado /active:no <br>
net user administrador /active:no <br>
winget upgrade --all --silent <br>
Pause <br>

echo ============= script termina aqui ============ 

Obs: Você pode criar um script para cada perfil de usuário <br.

**Outros**