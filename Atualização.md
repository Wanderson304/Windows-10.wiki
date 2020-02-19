**Técnicas de atualização do Windows**


[Falha ao configurar as atualizações do Windows. Revertendo alterações, Não desligue o computador.](https://answers.microsoft.com/en-us/insider/forum/all/windows-update-errors/6e7fa721-2a77-41be-b28e-ebdc6c82862e) <br>

Removemos o pacote com problemas. Executar os comandos abaixo no PowerShell 

get-appxpackage *microsoft.windowscommunicationsapps* | remove-appxpackage    [Enter] <br>

remove-appxprovisionedpackage -Online -Package Name [Coletar o nome do pacote em histórico de confihabilidade][Enter] <br>
