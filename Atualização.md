**Técnicas de atualização do Windows**


[Falha ao configurar as atualizações do Windows. Revertendo alterações, Não desligue o computador.](https://answers.microsoft.com/en-us/insider/forum/all/windows-update-errors/6e7fa721-2a77-41be-b28e-ebdc6c82862e) <br>

Removemos o pacote com problemas 

get-appxpackage *microsoft.windowscommunicationsapps* | remove-appxpackage    [Enter] <br>

remove-appxprovisionedpackage -Online -Package Name microsoft.windowscommunicationsapps_17.5.9600.22013_x64__8wekyb3d8bbwe [Enter] <br>
