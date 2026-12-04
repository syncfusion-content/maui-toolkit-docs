---
layout: post
title: Calendar Identifier in .NET MAUI Calendar control | Syncfusion®
description: Learn about calendar identifier in Syncfusion® .NET MAUI Calendar control to display different calendar types based on cultures.
platform: maui
control: SfCalendar
documentation: ug
---

# Calendar identifier in .NET MAUI Calendar control
The [.NET MAUI Calendar](https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Calendar.SfCalendar.html) supports Calendar Identifier to display the different types of calendars based on various cultures and regions. The supported identifiers are Gregorian, Hijri, Korean, Persian, Taiwan, ThaiBuddhist, and UmAlQura. Change the Calendar identifier using the [Identifier](https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Calendar.SfCalendar.html#Syncfusion_Maui_Toolkit_Calendar_SfCalendar_Identifier) property in the Calendar.

<table>
<tr>
<th>Supported Calendars</th>
<th>UnSupported Calendars</th>
</tr>
<tr>

<td>
* GregorianCalendar<br>
* HijriCalendar<br>
* KoreanCalendar<br>
* PersianCalendar<br>
* TaiwanCalendar<br>
* ThaiCalendar<br>
* UmAlQuraCalendar<br>
</td>

<td>
* Gezer Calendar<br>
* Haida Calendar<br>
* Igbo Calendar<br>
* Islamic Calendar<br>
* Javanese Calendar<br>
* Maramataka (Maori lunar Calendar)<br>
* Nepal Sambat<br>
* HebrewCalendar<br>
* JulianCalendar<br>
* JapaneseCalendar<br>
* Yoruba Calendar<br>
</td>
</tr>
</table>

N>
* The Flow Direction will be updated based on the Calendar identifier. All the DateTime values, such as DisplayDate, MinimumDate, MaximumDate, SelectedDate, SelectedDates, SelectedDateRange, SelectableDayPredicate, and SpecialDayPredicate, can be given in two ways.
* The DateTime instance without specifying Calendar identifier. The Calendar will handle the DateTime value for the specified Calendar identifier.
* When a DateTime instance has a Calendar identifier, the Calendar handles it directly.
* View header will show full week day name for all the Calendar identifiers except `Gregorian Calendar` while the text format is "ddddd".

{% tabs %}
{% highlight XAML hl_lines="2" %}

<calendar:SfCalendar x:Name="calendar"
					   Identifier="Hijri">
</calendar:SfCalendar>

{% endhighlight %}
{% highlight C# hl_lines="2" %}

SfCalendar calendar = new SfCalendar();
calendar.Identifier = CalendarIdentifier.Hijri;
this.Content = calendar;

{% endhighlight %}
{% endtabs %}

### DateTime values in Calendar identifiers
All the DateTime properties of the Calendar can be given in two ways when the Calendar identifier is specified other than the [GregorianCalendar](https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Calendar.CalendarIdentifier.html#Syncfusion_Maui_Toolkit_Calendar_CalendarIdentifier_Gregorian).

* Create an display date value by declaring the Calendar identifier and respective Calendar identifier date.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" %}

<calendar:SfCalendar x:Name="calendar" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="2" %}

this.calendar.Identifier = CalendarIdentifier.Hijri;
this.calendar.DisplayDate = new DateTime(1444, 11, 21, 0, 0, 0, new HijriCalendar());

{% endhighlight %}
{% endtabs %}

* Create an display date value by declaring the local system date. In this case, the system date will be converted to the respective Calendar identifier date.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" %}

<calendar:SfCalendar x:Name="calendar" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" hl_lines="2" %}

this.calendar.Identifier = CalendarIdentifier.Hijri;
this.calendar.DisplayDate = new DateTime(2023, 6, 9);

{% endhighlight %}
{% endtabs %}

![Multiple views of Calendar identifier in .NET MAUI Calendar.](images/calendar-identifier/maui-multiple-calendar-identifier-views.png)