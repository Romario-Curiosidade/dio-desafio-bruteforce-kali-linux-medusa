## [Configurar o ambiente Linux](../README.md)
Primeiramente, você deve ter um gerenciador de máquinas virtuais no seu computador.

Utilizamos a ferramenta do Oracle VirtualBox.

Acesse este link: https://www.oracle.com/br/virtualization/technologies/vm/downloads/virtualbox-downloads.html

E então escolha a sua plataforma do seu computador que você vai instalar o Gerenciador do VirtualBox, se é Windows, Linux etc.

<br>Com o VirtualBox instalado na sua máquina, entre em Novo.

![Nova máquina virtual](../imagens/a-nova-maquina-virtual.jpg)

Você fornece um nome de preferência para a sua máquina virtual no campo VM Name. 

<br>Depois clique em Specify Virtual Hard Disk

![Nova máquina virtual](../imagens/b-nova-maquina-virtual.jpg)

Aqui você vai escolher a opção Utilizar um disco rígido virtual existente.

<br><br>Primeiro, você vai baixar a máquina Kali Linux por meio deste link abaixo.

https://www.kali.org/get-kali/#kali-virtual-machines
E escolha o VirtualBox.

Depois escolha onde você baixou o arquivo na pasta no seu computador.

Você encontra o arquivo, e escolhe na opção de Utilizar um disco rígido virtual existente.

Pronto a máquina virtual Kali-Linux foi instalada no seu Gerenciador do VirtualBox.


Agora devemos fazer o mesmo procedimento para uma segunda máquina virtual que será a nossa máquina virtual "cobaia" chamada de Metasploitable. 

Assim testaremos os comandos da ferramenta Medusa nela.

No seu navegador, acesse este link https://sourceforge.net/projects/metasploitable/

Se não existir mais este link,  procure por Metasploitable2 olhe sempre no site da sourgeforge.

Você fará os mesmos procedimentos igual na máquina do Kali-Linux.  

E escolhendo na opção Utilizar um disco rígido virtual existente, coloque o arquivo .vmdk do Metasploitable.

E então você terá duas máquinas virtuais no seu Gerenciador do VirtualBox.

<br>Bom, você agora precisa fazer com que as duas máquinas virtuais se reconheçam na rede dentro do Oracle VirtualBox.

Clique e selecione a máquina virtual que você deseja modificar, vá em Configurações (o desenho da Engrenagem)

![Nova máquina virtual](../imagens/c-nova-maquina-virtual.jpg)

<br>Entre na opção Rede, e selecione o opção Placa de rede exclusiva de hospedeiro (host-only)

![Nova máquina virtual](../imagens/d-nova-maquina-virtual.jpg)

Faça esse procedimento nas duas máquinas virtuais.












