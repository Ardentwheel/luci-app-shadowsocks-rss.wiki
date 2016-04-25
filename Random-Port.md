Enable Random Port

    Server_Address=your_ip
    Server_port=8888
    Random_Port_start=8900
    Random_Port_start=9000
    <font color="red" >#Do not overlap you original Portal.</font>

    Server:
    iptables -t nat -A PREROUTING -p tcp -m multiport --dport 3820:4700 -j REDIRECT --to-ports 3812
    iptables -t nat -A PREROUTING -p udp -m multiport --dport 3820:4700 -j REDIRECT --to-ports 3812

    Client:
    iptables -t nat -I PREROUTING 1 -d $Server_Address -p tcp --dport $Server_port -j DNAT --to-destination $Server_Address:$Random_Port_start-$Random_Port_start--random
    iptables -t nat -I PREROUTING 1 -d $Server_Address -p udp --dport $Server_port -j DNAT --to-destination $Server_Address:$Random_Port_start-$Random_Port_start --random

In Server, you can save iptables' rule:

    (Ubuntu)
    iptables-save > /etc/iptables.rulesEnable Random Port

    Server_Address=your_ip
    Server_port=8888
    Random_Port_start=8900
    Random_Port_start=9000
    <font color="red" >#Do not overlap you original Portal.</font>

    Server:
    iptables -t nat -A PREROUTING -p tcp -m multiport --dport 3820:4700 -j REDIRECT --to-ports 3812
    iptables -t nat -A PREROUTING -p udp -m multiport --dport 3820:4700 -j REDIRECT --to-ports 3812

    Client:
    iptables -t nat -I PREROUTING 1 -d $Server_Address -p tcp --dport $Server_port -j DNAT --to-destination $Server_Address:$Random_Port_start-$Random_Port_start--random
    iptables -t nat -I PREROUTING 1 -d $Server_Address -p udp --dport $Server_port -j DNAT --to-destination $Server_Address:$Random_Port_start-$Random_Port_start --random

In Server, you can save iptables' rule:

    (Ubuntu)
    iptables-save > /etc/iptables.rules