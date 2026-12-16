# Gestió i Automatització de Servidors amb Scripting en Bash

## Bloc 1: Scripts Bàsics i Control de Flux

### Exercici 1.1: Control d'entorn i valors de retorn (check_root.sh)

Dissenya un script anomenat check_root.sh per verificar si qui l'executa té permisos suficients al servidor
```bash
#!/bin/bash

if [ "$(id -u)" -ne 0 ]; then
    echo "Error: No funciona."
    exit 1
else
    echo "Usuari actual: $(whoami)"
    echo "Directori de treball: $PWD"
    exit 0
fi

```

Resultat esperat:

![img1](/img/Captura%20de%20pantalla%202026-12-16%20184233.png)

un altre resposete podria ser la de root com es veu abaix

![img2](/img/Captura%20de%20pantalla%202026-12-16%20185940.png)

### Exercici 1.2: Validació de paràmetres i càlcul d'espai (check_space.sh)

Crea un script anomenat check_space.sh que rebi com a argument la ruta d'un directori del sistema.

```bash

#!/bin/bash


if [ $# -eq 0 ]; then
    echo "Error: Cal indicar un directori."
    exit 1
fi

if [ ! -d "$1" ]; then
    echo "Error: El directori indicat no existeix."
    exit 2
fi

espai=$(du -sh "$1" | cut -f1)
echo "L'espai ocupat pel directori $1 és de $espai bytes."
exit 0

```

## Bloc 2: Gestió d'Usuaris i Grups

### Exercici 2.1: Creació d'un usuari amb validacions (crea_usuari.sh)
Requisits:

Comprova que l'script s'executi com a root. Si no, mostra un missatge i surt amb codi de retorn 1.
Valida que s'hagin rebut exactament 2 arguments $# -ne 2. En cas contrari, mostra "Ús: ./crea_usuari.sh <usuari> <contrasenya>" i surt amb codi 2.
Comprova si l'usuari ja existeix al sistema redirigint tota la sortida i d'errors a /dev/null: id "$1" &>/dev/null.
Si l'usuari ja existeix, mostra "L'usuari <usuari> ja existeix al sistema." i surt amb codi 3.
Si l'usuari no existeix:
Crea l'usuari amb useradd -m -s /bin/bash "$1".
Assigna la contrasenya usant una canonada (pipe) amb echo "$1:$2" | chpasswd.
Mostra el missatge "Usuari <usuari> creat correctament." i surt amb codi 0.


### Exercici 2.2: Alta massiva d'usuaris des de fitxer (alta_massiva.sh)

Crea un script anomenat alta_massiva.sh per automatitzar la creació de comptes d'usuari a partir d'un fitxer de text.