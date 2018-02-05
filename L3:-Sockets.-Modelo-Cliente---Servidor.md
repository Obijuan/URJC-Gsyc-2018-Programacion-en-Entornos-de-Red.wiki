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





## Puertos

# Modelo Cliente - Servidor

# Mi primer cliente

