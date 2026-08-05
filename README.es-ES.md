

# Maalem
Aplicación web de ayuda escolar

![alt text](https://img.sshort.net/i/fcUq.jpg "Maalem")

## Instalación de la versión de Dev en Windows

[Instalar chocolatey](https://chocolatey.org/install)

*Instalación de git
```bash
choco install git
```

[Instalar Docker Desktop](https://www.docker.com/products/docker-desktop)

* Clonar los archivos desde github con git
```
git clone https://github.com/alexisprovost/Maalem.git
```
* Cambiar el directorio al proyecto
```bash
cd Maalem
```
* Iniciar el stack por primera vez
```bash
(Windows) => firstrun.bat
```
o
```
(Linux) => firstrun.sh
```
* Iniciar el stack posteriormente con docker-compose
```bash
docker-compose up -d
```

Cerrar todos los contenedores en el stack excepto mongodb

Agregar un archivo .env en la carpeta api
```
PORT=9000
DB_URI=mongodb://app:8F1fFToPC39K@localhost:27017/api
GOOGLE_CLIENT_ID='Google Secret ID'
GOOGLE_CLIENT_SECRET='Google Secret'
GOOGLE_CLIENT_CALLBACK='http://localhost:9000/auth/google/callback'
```

Crear un usuario en MongoDB con la ayuda de un software como Robot 3t

DB: api

usuario: app

contraseña: 8F1fFToPC39K

### En el archivo DB_URI modificar localhost a mongodb (el nombre del contenedor) si la api se inicia en docker.

### Iniciar la app React y la API

```
cd app
npm start
```

```
cd api
npm start
```

## Instalación de la versión de Prod en Windows

| Atención: abrir powershell o cmd como administrador durante la instalación! |
| --- |

[Instalar chocolatey](https://chocolatey.org/install)

*Instalación de git
```bash
choco install git
```

* Instalación de docker con chocolatey
```bash
choco install docker-cli
choco install docker-compose
choco install docker-desktop
```

[Instalar Docker Desktop](https://www.docker.com/products/docker-desktop)

* Clonar los archivos desde github con git
```
git clone https://github.com/alexisprovost/Maalem.git
```
* Cambiar el directorio al proyecto
```bash
cd Maalem
```
* Iniciar el stack por primera vez
```bash
(Windows) => firstrun.bat
```
o
```
(Linux) => firstrun.sh
```
* Iniciar el stack posteriormente con docker-compose
```bash
docker-compose up -d
```
### En la instancia de desarrollo, es necesario cerrar los contenedores NGINX y CERTBOT

## Push a github
```
git add *
```
* `*` archivos modificados
o
* 'nombre archivo'

Commit + Mensaje
```
git commit -m "Mensaje sobre las modificaciones"
```

Push a github
```
git push origin main
```
