# Empezar
-Instalar git para windows
https://git-scm.com/download/win

``` 
git config --global user.name "Tu Nombre"
git config --global user.email "tuemail@example.com"

```
# Front
 - Quasar y Vue, quasar ya incluye el vue solo instalar quasar.
 - Se gasta Axio per a fer les peticions al back(conectar back y front) be instalat en quasar 
 - configurar en quasar devServer , para enmascar la url
```       
      devServer: {
          open: true,
          proxy: {
              // proxy all requests starting with /api to jsonplaceholder
              '/api': {
                  target: 'http://localhost:3000/',
                  changeOrigin: true,
                  rewrite: (path) => path.replace('/api', ''),
              },
          },
```
-- Arrancar front quasar dev

# Back
 - node js servidor/plataforma web.
 - express sirve para las rutas.   (proyecto nestJs)
 - mysql2 driver/framework para hacer llamadas al servidor sql   (proyecto: moongose)

--Arrancar back npm run dev

# Docker
Al iniciar la base de datos necesitas crear un docker

docker-compose up -d

