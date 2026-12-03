---
layout: post
title: Events in .NET MAUI Chips | Syncfusion®
description: Learn about Events support in the Syncfusion® Toolkit .NET MAUI Chips control, its elements and more.
platform: maui-toolkit
control: Chips
documentation: ug
---

# Events in .NET MAUI Chips

## SelectionChanging event

The [SelectionChanging](https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Chips.SfChipGroup.html#Syncfusion_Maui_Toolkit_Chips_SfChipGroup_SelectionChanging) event is triggered before the Chip is selected. You can restrict a Chip from being selected, by canceling this event, by setting `Cancel` property in the event argument to true. The argument contains the following information,

 * [AddedItem] - Used to get the selected Chip from `Chip Group`.
 * [RemovedItem] - Used to get the previous selected or deselected Chip from `Chip Group`.
 * [Cancel] - Used to set the value indicating whether the selection should be canceled. 

## SelectionChanged event
The [SelectionChanged](https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Chips.SfChipGroup.html#Syncfusion_Maui_Toolkit_Chips_SfChipGroup_SelectionChanged) event triggered after a Chip is selected. The argument contains the following information,

 * [AddedItem] - Get the selected Chip from `Chip Group`.
 * [RemovedItem] - Get the previous selected or deselected Chip from `Chip Group`.

N>  Currently, [Choice](https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Chips.SfChipsType.html#Syncfusion_Maui_Toolkit_Chips_SfChipsType_Choice) and [Filter](https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Chips.SfChipsType.html#Syncfusion_Maui_Toolkit_Chips_SfChipsType_Filter) types are only supported for `SelectionChanging` and `SelectionChanged` events.

##  ChipClicked

The [ChipClicked](https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Chips.SfChipGroup.html#Syncfusion_Maui_Toolkit_Chips_SfChipGroup_ChipClicked) event is triggered when a Chip clicked in the [Chip Group]. The event argument is type of `EventArgs`.

## ItemRemoved event

The [ItemRemoved](https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Chips.SfChipGroup.html#Syncfusion_Maui_Toolkit_Chips_SfChipGroup_ItemRemoved) event is triggered after the Chip is removed from `Chip Group`. The argument contains the following information,

* [RemovedItem] - Get the removed Chip item from the `Chip Group`.

N> The [ItemRemoved] event is supported only in the `Input` type.

##  CloseButtonClicked

The `CloseButtonClicked` event is triggered when the closed Button is clicked. The event argument is type of `EventArgs`.

{% tabs %}
{% highlight xaml %}
    
<ChipControl:SfChip WidthRequest="100"
                    x:Name="chip"
                    CloseButtonClicked="SfChip_CloseButtonClicked"/>

{% endhighlight %}
{% highlight c# %}

SfChip chip = new SfChip();
chip.CloseButtonClicked+=chip_CloseButtonClicked;

{% endhighlight %}
{% endtabs %}

{% tabs %}
{% highlight c# %}
    
private async void SfChip_CloseButtonClicked(object sender, EventArgs e)
{
    await DisplayAlert("Message", "Chip CloseButton Clicked", "close");
}

{% endhighlight %}
{% endtabs %}


