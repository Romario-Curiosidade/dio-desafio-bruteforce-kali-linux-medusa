## [Testar conectividade das máquinas virtuais](../README.md)

No prompt de comando da máquina do Kali Linux, execute o comando ip a

Nisso parecerá em eth0 que é a sua placa de rede o inet o meu é o IP 192.168.56.102.  

Observação: O seu IP não necessariamente será igual ao meu, pode ser um outro número IP.

<table>
  <tr>
    <td width="900" bgcolor="#f3f4f6">
      <strong>
        
> ```text
> 1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
>  
>    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
>    
>    inet 127.0.0.1/8 scope host lo
>    
>       valid_lft forever preferred_lft forever
>    
>    inet6 ::1/128 scope host noprefixroute 
>    
>       valid_lft forever preferred_lft forever
>      
>
> 2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc fq_codel state UP group default qlen 1000
>
>    link/ether 08:00:27:d3:65:aa brd ff:ff:ff:ff:ff:ff
>   
>   inet 192.168.56.102/24 brd 192.168.56.255 scope global dynamic noprefixroute eth0
> ```
   
  </tr>
</table>

*Restante do comando omitido



<br>Agora, vá em sua segunda máquina virtual do Metasploitable, e faça o mesmo procedimento.

![Nova máquina virtual](../imagens/e-ip-metasploitable.png)

Veja o IP em inet é 192.168.56.101/24


<br>Agora se deu tudo certo, volte a máquina virtual Kali Linux e faça o comando ping e teste a conectividade com a máquina do Metasploitable.

![Nova máquina virtual](../imagens/f-ip-comando-ping.png)

<strong>ping -c 3 192.168.56.101</strong>

<em>Comando: ping - teste de conectividade,
Parâmetro -c 3 - vai testar 3 vezes,
192.168.56.101 - IP da máquina receptora do pacote que você quer consultar.</em>

Tem que mostrar 0% packet loss. Se mostrou pronto resolvido essa parte. Senão, verifique cada procedimento desde o começo.


