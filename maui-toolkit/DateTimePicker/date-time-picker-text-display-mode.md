---
layout: post
title: Text Display Mode in .NET MAUI Date Time Picker control | Syncfusion®
description: Learn about text display mode in Syncfusion® .NET MAUI Date Time Picker control with Default, Fade, Shrink options.
platform: maui
control: SfDateTimePicker
documentation: ug
---

# Text display mode in .NET MAUI date Time Picker control

The date Time Picker text display mode is specified in the date Time Picker property enumeration, which is used to display the date Time Picker items based on the modes. It offers four modes: [Default](https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Picker.PickerTextDisplayMode.html#Syncfusion_Maui_Toolkit_Picker_PickerTextDisplayMode_Default), [Fade](https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Picker.PickerTextDisplayMode.html#Syncfusion_Maui_Toolkit_Picker_PickerTextDisplayMode_Fade), [Shrink](https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Picker.PickerTextDisplayMode.html#Syncfusion_Maui_Toolkit_Picker_PickerTextDisplayMode_Shrink) and [FadeAndShrink](https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Picker.PickerTextDisplayMode.html#Syncfusion_Maui_Toolkit_Picker_PickerTextDisplayMode_FadeAndShrink). The default date Time Picker text display mode is [Default](https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Picker.PickerTextDisplayMode.html#Syncfusion_Maui_Toolkit_Picker_PickerTextDisplayMode_Default) in the [Date-Time Picker](https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Picker.SfDateTimePicker.html).

## Fade mode

The fade mode in the date Time Picker gradually decreases the visibility of unselected items relative to the selected item. This effect is achieved by setting the [TextDisplayMode](https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Picker.PickerBase.html#Syncfusion_Maui_Toolkit_Picker_PickerBase_TextDisplayMode) property to [Fade](https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Picker.PickerTextDisplayMode.html#Syncfusion_Maui_Toolkit_Picker_PickerTextDisplayMode_Fade) in [Date-Time Picker](https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Picker.SfDateTimePicker.html).

{% tabs %}

{% highlight xaml tabtitle="XAML" hl_lines="2" %}

<dateTimePicker:SfDateTimePicker x:Name="dateTimePicker"
                 TextDisplayMode="Fade"/>

{% endhighlight %}

{% highlight c# tabtitle="C#" hl_lines="3" %}

SfDateTimePicker dateTimePicker = new SfDateTimePicker()
{
    TextDisplayMode = PickerTextDisplayMode.Fade
};

this.Content = dateTimePicker;

{% endhighlight %}

{% endtabs %}

![Fade mode in .NET MAUI Date Time Picker.](images/text-display-mode/date-time-picker-fade.png)

## Shrink mode

The shrink mode is used to display the font size of date Time Picker items decreased from the selected item by setting the [TextDisplayMode](https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Picker.PickerBase.html#Syncfusion_Maui_Toolkit_Picker_PickerBase_TextDisplayMode) property to [Shrink](https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Picker.PickerTextDisplayMode.html#Syncfusion_Maui_Toolkit_Picker_PickerTextDisplayMode_Shrink) in [Date-Time Picker](https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Picker.SfDateTimePicker.html).

{% tabs %}

{% highlight xaml tabtitle="XAML" hl_lines="2" %}

<dateTimePicker:SfDateTimePicker x:Name="dateTimePicker"
                 TextDisplayMode="Shrink"/>

{% endhighlight %}

{% highlight c# tabtitle="C#" hl_lines="3" %}

SfDateTimePicker dateTimePicker = new SfDateTimePicker()
{
    TextDisplayMode = PickerTextDisplayMode.Shrink
};

this.Content = dateTimePicker;

{% endhighlight %}

{% endtabs %}

![Shrink mode in .NET MAUI Date Time Picker.](images/text-display-mode/date-time-picker-shrink.png)

## FadeAndShrink mode

The fade and shrink mode are used to decrease the opacity and font size of date Time Picker items from the selected item by setting the [TextDisplayMode](https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Picker.PickerBase.html#Syncfusion_Maui_Toolkit_Picker_PickerBase_TextDisplayMode) property to [FadeAndShrink](https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Picker.PickerTextDisplayMode.html#Syncfusion_Maui_Toolkit_Picker_PickerTextDisplayMode_FadeAndShrink) in [Date-Time Picker](https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Picker.SfDateTimePicker.html).

{% tabs %}

{% highlight xaml tabtitle="XAML" hl_lines="2" %}

<dateTimePicker:SfDateTimePicker x:Name="dateTimePicker"
                 TextDisplayMode="FadeAndShrink"/>

{% endhighlight %}

{% highlight c# tabtitle="C#" hl_lines="3" %}

SfDateTimePicker dateTimePicker = new SfDateTimePicker()
{
    TextDisplayMode = PickerTextDisplayMode.FadeAndShrink
};

this.Content = dateTimePicker;

{% endhighlight %}

{% endtabs %}

![Fade and Shrink mode in .NET MAUI Date Time Picker.](images/text-display-mode/date-time-picker-fade-shrink.png)