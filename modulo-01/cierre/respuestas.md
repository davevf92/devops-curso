tarea b:
1:
 ./start.sh
bash: ./start.sh: Permission denied

2: 
ls -l start.sh
-rw-r----- 1 davevf92 davevf92 163 Dec 25 17:51 start.sh
con bash start.sh si funcionaria, porque tienen los permisos de lectura,  bash lo unico que necesita es eso, lectura, ya el adentra va interpetando todo el contenido.

3:
ls -l
total 8
drwxr-xr-x 2 davevf92 davevf92 4096 Dec 25 18:03 logs
-rw-r----- 1 davevf92 davevf92  163 Dec 25 17:51 start.sh
davevf92@DESKTOP-EEI666K:~/lab-linux/ciere-m1$ chmod 740 start.sh
davevf92@DESKTOP-EEI666K:~/lab-linux/ciere-m1$ ls -l start.sh
-rwxr----- 1 davevf92 davevf92 163 Dec 25 17:51 start.sh
utilice 740, le mantengo al grupo el permiso de lectura que tenia, y me asigne a mi, los permisos de lectura, escritura y ejecucion, rwx, aunque si fuese a quitarle al grupo este permiso de lectura, para evitar una ejecucion con bash, asignaria un 700, que en letras quedari -rwx------

tarea c:
davevf92@DESKTOP-EEI666K:~/lab-linux/ciere-m1$ # ===== TAREA B - La app no arranca (permisos) =====
davevf92@DESKTOP-EEI666K:~/lab-linux/ciere-m1$ ./start.sh
bash: ./start.sh: Permission denied
davevf92@DESKTOP-EEI666K:~/lab-linux/ciere-m1$ ls -l start.sh
-rw-r----- 1 davevf92 davevf92 163 Dec 25 17:51 start.sh
davevf92@DESKTOP-EEI666K:~/lab-linux/ciere-m1$ ls -l
total 8
drwxr-xr-x 2 davevf92 davevf92 4096 Dec 25 18:03 logs
-rw-r----- 1 davevf92 davevf92  163 Dec 25 17:51 start.sh
davevf92@DESKTOP-EEI666K:~/lab-linux/ciere-m1$ chmod 740 start.sh
davevf92@DESKTOP-EEI666K:~/lab-linux/ciere-m1$ ls -l start.sh
-rwxr----- 1 davevf92 davevf92 163 Dec 25 17:51 start.sh
davevf92@DESKTOP-EEI666K:~/lab-linux/ciere-m1$ # ===== TAREA C - Arrancar en otro puerto (variables y procesos) =====
davevf92@DESKTOP-EEI666K:~/lab-linux/ciere-m1$ PORT=8081 ./start.sh &
[1] 1239
davevf92@DESKTOP-EEI666K:~/lab-linux/ciere-m1$ ./start.sh: line 2: logas/app.log: No such file or directory
./start.sh: line 3: logas/servidor.log: No such file or directory
^C
[1]+  Exit 1                     PORT=8081 ./start.sh
davevf92@DESKTOP-EEI666K:~/lab-linux/ciere-m1$ cat start.sh
cd "$(dirname "$0")"
echo "$(date) INFO arranzando en el puerto ${PORT:-8080}" >> logas/app.log
python3 -m http.server "${PORT:-8080}"  >> logas/servidor.log 2>&1
davevf92@DESKTOP-EEI666K:~/lab-linux/ciere-m1$ vim start.sh
davevf92@DESKTOP-EEI666K:~/lab-linux/ciere-m1$ PORT=8081 ./start.sh &
[1] 1246
davevf92@DESKTOP-EEI666K:~/lab-linux/ciere-m1$ ./start.sh: line 2: logas/app.log: No such file or directory
^C
davevf92@DESKTOP-EEI666K:~/lab-linux/ciere-m1$ cat start.sh
cd "$(dirname "$0")"
echo "$(date) INFO arranzando en el puerto ${PORT:-8080}" >> logas/app.log
python3 -m http.server "${PORT:-8080}"  >> logs/servidor.log 2>&1
davevf92@DESKTOP-EEI666K:~/lab-linux/ciere-m1$ vim start.sh
davevf92@DESKTOP-EEI666K:~/lab-linux/ciere-m1$ cat start.sh
cd "$(dirname "$0")"
echo "$(date) INFO arranzando en el puerto ${PORT:-8080}" >> logs/app.log
python3 -m http.server "${PORT:-8080}"  >> logs/servidor.log 2>&1
davevf92@DESKTOP-EEI666K:~/lab-linux/ciere-m1$ vim start.s^C
davevf92@DESKTOP-EEI666K:~/lab-linux/ciere-m1$ echo $PORT

davevf92@DESKTOP-EEI666K:~/lab-linux/ciere-m1$ PORT=8081 ./start.sh &
[2] 1255
davevf92@DESKTOP-EEI666K:~/lab-linux/ciere-m1$ jobs
[1]-  Running                    PORT=8081 ./start.sh &
[2]+  Exit 1                     PORT=8081 ./start.sh
davevf92@DESKTOP-EEI666K:~/lab-linux/ciere-m1$ ss -tlpn | grep :8081
LISTEN 0      5            0.0.0.0:8081      0.0.0.0:*    users:(("python3",pid=1249,fd=3))
davevf92@DESKTOP-EEI666K:~/lab-linux/ciere-m1$ curl -I http://localhost:8081
HTTP/1.0 200 OK
Server: SimpleHTTP/0.6 Python/3.14.4
Date: Fri, 25 Dec 2026 21:31:48 GMT
Content-type: text/html; charset=utf-8
Content-Length: 379

davevf92@DESKTOP-EEI666K:~/lab-linux/ciere-m1$ echo $PORT

davevf92@DESKTOP-EEI666K:~/lab-linux/ciere-m1$

antes de continuar, los errores de logas, es porque en el momento, no se veia bien la pc, pero los corregi.

al ejecutar echo $PORT sale vacia la variable, porque no se exporto, solo esta visible, en el momento en que se esta utilizando, pero al consultar no se ve, porque esa variable vive en el comando que se ejecuto, por eso permitio pasarle al start.sh el valor del puerto


tarea D:
1: 77 lineas
2: el ip que mas peticiones tuvo fue 10.0.0.7 con 40 peticiones
3: el ip que mas errores 500 provoco fue 10.0.0.9 con 12 errores
4: hubo 5 respuestas 404
5: 
davevf92@DESKTOP-EEI666K:~/lab-linux/ciere-m1$ cat logs/access.log | head -3
10.0.0.7 - - [24/Dec/2026:10:00:00 -0300] "GET /api/productos HTTP/1.1" 200 512
10.0.0.7 - - [24/Dec/2026:10:00:00 -0300] "GET /api/productos HTTP/1.1" 200 512
10.0.0.7 - - [24/Dec/2026:10:00:00 -0300] "GET /api/productos HTTP/1.1" 200 512
davevf92@DESKTOP-EEI666K:~/lab-linux/ciere-m1$ cat logs/access-copy.log | head -3
*.*.*.* - - [24/Dec/2026:10:00:00 -0300] "GET /api/productos HTTP/1.1" 200 512
*.*.*.* - - [24/Dec/2026:10:00:00 -0300] "GET /api/productos HTTP/1.1" 200 512
*.*.*.* - - [24/Dec/2026:10:00:00 -0300] "GET /api/productos HTTP/1.1" 200 512

Tarea E:
1:
davevf92@DESKTOP-EEI666K:~/lab-linux/ciere-m1$ du -ah | sort -rn
71M     .
51M     ./logs
43M     ./logs/app.log
28K     ./logs/app.log.2.gz
21M     ./.cache-app
20M     ./.cache-app/cache.bin
8.3M    ./logs/app.log.1
8.0K    ./logs/access.log
8.0K    ./logs/access-copy.log
4.0K    ./start.sh
4.0K    ./logs/servidor.log
davevf92@DESKTOP-EEI666K:~/lab-linux/ciere-m1$

du -sh *, no ensenna una de ellas porque * por defecto no muestra las carpetas ocultas, ademas, con -s, lo que hace es el calculo general de lo que hay dentro, no divide por subdirectorios etc.
2:
davevf92@DESKTOP-EEI666K:~/lab-linux/ciere-m1$ cd logs/
davevf92@DESKTOP-EEI666K:~/lab-linux/ciere-m1/logs$ du -ah
43M     ./app.log
8.0K    ./access-copy.log
4.0K    ./servidor.log
28K     ./app.log.2.gz
8.3M    ./app.log.1
8.0K    ./access.log
51M     .

3:
lo primero que haria es comprobar el espacio que ocupa cada logs
ls -lh app.log*

 luego a app.log.1, como es el log que ya no esta activo lo comprimiria, asi se reduce su espacio de almacenamiento, 
gzip app.log.1

y luego, revisaria las politicas de rotacion de los logs, y de esta manera podria valorar ademas si puedo eliminar el app.log.2.gz. 

si en caso de aun tener necesidad de liberar espacio, la politica de la empresa me lo permite, y esta en riesgo de que la aplicacion deje de funcionar por temas de espacio, entonces ahi, vaciaria el contenido del log activo con un 
truncate -s 0

davevf92@DESKTOP-EEI666K:~/lab-linux/ciere-m1/logs$ gzip app.log.1
davevf92@DESKTOP-EEI666K:~/lab-linux/ciere-m1/logs$ # salvo el log activo, para si en el ejercicio lo necesito poder reutilizarlo
davevf92@DESKTOP-EEI666K:~/lab-linux/ciere-m1/logs$ cp app.log ~/lab-linux/ciere-m1/app.log-copy
davevf92@DESKTOP-EEI666K:~/lab-linux/ciere-m1/logs$ truncate -s 0 app.log

4:
davevf92@DESKTOP-EEI666K:~/lab-linux/ciere-m1/logs$ du -ah
0       ./app.log
8.0K    ./access-copy.log
4.0K    ./servidor.log
28K     ./app.log.2.gz
8.0K    ./access.log
28K     ./app.log.1.gz
80K     .
davevf92@DESKTOP-EEI666K:~/lab-linux/ciere-m1/logs$

Tarea F:
1:
python3 se ejecuta desde /usr/bin/python3 
2:
el fichero viene del paquete python3-minimal.
Tarea G:
lo primero que hice fue comprobar que estaba corriendo y el id de la aplicaciones:
ss -ltnp

luego detuve la aplicacion:
kill -15 1249
la sennal que envie fue SIGTERM (15), que solicita al proceso que termine de forma ordenada, permitiéndole liberar recursos.

2:
davevf92@DESKTOP-EEI666K:~/lab-linux/ciere-m1/logs$ ss -ltnp 'sport = :8081'
State              Recv-Q              Send-Q                             Local Address:Port                             Peer Address:Port              Process
davevf92@DESKTOP-EEI666K:~/lab-linux/ciere-m1/logs$
3:
davevf92@DESKTOP-EEI666K:~/lab-linux$ ls ciere-m1/
app.log-copy  logs  start.sh
davevf92@DESKTOP-EEI666K:~/lab-linux$ ls -a ciere-m1/
.  ..  .cache-app  app.log-copy  logs  start.sh
davevf92@DESKTOP-EEI666K:~/lab-linux$ rm -r ciere-m1
davevf92@DESKTOP-EEI666K:~/lab-linux$ ls -a
.   .env   laboratorio-1-7.txt  laboratorio-ev-1-6.txt  logs             notas.txt  proyecto         servidores.json
..  disco  laboratorio-1-8.txt  leccion-1-5             notas-copia.txt  permisos   script_token.sh  web
davevf92@DESKTOP-EEI666K:~/lab-linux$

