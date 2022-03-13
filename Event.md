## <div dir="rtl">ایونت یا رویداد چیست؟</div>

<div dir="rtl">
رویدادهای بازی مثل جمع کردن سکه، رفتن به مرحله خاصی از بازی و … که در یک بازه زمانی مشخص برگزار می‌شود. این امکان برای توسعه دهنده‌های بازی‌ها فراهم شده است که بتوانند ایونت‌های بازی خود را در صفحات اصلی کافه بازار در دسترس کاربران قرار دهند.

از طریق صفحه جزییات ایونت می‌توانید توضیحات ایونت، زمان باقی مانده، عکس و ویدیوی مرتبط با ایونت را نمایش دهید.

</div>

## <div dir="rtl">پیاده‌سازی</div>
<div dir="rtl">
برای استفاده از امکانات سرویس ایونت، طبق راهنمای ذکر شده در مستندات، ابتدا کتابخانه GameHub را به پروژه خود اضافه کنید.   

[نصب و اتصال](https://github.com/cafebazaar/GameHub/wiki/%D9%86%D8%B5%D8%A8-%D9%88-%D8%A7%D8%AA%D8%B5%D8%A7%D9%84)
</div>

### <div dir="rtl">۱. دریافت لیست ایونت های فعال در کافه بازار</div>

<div dir="rtl">
شما می‌توانید لیست ایونت‌های بازی خود را که در حال حاضر در کافه بازار فعال هستند را از طریق دستور زیر دریافت نمایید.
</div>

<div dir="rtl">
مقادیر ورودی:

<b>packageName (String) :</b> پکیج نیم بازی مورد نظر
</div>

```java
 public void getEvents(View view) {
        gameHub.getEvents(getApplicationContext(), (status, message, stackTrace, events) ->
                Log.i(Logger.TAG, String.format("getEvents => Status: %d, Message: %s, StackTrace: %s", status, message, stackTrace)));
    }
```

<div dir="rtl">خروجی:</div> 
<br/>

```js
{
  "events": [
    {
      "eventId": "1", //String
      "startTimestamp": "1644654639", //String
      "endTimestamp": "1647335148" //String
    }
  ]
}
```

### <div dir="rtl">۲. اعلان انجام ایونت توسط کاربر</div>

<div dir="rtl">
در صورتی که کاربر از طریق کافه بازار در ایونت بازی شرکت کرد و مراحل آن را به پایان رساند، دستور زیر را فراخوانی کنید تا کافه بازار از انجام ایونت توسط کاربر اطلاع پیدا کند. توجه کنید که قبل از فراخوانی این دستور لازم است کاربر وارد حساب کاربری خود در کافه بازار شده باشد.
</div>

<div dir="rtl">
مقادیر ورودی:

<b>eventId (String): </b> آیدی ایونت که از طریق کافه بازار در اختیار شما قرار گرفته است
</div>


```java
 public void eventDoneNotify(View view) {
        gameHub.eventDoneNotify(getApplicationContext(), eventId, (status, message, stackTrace, effectiveDoneTime) ->
                Log.i(Logger.TAG, String.format("eventDoneNotify => Status: %d, Message: %s, StackTrace: %s", status, message, stackTrace)));
    }
```
<div dir="rtl">خروجی:</div> 
<div dir="rtl">دریافت ریسپانس کد ۲۰۰</div> 