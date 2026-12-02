# Parte local: app en Docker (apartado 3.1)

```
Local/
├── app.js, package.json, package-lock.json   # app original (sin cambios)
├── Dockerfile           # imagen de la app (solo *.js y *.json)
├── .dockerignore        # deja fuera del build todo lo demás
└── docker-compose.yml   # red propia redes-net, host 8080 -> contenedor 3000
```

## Arrancar con Docker Compose

```powershell
docker compose up -d --build
```

- Red propia `redes-net` (bridge, 172.28.0.0/24).
- El servidor escucha en el **3000** dentro del contenedor y se publica en el **8080** del host,
  un puerto distinto del que usa el servidor.
- Prueba: <http://localhost:8080>


## Comprobaciones útiles

```powershell
docker ps
docker network inspect redes-net
curl.exe http://localhost:8080
docker logs app-local
```

## Parar y limpiar

```powershell
docker compose down
```
