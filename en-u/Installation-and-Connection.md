<br/><br/>
Welcome to the step by step tutorial on installing “GameHub” sdk for Unity.
<br/>

### I. Downloading and importing [Unity package:](releases) :<br/><br/>

<p style="text-align:right"><img src="https://github.com/cafebazaar/GameHub/blob/master/images/import-package.png?raw=true"/></p>
<br/>

***
<br/>

### II. Connect :
<br/>

The GameHub service allows your game to connect Bazaar directly in order to  participate players to sub-services. You should create an instance of “GameHub” inside the Start or Awake method and then connect to the service.
<br/>

```js
var gameHub = new GameHub();
var result = await gameHub.Connect();
```