Comandos CMD  e EXECULTAR

**CMD Basch**

**Treinamentos** <br>

1 - [Curso CMD Batch Script ](https://www.youtube.com/watch?v=wru9jNgBvaI&list=PLO_mlVzHgDw02tItMApdR4MOpZB37162D) - Aula 05 - 21:41 ... <br>
2 - [Scripts em CMD](https://www.youtube.com/watch?v=l50h2RaVsug&list=PLzeGWpM8TwAQQUwuOgszahn_NNhzMiMC_) <br>
3 - [Automatizando processos no Windows com CMD e .bat](https://www.udemy.com/course/automatizandocomcmd/) <br>

**Outros**

[50 comandos do Prompt de Comandos 01 - Comandos Básicos Gerais](https://www.youtube.com/watch?v=9JCEIq7svL4) <br>
[50 comandos do Prompt de Comandos 02 - Gerenciamento de Arquivos e Pastas](https://www.youtube.com/watch?v=YB-Fp0oD45E) <br>
[50 comandos do Prompt de Comandos 03 - Comandos de Rede](https://www.youtube.com/watch?v=smZXNJaZrbo) <br>
[Lista de comandos via CMD e Terminal - Coletania de comandos](https://ss64.com/) <br>
[100 comandos para você executar no Windows 10 que pouca gente conhece](https://canaltech.com.br/windows/100-comandos-para-voce-executar-no-windows-10-que-pouca-gente-conhece/) <br>

sOLUCIONAR PROBLEMAS DE ACESSAR IE na máquina

escreva:

tpb/login de rede
senha

-----------------------------------------------------

Descobrir qual a edição da midia: [Saiba mais](https://www.winhelponline.com/blog/iso-find-windows-build-version-edition-using-dism/)<br>

[] Unidade onde está a mídia. <br> 
dism /Get-WimInfo /WimFile:[F]:\sources\install.wim 

-----------------------------------------------------
PROXY NET 
Endereço: 10.241.6.240
Portas: 8080

Endereço: 10.241.7.6

Taskschd.msc  - Agendador de Tarefas

iexplore.exe –extoff IE modo seguro


ncpa.cpl - acessar propriedades de internet 
DNS GOOGLE: 
PREFERENCIAL - 8.8.8.8
ALTERNATIVO - 8.8.4.4

slmgr /rearm - limpar todos os registro de ativação. 

dism online / limpeza-image / / restorehealth limpara imagem do WIndows

(reparar Windows 8/8.1810) Dism
https://msdn.microsoft.com/pt-br/library/hh824869.aspx 

Dism /online /cleanup-image /restorehealth
Dism /online /cleanup-image /scanhealth
Dism /online /cleanup-image /checkhealth
Sfc /scannow

wsreset.exe (Execultar) reseta a loja

Abrir power shell em modo avançado
CTRL + SHIFT + ESC ao mesmo tempo. Clicar em arquivos, executar nova tarefa, escreva poweshell, marque a caixa executar em modo administardor. 

Mais
https://support.microsoft.com/pt-br/kb/192806

===============================================

Adicionar uma conta
nete user nomedaconta /add

Criar nova conta
net localgroup administradores teste /add   (Usar no execultar) 

Abrir usuários e grupos locais: lusrmgr.msc <br>

Ativar uma conta via  CMD
net user Administrador /Active:yes

Desativar
net user Administrador /Active:no


Abra um prompt de comando de administrador

criar conta

net user jesus 123456 /add

Adicionar ao administrador
net localgroup jesus 123456  /add

A descrição acima é a maneira mais rápida para criar uma conta de administrador (se você estiver em uma sessão de LMI com o cliente) <br>

Abrir usuários e grupos locais: lusrmgr.msc

Abrir politica de grupo: gpedit.msc [Saiba mais](https://www.techtudo.com.br/dicas-e-tutoriais/2018/05/quatro-formas-de-acessar-gpeditmsc-group-policy-editor-no-windows-10.ghtml) <br>
========================================================

Winver - ver copilação do Windows 
systeminfo32 ou systeminfo  : ver dados do sistema e data de instalação

===========================================================
CMD - slmgr
slmgr.vbs /ato  - ATIVAR wINDOWS 

slmg /dlv (no CMD) (
slmgr (enter) ver parametros do comando slmgr
slmgr (escreva isso no proprit de comando para ver mais sintaxe)

slmgr /xpr - saber se Windows está ativado permanetimente 

Paginas não abrem
ipconfig  /registerdns registra
ipconfig /flushdns  limpas os caches de DNS


RevelaR CHAVE OEM. Use no CMD EM MODO AVANÇADO OEM <br>
wmic path softwareLicensingService get OA3xOriginalProductKey

prefetch - Limpar arquivos de cache

gpedit.msc - Editor de politica de grupo (MUito Bom)

IE em modo seguro : iexplore.exe -extoff


OFFICE 2016
Escript de instalação de Buil 
"C:\Program Files\Common Files\Microsoft shared\ClickToRun\officec2rclient.exe" /update user updatetoversion=16.0.6366.2062 (Após o sinal de igual colocamos a build a ser instalada.


Reste de internet:
https://answers.microsoft.com/pt-br/windows/forum/windows_vista-update/sobre-rede-de-acesso-no-meu-computador-diz-que/6130ccf4-518f-4379-b525-1b23388e69e6

Execute os comandos descritos abaixo, pressionando Enter ao final de cada linha:

ipconfig /release <Aperte Enter>

ipconfig /renew <Aperte Enter>

ipconfig /flushdns <Aperte Enter>

ipconfig /registerdns <Aperte Enter>

nbtstat -rr <Aperte Enter>

netsh int ip reset all <Aperte Enter>

netsh winsock reset <Aperte Enter>

Varios comandos do executar:
https://pplware.sapo.pt/truques-dicas/140-comandos-pelo-executar-do-windows/

**PSEXEC** <br>

Ferramenta de acesso remoto via CMD [PSEXEC](https://social.technet.microsoft.com/wiki/pt-br/contents/articles/52022.psexec-o-que-e-e-como-usar.aspx) <br>



