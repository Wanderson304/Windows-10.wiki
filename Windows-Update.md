**Windows Update**

[Resolver erros de atualização do Windows 10](https://docs.microsoft.com/pt-br/windows/deployment/upgrade/resolve-windows-10-upgrade-errors)<br>

Alterar inicialização dos serviços do Windows Update para Automático<br>
Executar os comandos abaixo via CMD <br>

sc config wuauserv start= auto <br>
sc config bits start= auto <br>
sc config DcomLaunch start = auto <br>
