---
layout: post
title: Events in .NET MAUI Accordion control | Syncfusion®
description: Learn about events support in Syncfusion® Toolkit for .NET MAUI Accordion control, its elements and more.
platform: maui-toolkit
control: SfAccordion
documentation: ug
--- 

# Accordion events in .NET MAUI Accordion

There are four built-in events in the Accordion control namely:

* `Expanding`
* `Expanded`
* `Collapsing`
* `Collapsed`

## Expanding event

The `Expanding` event will be triggered when the Accordion item is being expanded. It can cancel the expansion using `ExpandingAndCollapsingEventArgs`, which contains the following property:

* `Cancel`: Indicates that the expansion or collapse action should be cancelled.
* `Index`: Gets the index of the current expanding Accordion item.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="2" %}
<syncfusion:SfAccordion x:Name="accordion" 
                        Expanding="accordion_Expanding">
    <syncfusion:SfAccordion.Items>
        <syncfusion:AccordionItem>
            ...
            ...
        </syncfusion:AccordionItem>
    </syncfusion:SfAccordion.Items>
 </syncfusion:SfAccordion>
{% endhighlight %}

{% highlight c# tabtitle="MainPage.xaml.cs" %}
private void accordion_Expanding(object sender, Syncfusion.Maui.Toolkit.Accordion.ExpandingAndCollapsingEventArgs e)
{
    if (e.Index == 2)
    {
        e.Cancel = true;
    }
}
{% endhighlight %}
{% endtabs %}

## Expanded event

The `Expanded` event is triggered when an Accordion item is fully expanded. You can execute your own code when this event occurs.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="2" %}
<syncfusion:SfAccordion x:Name="accordion" 
                        Expanded="accordion_Expanded">
    <syncfusion:SfAccordion.Items>
        <syncfusion:AccordionItem>
            ...
            ...
        </syncfusion:AccordionItem>
    </syncfusion:SfAccordion.Items>
 </syncfusion:SfAccordion>
{% endhighlight %}

{% highlight c# tabtitle="MainPage.xaml.cs" %}
private void accordion_Expanded(object sender, Syncfusion.Maui.Toolkit.Accordion.ExpandedAndCollapsedEventArgs e)
{
    // Get the index of current accordion item
    int index = e.Index;
}
{% endhighlight %}
{% endtabs %}

## Collapsing event

The `Collapsing` event will be triggered when the Expander control is being collapsed. You can cancel the collapsing using `ExpandingAndCollapsingEventArgs`, which contains the following property:

* `Cancel`: Indicates that the expansion or collapse action should be cancelled.
* `Index`: Gets the index of the current collapsing Accordion item.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="2" %}
<syncfusion:SfAccordion x:Name="accordion" 
                        Collapsing="accordion_Collapsing">
    <syncfusion:SfAccordion.Items>
        <syncfusion:AccordionItem>
            ...
            ...
        </syncfusion:AccordionItem>
    </syncfusion:SfAccordion.Items>
 </syncfusion:SfAccordion>
{% endhighlight %}

{% highlight c# tabtitle="MainPage.xaml.cs" %}
private void accordion_Collapsing(object sender, Syncfusion.Maui.Toolkit.Accordion.ExpandingAndCollapsingEventArgs e)
{
    if (e.Index == 2)
    {
        e.Cancel = true;
    }
}
{% endhighlight %}
{% endtabs %}

## Collapsed event 

The `Collapsed` event is triggered when an Accordion item is collapsed. You can execute your own code when this event occurs.

{% tabs %}
{% highlight xaml tabtitle="MainPage.xaml" hl_lines="2" %}
<syncfusion:SfAccordion x:Name="accordion" 
                        Collapsed="accordion_Collapsed">
    <syncfusion:SfAccordion.Items>
        <syncfusion:AccordionItem>
            ...
            ...
        </syncfusion:AccordionItem>
    </syncfusion:SfAccordion.Items>
 </syncfusion:SfAccordion>
{% endhighlight %}

{% highlight c# tabtitle="MainPage.xaml.cs" %}
private void accordion_Collapsed(object sender, Syncfusion.Maui.Toolkit.Accordion.ExpandedAndCollapsedEventArgs e)
{
    // Get the index of current accordion item
    int index = e.Index;
}
{% endhighlight %}
{% endtabs %}