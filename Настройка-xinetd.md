**xinetd** (eXtended InterNET Daemon) — это служба, работающая во многих Unix-подобных системах и управляющая сетевыми соединениями.

Установить xinetd:

`sudo apt-get install xinetd`

Файлы конфигурации хранятся в `/etc/xinetd.d`

необходимо в данной директории создать следующие файлы:

`/etc/xinetd.d/service/gate_dn`

>service gate_dn  
{  
  disable = no  
  type = UNLISTED  
  socket_type = stream  
  port = 10100  
  wait = no  
  user = fzp  
  server = /gate_dn.sh
}  

`/etc/xinetd.d/service/gate_up`

>service gate_up  
{  
 disable = no
 type = UNLISTED  
 socket_type = stream  
 port = 10101  
 wait = no  
 user = fzp  
 server = /gate_up.sh  
}  

В корневой каталог необходимо поместить файлы `fin_dn` и `gate_up.sh` 

исходный код `fin_dn` содержится в файле `fin.cpp`