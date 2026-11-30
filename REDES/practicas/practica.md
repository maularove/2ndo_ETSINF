mauro@DESKTOP-C78QKJ3:~$ ls
mauro@DESKTOP-C78QKJ3:~$ ls
mauro@DESKTOP-C78QKJ3:~$ sudo apt update
[sudo] password for mauro:
Sorry, try again.
[sudo] password for mauro:
Sorry, try again.
[sudo] password for mauro:
sudo: 3 incorrect password attempts
mauro@DESKTOP-C78QKJ3:~$ ^C
mauro@DESKTOP-C78QKJ3:~$ exit
logout
La operación se completó correctamente.

MAURO@DESKTOP-C78QKJ3 MINGW64 ~
$ wsl --install

mauro@DESKTOP-C78QKJ3:/mnt/c/Users/MAURO$ mkdir ~/redes && cd ~/redes

mauro@DESKTOP-C78QKJ3:~/redes$ cp /mnt/c/Users/MAURO/Desktop/2do\ UNI/redes/PRACTIQUES/ScannerRedes.java .




mauro@DESKTOP-C78QKJ3:~/redes$ cp /mnt/c/Users/MAURO/Desktop/2do\ UNI/redes/PRACTIQUES/ClienteEco.java .
cp: cannot stat '/mnt/c/Users/MAURO/Desktop/2do UNI/redes/PRACTIQUES/ClienteEco.java': No such file or directory
mauro@DESKTOP-C78QKJ3:~/redes$ ls
ScannerRedes.java
mauro@DESKTOP-C78QKJ3:~/redes$ cp /mnt/c/Users/MAURO/Desktop/2do\ UNI/redes/PRACTIQUES/ClienteEco.java .
mauro@DESKTOP-C78QKJ3:~/redes$ ls
ClienteEco.java  ScannerRedes.java
mauro@DESKTOP-C78QKJ3:~/redes$ nc -l 9999
Hola Mundo!

mauro@DESKTOP-C78QKJ3:~/redes$


---
bash: ng: command not found

MAURO@DESKTOP-C78QKJ3 MINGW64 ~
$ wsl
mauro@DESKTOP-C78QKJ3:/mnt/c/Users/MAURO$ cd ~/redes
mauro@DESKTOP-C78QKJ3:~/redes$ javac ClienteEco.java
mauro@DESKTOP-C78QKJ3:~/redes$ java ClienteEco localhost 9999
Conectado

Desconectado
mauro@DESKTOP-C78QKJ3:~/redes$




