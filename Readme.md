Tarea 11_SXE
Paso 1

### Configuracion del fichero

Creamos un fichero docker-compose.yml con e
l siguiente contenido:

```yaml
services:
  web:
    image: odoo:18.0
    depends_on:
      - mydb
    ports:
      - "8069:8069"
    environment:
      - HOST=mydb
      - USER=odoo
      - PASSWORD=myodoo
  mydb:
    image: postgres:15
    environment:
      - POSTGRES_DB=postgres
      - POSTGRES_PASSWORD=myodoo
      - POSTGRES_USER=odoo

  pgAdmin:
    image: dpage/pgadmin4
    depends_on:
      - mydb
    ports:
      - "8081:80"
    environment:
      - PGADMIN_DEFAULT_EMAIL=shermidagre@gmail.com
      - PGADMIN_DEFAULT_PASSWORD=sxe_password_example

```

### Lo iniciamos
Luego en la terminal nos ubicamos en la carpeta donde creamos el fichero docker-compose.yml y ejecutamos el siguiente comando:

```bash
docker-compose up -d
```
### Verificamos que los contenedores encendieron y se puede entrar en ellos

```bash
docker ps
```

#### Deberia verse asi el pgAdmin despues de meter las credenciales en el navegador

![Captura de pantalla 2025-11-11 234628.png](Captura%20de%20pantalla%202025-11-11%20234628.png)

#### Creacion de la bd de odoo

![Captura de pantalla 2025-11-11 234935.png](Captura%20de%20pantalla%202025-11-11%20234935.png)


### Entramos a Odoo

Abrimos el navegador y entramos a la siguiente direccion:

http://localhost:8069

![Captura de pantalla 2025-11-11 235333.png](Captura%20de%20pantalla%202025-11-11%20235333.png)

### Extensiones sugeridas

![Captura de pantalla 2025-11-11 235543.png](Captura%20de%20pantalla%202025-11-11%20235543.png)

### Extensiones instaladas :

#### Ventas : 

![Captura de pantalla 2025-11-11 235644.png](Captura%20de%20pantalla%202025-11-11%20235644.png)

#### Odoo Bot cabra absoluta :

![Captura de pantalla 2025-11-11 235738.png](Captura%20de%20pantalla%202025-11-11%20235738.png)