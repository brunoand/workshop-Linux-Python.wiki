### Preparação para a prática

Os alunos deverão trazer laptops próprios para o curso devido a alguns motivos bem razoáveis:

- Evitar contratempos com relação a eventuais quedas de internet ou acesso ao servidor.
- Limitações que o uso do servidor nos traria por questões de segurança.

Os alunos tem duas opções, a primeira é já terem o sistema operacional instalado no laptop, o que não seria algo comum devido ao carater básico deste curso (uma instalação limpa ou em dual boot é algo já avançado), portanto irei ensinar como utilizar o Virtual Box para a criação de uma máquina virtual linux dentro do seu windows (Não importa a versão!!).

### Virtual Box

'VirtualBox é um software de virtualização desenvolvido pela empresa Innotek depois comprado pela Sun Microsystems que posteriormente foi comprada pela Oracle que, como o VMware Workstation, visa criar ambientes para instalação de sistemas distintos.' https://pt.wikipedia.org/wiki/VirtualBox

### Passo 1 - Download do Virtual Box e da imagem da ultima versão do Ubuntu

- Virtual Box - https://www.virtualbox.org/wiki/Downloads
- Ubuntu 32 bits (Não é necessário fazer donativos!) - https://ubuntu.br.uptodown.com/ubuntu/download/526199

### Passo 2 - Instale o Virtual Box e o execute. Clique no botão 'Novo'.

![](https://github.com/brunoand/workshop-Linux-Python/blob/master/Wiki/instalar-o-ubuntu-com-o-virtualbox-1.png)

### Passo 3 - Na primeira tela do assistente de criação de máquina virtual, digite um nome para a nova máquina. Depois, selecione “Linux” no campo “Tipo”. Em “Versão”, escolha o sistema operacional, neste caso, “Ubuntu”. Clique no botão “Próximo”;

![](https://github.com/brunoand/workshop-Linux-Python/blob/master/Wiki/instalar-o-ubuntu-com-o-virtualbox-2.png)

### Passo 4. Na próxima tela, escolha a quantidade de memória a ser usada pela máquina virtual, escolha um mínimo de 2gb e então clique no botão “Próximo”;

![](https://github.com/brunoand/workshop-Linux-Python/blob/master/Wiki/instalar-o-ubuntu-com-o-virtualbox-3.png)

### Passo 5. Em “Disco rígido”, marque a opção “Criar um novo disco rígido virtual agora”. Clique no botão “Próximo”;

![](https://github.com/brunoand/workshop-Linux-Python/blob/master/Wiki/instalar-o-ubuntu-com-o-virtualbox-4.png)

### Passo 6. Na tela “Tipo de arquivo de disco rígido”, marque a opção “VDI (VirtualBox Disk Image)” e clique no botão “Próximo”;

![](https://github.com/brunoand/workshop-Linux-Python/blob/master/Wiki/instalar-o-ubuntu-com-o-virtualbox-5.png)

### Passo 7. Em “Armazenamento em disco rígido físico”, marque a opção “Tamanho fixo”. Clique no botão “Próximo”;

![](https://github.com/brunoand/workshop-Linux-Python/blob/master/Wiki/instalar-o-ubuntu-com-o-virtualbox-6.png)

### Passo 8. Já em “Localização e tamanho de arquivo”, digite o nome do arquivo a ser criado e em seguida, selecione o tamanho deste arquivo (10gb) . Para confirmar tudo e criar o disco, clique no botão “Criar”;

![](https://github.com/brunoand/workshop-Linux-Python/blob/master/Wiki/instalar-o-ubuntu-com-o-virtualbox-7.png)

### Passo 9. De volta a janela principal do VirtualBox, clique na nova máquina virtual criada e depois no botão “Configurações”;

![](https://github.com/brunoand/workshop-Linux-Python/blob/master/Wiki/instalar-o-ubuntu-com-o-virtualbox-8.png)

### Passo 10. Em “Configurações”, clique no item “Armazenamento”;

![](https://github.com/brunoand/workshop-Linux-Python/blob/master/Wiki/instalar-o-ubuntu-com-o-virtualbox-9.png)

### Passo 11. Dentro de “Armazenamento”, Clique no item “Vazio” que fica abaixo da controladora de disco ótico (ícone de CD/DVD). Feito isso, clique na seta ao lado do campo “Drive Óptico”. No menu que aparece, aperte na opção “Drive de Hospedeiro” para usar a unidade física de CD/DVD. Se for usar uma imagem ISO, clique na opção “Selecionar Arquivo de Disco Óptico Virtual…”;

![](https://github.com/brunoand/workshop-Linux-Python/blob/master/Wiki/instalar-o-ubuntu-com-o-virtualbox-10.png)

### Passo 12. Se você clicou na opção “Selecionar Arquivo de Disco Óptico Virtual…”, será exibida uma tela onde você deverá informar onde está a imagem ISO, selecionar e então clicar no botão “Abrir”;

![](https://github.com/brunoand/workshop-Linux-Python/blob/master/Wiki/instalar-o-ubuntu-com-o-virtualbox-11.png)

### Passo 13. Finalmente, clique na máquina virtual e depois no botão “Iniciar”.

![](https://github.com/brunoand/workshop-Linux-Python/blob/master/Wiki/instalar-o-ubuntu-com-o-virtualbox-12.png)

A partir desse ponto, aguarde até a tela do instalador do Ubuntu aparecer e siga o procedimento de instalação. Depois disso, você já poderá usar o Ubuntu no seu sistema, sem precisar reiniciar.


<i>fonte https://www.techtudo.com.br/dicas-e-tutoriais/noticia/2016/04/como-instalar-o-ubuntu-com-o-virtualbox.html</i>