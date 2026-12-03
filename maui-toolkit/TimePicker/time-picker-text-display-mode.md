---
layout: post
title: Text Display Mode in .NET MAUI Time Picker control | Syncfusion®
description: Configure text display modes including Default, Fade, Shrink, and FadeAndShrink in the .NET MAUI Time Picker.
platform: maui
control: SfTimePicker
documentation: ug
---

# Text display mode in .NET MAUI Time Picker

The Time Picker text display mode is specified in the Time Picker property enumeration, which is used to display the Time Picker items based on the modes. It offers four modes: [Default](https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Picker.PickerTextDisplayMode.html#Syncfusion_Maui_Toolkit_Picker_PickerTextDisplayMode_Default), [Fade](https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Picker.PickerTextDisplayMode.html#Syncfusion_Maui_Toolkit_Picker_PickerTextDisplayMode_Fade), [Shrink](https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Picker.PickerTextDisplayMode.html#Syncfusion_Maui_Toolkit_Picker_PickerTextDisplayMode_Shrink) and [FadeAndShrink](https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Picker.PickerTextDisplayMode.html#Syncfusion_Maui_Toolkit_Picker_PickerTextDisplayMode_FadeAndShrink). The default Time Picker text display mode is [Default](https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Picker.PickerTextDisplayMode.html#Syncfusion_Maui_Toolkit_Picker_PickerTextDisplayMode_Default) in the [Time Picker](https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Picker.SfTimePicker.html).

## Fade mode

The fade mode in the Time Picker gradually decreases the visibility of unselected items relative to the selected item. This effect is achieved by setting the `TextDisplayMode` property to [Fade](https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Picker.PickerTextDisplayMode.html#Syncfusion_Maui_Toolkit_Picker_PickerTextDisplayMode_Fade) in [Time Picker](https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Picker.SfTimePicker.html).

{% tabs %}

{% highlight xaml tabtitle="XAML" hl_lines="2" %}

<timePicker:SfTimePicker x:Name="timePicker"
                 TextDisplayMode="Fade"/>

{% endhighlight %}

{% highlight c# tabtitle="C#" hl_lines="3" %}

SfTimePicker timePicker = new SfTimePicker()
{
    TextDisplayMode = PickerTextDisplayMode.Fade
};

this.Content = timePicker;

{% endhighlight %}

{% endtabs %}

![Fade Mode in .NET MAUI Time Picker.](images/text-display-mode/time-picker-fade-mode.png)

## Shrink mode

The shrink mode is used to display the font size of Time Picker items decreased from the selected item by setting the [TextDisplayMode](https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Picker.PickerBase.html#Syncfusion_Maui_Toolkit_Picker_PickerBase_TextDisplayMode) property to [Shrink](https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Picker.PickerTextDisplayMode.html#Syncfusion_Maui_Toolkit_Picker_PickerTextDisplayMode_Shrink) in [Time Picker](https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Picker.SfTimePicker.html).

{% tabs %}

{% highlight xaml tabtitle="XAML" hl_lines="2" %}

<timePicker:SfTimePicker x:Name="timePicker"
                 TextDisplayMode="Shrink"/>

{% endhighlight %}

{% highlight c# tabtitle="C#" hl_lines="3" %}

SfTimePicker timePicker = new SfTimePicker()
{
    TextDisplayMode = PickerTextDisplayMode.Shrink
};

this.Content = timePicker;

{% endhighlight %}

{% endtabs %}

![Shrink Mode in .NET MAUI Time Picker.](images/text-display-mode/time-picker-shrink-mode.png)

## FadeAndShrink mode

The fade and shrink mode are used to decrease the opacity and font size of Time Picker items from the selected item by setting the [TextDisplayMode](https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Picker.PickerBase.html#Syncfusion_Maui_Toolkit_Picker_PickerBase_TextDisplayMode) property to [FadeAndShrink](https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Picker.PickerTextDisplayMode.html#Syncfusion_Maui_Toolkit_Picker_PickerTextDisplayMode_FadeAndShrink) in [Time Picker](https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Picker.SfTimePicker.html).

{% tabs %}

{% highlight xaml tabtitle="XAML" hl_lines="2" %}

<timePicker:SfTimePicker x:Name="timePicker"
                 TextDisplayMode="FadeAndShrink"/>

{% endhighlight %}

{% highlight c# tabtitle="C#" hl_lines="3" %}

SfTimePicker timePicker = new SfTimePicker()
{
    TextDisplayMode = PickerTextDisplayMode.FadeAndShrink
};

this.Content = timePicker;

{% endhighlight %}

{% endtabs %}

![Fade and Shrink Mode in .NET MAUI Time Picker.](images/text-display-mode/time-picker-fade-shrink-mode.png)