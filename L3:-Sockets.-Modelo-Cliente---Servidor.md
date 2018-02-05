# Introducción

TODO

# Internet

Internet es una **red de ordenadores** conectados, a nivel mundial. Para que se puedan comunicar entre ellos, es necesario identificar sus conexiones. Para eso usamos las **direcciones IP**

## Direcciones IP

Las **direcciones IP** identifican la **conexión** de un dispositivo (móvil, ordenador...) a internet. Están formadas por cuatro números entre 0 y 255 separados por punto. Un **ejemplo de dirección IP** sería esta: **212.128.254.130**

¿Tienes ahora mismo tu móvil conectado por wifi y puedes navegar? Entonces tu móvil **tiene asignada un dirección IP**

* **Ejercicio 1**: Averigua **la dirección IP de tu móvil** y apúntala. Búscalo en los ajustes de la wifi

Esta dirección identifica a tu **conexión** a Internet actual. NO es un número fijo. Cuando te conectes a Internet desde otra wifi diferente, se te asignará otra **dirección IP diferente**

* **Ejercicio 2**: Cuando llegues a tu casa, o a otro sitio que no sea la Universidad, conéctate a la wifi y apunta la dirección IP. Compáralas

Con los ordenadores ocurre lo mismo: al estar conectados a Internet, tienen asignada una dirección IP. Vamos a **obtener la dirección IP** de tu ordenador del laboratorio. Desde Ubuntu lo obtenemos desde **Configuración del Sistema/RED**

![](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L3/Sockets/Pant-01.gif)

También lo podemos hacer desde la **línea de comandos** (a.k.a *modo hacker*) usando el comando **ifconfig**

![](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L3/Sockets/Pant-02.gif)

## Ping: ¿Hola? ¿Hay alguien ahí?

Una vez que **conocemos la dirección IP** de una máquina, podemos empezar a experimentar. Una de las cosas que se puede hacer es preguntar a esa máquina si está funcionando. Una especie de llamada del tipo: **¿Hola? ¿Hay alguien en casa?**

Se hace ejecutando el comando **Ping** desde la línea de comandos, seguido de la **dirección IP** a la que se quiere preguntar. Por ejemplo:

```
ping 212.128.254.129
```

En esta **animación** lo vemos en acción

![](https://github.com/Obijuan/URJC-Gsyc-2018-Programacion-en-Entornos-de-Red/raw/master/wiki/L3/Sockets/Pant-03.gif)

Para **terminar** de hacer ping pulsamos las teclas **Ctrl-C**

Cada línea que aparece es un mensaje que se ha enviado a la máquina con esa dirección IP, en el que aparece al final el **tiempo en milisegundos** que ha tardado en responder

```
obijuan@alpha02:~$ ping 212.128.254.129
PING 212.128.254.129 (212.128.254.129) 56(84) bytes of data.
64 bytes from 212.128.254.129: icmp_seq=1 ttl=64 time=0.721 ms
64 bytes from 212.128.254.129: icmp_seq=2 ttl=64 time=0.503 ms
64 bytes from 212.128.254.129: icmp_seq=3 ttl=64 time=0.670 ms
```
En responder al primer mensaje ha tardado **0.721ms**, en responder al segundo **0.503** y en responder al tercero **0.670ms**

El ping se utiliza para saber si hay acceso a una máquina (puede estar caida) y para evaluar el retardo que hay a esa máquina

* **Ejercicio 3**: Haz ping desde tu máquina a tu propia máquina (usando la dirección IP de tu máquina). ¿Funciona?

* **Ejercicio 4**: Pídele a tu compañero de al lado la dirección IP de su ordenador, y hazle un ping. ¿Qué retardo obtienes? Compáralo con los retardos del ejercicio 3

* **Ejercicio 5**: Haz ping a tu teléfono móvil. ¿Funciona? ¿Qué retardos hay?

## Nombres de Dominio

Cuando usamos internet, no tenemos que conocer las IP de las máquinas. Nos basta con conocer el **nombre de dominio** de la máquina. El [servicio DNS](https://es.wikipedia.org/wiki/Sistema_de_nombres_de_dominio), es un directorio donde están asociados los **nombres de las máquinas** con sus **direcciones de IP**. De esta forma, cuando nos conectamos a una web, introducimos el nombre. Por ejemplo www.urjc.es

Con el comando **ping** también podemos usar los **nombres de dominio**. Esto nos permite conocer la dirección IP de ese dominio

* **Ejercicio 6**: Haz ping a **www.urjc.es** y obtén su dirección IP

* **Ejercico 7**: Haz ping a esa dirección IP, para comprobar que funciona

* **Ejercicio 8**: Abre un navegador web, y conéctate a la web de la urjc introduciendo su dirección IP, en vez de su nombre de dominio. ¿Funciona?

## Puertos

# Modelo Cliente - Servidor

# Mi primer cliente

