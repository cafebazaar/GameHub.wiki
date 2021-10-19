<br/><br/>
You can consume a product just by calling `Consume` function in `Payment` class:

`purchaseToken` -> You get this token in data of purchase result on [previous step](https://github.com/cafebazaar/PoolakeyUnitySdk/wiki/Purchase-or-Subscribe), when player purchases a product. Also you can simple query purchased products by that particular player, using getPurchasedProducts in Payment class, which also gives you purchaseToken to consume. You can read more about querying purchased products from here.  

Using async :  
```c#
var result = await payment.Consume(purchaseToken);
Debug.Log($"{result.message}, {result.stackTrace}");
```

Using callback :
```c#
_ = payment.Consume(purchaseToken, OnConsumeComlete);

void OnConsumeComlete(Result result)
{
    Debug.Log($"{result.message}, {result.stackTrace}");
}
```
