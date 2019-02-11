We're using SSH for remote connection.  
To connect to ROV simply type in BASH:  
`ssh -X user@192.168.x.x`  
Чтобы получить список доступных IP адресов, можно просканировать сеть с помощью утилиты nmap командой:  
`IPS_UP=$(nmap -nsP 192.168.0.0/24 2>/dev/null -oG - | grep "Up$" | awk '{printf "%s ", $2}')`  
`echo $IPS_UP`
