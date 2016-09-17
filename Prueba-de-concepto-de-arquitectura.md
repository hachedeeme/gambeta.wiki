# Prueba de concepto

## Tarea
Como usuario quiero crear un partido con nombre, lugar, fecha y hora.

## Pasos

#### 1º paso
El usuario clickea en el boton de "Create Game"

#### 2º paso
Se accede a la ruta ***/games/create***. Esto se resuelve en el archivo ***games.client.routes.js***, ahí se define cual va a ser la vista, cual es el controller y el alias que tiene.

```javascript
.state('games.create', {
  url: '/create',
  templateUrl: 'modules/games/client/views/form-game.client.view.html',
  controller: 'GamesController',
  controllerAs: 'self'
})
```
#### 3º paso
Se renderiza la vista ***form-game.client.view.html***, en ella aparece un formulario con los capos a llenar.

```html
<form name="self.form.gameForm" class="form-horizontal" ng-submit="self.save(self.form.gameForm.$valid)" novalidate>
  <fieldset>
    <div class="form-group">
      <label class="control-label" for="name">Name</label>
      <input name="name" type="text" ng-model="self.game.name" id="name" class="form-control" placeholder="Name">
    </div>
    <div class="form-group">
      <label class="control-label" for="location">Location</label>
      <input name="location" type="text" ng-model="self.game.location" id="location" class="form-control" placeholder="location">
    </div>
    <div class="form-group">
      <label class="control-label" for="date">Date</label>
      <uib-datepicker ng-model="self.game.date" date-format="DD-MM-YYYY">
    </div>
    <div class="form-group">
      <label class="control-label">Time</label>
        <uib-timepicker name="fromDateTime" ng-model="self.game.date"  hour-step="1" minute-step="5" show-meridian="false">
        </uib-timepicker>
    </div>
    <div class="form-group">
      <button type="submit" class="btn btn-default">{{self.game._id ? 'Update' : 'Create'}}</button>
    </div>
    <div ng-show="self.error" class="text-danger">
      <strong ng-bind="self.error"></strong>
    </div>
  </fieldset>
</form>
```
#### 4º paso
El usuario llena el formulario con la información que necesita, los datos están bindeados a las propiedades del objeto ***game*** que está definido como una propiedad del controller (como en la ruta definimos que el controller se llamaría ***self***, podemos usarlo desde la vista usando ***self***). El controller está definido en el archivo ***games.client.controller.js***.

```javascript

angular
  .module('games')
  .controller('GamesController', GamesController);

GamesController.$inject = ['$scope', '$state', '$window', 'Authentication', 'gameResolve'];

function GamesController ($scope, $state, $window, Authentication, game) {
  var self = this;

  self.authentication = Authentication;
  self.game = game;
  self.error = null;
  self.form = {};
  self.remove = remove;
  self.save = save;

  ...
```
#### 5º paso
El usuario apreta el boton **"Save"** esto ejecuta el método ***save*** del controller:

```javascript
function save(isValid) {
  if (!isValid) {
    $scope.$broadcast('show-errors-check-validity', 'self.form.gameForm');
    return false;
  }

  if (self.game._id) {
    self.game.$update(successCallback, errorCallback);
  } else {
    self.game.$save(successCallback, errorCallback);
  }

  function successCallback(res) {
    $state.go('games.view', {
      gameId: res._id
    });
  }

  function errorCallback(res) {
    self.error = res.data.message;
  }
}
```
Este le delega al ***game*** la responsabilidad de guardarse o actualizarse.
