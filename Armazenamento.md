**Armazenamento**

**Armazenamento do Windows**

[Disco virtual](https://pplware.sapo.pt/microsoft/windows/dica-aprenda-criar-discos-virtuais-no-windows-10/)<br>
[Pool de armazenamento](https://support.microsoft.com/pt-br/help/12438/windows-10-storage-spaces)<br>
[Empresa de recuperação de dados](https://www.youtube.com/@datadiskbr) <br>

**Layout de armazenamento**

[Simples](https://support.microsoft.com/pt-br/help/12438/windows-10-storage-spaces)<br>

Os espaços simples foram criados para melhorar o desempenho, mas não protegem seus arquivos de falhas na unidade. São melhores para dados temporários (como arquivos de renderização de vídeo), arquivos de rascunho do editor de imagens e arquivos de objetos de compilador intermediários. Os espaços simples exigem pelo menos duas unidades para serem úteis.
 
[Espelho duas vias e três vias](https://support.microsoft.com/pt-br/help/12438/windows-10-storage-spaces)<br>

Foram criados para melhorar o desempenho e proteger seus arquivos de falhas na unidade com a manutenção de várias cópias. Os espaços de espelho bidirecionais criam duas cópias de seus arquivos e podem tolerar uma falha de unidade, enquanto os espaços de espelho triplo podem tolerar duas falhas de unidade. Os espaços de espelho são indicados para armazenar uma grande variedade de dados, desde um compartilhamento de arquivos para fins gerais até uma biblioteca de VHDs. Quando um espaço de espelho é formatado com ReFS (Sistema de Arquivos Resiliente), o Windows mantém a integridade dos dados automaticamente, tornando seus arquivos ainda mais resilientes a falhas de unidade. Os espaços de espelhamento bidirecional exigem pelo menos duas unidades, e os espaços de espelho triplo exigem pelo menos cinco.

[Paridade](https://support.microsoft.com/pt-br/help/12438/windows-10-storage-spaces)<br>

Foram criados para melhorar a eficiência de armazenamento e proteger seus arquivos de falhas na unidade com a manutenção de várias cópias. Os espaços de paridade são melhores para dados de arquivamento e mídia de streaming, como músicas e vídeos. Esse layout de armazenamento requer pelo menos três unidades para protegê-lo de uma única falha de unidade e pelo menos sete unidades para protegê-lo de duas falhas de unidade. 

**Outros**

[Como usar o Diskpart para excluir, limpar ou estender partições de disco](https://uniacademy.com.br/como-usar-o-diskpart-para-excluir-limpar-ou-estender-particoes-de-disco-2/) <br>