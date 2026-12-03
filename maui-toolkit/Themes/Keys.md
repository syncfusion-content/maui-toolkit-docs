---
layout: post
title: About Keys for Syncfusion® Controls | Syncfusion®
description: Explore key mappings for Syncfusion® controls in the documentation, detailing UI element interactions for enhanced user experience.
platform: maui-toolkit
control: General
documentation: UG
---

# Keys of Syncfusion<sup>®</sup> controls

This page lists the keys for each control and the element to which it is mapped for all the controls.

## Bottom sheet

<table>
    <tr>
        <th>Theme Dictionary <br/> <br/> </th>        
        <th>Keys <br/> <br/> </th>
        <th> Description <br/> <br/> </th>
    </tr>

    <tr>
        <td rowspan="3">
          SfBottomSheetStyles  <br/> <br/>
        </td>
		<td> SfBottomSheetTheme <br/> <br/>
        </td>
        <td>    
            By merging this key in application resources, you can customize the appearance of bottom sheet without merging common theme resource and control style resource dictionaries.
			
{% highlight xaml %}

<Application xmlns:syncTheme="clr-namespace:Syncfusion.Maui.Toolkit.Themes;assembly=Syncfusion.Maui.Toolkit"
             ...>
 <Application.Resources>
    <ResourceDictionary>
        <ResourceDictionary.MergedDictionaries>
            <syncTheme:SyncfusionThemeResourceDictionary />
            <ResourceDictionary>
                <x:String x:Key="SfBottomSheetTheme">CommonTheme</x:String>
                <Color x:Key="SfBottomSheetBackground">AliceBlue</Color>
                <Color x:Key="SfBottomSheetGrabberBackground">Black</Color>
            </ResourceDictionary>
        </ResourceDictionary.MergedDictionaries>
    </ResourceDictionary>
 </Application.Resources>
 </Application>

{% endhighlight %}
            <br/>
            <br/>
        </td>
        </tr>
     <tr>
        <td>SfBottomSheetBackground<br/><br/></td>
        <td>The background color of the bottom sheet<br/><br/></td>
    </tr>
     <tr>
        <td>SfBottomSheetGrabberBackground<br/><br/></td>
        <td>The background color of the grabber<br/><br/></td>
    </tr>
   
 </table>

## Cartesian chart

<table>
    <tr>
        <th>Theme Dictionary <br/> <br/> </th>        
        <th>Keys <br/> <br/> </th>
        <th> Description <br/> <br/> </th>
    </tr>

    <tr>
        <td rowspan="16">
            SfCartesianChartStyles  <br/> <br/>
        </td>
		<td> SfCartesianChartTheme <br/> <br/>
        </td>
        <td>    
            By merging this key in application resources, you can customize the appearance of Cartesian chart without merging common theme resource and control style resource dictionaries.
			
{% highlight xaml %}

<Application xmlns:syncTheme="clr-namespace:Syncfusion.Maui.Toolkit.Themes;assembly=Syncfusion.Maui.Toolkit"
             ...>
 <Application.Resources>
    <ResourceDictionary>
        <ResourceDictionary.MergedDictionaries>
            <syncTheme:SyncfusionThemeResourceDictionary />
            <ResourceDictionary>
                <x:String x:Key="SfCartesianChartTheme">CommonTheme</x:String>
                <Color x:Key="SfCartesianChartBackground">AliceBlue</Color>
                <Color x:Key="SfCartesianChartMajorGridLineStroke">Black</Color>
            </ResourceDictionary>
        </ResourceDictionary.MergedDictionaries>
    </ResourceDictionary>
 </Application.Resources>
 </Application>

{% endhighlight %}
            <br/>
            <br/>
        </td>
        </tr>
     <tr>
        <td>SfCartesianChartBackground<br/><br/></td>
        <td>Background color of the cartesian chart<br/><br/></td>
    </tr>
    <tr>
        <td>SfCartesianChartMajorGridLineStroke<br/><br/></td>
        <td>Stoke of the axis major grid line.<br/><br/></td>
    </tr>
    <tr>
        <td>SfCartesianChartMinorGridLineStroke<br/><br/></td>
        <td>Stoke of the axis minor grid line.<br/><br/></td>
    </tr>
    <tr>
        <td>SfCartesianChartMajorTickLineStroke<br/><br/></td>
        <td>Stoke of the axis major tick line.<br/><br/></td>
    </tr>
    <tr>
        <td>SfCartesianChartMinorTickLineStroke<br/><br/></td>
        <td>Stoke of the axis minor tick line.<br/><br/></td>
    </tr>
    <tr>
        <td>SfCartesianChartAxisLineStroke<br/><br/></td>
        <td>Stoke of the axis line.<br/><br/></td>
    </tr>
    <tr>
        <td>SfCartesianChartAxisTitleTextColor<br/><br/></td>
        <td>Color of the axis title.<br/><br/></td>
    </tr>
    <tr>
        <td>SfCartesianChartAxisTitleBackground<br/><br/></td>
        <td>Background color of the axis title.<br/><br/></td>
    </tr>
    <tr>
        <td>SfCartesianChartAxisTitleStroke<br/><br/></td>
        <td>Stoke of the axis title<br/><br/></td>
    </tr>
    <tr>
        <td>SfCartesianChartAxisTitleTextFontSize<br/><br/></td>
        <td>Font size of the axis title text.<br/><br/></td>
    </tr>
    <tr>
        <td>SfCartesianChartDataPointSelectionBrush<br/><br/></td>
        <td>Color of the selected segment of the series.<br/><br/></td>
    </tr>
    <tr>
        <td>SfCartesianChartSeriesSelectionBrush<br/><br/></td>
        <td>Color of the selected series.<br/><br/></td>
    </tr>
    <tr>
        <td>SfCartesianChartTooltipBackground<br/><br/></td>
        <td>Background of the tooltip<br/><br/></td>
    </tr>
    <tr>
        <td>SfCartesianChartTooltipTextColor<br/><br/></td>
        <td>Text color of the tooltip<br/><br/></td>
    </tr>
    <tr>
        <td>SfCartesianChartTooltipTextFontSize<br/><br/></td>
        <td>Font size of the tooltip<br/><br/></td>
    </tr>   
 </table>

## Chips

<table>
    <tr>
        <th>Theme Dictionary<br/>
            <br/></th>        
        <th>
          Keys
            <br/>
            <br/>
        </th>
        <th>
            Description
            <br/>
            <br/>
        </th>
    </tr>

    <tr>
        <td rowspan="32">
            SfChipStyles 
            <br/>
            <br/>
        </td>
		<td>
           SfChipTheme 
            <br/>
            <br/>
        </td>
        <td>    
            By merging this key in application resources, you can customize the appearance of chips without merging common theme resource and control style resource dictionaries.
			
{% highlight xaml %}

<Application xmlns:syncTheme="clr-namespace:Syncfusion.Maui.Toolkit.Themes;assembly=Syncfusion.Maui.Toolkit"
             ...>
 <Application.Resources>
    <ResourceDictionary>
        <ResourceDictionary.MergedDictionaries>
            <syncTheme:SyncfusionThemeResourceDictionary />
            <ResourceDictionary>
                <x:String x:Key="SfChipTheme">CommonTheme</x:String>
                <Color x:Key="SfChipNormalBackground">Purple</Color>
                <Color x:Key="SfChipNormalTextColor">YellowGreen</Color>
            </ResourceDictionary>
        </ResourceDictionary.MergedDictionaries>
    </ResourceDictionary>
 </Application.Resources>
 </Application>

{% endhighlight %}
            <br/>
            <br/>
        </td>
        </tr>
    <tr>
        <td>
            SfChipNormalStrokeThickness
            <br/>
            <br/>
        </td>
        <td>
            StrokeThickness of the chips.
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfChipNormalFontSize
            <br/>
            <br/>
        </td>
        <td>
            FontSize of the chips.
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfChipNormalCornerRadius
            <br/>
            <br/>
        </td>
        <td>
            CornerRadius of the chips.
            <br/>
            <br/>
        </td>
    </tr>
        <tr>
        <td>
            SfChipNormalBackground 
            <br/>
            <br/>
        </td>
        <td>
            Color of the chips Background.
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfChipNormalTextColor  
            <br/>
            <br/>
        </td>
        <td>
            Color of the chip TextColor.
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfChipNormalClearButtonIconColor  
            <br/>
            <br/>
        </td>
        <td>
            Color of the clear button icon.
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfChipNormalStroke 
            <br/>
            <br/>
        </td>
        <td>
            Color of the chips stroke.
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfChipNormalSelectionIndicatorColor
            <br/>
            <br/>
        </td>
        <td>
            Color of the chips selection indicator.
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfChipDisabledBackground
            <br/>
            <br/>
        </td>
        <td>
            Color of the chips background in disabled state.
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfChipDisabledTextColor
            <br/>
            <br/>
        </td>
        <td>
            Color of the chips text in disabled state.
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfChipDisabledClearButtonIconColor
            <br/>
            <br/>
        </td>
        <td>
            Color of the clear button icon in disabled state.
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfChipDisabledStroke
            <br/>
            <br/>
        </td>
        <td>
            Color of the chips stroke in disabled state.
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfChipDisabledSelectionIndicatorColor
            <br/>
            <br/>
        </td>
        <td>
            Color of the chips selection indicator in disabled state.
            <br/>
            <br/>
        </td>
    </tr>
        <tr>
        <td>
           SfChipGroupTheme 
            <br/>
            <br/>
        </td>
        <td>    
            By merging this key in application resources, you can customize the appearance of chip group without merging common theme resource and control style resource dictionaries.
			
{% highlight xaml %}

<Application xmlns:syncTheme="clr-namespace:Syncfusion.Maui.Toolkit.Themes;assembly=Syncfusion.Maui.Toolkit"
             ...>
 <Application.Resources>
    <ResourceDictionary>
        <ResourceDictionary.MergedDictionaries>
            <syncTheme:SyncfusionThemeResourceDictionary />
            <ResourceDictionary>
                <x:String x:Key="SfChipGroupTheme">CommonTheme</x:String>
                <Color x:Key="SfChipGroupNormalSelectionBackground">Purple</Color>
                <Color x:Key="SfChipGroupNormalSelectedTextColor">YellowGreen</Color>
            </ResourceDictionary>
        </ResourceDictionary.MergedDictionaries>
    </ResourceDictionary>
 </Application.Resources>
 </Application>

{% endhighlight %}
            <br/>
            <br/>
        </td>
        </tr>
    <tr>
        <td>
            SfChipGroupNormalStrokeThickness
            <br/>
            <br/>
        </td>
        <td>
            StrokeThickness of the chip group.
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfChipGroupNormalCornerRadius
            <br/>
            <br/>
        </td>
        <td>
            CornerRadius of the chip group.
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfChipGroupNormalSelectedTextColor  
            <br/>
            <br/>
        </td>
        <td>
            Color of the chip group selected text in normal state.
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfChipGroupNormalClearButtonIconColor
            <br/>
            <br/>
        </td>
        <td>
            Color of the clear button icon.
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfChipGroupNormalBackground  
            <br/>
            <br/>
        </td>
        <td>
            Color of the chip group background.
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfChipGroupNormalTextColor
            <br/>
            <br/>
        </td>
        <td>
            Color of the chip group text.
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfChipGroupNormalStroke  
            <br/>
            <br/>
        </td>
        <td>
            Color of the chip group stroke in normal state.
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfChipGroupNormalSelectionBackground
            <br/>
            <br/>
        </td>
        <td>
            Color of the chip group selection background.
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfChipGroupNormalSelectionIndicatorColor
            <br/>
            <br/>
        </td>
        <td>
            Color of the chip group selection indicator.
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfChipGroupPressedStroke  
            <br/>
            <br/>
        </td>
        <td>
            Color of the chip group stroke in pressed state.
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfChipGroupDisabledBackground  
            <br/>
            <br/>
        </td>
        <td>
            Color of the chip group background in disabled state.
            <br/>
            <br/>
        </td>
    </tr>
      <tr>
        <td>
            SfChipGroupDisabledTextColor
            <br/>
            <br/>
        </td>
        <td>
            Color of the chip group text in disabled state.
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfChipGroupDisabledStroke
            <br/>
            <br/>
        </td>
        <td>
            Color of the chip group stroke in disabled state.
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfChipGroupSelectedDisabledBackground
            <br/>
            <br/>
        </td>
        <td>
            Color of the chip group selected background in disabled state.
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfChipGroupSelectedDisabledTextColor
            <br/>
            <br/>
        </td>
        <td>
            Color of the chip group selected text in disabled state.
            <br/>
            <br/>
        </td>
    </tr>
     <tr>
        <td>
            SfChipGroupDisabledSelectionIndicatorColor
            <br/>
            <br/>
        </td>
        <td>
            Color of the chip group selection indicator in disabled state.
            <br/>
            <br/>
        </td>
    </tr>
</table>

## Circular chart
 <table>
     <tr>
         <th>Theme Dictionary <br/> <br/> </th>        
         <th>Keys <br/> <br/> </th>
         <th> Description <br/> <br/> </th>
     </tr>
     <tr>
         <td rowspan="6">
             SfCircularChartStyles  <br/> <br/>
         </td>
         <td> SfCircularChartTheme <br/> <br/>
         </td>
         <td>    
             By merging this key in application resources, you can customize the appearance of circular chart without merging common theme resource and control style resource dictionaries.
             
 {% highlight xaml %}
 <Application xmlns:syncTheme="clr-namespace:Syncfusion.Maui.Toolkit.Themes;assembly=Syncfusion.Maui.Toolkit"
              ...>
  <Application.Resources>
     <ResourceDictionary>
         <ResourceDictionary.MergedDictionaries>
             <syncTheme:SyncfusionThemeResourceDictionary />
             <ResourceDictionary>
                 <x:String x:Key="SfCircularChartTheme">CommonTheme</x:String>
                 <Color x:Key="SfCircularChartBackground">LightYellow</Color>
                 <Color x:Key="SfCircularChartTooltipBackground">Gray</Color>
             </ResourceDictionary>
         </ResourceDictionary.MergedDictionaries>
     </ResourceDictionary>
  </Application.Resources>
  </Application>
 {% endhighlight %}
             <br/>
             <br/>
         </td>
         </tr>
     <tr>
        <td>SfCircularChartBackground<br/><br/></td>
        <td>Background of the circular chart<br/><br/></td>
    </tr>
    <tr>
        <td>SfCircularChartSelectionBrush<br/><br/></td>
        <td>Color of the selected segment of the series.<br/><br/></td>
    </tr>
    <tr>
        <td>SfCircularChartTooltipBackground<br/><br/></td>
        <td>Background of the tooltip<br/><br/></td>
    </tr>
    <tr>
        <td>SfCircularChartTooltipTextColor<br/><br/></td>
        <td>Text color of the tooltip<br/><br/></td>
    </tr>
    <tr>
        <td>SfCircularChartTooltipTextFontSize<br/><br/></td>
        <td>Font size of tooltip text<br/><br/></td>
    </tr>
  </table>  

## Effects view

<table>
    <tr>
        <th>Theme Dictionary<br/>
            <br/></th>        
        <th>
          Keys
            <br/>
            <br/>
        </th>
        <th>
            Description
            <br/>
            <br/>
        </th>
    </tr>

    <tr>
        <td rowspan="5">
            SfEffectsViewStyles 
            <br/>
            <br/>
        </td>
		<td>
           SfEffectsViewTheme 
            <br/>
            <br/>
        </td>
        <td>    
            By merging this key in application resources, you can customize the appearance of effects view without merging common theme resource and control style resource dictionaries.
			
{% highlight xaml %}

<Application xmlns:syncTheme="clr-namespace:Syncfusion.Maui.Toolkit.Themes;assembly=Syncfusion.Maui.Toolkit"
             ...>
 <Application.Resources>
    <ResourceDictionary>
        <ResourceDictionary.MergedDictionaries>
            <syncTheme:SyncfusionThemeResourceDictionary />
            <ResourceDictionary>
                <x:String x:Key="SfEffectsViewTheme">CommonTheme</x:String>
                <Color x:Key="SfEffectsViewRippleBackground">Yellow</Color>
                <Color x:Key="SfEffectsViewHighlightBackground">Red</Color>
            </ResourceDictionary>
        </ResourceDictionary.MergedDictionaries>
    </ResourceDictionary>
 </Application.Resources>
 </Application>

{% endhighlight %}
            <br/>
            <br/>
        </td>
        </tr>
        <tr>
        <td>
            SfEffectsViewRippleBackground  
            <br/>
            <br/>
        </td>
        <td>
            Color of the effects view ripple background.
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfEffectsViewSelectionBackground  
            <br/>
            <br/>
        </td>
        <td>
            Color of the effects view selection background
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfEffectsViewHighlightBackground  
            <br/>
            <br/>
        </td>
        <td>
            Color of the effects view highlight background.
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfEffectsViewRippleAnimationDuration  
            <br/>
            <br/>
        </td>
        <td>
            Duration of the effects view ripple animation.
            <br/>
            <br/>
        </td>
    </tr>
    </table>

## Funnel chart

<table>
     <tr>
         <th>Theme Dictionary <br/> <br/> </th>         
         <th>Keys <br/> <br/> </th>
         <th> Description <br/> <br/> </th>
     </tr>
     <tr>
         <td rowspan="6">
             SfFunnelStyles  <br/> <br/>
         </td>
         <td> SfFunnelChartTheme <br/> <br/>
         </td>
         <td>    
             By merging this key in application resources, you can customize the appearance of funnel chart without merging common theme resource and control style resource dictionaries.
             
 {% highlight xaml %}
 <Application xmlns:syncTheme="clr-namespace:Syncfusion.Maui.Toolkit.Themes;assembly=Syncfusion.Maui.Toolkit"
              ...>
  <Application.Resources>
     <ResourceDictionary>
         <ResourceDictionary.MergedDictionaries>
             <syncTheme:SyncfusionThemeResourceDictionary />
             <ResourceDictionary>
                 <x:String x:Key="SfFunnelChartTheme">CommonTheme</x:String>
                 <Color x:Key="SfFunnelChartBackground">LightYellow</Color>
                 <Color x:Key="SfFunnelChartTooltipBackground">Gray</Color>
             </ResourceDictionary>
         </ResourceDictionary.MergedDictionaries>
     </ResourceDictionary>
  </Application.Resources>
  </Application>
 {% endhighlight %}
             <br/>
             <br/>
         </td>
         </tr>
    <tr>
        <td>SfFunnelChartBackground<br/><br/></td>
        <td>Background of the funnel chart<br/><br/></td>
    </tr>
    <tr>
        <td>SfFunnelChartSelectionBrush<br/><br/></td>
        <td>Color of the selected segment.<br/><br/></td>
    </tr>
    <tr>
        <td>SfFunnelChartTooltipBackground<br/><br/></td>
        <td>Background of the tooltip<br/><br/></td>
    </tr>
    <tr>
        <td>SfFunnelChartTooltipTextColor<br/><br/></td>
        <td>Text color of the tooltip<br/><br/></td>
    </tr>
    <tr>
        <td>SfFunnelChartTooltipTextFontSize<br/><br/></td>
        <td>Font size of the tooltip text<br/><br/></td>
    </tr>
  </table>

## Navigation drawer

<table>
    <tr>
        <th>Theme Dictionary<br/>
            <br/></th>        
        <th>
          Keys
            <br/>
            <br/>
        </th>
        <th>
            Description
            <br/>
            <br/>
        </th>
    </tr>

    <tr>
        <td rowspan="3">
            SfNavigationDrawerStyles 
            <br/>
            <br/>
        </td>
		<td>
           SfNavigationDrawerTheme 
            <br/>
            <br/>
        </td>
        <td>    
            By merging this key in application resources, you can customize the appearance of navigation drawer without merging common theme resource and control style resource dictionaries.
			
{% highlight xaml %}

<Application xmlns:syncTheme="clr-namespace:Syncfusion.Maui.Toolkit.Themes;assembly=Syncfusion.Maui.Toolkit"
             ...>
 <Application.Resources>
    <ResourceDictionary>
        <ResourceDictionary.MergedDictionaries>
            <syncTheme:SyncfusionThemeResourceDictionary />
            <ResourceDictionary>
                <x:String x:Key="SfNavigationDrawerTheme">CommonTheme</x:String>
                <Color x:Key="SfNavigationDrawerContentBackground">Yellow</Color>
                <Color x:Key="SfNavigationDrawerGreyLayoutBackground">Red</Color>
            </ResourceDictionary>
        </ResourceDictionary.MergedDictionaries>
    </ResourceDictionary>
 </Application.Resources>
 </Application>

{% endhighlight %}
            <br/>
            <br/>
        </td>
        </tr>
        <tr>
        <td>
            SfNavigationDrawerContentBackground  
            <br/>
            <br/>
        </td>
        <td>
            Color of the navigation drawer background.
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfNavigationDrawerGreyLayoutBackground 
            <br/>
            <br/>
        </td>
        <td>
            Color of the navigation drawer layout background.
            <br/>
            <br/>
        </td>
    </tr>
    </table>

## OTP input

<table>
    <tr>
        <th>Theme Dictionary<br/>
            <br/></th>        
        <th>
          Keys
            <br/>
            <br/>
        </th>
        <th>
            Description
            <br/>
            <br/>
        </th>
    </tr>

    <tr>
        <td rowspan="15">
            SfOtpInputStyles 
            <br/>
            <br/>
        </td>
		<td>
           SfOtpInputTheme 
            <br/>
            <br/>
        </td>
        <td>    
            By merging this key in application resources, you can customize the appearance of OTP input without merging common theme resource and control style resource dictionaries.
			
{% highlight xaml %}

<Application xmlns:syncTheme="clr-namespace:Syncfusion.Maui.Toolkit.Themes;assembly=Syncfusion.Maui.Toolkit"
             ...>
 <Application.Resources>
    <ResourceDictionary>
        <ResourceDictionary.MergedDictionaries>
            <syncTheme:SyncfusionThemeResourceDictionary />
            <ResourceDictionary>
                <x:String x:Key="SfOtpInputTheme">CommonTheme</x:String>
                <Color x:Key="SfOtpInputTextColor">Yellow</Color>
                <Color x:Key="SfOtpInputFilledBackground">Red</Color>
            </ResourceDictionary>
        </ResourceDictionary.MergedDictionaries>
    </ResourceDictionary>
 </Application.Resources>
 </Application>

{% endhighlight %}
            <br/>
            <br/>
        </td>
        </tr>
        <tr>
        <td>
            SfOtpInputTextColor  
            <br/>
            <br/>
        </td>
        <td>
            Text color of the OTP Input.
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfOtpInputFilledBackground 
            <br/>
            <br/>
        </td>
        <td>
            The background color of the OTP Input on filled state.
            <br/>
            <br/>
        </td>
    </tr>

   <tr>
        <td> SfOtpInputBorderDefault <br/><br/></td>
        <td>Border color of the OTP Input.<br/><br/>
        </td>
    </tr>

    <tr>
        <td> SfOtpInputPlaceholderColor <br/><br/></td>
        <td> Placeholder color of the OTP Input.<br/><br/>
        </td>
    </tr>

    <tr>
        <td> SfOtpInputSuccessStroke <br/><br/></td>
        <td>Border color when OTP Input is successfully validated.<br/><br/>
        </td>
    </tr>

    <tr>
        <td> SfOtpInputWarningStroke <br/><br/></td>
        <td> Border color when there's a warning state in OTP Input.<br/><br/>
        </td>
    </tr>

    <tr>
        <td> SfOtpInputErrorStroke <br/><br/></td>
        <td> Border color when there's an error state in OTP Input.<br/><br/>
        </td>
    </tr>

    <tr>
        <td> SfOtpInputDefaultBackground <br/><br/></td>
        <td> Default background color of the OTP Input.<br/><br/>
        </td>
    </tr>

    <tr>
        <td> SfOtpInputHoveredBackground <br/><br/></td>
        <td> Background color when hovered over OTP Input.<br/><br/>
        </td>
    </tr>

    <tr>
        <td> SfOtpInputBorderHovered <br/><br/></td>
        <td> Border color when hovered over OTP Input.<br/><br/>
        </td>
    </tr>

    <tr>
        <td> SfOtpInputBorderPressed <br/><br/></td>
        <td> Border color when OTP Input is pressed.<br/><br/>
        </td>
    </tr>

    <tr>
        <td> SfOtpInputBorderDisabled <br/><br/></td>
        <td> Border color when OTP Input is disabled.<br/><br/>
        </td>
    </tr>

    <tr>
        <td> SfOtpInputBackgroundDisabled <br/><br/></td>
        <td> Background color when OTP Input is disabled.<br/><br/>
        </td>
    </tr>
    
    <tr>
        <td> SfOtpInputDisabledTextColor <br/><br/></td>
        <td> Text color when OTP Input is disabled.<br/><br/>
        </td>
    </tr>

    </table>

## Popup

<table>
    <tr>
        <th>Theme Dictionary<br/>
            <br/></th>        
        <th>
          Keys
            <br/>
            <br/>
        </th>
        <th>
            Description
            <br/>
            <br/>
        </th>
    </tr>

    <tr>
        <td rowspan="23">
            SfPopupStyles  
            <br/>
            <br/>
        </td>
        <td>
           SfPopupTheme 
            <br/>
            <br/>
        </td>
        <td>    
            By merging this key in application resources, you can customize the appearance of popup without merging common theme resource and control style resource dictionaries.
			
{% highlight xaml %}

<Application xmlns:syncTheme="clr-namespace:Syncfusion.Maui.Toolkit.Themes;assembly=Syncfusion.Maui.Toolkit"
             ...>
 <Application.Resources>
    <ResourceDictionary>
        <ResourceDictionary.MergedDictionaries>
            <syncTheme:SyncfusionThemeResourceDictionary />
            <ResourceDictionary>
                <x:String x:Key="SfPopupTheme">CommonTheme</x:String>
                <Color x:Key="SfPopupNormalHeaderTextColor">Black</Color>
                <Color x:Key="SfPopupHoverFooterButtonBackground">Gray</Color>
            </ResourceDictionary>
        </ResourceDictionary.MergedDictionaries>
    </ResourceDictionary>
 </Application.Resources>

....

</Application>

{% endhighlight %}
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td> SfPopupHoverFooterButtonBackground <br/><br/></td>
        <td> Hover Background color of the SfPopup Footer button.<br/><br/></td>
    </tr>
    <tr>
        <td> SfPopupFooterButtonRippleBackground <br/><br/></td>
        <td> Ripple Background Color of the Sfpopup Footer button.<br/><br/></td>
    </tr>
    <tr>
        <td> SfPopupNormalHeaderBackground <br/><br/></td>
        <td> Background color of the SfPopup Header.<br/><br/></td>
    </tr>
    <tr>
        <td> SfPopupNormalHeaderTextColor <br/><br/></td>
        <td> Text color of the SfPopup Header.<br/><br/></td>
    </tr>
    <tr>
        <td> SfPopupNormalMessageBackground <br/><br/></td>
        <td> Background color of the SfPopup Message.<br/><br/></td>
    </tr>
    <tr>
        <td> SfPopupNormalMessageTextColor <br/><br/></td>
        <td> Text color of the SfPopup Message.<br/><br/></td>
    </tr>
    <tr>
        <td> SfPopupNormalFooterBackground <br/><br/></td>
        <td> Background color of the SfPopup Footer.<br/><br/></td>
    </tr>
    <tr>
        <td> SfPopupNormalAcceptButtonBackground <br/><br/></td>
        <td> Background color of the SfPopup AcceptButton.<br/><br/></td>
    </tr>
    <tr>
        <td> SfPopupNormalAcceptButtonTextColor <br/><br/></td>
        <td> Text color of the SfPopup AcceptButton.<br/><br/></td>
    </tr>
    <tr>
        <td> SfPopupNormalDeclineButtonBackground <br/><br/></td>
        <td> Background color of the SfPopup DeclineButton.<br/><br/></td>
    </tr>
    <tr>
        <td> SfPopupNormalDeclineButtonTextColor <br/><br/></td>
        <td> Text color of the SfPopup DeclineButton.<br/><br/></td>
    </tr>
    <tr>
        <td> SfPopupNormalStroke <br/><br/></td>
        <td> Stroke color of the SfPopup.<br/><br/></td>
    </tr>
    <tr>
        <td> SfPopupNormalHeaderFontSize <br/><br/></td>
        <td> Font Size of the SfPopup Header.<br/><br/></td>
    </tr>
    <tr>
        <td> SfPopupNormalMessageFontSize <br/><br/></td>
        <td> Font Size of the SfPopup Message.<br/><br/></td>
    </tr>
    <tr>
        <td> SfPopupNormalFooterFontSize <br/><br/></td>
        <td> Font Size of the SfPopup Footer.<br/><br/></td>
    </tr>
    <tr>
        <td> SfPopupNormalStrokeThickness <br/><br/></td>
        <td> Stroke Thickness of the SfPopup.<br/><br/></td>
    </tr>
    <tr>
        <td> SfPopupNormalOverlayBackground <br/><br/></td>
        <td> Background color of the SfPopup Overlay.<br/><br/></td>
    </tr>
    <tr>
        <td> SfPopupHoverCloseButtonIconBackground <br/><br/></td>
        <td> Hover Background color of the SfPopup CloseButtonIcon.<br/><br/></td>
    </tr>
    <tr>
        <td> SfPopupPressedCloseButtonIconBackground <br/><br/></td>
        <td> Pressed Background color of the SfPopup CloseButtonIcon.<br/><br/></td>
    </tr>
    <tr>
        <td> SfPopupNormalCloseButtonIconStroke <br/><br/></td>
        <td> Stroke color of the SfPopup CloseButtonIcon.<br/><br/></td>
    </tr>
    <tr>
        <td> SfPopupNormalBackground <br/><br/></td>
        <td> Background color of the SfPopup.<br/><br/></td>
    </tr>
    <tr>
        <td> SfPopupNormalCloseButtonIconStrokeThickness <br/><br/></td>
        <td> Stroke Thickness of the SfPopup CloseButtonIcon.<br/><br/></td>
    </tr>
</table>

## Pull-to-refresh

<table>
    <tr>
        <th>Theme Dictionary<br/>
            <br/></th>        
        <th>
          Keys
            <br/>
            <br/>
        </th>
        <th>
            Description
            <br/>
            <br/>
        </th>
    </tr>

    <tr>
        <td rowspan="4">
            SfPullToRefreshStyles  
            <br/>
            <br/>
        </td>
        <td>
           SfPullToRefreshTheme 
            <br/>
            <br/>
        </td>
        <td>    
            By merging this key in application resources, you can customize the appearance of pull-to-refresh without merging common theme resource and control style resource dictionaries.
			
{% highlight xaml %}

<Application xmlns:syncTheme="clr-namespace:Syncfusion.Maui.Toolkit.Themes;assembly=Syncfusion.Maui.Toolkit"
             ...>
 <Application.Resources>
    <ResourceDictionary>
        <ResourceDictionary.MergedDictionaries>
            <syncTheme:SyncfusionThemeResourceDictionary />
            <ResourceDictionary>
                <x:String x:Key="SfPullToRefreshTheme">CommonTheme</x:String>
                <Color x:Key="SfPullToRefreshProgressBackground">Black</Color>
                <Color x:Key="SfPullToRefreshProgressColor">White</Color>
            </ResourceDictionary>
        </ResourceDictionary.MergedDictionaries>
    </ResourceDictionary>
 </Application.Resources>

....

</Application>

{% endhighlight %}
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td> SfPullToRefreshProgressBackground <br/><br/></td>
        <td> Background color of the progress circle view.<br/><br/></td>
    </tr>
    <tr>
        <td> SfPullToRefreshProgressColor <br/><br/></td>
        <td> Color of the progress indicator.<br/><br/></td>
    </tr>
    <tr>
        <td> SfPullToRefreshProgressThickness <br/><br/></td>
        <td> Thickness of the progress indicator.<br/><br/></td>
    </tr>
</table>

## Pyramid chart
  <table>
      <tr>
          <th>Theme Dictionary <br/> <br/> </th>        
          <th>Keys <br/> <br/> </th>
          <th> Description <br/> <br/> </th>
      </tr>
      <tr>
          <td rowspan="6">
              SfPyramidChartStyles  <br/> <br/>
          </td>
          <td> SfPyramidChartTheme <br/> <br/>
          </td>
          <td>    
              By merging this key in application resources, you can customize the appearance of pyramid chart without merging common theme resource and control style resource dictionaries.
              
  {% highlight xaml %}
  <Application xmlns:syncTheme="clr-namespace:Syncfusion.Maui.Toolkit.Themes;assembly=Syncfusion.Maui.Toolkit"
               ...>
   <Application.Resources>
      <ResourceDictionary>
          <ResourceDictionary.MergedDictionaries>
              <syncTheme:SyncfusionThemeResourceDictionary />
              <ResourceDictionary>
                  <x:String x:Key="SfPyramidChartTheme">CommonTheme</x:String>
                  <Color x:Key="SfPyramidChartBackground">LightYellow</Color>
                  <Color x:Key="SfPyramidChartTooltipBackgrounds">Gray</Color>
              </ResourceDictionary>
          </ResourceDictionary.MergedDictionaries>
      </ResourceDictionary>
   </Application.Resources>
   </Application>
  {% endhighlight %}
              <br/>
              <br/>
          </td>
          </tr>
    <tr>
        <td>SfPyramidChartBackground<br/><br/></td>
        <td>Background color of the pyramid chart<br/><br/></td>
    </tr>
    <tr>
        <td>SfPyramidChartSelectionBrush<br/><br/></td>
        <td>Color of the selected segment of the series.<br/><br/></td>
    </tr>
    <tr>
        <td>SfPyramidChartTooltipBackgrounds<br/><br/></td>
        <td>Background of the tooltip<br/><br/></td>
    </tr>
    <tr>
        <td>SfPyramidChartTooltipTextColor<br/><br/></td>
        <td>Text color of the tooltip<br/><br/></td>
    </tr>
    <tr>
        <td>SfPyramidChartTooltipTextFontSize<br/><br/></td>
        <td>Font size of the tooltip text<br/><br/></td>
    </tr>
   </table>

## Segmented control

<table>
    <tr>
        <th>Theme Dictionary<br/>
            <br/></th>        
        <th>
          Keys
            <br/>
            <br/>
        </th>
        <th>
            Description
            <br/>
            <br/>
        </th>
    </tr>

    <tr>
        <td rowspan="16">
            SfSegmentedControlStyles
            <br/>
            <br/>
        </td>
		<td>
           SfSegmentedControlTheme 
            <br/>
            <br/>
        </td>
        <td>    
            By merging this key in application resources, you can customize the appearance of segmented control without merging common theme resource and control style resource dictionaries.
			
{% highlight xaml %}

<Application xmlns:syncTheme="clr-namespace:Syncfusion.Maui.Toolkit.Themes;assembly=Syncfusion.Maui.Toolkit"
             ...>
 <Application.Resources>
    <ResourceDictionary>
        <ResourceDictionary.MergedDictionaries>
            <syncTheme:SyncfusionThemeResourceDictionary />
            <ResourceDictionary>
                <x:String x:Key="SfSegmentedControlTheme">CommonTheme</x:String>
                <Color x:Key="SfSegmentedControlNormalStroke">Red</Color>
                <Color x:Key="SfSegmentedControlNormalBackground">Green</Color>
            </ResourceDictionary>
        </ResourceDictionary.MergedDictionaries>
    </ResourceDictionary>
 </Application.Resources>

....

</Application>

{% endhighlight %}
            <br/>
            <br/>
        </td>
	</tr>
    
    <tr>
    <td>
            SfSegmentedControlNormalStroke    
            <br/>
            <br/>
        </td>
        <td>
            Color of border in the segmented control.
            <br/>
            <br/>
        </td>
    </tr>

    <tr>
    <td>
            SfSegmentedControlNormalTextColor     
            <br/>
            <br/>
        </td>
        <td>
            Color of text in the segmented control.
            <br/>
            <br/>
        </td>
    </tr>

	<tr>
    <td>
            SfSegmentedControlNormalBackground      
            <br/>
            <br/>
        </td>
        <td>
            Background color of the segmented control.
            <br/>
            <br/>
        </td>
    </tr>

	<tr>
    <td>
            SfSegmentedControlDisabledSegmentBackground       
            <br/>
            <br/>
        </td>
        <td>
            Background Color of segment when it is disabled. 
            <br/>
            <br/>
        </td>
    </tr>

	<tr>
    <td>
            SfSegmentedControlDisabledSegmentTextColor        
            <br/>
            <br/>
        </td>
        <td>
            Color of segment item text when it is disabled.  
            <br/>
            <br/>
        </td>
    </tr>

	<tr>
    <td>
            SfSegmentedControlSelectionBackground         
            <br/>
            <br/>
        </td>
        <td>
            Background color of segment when it is selected.   
            <br/>
            <br/>
        </td>
    </tr>

	<tr>
    <td>
            SfSegmentedControlSelectionTextColor          
            <br/>
            <br/>
        </td>
        <td>
            Color of segmented items text when it is selected. 
            <br/>
            <br/>
        </td>
    </tr>

	<tr>
    <td>
            SfSegmentedControlSelectionStroke           
            <br/>
            <br/>
        </td>
        <td>
            Color of segmented item border when it is selected.   
            <br/>
            <br/>
        </td>
    </tr>

	<tr>
    <td>
            SfSegmentedControlHoveredBackground            
            <br/>
            <br/>
        </td>
        <td>
            Background color of segment when it is hovered.   
            <br/>
            <br/>
        </td>
    </tr>

	<tr>
    <td>
            SfSegmentedControlKeyboardFocusStroke             
            <br/>
            <br/>
        </td>
        <td>
            Segmented controls border color when it is focused using the keyboard navigation keys.
            <br/>
            <br/>
        </td>
    </tr>

	<tr>
    <td>
            SfSegmentedControlNormalStrokeThickness              
            <br/>
            <br/>
        </td>
        <td>
            Thickness of the border stroke in the segmented control.    
            <br/>
            <br/>
        </td>
    </tr>

	<tr>
    <td>
            SfSegmentedControlNormalCornerRadius               
            <br/>
            <br/>
        </td>
        <td>
            Corner radius of the segmented control.     
            <br/>
            <br/>
        </td>
    </tr>

	<tr>
    <td>
            SfSegmentedControlNormalSegmentCornerRadius                
            <br/>
            <br/>
        </td>
        <td>
            Corner radius of segment in the segmented control.      
            <br/>
            <br/>
        </td>
    </tr>

	<tr>
    <td>
            SfSegmentedControlNormalFontSize                 
            <br/>
            <br/>
        </td>
        <td>
            Font size of the segment item in the segmented control.   
            <br/>
            <br/>
        </td>
    </tr>

	<tr>
    <td>
            SfSegmentedControlBorderSelectionStrokeThickness                  
            <br/>
            <br/>
        </td>
        <td>
            Thickness of the border stroke in the segmented control, when it is selected.     
            <br/>
            <br/>
        </td>
    </tr>
</table>

## Shimmer

<table>
    <tr>
        <th>Theme Dictionary<br/>
            <br/></th>        
        <th>
          Keys
            <br/>
            <br/>
        </th>
        <th>
            Description
            <br/>
            <br/>
        </th>
    </tr>
    <tr>
        <td rowspan="14">
            SfShimmerStyles  
            <br/>
            <br/>
        </td>
		<td>
           SfShimmerTheme 
            <br/>
            <br/>
        </td>
        <td>    
            By merging this key in application resources, you can customize the appearance of shimmer without merging common theme resource and control style resource dictionaries.

{% highlight xaml %}

<Application xmlns:syncTheme="clr-namespace:Syncfusion.Maui.Toolkit.Themes;assembly=Syncfusion.Maui.Toolkit"
             ...>
 <Application.Resources>
    <ResourceDictionary>
        <ResourceDictionary.MergedDictionaries>
            <syncTheme:SyncfusionThemeResourceDictionary />
            <ResourceDictionary>
                <x:String x:Key="SfShimmerTheme">CommonTheme</x:String>
                <Color x:Key="SfShimmerFillColor">Pink</Color>
                <Color x:Key="SfShimmerWaveColor">Purple</Color>
            </ResourceDictionary>
        </ResourceDictionary.MergedDictionaries>
    </ResourceDictionary>
 </Application.Resources>

....

</Application>

{% endhighlight %}
            <br/>
            <br/>
        </td>
        <tr>
        <td>
            SfShimmerFillColor  
            <br/>
            <br/>
        </td>
        <td>
            Fill color of the shimmer.
            <br/>
            <br/>
        </td>
    </tr>
	</tr>
    <tr>
        <td>
            SfShimmerWaveColor 
            <br/>
            <br/>
        </td>
        <td>
            Wave color of the shimmer.
        <br/>
        <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfShimmerNormalBackground  
            <br/>
            <br/>
        </td> 
        <td>
            Background color of the shimmer.
            <br/>
            <br/>
        </td>
    </tr>
</table>

## Sunburst chart

 <table>
    <tr>
        <th>Theme Dictionary<br/>
            <br/></th>        
        <th>
          Keys
            <br/>
            <br/>
        </th>
        <th>
            Description
            <br/>
            <br/>
        </th>
    </tr>
     <tr>
         <td rowspan="7">
             SfSunburstChartStyles  
             <br/> 
             <br/>
         </td>
         <td> 
            SfSunburstChartTheme 
             <br/> 
             <br/>
         </td>
         <td>    
             By merging this key in application resources, you can customize the appearance of sunburst chart without merging common theme resource and control style resource dictionaries.
             
{% highlight xaml %}

 <Application xmlns:syncTheme="clr-namespace:Syncfusion.Maui.Toolkit.Themes;assembly=Syncfusion.Maui.Toolkit"
              ...>
  <Application.Resources>
     <ResourceDictionary>
         <ResourceDictionary.MergedDictionaries>
             <syncTheme:SyncfusionThemeResourceDictionary />
             <ResourceDictionary>
                 <x:String x:Key="SfSunburstChartTheme">CommonTheme</x:String>
                 <Color x:Key="SfSunburstChartBackground">LightGreen</Color>
                 <Color x:Key="SfSunburstChartTooltipBackground">LightYellow</Color>
             </ResourceDictionary>
         </ResourceDictionary.MergedDictionaries>
     </ResourceDictionary>
  </Application.Resources>
  
  ....

  </Application>

 {% endhighlight %}
             <br/>
             <br/>
         </td>
         </tr>
    <tr>
        <td>
           SfSunburstChartBackground
            <br/>
            <br/>
        </td>
        <td>
           Background color of the sunburst chart
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
           SfSunburstChartTooltipBackground
            <br/>
            <br/>
        </td>
        <td>
           Background of the tooltip
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
           SfSunburstChartTooltipTextColor
            <br/>
            <br/>
        </td>
        <td>
           Text color of the tooltip
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
           SfSunburstChartTooltipTextFontSize
            <br/>
            <br/>
        </td>
        <td>
           Font size of the tooltip text
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
           SfSunburstChartLegendTextColor
            <br/>
            <br/>
        </td>
        <td>
           Text color of the legend
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
           SfSunburstChartLegendFontSize
            <br/>
            <br/>
        </td>
        <td>
           Font size of the legend
            <br/>
            <br/>
        </td>
    </tr>    
</table>

## Tab view

<table>
    <tr>
        <th>Theme Dictionary<br/>
            <br/></th>        
        <th>
          Keys
            <br/>
            <br/>
        </th>
        <th>
            Description
            <br/>
            <br/>
        </th>
    </tr>

    <tr>
        <td rowspan="42">
            SfTabViewStyles 
            <br/>
            <br/>
        </td>
		<td>
           SfTabViewTheme 
            <br/>
            <br/>
        </td>
        <td>    
            By merging this key in application resources, you can customize the appearance of tab view without merging common theme resource and control style resource dictionaries.
			
{% highlight xaml %}

<Application xmlns:syncTheme="clr-namespace:Syncfusion.Maui.Toolkit.Themes;assembly=Syncfusion.Maui.Toolkit"
             ...>
 <Application.Resources>
    <ResourceDictionary>
        <ResourceDictionary.MergedDictionaries>
            <syncTheme:SyncfusionThemeResourceDictionary />
            <ResourceDictionary>
                <x:String x:Key="SfTabViewTheme">CommonTheme</x:String>
                <Color x:Key="SfTabViewActiveMouseHoveredIndicatorBackground">DarkBlue</Color>
                <Color x:Key="SfTabViewNormalTabBarBackground">Gold</Color>
            </ResourceDictionary>
        </ResourceDictionary.MergedDictionaries>
    </ResourceDictionary>
 </Application.Resources>
 </Application>

{% endhighlight %}
            <br/>
            <br/>
        </td>
        </tr>
    <tr>
        <td>
            SfTabViewDisabledTextColor  
            <br/>
            <br/>
        </td>
        <td>
            Color of the tab view text in disabled state.
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
		<td>
			SfTabViewActiveDisabledBackground  
			<br/>
			<br/>
		</td>
		<td>
			Background color of the active tab view when disabled.
			<br/>
			<br/>
		</td>
	</tr>
	<tr>
        <td>
            SfTabViewActiveIndicatorBackground  
            <br/>
            <br/>
        </td>
        <td>
            BackgroundColor of the active indicator in a tab view.
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfTabViewActiveMouseHoveredIndicatorBackground  
            <br/>
            <br/>
        </td>
        <td>
            BackgroundColor of the active indicator in a tab view when hovered.
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfTabViewActiveDisabledIndicatorBackground  
            <br/>
            <br/>
        </td>
        <td>
            BackgroundColor of the active indicator in a tab view when disabled. 
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfTabViewNormalTextColor 
            <br/>
            <br/>
        </td>
        <td>
            Color of the tab view text.
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfTabViewActiveNormalBackground  
            <br/>
            <br/>
        </td>
        <td>
            BackgroundColor of the active tab view. 
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfTabViewInActiveNormalTextColor 
            <br/>
            <br/>
        </td>
        <td>
            TextColor of the inactive tab view. 
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfTabViewActivePressedBackground  
            <br/>
            <br/>
        </td>
        <td>
            BackgroundColor of the active tab view in pressed state.
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfTabViewInActiveTextColor
            <br/>
            <br/>
        </td>
        <td>
            TextColor of the inactive tab view.
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfTabViewInActivePressedBackground
            <br/>
            <br/>
        </td>
        <td>
            BackgroundColor of the inactive tab view in pressed state.
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfTabViewActiveTextColor
            <br/>
            <br/>
        </td>
        <td>
            TextColor of the active tab view. 
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfTabViewInActiveNormalBackground 
            <br/>
            <br/>
        </td>
        <td>
            BackgroundColor of the inactive tab view.
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfTabViewSelectedTextColor
            <br/>
            <br/>
        </td>
        <td>
            TextColor of the selected tab view.
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfTabViewInActiveDisabledBackground
            <br/>
            <br/>
        </td>
        <td>
            BackgroundColor of the inactive tab view in disabled state.
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfTabViewInActiveHoveredBackground
            <br/>
            <br/>
        </td>
        <td>
            BackgroundColor of the inactive tab view in hover state.
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfTabViewNormalFilledTextColor
            <br/>
            <br/>
        </td>
        <td>
            Color of the filled tab view text.
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfTabViewActiveFilledNormalBackground
            <br/>
            <br/>
        </td>
        <td>
            Color of the active fill tab view background.
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfTabViewActiveHoveredFilledTextColor
            <br/>
            <br/>
        </td>
        <td>
            Color of the active hovered fill tab view text.
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfTabViewActiveHoveredBackground 
            <br/>
            <br/>
        </td>
        <td>
            BackgroundColor of the active tab view in hover state.
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfTabViewInActiveHoveredFilledTextColor 
            <br/>
            <br/>
        </td>
        <td>
            TextColor of the inactive tab view in hover state.
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfTabViewInActiveHoveredFilledBackground 
            <br/>
            <br/>
        </td>
        <td>
            BackgroundColor of the inactive fill tab view in hover state.
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfTabViewActivePressedFilledTextColor 
            <br/>
            <br/>
        </td>
        <td>
            TextColor of the active filled tab view in pressed state.
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfTabViewActivePressedFilledBackground
            <br/>
            <br/>
        </td>
        <td>
            BackgroundColor of the active filled tab view in pressed state.
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfTabViewInActivePressedFilledTextColor
            <br/>
            <br/>
        </td>
        <td>
            TextColor of the inactive filled tab view in pressed state.
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfTabViewInActivePressedFilledBackground
            <br/>
            <br/>
        </td>
        <td>
            BackgroundColor of the inactive filled tab view in pressed state.
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfTabViewActiveFocusedFilledTextColor
            <br/>
            <br/>
        </td>
        <td>
            TextColor of the active filled tab view in focus state.
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfTabViewActiveFocusedFilledBackground
            <br/>
            <br/>
        </td>
        <td>
            BackgroundColor of the active filled tab view in focus state.
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfTabViewSelectedFilledTextColor
            <br/>
            <br/>
        </td>
        <td>
            TextColor of the selected filled tab view.
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfTabViewSelectedFilledBackground
            <br/>
            <br/>
        </td>
        <td>
            BackgroundColor of the selected filled tab view.
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfTabViewDisabledFilledTextColor
            <br/>
            <br/>
        </td>
        <td>
            TextColor of the disabled filled tab view.
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
		<td>
			SfTabViewActiveHoveredFilledBackground  
			<br/>
			<br/>
		</td>
		<td>
			Background color of the active filled tab view in hover state.
			<br/>
			<br/>
		</td>
	</tr>
	<tr>
		<td>
			SfTabViewDisabledTabBarBackground  
			<br/>
			<br/>
		</td>
		<td>
			Background color of the tab view tab bar when disabled.
			<br/>
			<br/>
		</td>
	</tr>
	<tr>
		<td>
			SfTabViewInActiveFocusedBackground  
			<br/>
			<br/>
		</td>
		<td>
			Background color of the inactive tab view in focus state.
			<br/>
			<br/>
		</td>
	</tr>
	<tr>
		<td>
			SfTabViewNormalFontSize  
			<br/>
			<br/>
		</td>
		<td>
			Font size of the text in the tab view when in normal state.
			<br/>
			<br/>
		</td>
	</tr>
	<tr>
		<td>
			SfTabViewNormalTabBarBackground  
			<br/>
			<br/>
		</td>
		<td>
			Background color of the tab view tab bar in normal state.
			<br/>
			<br/>
		</td>
	</tr>
	<tr>
		<td>
			SfTabViewScrollButtonBackground  
			<br/>
			<br/>
		</td>
		<td>
			Background color of the tab view scroll button.
			<br/>
			<br/>
		</td>
	</tr>
	<tr>
		<td>
			SfTabViewScrollButtonDisabledIconColor  
			<br/>
			<br/>
		</td>
		<td>
			Icon color of the tab view scroll button when disabled.
			<br/>
			<br/>
		</td>
	</tr>
	<tr>
		<td>
			SfTabViewScrollButtonIconColor  
			<br/>
			<br/>
		</td>
		<td>
			Icon color of the tab view scroll button.
			<br/>
			<br/>
		</td>
	</tr>
	<tr>
		<td>
			SfTabViewInActiveNormalTextColor  
			<br/>
			<br/>
		</td>
		<td>
			Text color of the inactive tab view in normal state.
			<br/>
			<br/>
		</td>
	</tr>
	<tr>
        <td>
            SfTabViewDisabledFilledBackground
            <br/>
            <br/>
        </td>
        <td>
            BackgroundColor of the disabled filled tab view.
            <br/>
            <br/>
        </td>
    </tr>
</table>

## Text input layout

<table>
    <tr>
        <th>Theme Dictionary<br/> 
            <br/></th>        
        <th>
          Keys
            <br/>
            <br/>
        </th>
        <th>
            Description
            <br/>
            <br/>
        </th>
    </tr>

    <tr>
        <td rowspan="11">
            SfTextInputLayoutStyles 
            <br/>
            <br/>
        </td>
		<td>
           SfTextInputLayoutTheme 
            <br/>
            <br/>
        </td>
        <td>    
            By merging this key in application resources, you can customize the appearance of text input layout without merging common theme resource and control style resource dictionaries.
			
{% highlight xaml %}

<Application xmlns:syncTheme="clr-namespace:Syncfusion.Maui.Toolkit.Themes;assembly=Syncfusion.Maui.Toolkit"
             ...>
 <Application.Resources>
    <ResourceDictionary>
        <ResourceDictionary.MergedDictionaries>
            <syncTheme:SyncfusionThemeResourceDictionary />
            <ResourceDictionary>
                <x:String x:Key="SfTextInputLayoutTheme">CommonTheme</x:String>
                <Color x:Key="SfTextInputLayoutStroke">Yellow</Color>
                <Color x:Key="SfTextInputLayoutContainerBackground">Pink</Color>
            </ResourceDictionary>
        </ResourceDictionary.MergedDictionaries>
    </ResourceDictionary>
 </Application.Resources>
 </Application>

{% endhighlight %}
            <br/>
            <br/>
        </td>
        </tr>
    <tr>
        <td>
            SfTextInputLayoutNormalContainerBackground  
            <br/>
            <br/>
        </td>
        <td>
            Color of the text input layout background in normal state.
            <br/>
            <br/>
        </td>
    </tr>
        <tr>
        <td>
            SfTextInputLayoutStroke  
            <br/>
            <br/>
        </td>
        <td>
            Color of the text input layout stroke.
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfTextInputLayoutMouseHoveredContainerBackground
            <br/>
            <br/>
        </td>
        <td>
            Color of the text input layout background text in hover state.
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfTextInputLayoutContainerBackground  
            <br/>
            <br/>
        </td>
        <td>
            Color of the text input layout background.
            <br/>
            <br/>
        </td>
    </tr>
     <tr>
        <td>
            SfTextInputLayoutHoveredStroke
            <br/>
            <br/>
        </td>
        <td>
            Color of the text input layout stroke in hover state.
            <br/>
            <br/>
        </td>
    </tr>
      <tr>
        <td>
            SfTextInputLayoutFocusedContainerBackground
            <br/>
            <br/>
        </td>
        <td>
            Color of the text input layout background in focused state.
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfTextInputLayoutCommonStroke 
            <br/>
            <br/>
        </td>
        <td>
            Color of the text input layout common stroke.
            <br/>
            <br/>
        </td>
    </tr>
    <tr>
        <td>
            SfTextInputLayoutDisabledContainerBackground
            <br/>
            <br/>
        </td>
        <td>
            Color of the text input layout background in disabled state.
            <br/>
            <br/>
        </td>
    </tr>
     <tr>
        <td>
            SfTextInputLayoutDisabledStroke
            <br/>
            <br/>
        </td>
        <td>
            Color of the text input layout stroke in disabled state.
            <br/>
            <br/>
        </td>
    </tr>
     <tr>
        <td>
            SfTextInputLayoutErrorStroke
            <br/>
            <br/>
        </td>
        <td>
            Color of the text input layout error stroke.
            <br/>
            <br/>
        </td>
    </tr>
</table> 