## [Varredura de Rede com o software Nmap](../README.md)

<p style="text-align: justify;">Na cibersegurança (especialmente em testes de invasão/pentest), a principal diferença é que a varredura (scanning) mapeia a superfície de ataque para encontrar hosts ativos e portas abertas, enquanto a enumeração (enumeration), vamos comentar nas próximas partes do projeto, extrai informações detalhadas e específicas desses serviços expostos.
Ambas fazem parte das fases iniciais de um ataque ou auditoria, ocorrendo logo após o reconhecimento (reconnaissance), mas têm profundidades e objetivos distintos.</p>

Vamos utilizar o programa Nmap que está já instalado na máquina virtual do Kali Linux.

![Nova máquina virtual](../imagens/g-varredura-nmap.png)

O Nmap (Network Mapper) é um software gratuito e de código aberto criado por Gordon Lyon ("Fyodor") para exploração de redes, mapeamento de dispositivos e auditoria de segurança.

Como vemos as portas citadas 21, 22, 80, 445, 139 estão abertas, essa é a varredura. Você somente verifica mexendo nas maçanetas das portas se está aberta ou fechada.

<strong>nmap -sV -p 21,22,80,445,139 192.168.56.101</strong>

<em>Comando: nmap - varredura de rede, parâmetro -sV (Version detection) mostra a versão do programa, algo importante para descobrir vulnerabilidades, 192.168.56.101 é o IP do alvo a ser analisado.</em>
