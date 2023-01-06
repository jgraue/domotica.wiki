Para configurar un server, se debe crear o configurar una interfaz que tiene como nombre **l2tp-server**

/interface l2tp-server server
    set 
        enabled=yes
        ipsec-secret=<password_secret> 
        max-mru=1420 
        max-mtu=1460
        use-ipsec=yes

El ipsec-secret es la pre-shared key (o PSK)
El use-ipsec=yes forzara a que ademas de encapsular el trafico en L2TP, utilice IPSec para encriptarlo

Para que se puedan conectar diferentes usuarios, se debera agregar en la parte de configuracion de PPP, las diferentes credenciales o combinaciones de usuario y password.

/ppp secret 

