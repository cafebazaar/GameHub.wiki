### <div dir="rtl">I. ساختن کلاس `Payment` :</div>
<br/>

<div dir="rtl" style="text-align:justify">ساختار پرداخت درون برنامه‌ای به شکلی هست که برنامه شما باید مستقیما با برنامه بازار صحبت کند تا بتواند عملیات خرید و... را انجام دهد. برای صحبت کردن با بازار، ابتدا باید به بازار متصل شوید. برای انجام این کار ، در متد `Start` یا `Awake` یک نمونه از کلاس `SecurityCheck` درست کنید:</div><br/>

```c#
SecurityCheck securityCheck = SecurityCheck.Enable("KEY");
```
<div dir="rtl" style="text-align:justify">به جای مقدار KEY باید از کلید برنامه خود استفاده کنید، برای دریافت کلید برنامه به پنل پیشخان مراجعه کنید و در صفحه اطلاعات برنامه، وارد تب «پرداخت درون برنامه‌ای» شوید و کلید را از آنجا کپی کنید و به جای مقدار KEY در نمونه کد بالا قرار دهید.</div>
<br/><br/>
<p dir="rtl">همچنین می‌توانید بدون استفاده از RSA  و از طریق کد زیر یک نمونه از کلاس  `SecurityCheck` درست کنید:</p>

```c#
SecurityCheck securityCheck = SecurityCheck.Disable();
```
<br/>
<div dir="rtl">در مرحله بعد باید یک نمونه از کلاس `PaymentConfiguration` درست کنید و `localSecurityCheck` را به آن تزریق کنید :</div>

```c#
PaymentConfiguration paymentConfiguration = new PaymentConfiguration(securityCheck);
```
<br/>
<div dir="rtl">و در آخرین مرحله باید یک نمونه از کلاس Payment درست کنید. کلاس Payment پل ارتباطی بین برنامه شما و بازار است و از این کلاس برای اتصال به بازار، خرید یک محصول و... می‌توانید استفاده کنید. در نهایت قطعه کد زیر برای ساخت Payment است.</div>


```c#
private Payment payment;
```

```c#
SecurityCheck securityCheck = SecurityCheck.Enable("KEY");
PaymentConfiguration paymentConfiguration = new PaymentConfiguration(securityCheck);
payment = new Payment(paymentConfiguration);
```

<br/><br/>

***
<br/>

### <div dir="rtl">II. اتصال به پولکی</div><br/>
<div dir="rtl">برای اتصال به بازار، باید از فانکشن connect موجود در کلاس Payment استفاده کنید:</div>
<br/>

**<div dir="rtl">توجه داشته باشید،  تمام API هایی که کار دریافت اطلاعات از پولکی را انجام می‌دهند، به دو صورت Async و Callback پیاده سازی شده‌اند. شما می‌توانید با توجه به نیاز خود از یکی از این روش‌ها استفاده کنید.</div>**
‌<br/>

<div dir="rtl">با استفاده از Async</div>

```c#
var result = await payment.Connect();
Debug.Log($"{result.message}, {result.stackTrace}");
```

<div dir="rtl">با استفاده از Callback</div>

```c#
_ = payment.Connect(OnPaymentConnect);

void OnPaymentConnect(Result result)
{
    Debug.Log($"{result.message}, {result.stackTrace}");
}
```
<br/><br/>

***
<br/>

### <div dir="rtl">III. بستن ارتباط با پولکی در صورت بستن بازی</div><br/>
<div dir="rtl">برای جلوگیری از مشکلاتی همچون `Memory Leak`  این قطعه کد توصیه می‌شود :</div>

```c#
void OnApplicationQuit()
{
    payment.Disconnect();
}
```
<br/><br/><br/>

***
### <div dir="rtl">مرحله سوم : [دریافت اطلاعات محصول](https://github.com/cafebazaar/PoolakeyUnitySdk/wiki/دریافت-اطلاعات-محصول)</div><br/>