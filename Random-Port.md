Enable Random Port      (<font color="red">Do not overlap you original Portal.</font>)

    Server_Address=your_ip
    Server_port=8888
    Random_Port_start=8900
    Random_Port_last=9000

    Server:
    iptables -t nat -A PREROUTING -p tcp -m multiport --dport $Random_Port_start:$Random_Port_last -j REDIRECT --to-ports $Server_port
    iptables -t nat -A PREROUTING -p udp -m multiport --dport $Random_Port_start:$Random_Port_last -j REDIRECT --to-ports $Server_port

    Client:
    iptables -t nat -I PREROUTING 1 -d $Server_Address -p tcp --dport $Server_port -j DNAT --to-destination $Server_Address:$Random_Port_start-$Random_Port_last --random
    iptables -t nat -I PREROUTING 1 -d $Server_Address -p udp --dport $Server_port -j DNAT --to-destination $Server_Address:$Random_Port_start-$Random_Port_last --random

In Server, you can save iptables' rule:

    (Ubuntu)
    iptables-save > /etc/iptables.rulesEnable Random Port
