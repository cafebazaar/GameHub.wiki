<br/><br/>

Tournament is one of the GameHub services. In this service, the competition between players of different games takes place in a joint tournament. Players earn points when participation in the competitions or challenges presented by game developers as CafeBazaar Tournament and will be able to upgrade their rank and claim awards after accumulating the points in the leaderboard presented by cafebazaar app.
<br/><br/>

### Getting `matchId` :
By defining a match on the tournament page, you will receive `matchId`. When defining a competition, the “minimum competition time” is required which is the required time to finish every match in the fastest way disregarding the points.
<br/><br/>

### Start Match :
When the match starts, call the below code. If successful, you will receive a message containing a unique “sessionld” of your match. Arguments are:
matchId: The specific ID of each competition you receive from the panel.<br/><br/>
`Metadata`: Extra data for developer usage<br/>
`Score`: any amount of information on a competition on your behalf to identify with a competition at the end of it. (The cheating rate of users can be minimized by sending the specific ID of the completion in online two-player mode) <br/><br/>
`Note:` that you cannot conduct two games simultaneously.  
```js
ITournamentMatchCallback callback = (status, sessionId, matchId, metaData) -> {
    Log.i("TAG", String.format("Start => Status: %d, SessionId: %s, MatchId: %s, MetaData: %s", status, sessionId, matchId, metaData));
    if (status == Status.SUCCESS.getLevelCode()) {
        reservedSessionId = sessionId;
    }
};

gameHub.startTournamentMatch(this, callback, "OgMSbLOC", "extra");
// Start => Status: 0, SessionId: r767kl4D, MatchId: OgMSbLOC, MetaData: extra
```

<br/><br/>
### End Match :
After the match is finished, apply the following command. The entering codes are:<br/>
`sessionId`: The unique Id that you received from `StartTournametMatch` result.  
`score`: a number between 0~1. 0 is the value for beating and 1 is the value for the winning of the player. In versus games when the points of two players are equal, the value of 0.5 should be considered. 
<br/><br/>`Note:` The duration between Start and End method calls must be greater than the “minimum competition time” in the panel.
```js
if (reservedSessionId == null) {
    Log.e("TAG", "Call startTournamentMatch before!");
    return;
}

ITournamentMatchCallback callback = (status, sessionId, matchId, metaData) -> {
    Log.i("TAG", String.format("End => Status: %d, SessionId: %s, MatchId: %s, MetaData: %s", status, sessionId, matchId, metaData));
    reservedSessionId = null;
};

gameHub.endTournamentMatch(callback, reservedSessionId, 0.5f);
// Status: 0, SessionId: r767kl4D, MatchId: OgMSbLOC, MetaData: extra
```

<br/><br/>
### Ranking Display: 
Using the following command to appear the ranking of the last active tournament in the CafeBazaar app.

```js
gameHub.showTournamentRanking(getApplicationContext(), "-1", (status, message, stackTrace) -> {
    Log.i("TAG", String.format("showTournamentRanking => Status: %d, Message: %s, StackTrace: %s", status, message, stackTrace));
});
```

<br/><br/>
### Get Ranking Data: 
Using get-ranking-data to generate your own leaderboard on your game.

```js
gameHub.getTournamentRanking(getApplicationContext(), "-1", (status, message, stackTrace, rankItems) -> {
    Log.i("TAG", String.format("getTournamentRanking => Status: %d, Message: %s, StackTrace: %s", status, message, stackTrace));
});

// Status: 0, Message: getTournamentRanking, StackTrace: 
//{"participants":[
//      {"award":"","hasFollowingEllipsis":false,"isCurrentUser":true,"isWinner":false,"nickname":"برنده نهایی","rank":"۱","score":"۵۳۰"},
//      {"award":"","hasFollowingEllipsis":false,"isCurrentUser":false,"isWinner":false,"nickname":"مرد جنگ","rank":"۲","score":"۲۶۰"},
//      {"award":"","hasFollowingEllipsis":false,"isCurrentUser":false,"isWinner":false,"nickname":"توتیا","rank":"۳","score":"۱۸۱"}
//      ...
//]}
```
