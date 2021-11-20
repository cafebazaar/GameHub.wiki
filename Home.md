Welcome to the GameHub wiki!

<br/><br/>
Welcome to the step by step tutorial on installing “GameHub” sdk for Unity.
<br/>

### I. Add Library :<br/><br/>

Add GameHub dependency to ‍`dependencies‍` node in `app/build.gradle`

```js
dependencies {
   implementation 'com.github.cafebazaar:GameHub:x.x.x'
}
```
***
<br/>

### II. Connect :
<br/>

The GameHub service allows your game to you connect Bazaar directly in order to participate players to sub-services. You should create an instance of “GameHub”. You can create it inside the `onCreate` method and then connect to the service anywhere.
<br/>

```js
@Override
protected void onCreate(Bundle savedInstanceState) {
   super.onCreate(savedInstanceState);
   ...
   setContentView(R.layout.activity_main);
   gameHub = new GameHub();
   gameHub.connect(getApplicationContext(), true, (status, message, stackTrace) -> {
      Log.i("TAG", String.format("Connect => Status: %d, Message: %s, StackTrace: %s", status, message, stackTrace));
   });
}
```