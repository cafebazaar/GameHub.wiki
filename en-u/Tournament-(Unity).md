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
```c#
var result = await gameHub.StartTournamentMatch("OgMSbLOC", "metadata");
if (result.status == Result.Status.Success)
{
    reservedSessionId = result.sessionId;
}
Log(result.toString());

// Start => Status: 0, SessionId: r767kl4D, MatchId: OgMSbLOC, MetaData: extra
```

<br/><br/>
### End Match :
After the match is finished, apply the following command. The entering codes are:<br/>
`sessionId`: The unique Id that you received from `StartTournametMatch` result.  
`score`: a number between 0~1. 0 is the value for beating and 1 is the value for the winning of the player. In versus games when the points of two players are equal, the value of 0.5 should be considered. 
<br/><br/>`Note:` The duration between Start and End method calls must be greater than the “minimum competition time” in the panel.
```c#
var result = await gameHub.EndTournamentMatch(reservedSessionId, 0.4f);
Log(result.toString());

// Status: 0, SessionId: r767kl4D, MatchId: OgMSbLOC, MetaData: extra
```

<br/><br/>
### Ranking Display: 
Using the following command to appear the ranking of the last active tournament in the CafeBazaar app.

 ```c#
gameHub.ShowLastTournamentRanking();
```

<br/><br/>
### Get Ranking Data: 
Using get-ranking-data to generate your own leaderboard on your game.

```c#
public async void GetLastTournamentRanking()
{
    var result = await gameHub.GetLastTournamentRanking();
    Log(result.toString());
}

// Status: 0, Message: getTournamentRanking, StackTrace: 
//{"participants":[
//      {"award":"","hasFollowingEllipsis":false,"isCurrentUser":true,"isWinner":false,"nickname":"برنده نهایی","rank":"۱","score":"۵۳۰"},
//      {"award":"","hasFollowingEllipsis":false,"isCurrentUser":false,"isWinner":false,"nickname":"مرد جنگ","rank":"۲","score":"۲۶۰"},
//      {"award":"","hasFollowingEllipsis":false,"isCurrentUser":false,"isWinner":false,"nickname":"توتیا","rank":"۳","score":"۱۸۱"}
//      ...
//]}
```
