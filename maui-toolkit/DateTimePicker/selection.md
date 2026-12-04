---
layout: post
title: Selection in .NET MAUI Date Time Picker control | Syncfusion®
description: Learn about selection in Syncfusion® .NET MAUI Date Time Picker control to manage selected date and time values.
platform: maui
control: SfDateTimePicker
documentation: ug
---

# Selection in .NET MAUI date Time Picker control

## Set selected date and selected time to the date Time Picker

The Date Time Picker control allows you to select the date and time by using the [SelectedDate](https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Picker.SfDateTimePicker.html#Syncfusion_Maui_Toolkit_Picker_SfDateTimePicker_SelectedDate) property in the [Date Time Picker](https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Picker.SfDateTimePicker.html). The default value of the `SelectedDate` is the current date and time.

{% tabs %}
{% highlight xaml tabtitle="XAML" hl_lines="2" %}

<picker:SfDateTimePicker x:Name="dateTimePicker" 
                         SelectedDate="9/7/2023 10:15:22">
</picker:SfDateTimePicker>

{% endhighlight %}
{% highlight c# tabtitle="C#" hl_lines="3 4" %}

SfDateTimePicker dateTimePicker = new SfDateTimePicker()
{
    SelectedDate = new DateTime(2023, 09, 07, 10, 15, 22),
};

this.Content = dateTimePicker;

{% endhighlight %}  
{% endtabs %}

   ![Set selected date in .NET MAUI Date Time Picker.](images/getting-started/maui-date-time-picker-set-selected-date.png)

## Clear selection

The .NET MAUI Date Time Picker provides clear selection support, allowing you to clear the selected date and time by setting the `SelectedDate` property to `null`.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" %}

<picker:SfDateTimePicker x:Name="dateTimePicker" />

{% endhighlight %}
{% highlight c# tabtitle="MainPage.xaml.cs" %}

    this.dateTimePicker.SelectedDate = null;

{% endhighlight %}  
{% endtabs %}