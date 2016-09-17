# Prueba de concepto

## Tarea
Como usuario quiero crear un partido con nombre, lugar, fecha y hora.

## Pasos

#### Primer paso
El usuario clickea en el boton de "Create Game"

#### Segundo paso
Se accede a la ruta ***/games/create***. Esto se resueleve en el archivo ***games.client.routes.js***, ahí se define cual va a ser la vista, cual es el controller y el alias que tiene.

```javascript
.state('games.create', {
  url: '/create',
  templateUrl: 'modules/games/client/views/form-game.client.view.html',
  controller: 'GamesController',
  controllerAs: 'self'
})
```
