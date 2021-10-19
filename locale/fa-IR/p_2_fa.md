### **<div dir="rtl">خرید محصول :</div>**<br/>
<div dir="rtl">با دستور زیر از طریق شناسه محصول خرید انجام می‌گردد. در نظر داشته باشید در صورتی که خرید قبلی با همین شناسه مصرف نشده باشد صرفا اطلاعات خرید قبلی به عنوان خرید موفق باز می‌گردد. مقادیر ورودی به شرح زیر است :</div>
<br/>

<div dir="rtl"><b>productId : </b>باید مقدار شناسه محصولی که قصد خرید آن را دارید را جایگزین کنید. برای دریافت مقدار شناسه محصول مورد نظر، به پیشخان توسعه‌دهندگان مراجعه کنید و در صفحه اطلاعات برنامه، در تب «پرداخت درون برنامه‌ای» یک محصول جدید بسازید و شناسه‌ای برای آن در نظر بگیرید یا این که می‌توانید، شناسه محصول‌های پیشین که ساخته‌اید را جایگزین مقدار `PRODUCT_ID` کنید.  

<br/><b>type : </b> با تعیین آن به `Payment.Type.subscription` اشتراک فراخوانی می‌شود در غیر این صورت  مقدار پیش‌فرض `Payment.Type.inApp` است و خرید فراخوانی می‌شود.
<br/><br/><b>onStart : </b> زمانی که فرآیند خرید به درستی آغاز شده است فراخوانی می‌شود.
<br/><br/><b>onComplete : </b> زمانی که فرآیند خرید به صورت کامل پایان یافته است، فراخوانی می‌شود.
<br/><br/><b>payload : </b> به صورت پیش‌فرض یک رشته خالی است که توسط توسعه‌دهنده ارسال و در پایان فعالیت دریافت می‌شود و معمولا برای ارزیابی صحت درخواست ارسالی کاربرد دارد.
<br/><br/><b>dynamicPriceToken : </b> به وسیله این کلید  توسعه دهنده می‌تواند برای هر بازیکن، قیمت یک محصول خاص را تغییر دهد. برای اطلاعات بیشتر به مستندات توسعه دهندگان مراجعه فرمایید.    
<br/><br/>
اکنون با استفاده از فانکشن `Purchase` از کلاس `Payment` روند خرید محصول مورد نظر را شروع کنید:</div><br/>
<div dir="rtl">با استفاده از Async :</div>

```c#
var result = await payment.Purchase("PRODUCT_ID");
Debug.Log($"{result.message}, {result.stackTrace}");
if (result.status == Status.Success)
{
    var purchase = result.data;
    Debug.Log(purchase.ToString());
}
```


<div dir="rtl">با استفاده از Callbackهای onStart، onComplete و مقداردهی payload :</div>

```c#
_ = payment.Purchase("PRODUCT_ID", Payment.Type.inApp, OnPuschaseStart, OnPuschaseComplete, "PAYLOAD");
```
<br/><br/>

***
<br/>

### **<div dir="rtl">اشتراک محصول :</div>**<br/>

<div dir="rtl">برای اشتراک یک محصول، دقیقا مثل شروع خرید یک محصول عمل کنید و فقط مقدار `type` را `Payment.Type.subscription` تعیین کنید.</div>

<br/>
<div dir="rtl">با استفاده از Async :</div>

```c#
var result = await payment.Purchase("PRODUCT_ID", Payment.Type.subscription);
Debug.Log($"{result.message}, {result.stackTrace}");
if (result.status == Status.Success)
{
    var purchase = result.data;
    Debug.Log(purchase.ToString());
}
```

<div dir="rtl">با استفاده از Callbackهای onStart، onComplete و مقداردهی payload :</div>

```c#
_ = payment.Purchase("PRODUCT_ID", Payment.Type.subscription, OnSubscribeStart, OnSubscribeComplete, "PAYLOAD");
```
<br/><br/><br/>
<br/><br/><br/>

***
### <div dir="rtl">مرحله آخر :  [مصرف محصول](https://github.com/cafebazaar/PoolakeyUnitySdk/wiki/مصرف-محصول)</div><br/>