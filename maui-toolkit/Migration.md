---
layout: post
title: Switch from Syncfusion® .NET MAUI to Syncfusion® Toolkit for .NET MAUI
description: Describes the necessary changes to easily update the existing Syncfusion® .NET MAUI control to use the new toolkit with minimal code modifications.
platform: maui-toolkit
control: General
documentation: UG
---

# Migrate to Syncfusion<sup>®</sup> Toolkit for .NET MAUI

To ensure a smooth migration from **Syncfusion<sup>®</sup> .NET MAUI** to the **Syncfusion<sup>®</sup> Toolkit for .NET MAUI** controls, we have designed the Toolkit components to closely resemble those in Syncfusion<sup>®</sup> .NET MAUI. This approach minimizes the changes required during migration, with the primary difference being the use of toolkit-specific namespaces.
By preserving similar APIs and functionality, developers can easily update their existing projects to use the new toolkit with minimal code modifications. Refer to the table below for a detailed overview of the necessary changes:

## XAML Namespaces

<table>
<tr>
<th>Controls</th>
<th>Syncfusion<sup>®</sup> .NET MAUI Namespace</th>
<th>Syncfusion<sup>®</sup> Toolkit for .NET MAUI Namespace</th>
<th>Description</th>
</tr>
<tr>
  <td><a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Accordion.SfAccordion.html" aria-label="Go to Accordion">Accordion</a></td>
  <td>xmlns:Accordion="clr-namespace:Syncfusion.Maui.Accordion;assembly=Syncfusion.Maui.Expander"</td>
  <td>xmlns:Accordion="clr-namespace:Syncfusion.Maui.Toolkit.Accordion;assembly=Syncfusion.Maui.Toolkit"</td>
  <td>Defines the XAML namespace for <a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Accordion.SfAccordion.html" aria-label="Go to Accordion">Accordion</a> control.</td>
</tr>
<tr>
  <td><a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Buttons.SfButton.html" aria-label="Go to Button">Button</a></td>
  <td>xmlns: Button ="clr-namespace:Syncfusion.Maui.Buttons;assembly=Syncfusion.Maui.Buttons"</td>
  <td>xmlns:Button ="clr-namespace:Syncfusion.Maui.Toolkit.Buttons;assembly=Syncfusion.Maui.Toolkit"</td>
  <td>Defines the XAML namespace for <a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Buttons.SfButton.html" aria-label="Go to Button">Button</a> control.</td>
</tr>
<tr>
<td><a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Calendar.SfCalendar.html" aria-label="Go to Calendar">Calendar</a></td>
<td>xmlns: Calendar ="clr-namespace:Syncfusion.Maui.Calendar;assembly=Syncfusion.Maui.Calendar"</td>
<td>xmlns:Calendar="clr-namespace:Syncfusion.Maui.Toolkit.Calendar;assembly=Syncfusion.Maui.Toolkit"</td>
<td>Defines the XAML namespace for <a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Calendar.SfCalendar.html" aria-label="Go to Calendar">Calendar</a> control.</td>
</tr>
<tr>
<td><a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Cards.html" aria-label="Go to Cards">Cards</a></td>
<td>xmlns:Cards="clr-namespace:Syncfusion.Maui.Cards;assembly=Syncfusion.Maui.Cards"</td>
<td>xmlns:Cards="clr-namespace:Syncfusion.Maui.Toolkit.Cards;assembly=Syncfusion.Maui.Toolkit"</td>
<td>Defines the XAML namespace for <a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Cards.html" aria-label="Go to Cards">Cards</a> control.</td>
</tr>
<tr>
<td><a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Carousel.SfCarousel.html" aria-label="Go to Carousel">Carousel</a></td>
<td>xmlns: Carousel ="clr-namespace:Syncfusion.Maui.Carousel;assembly=Syncfusion.Maui.Carousel"</td>
<td>xmlns:Carousel="clr-namespace:Syncfusion.Maui.Toolkit.Carousel;assembly=Syncfusion.Maui.Toolkit"</td>
<td>Defines the XAML namespace for <a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Carousel.SfCarousel.html" aria-label="Go to Carousel">Carousel</a> control.</td>
</tr>
<tr>
<td><a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Charts.SfCartesianChart.html" aria-label="Go to Cartesian Chart">Cartesian Chart</a>, <a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Charts.SfCircularChart.html" aria-label="Go to Circular Chart">Circular Chart</a>, <a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Charts.SfFunnelChart.html" aria-label="Go to Funnel Chart">Funnel Chart</a>, <a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Charts.SfPolarChart.html" aria-label="Go to Polar Chart">Polar Chart</a>, and <a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Charts.SfPyramidChart.html" aria-label="Go to Pyramid Chart">Pyramid Chart</a></td>
<td>xmlns:chart="clr-namespace:Syncfusion.Maui.Charts;assembly=Syncfusion.Maui.Charts"</td>
<td>xmlns:chart="clr-namespace:Syncfusion.Maui.Toolkit.Charts;assembly=Syncfusion.Maui.Toolkit"</td>
<td>Defines the XAML namespace for <a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Charts.SfCartesianChart.html" aria-label="Go to Cartesian Chart">Cartesian Chart</a>, <a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Charts.SfCircularChart.html" aria-label="Go to Circular Chart">Circular Chart</a>, <a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Charts.SfFunnelChart.html" aria-label="Go to Funnel Chart">Funnel Chart</a>, <a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Charts.SfPolarChart.html" aria-label="Go to Polar Chart">Polar Chart</a>, and <a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Charts.SfPyramidChart.html" aria-label="Go to Pyramid Chart">Pyramid Chart</a> controls.</td>
</tr>
<tr>
<td><a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.ProgressBar.SfCircularProgressBar.html" aria-label="Go to Circular Progress Bar">Circular Progress Bar</a></td>
<td>xmlns:progressBar="clr-namespace:Syncfusion.Maui.ProgressBar;assembly=Syncfusion.Maui.ProgressBar"</td>
<td>xmlns:progressBar="clr-namespace:Syncfusion.Maui.Toolkit.ProgressBar;assembly=Syncfusion.Maui.Toolkit"</td>
<td>Defines the XAML namespace for <a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.ProgressBar.SfCircularProgressBar.html" aria-label="Go to Circular Progress Bar">Circular Progress Bar</a> control.</td>
</tr>
<tr>
<td><a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Chips.SfChip.html" aria-label="Go to Chip">Chip</a></td>
<td>xmlns:Chip="clr-namespace:Syncfusion.Maui.Core;assembly=Syncfusion.Maui.Core"</td>
<td>xmlns:Chip="clr-namespace:Syncfusion.Maui.Toolkit.Chips;assembly=Syncfusion.Maui.Toolkit"</td>
<td>Defines the XAML namespace for <a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Chips.SfChip.html" aria-label="Go to Chip">Chip</a> control.</td>
</tr>
<tr>
<td><a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.EffectsView.SfEffectsView.html" aria-label="Go to Effects View">Effects View</a></td>
<td>xmlns:effectsView="clr-namespace:Syncfusion.Maui.Core;assembly=Syncfusion.Maui.Core"</td>
<td>xmlns:effectsView="clr-namespace:Syncfusion.Maui.Toolkit.EffectsView;assembly=Syncfusion.Maui.Toolkit"</td>
<td>Defines the XAML namespace for <a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.EffectsView.SfEffectsView.html" aria-label="Go to Effects View">Effects View</a> control.</td>
</tr>
<tr>
  <td><a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Expander.SfExpander.html" aria-label="Go to Expander">Expander</a></td>
  <td>xmlns:Expander="clr-namespace:Syncfusion.Maui.Expander;assembly=Syncfusion.Maui.Expander"</td>
  <td>xmlns:Expander="clr-namespace:Syncfusion.Maui.Toolkit.Expander;assembly=Syncfusion.Maui.Toolkit"</td>
  <td>Defines the XAML namespace for <a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Expander.SfExpander.html" aria-label="Go to Expander">Expander</a> control.</td>
</tr>
<tr>
<td><a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.ProgressBar.SfLinearProgressBar.html" aria-label="Go to Linear Progress Bar">Linear Progress Bar</a></td>
<td>xmlns:progressBar="clr-namespace:Syncfusion.Maui.ProgressBar;assembly=Syncfusion.Maui.ProgressBar"</td>
<td>xmlns:progressBar="clr-namespace:Syncfusion.Maui.Toolkit.ProgressBar;assembly=Syncfusion.Maui.Toolkit"</td>
<td>Defines the XAML namespace for <a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.ProgressBar.SfLinearProgressBar.html" aria-label="Go to Linear Progress Bar">Linear Progress Bar</a> control.</td>
</tr>
<tr>
  <td><a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.NavigationDrawer.SfNavigationDrawer.html" aria-label="Go to Navigation Drawer">Navigation Drawer</a></td>
  <td>xmlns:navigationDrawer="clr-namespace:Syncfusion.Maui.NavigationDrawer;assembly=Syncfusion.Maui.NavigationDrawer"</td>
  <td>xmlns:navigationDrawer="clr-namespace:Syncfusion.Maui.Toolkit.NavigationDrawer;assembly=Syncfusion.Maui.Toolkit"</td>
  <td>Defines the XAML namespace for <a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.NavigationDrawer.SfNavigationDrawer.html" aria-label="Go to Navigation Drawer">Navigation Drawer</a> control.</td>
</tr>
<tr>
  <td><a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.NumericEntry.SfNumericEntry.html" aria-label="Go to Numeric Entry">Numeric Entry</a></td>
  <td>xmlns:numericEntry ="clr-namespace:Syncfusion.Maui.Inputs;assembly=Syncfusion.Maui.Inputs"</td>
  <td>xmlns:numericEntry="clr-namespace:Syncfusion.Maui.Toolkit.NumericEntry;assembly=Syncfusion.Maui.Toolkit"</td>
  <td>Defines the XAML namespace for <a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.NumericEntry.SfNumericEntry.html" aria-label="Go to Numeric Entry">Numeric Entry</a> control.</td>
</tr>
<tr>
  <td><a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.NumericUpDown.SfNumericUpDown.html" aria-label="Go to Numeric Up-Down">Numeric Up-Down</a></td>
  <td>xmlns:numericUpDown ="clr-namespace:Syncfusion.Maui.Inputs;assembly=Syncfusion.Maui.Inputs"</td>
  <td>xmlns:numericUpDown="clr-namespace:Syncfusion.Maui.Toolkit.NumericUpDown;assembly=Syncfusion.Maui.Toolkit"</td>
  <td>Defines the XAML namespace for <a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.NumericUpDown.SfNumericUpDown.html" aria-label="Go to Numeric Up-Down">Numeric Up-Down</a> control.</td>
</tr>
<tr>
  <td><a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Picker.SfPicker.html" aria-label="Go to Picker">Picker</a></td>
  <td>xmlns:Picker="clr-namespace:Syncfusion.Maui.Picker;assembly=Syncfusion.Maui.Picker"</td>
  <td>xmlns:Picker="clr-namespace:Syncfusion.Maui.Toolkit.Picker;assembly=Syncfusion.Maui.Toolkit"</td>
  <td>Defines the XAML namespace for <a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Picker.SfPicker.html" aria-label="Go to Picker">Picker</a> control.</td>
</tr>
<tr>
  <td><a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Popup.SfPopup.html" aria-label="Go to Popup">Popup</a></td>
  <td>xmlns:Popup="clr-namespace:Syncfusion.Maui.Popup;assembly=Syncfusion.Maui.Popup"</td>
  <td>xmlns:Popup="clr-namespace:Syncfusion.Maui.Toolkit.Popup;assembly=Syncfusion.Maui.Toolkit"</td>
  <td>Defines the XAML namespace for <a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Popup.SfPopup.html" aria-label="Go to Popup">Popup</a> control.</td>
</tr>
<tr>
  <td><a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.PullToRefresh.SfPullToRefresh.html" aria-label="Go to Pull-to-Refresh">Pull-to-Refresh</a></td>
  <td>xmlns:pullToRefreshControl="clr-namespace:Syncfusion.Maui.PullToRefresh;assembly=Syncfusion.Maui.PullToRefresh"</td>
  <td>xmlns:pullToRefreshControl="clr-namespace:Syncfusion.Maui.Toolkit.PullToRefresh;assembly=Syncfusion.Maui.Toolkit"</td>
  <td>Defines the XAML namespace for <a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.PullToRefresh.SfPullToRefresh.html" aria-label="Go to Pull-to-Refresh">Pull-to-Refresh</a> control.</td>
</tr>
<tr>
  <td><a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.SegmentedControl.SfSegmentedControl.html" aria-label="Go to Segmented Control">Segmented Control</a></td>
  <td>xmlns:segmentedControl="clr-namespace:Syncfusion.Maui.Buttons;assembly=Syncfusion.Maui.Buttons"</td>
  <td>xmlns:segmentedControl="clr-namespace:Syncfusion.Maui.Toolkit.SegmentedControl;assembly=Syncfusion.Maui.Toolkit"</td>
  <td>Defines the XAML namespace for <a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.SegmentedControl.SfSegmentedControl.html" aria-label="Go to Segmented Control">Segmented Control</a>.</td>
</tr>
<tr>
  <td><a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Shimmer.SfShimmer.html" aria-label="Go to Shimmer">Shimmer</a></td>
  <td>xmlns:Shimmer="clr-namespace:Syncfusion.Maui.Shimmer;assembly=Syncfusion.Maui.Core"</td>
  <td>xmlns:Shimmer="clr-namespace:Syncfusion.Maui.Toolkit.Shimmer;assembly=Syncfusion.Maui.Toolkit"</td>
  <td>Defines the XAML namespace for <a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Shimmer.SfShimmer.html" aria-label="Go to Shimmer">Shimmer</a> control.</td>
</tr>
<tr>
  <td>Sunburst Chart</td>
  <td>xmlns:sunburst="clr-namespace:Syncfusion.Maui.SunburstChart;assembly=Syncfusion.Maui.SunburstChart"</td>
  <td>xmlns:sunburst="clr-namespace:Syncfusion.Maui.Toolkit.SunburstChart;assembly=Syncfusion.Maui.Toolkit"</td>
  <td>Defines the XAML namespace for Sunburst Chart control.</td>
</tr>
<tr>
  <td><a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.TabView.SfTabView.html" aria-label="Go to Tab View">Tab View</a></td>
  <td>xmlns:tabView="clr-namespace:Syncfusion.Maui.TabView;assembly=Syncfusion.Maui.TabView"</td>
  <td>xmlns:tabView="clr-namespace:Syncfusion.Maui.Toolkit.TabView;assembly=Syncfusion.Maui.Toolkit"</td>
  <td>Defines the XAML namespace for <a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.TabView.SfTabView.html" aria-label="Go to Tab View">Tab View</a> control.</td>
</tr>
<tr>
  <td><a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.TextInputLayout.SfTextInputLayout.html" aria-label="Go to Text Input Layout">Text Input Layout</a></td>
  <td>xmlns:inputLayout="clr-namespace:Syncfusion.Maui.Core;assembly=Syncfusion.Maui.Core"</td>
  <td>xmlns:inputLayout="clr-namespace:Syncfusion.Maui.Toolkit.TextInputLayout;assembly=Syncfusion.Maui.Toolkit"</td>
  <td>Defines the XAML namespace for <a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.TextInputLayout.SfTextInputLayout.html" aria-label="Go to Text Input Layout">Text Input Layout</a> control.</td>
</tr>
</table>

## C# Namespaces

<table>
<tr>
<th>Controls</th>
<th>Syncfusion<sup>®</sup> .NET MAUI Namespace</th>
<th>Syncfusion<sup>®</sup> Toolkit for .NET MAUI Namespace</th>
<th>Description</th>
</tr>
<tr>
  <td><a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Buttons.SfButton.html" aria-label="Go to Button">Button</a></td>
  <td>Syncfusion.Maui.Buttons</td>
  <td>Syncfusion.Maui.Toolkit.Buttons</td>
  <td>Defines the namespace for <a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Buttons.SfButton.html" aria-label="Go to Button">Button</a> control.</td>
</tr>
<tr>
<td><a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Calendar.SfCalendar.html" aria-label="Go to Calendar">Calendar</a></td>
<td>Syncfusion.Maui.Calendar</td>
<td>Syncfusion.Maui.Toolkit.Calendar</td>
<td>Defines the namespace for <a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Calendar.SfCalendar.html" aria-label="Go to Calendar">Calendar</a> control.</td>
</tr>
<tr>
<td><a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Cards.html" aria-label="Go to Cards">Cards</a></td>
<td>Syncfusion.Maui.Cards</td>
<td>Syncfusion.Maui.Toolkit.Cards</td>
<td>Defines the namespace for <a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Cards.html" aria-label="Go to Cards">Cards</a> control.</td>
</tr>
<tr>
<td><a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Carousel.SfCarousel.html" aria-label="Go to Carousel">Carousel</a></td>
<td>Syncfusion.Maui.Carousel</td>
<td>Syncfusion.Maui.Toolkit.Carousel</td>
<td>Defines the namespace for <a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Carousel.SfCarousel.html" aria-label="Go to Carousel">Carousel</a> control.</td>
</tr>
<tr>
<td><a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Charts.SfCartesianChart.html" aria-label="Go to Cartesian Chart">Cartesian Chart</a>, <a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Charts.SfCircularChart.html" aria-label="Go to Circular Chart">Circular Chart</a>, <a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Charts.SfFunnelChart.html" aria-label="Go to Funnel Chart">Funnel Chart</a>, <a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Charts.SfPolarChart.html" aria-label="Go to Polar Chart">Polar Chart</a>, and <a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Charts.SfPyramidChart.html" aria-label="Go to Pyramid Chart">Pyramid Chart</a></td>
<td>Syncfusion.Maui.Charts</td>
<td>Syncfusion.Maui.Toolkit.Charts</td>
<td>Defines the namespace for <a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Charts.SfCartesianChart.html" aria-label="Go to Cartesian Chart">Cartesian Chart</a>, <a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Charts.SfCircularChart.html" aria-label="Go to Circular Chart">Circular Chart</a>, <a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Charts.SfFunnelChart.html" aria-label="Go to Funnel Chart">Funnel Chart</a>, <a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Charts.SfPolarChart.html" aria-label="Go to Polar Chart">Polar Chart</a>, and <a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Charts.SfPyramidChart.html" aria-label="Go to Pyramid Chart">Pyramid Chart</a> controls.</td>
</tr>
<tr>
<td><a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.ProgressBar.SfCircularProgressBar.html" aria-label="Go to Circular Progress Bar">Circular Progress Bar</a></td>
<td>Syncfusion.Maui.ProgressBar</td>
<td>Syncfusion.Maui.Toolkit.ProgressBar</td>
<td>Defines the namespace for <a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.ProgressBar.SfCircularProgressBar.html" aria-label="Go to Circular Progress Bar">Circular Progress Bar</a> control.</td>
</tr>
<tr>
<td><a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Chips.SfChip.html" aria-label="Go to Chip">Chip</a></td>
<td>Syncfusion.Maui.Core</td>
<td>Syncfusion.Maui.Toolkit.Chip</td>
<td>Defines the namespace for <a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Chips.SfChip.html" aria-label="Go to Chip">Chip</a> control.</td>
</tr>
<tr>
<td><a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.EffectsView.SfEffectsView.html" aria-label="Go to Effects View">Effects View</a></td>
<td>Syncfusion.Maui.Core</td>
<td>Syncfusion.Maui.Toolkit.EffectsView</td>
<td>Defines the namespace for <a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.EffectsView.SfEffectsView.html" aria-label="Go to Effects View">Effects View</a> control.</td>
</tr>
<tr>
<td><a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.ProgressBar.SfLinearProgressBar.html" aria-label="Go to Linear Progress Bar">Linear Progress Bar</a></td>
<td>Syncfusion.Maui.ProgressBar</td>
<td>Syncfusion.Maui.Toolkit.ProgressBar</td>
<td>Defines the namespace for <a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.ProgressBar.SfLinearProgressBar.html" aria-label="Go to Linear Progress Bar">Linear Progress Bar</a> control.</td>
</tr>
<tr>
  <td><a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.NavigationDrawer.SfNavigationDrawer.html" aria-label="Go to Navigation Drawer">Navigation Drawer</a></td>
  <td>Syncfusion.Maui.NavigationDrawer</td>
  <td>Syncfusion.Maui.Toolkit.NavigationDrawer</td>
  <td>Defines the namespace for <a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.NavigationDrawer.SfNavigationDrawer.html" aria-label="Go to Navigation Drawer">Navigation Drawer</a> control.</td>
</tr>
<tr>
  <td><a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.NumericEntry.SfNumericEntry.html" aria-label="Go to Numeric Entry">Numeric Entry</a></td>
  <td>Syncfusion.Maui.Inputs</td>
  <td>Syncfusion.Maui.Toolkit.NumericEntry</td>
  <td>Defines the namespace for <a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.NumericEntry.SfNumericEntry.html" aria-label="Go to Numeric Entry">Numeric Entry</a> control.</td>
</tr>
<tr>
  <td><a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.NumericUpDown.SfNumericUpDown.html" aria-label="Go to Numeric Up-Down">Numeric Up-Down</a></td>
  <td>Syncfusion.Maui.Inputs</td>
  <td>Syncfusion.Maui.Toolkit.NumericUpDown</td>
  <td>Defines the namespace for <a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.NumericUpDown.SfNumericUpDown.html" aria-label="Go to Numeric Up-Down">Numeric Up-Down</a> control.</td>
</tr>
<tr>
  <td><a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Picker.SfPicker.html" aria-label="Go to Picker">Picker</a></td>
  <td>Syncfusion.Maui.Picker</td>
  <td>Syncfusion.Maui.Toolkit.Picker</td>
  <td>Defines the namespace for <a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Picker.SfPicker.html" aria-label="Go to Picker">Picker</a> control.</td>
</tr>
<tr>
  <td><a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Popup.SfPopup.html" aria-label="Go to Popup">Popup</a></td>
  <td>Syncfusion.Maui.Popup</td>
  <td>Syncfusion.Maui.Toolkit.Popup</td>
  <td>Defines the namespace for <a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Popup.SfPopup.html" aria-label="Go to Popup">Popup</a> control.</td>
</tr>
<tr>
  <td><a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.PullToRefresh.SfPullToRefresh.html" aria-label="Go to Pull-to-Refresh">Pull-to-Refresh</a></td>
  <td>Syncfusion.Maui.PullToRefresh</td>
  <td>Syncfusion.Maui.Toolkit.PullToRefresh</td>
  <td>Defines the namespace for <a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.PullToRefresh.SfPullToRefresh.html" aria-label="Go to Pull-to-Refresh">Pull-to-Refresh</a> control.</td>
</tr>
<tr>
  <td><a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.SegmentedControl.SfSegmentedControl.html" aria-label="Go to Segmented Control">Segmented Control</a></td>
  <td>Syncfusion.Maui.Buttons</td>
  <td>Syncfusion.Maui.Toolkit.SegmentedControl</td>
  <td>Defines the namespace for <a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.SegmentedControl.SfSegmentedControl.html" aria-label="Go to Segmented Control">Segmented Control</a>.</td>
</tr>
<tr>
  <td><a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Shimmer.SfShimmer.html" aria-label="Go to Shimmer">Shimmer</a></td>
  <td>Syncfusion.Maui.Shimmer</td>
  <td>Syncfusion.Maui.Toolkit.Shimmer</td>
  <td>Defines the namespace for <a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Shimmer.SfShimmer.html" aria-label="Go to Shimmer">Shimmer</a> control.</td>
</tr>
<tr>
  <td>Sunburst Chart</td>
  <td>Syncfusion.Maui.SunburstChart</td>
  <td>Syncfusion.Maui.Toolkit.SunburstChart</td>
  <td>Defines the namespace for Sunburst Chart control.</td>
</tr>
<tr>
  <td><a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.TabView.SfTabView.html" aria-label="Go to Tab View">Tab View</a></td>
  <td>Syncfusion.Maui.TabView</td>
  <td>Syncfusion.Maui.Toolkit.TabView</td>
  <td>Defines the namespace for <a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.TabView.SfTabView.html" aria-label="Go to Tab View">Tab View</a> control.</td>
</tr>
<tr>
  <td><a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.TextInputLayout.SfTextInputLayout.html" aria-label="Go to Text Input Layout">Text Input Layout</a></td>
  <td>Syncfusion.Maui.Core</td>
  <td>Syncfusion.Maui.Toolkit.TextInputLayout</td>
  <td>Defines the namespace for <a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.TextInputLayout.SfTextInputLayout.html" aria-label="Go to Text Input Layout">Text Input Layout</a> control.</td>
</tr>
<tr>
  <td>Common</td>
  <td>Syncfusion.Maui.Core.Hosting</td>
  <td>Syncfusion.Maui.Toolkit.Hosting</td>
  <td>Provides functionality for configure your .NET MAUI application through the AppHostBuilder.</td>
</tr>
</table>

## C# Methods

<table>
<tr>
<th>Controls</th>
<th>Syncfusion<sup>®</sup> .NET MAUI</th>
<th>Syncfusion<sup>®</sup> Toolkit for .NET MAUI</th>
<th>Description</th>
</tr>
<tr>
  <td>Common</td>
  <td><a href="https://help.syncfusion.com/cr/maui/Syncfusion.Maui.Core.Hosting.AppHostBuilderExtensions.html#Syncfusion_Maui_Core_Hosting_AppHostBuilderExtensions_ConfigureSyncfusionCore_Microsoft_Maui_Hosting_MauiAppBuilder_" aria-label="Go to ConfigureSyncfusionCore()">ConfigureSyncfusionCore()</a></td>
  <td><a href="https://help.syncfusion.com/cr/maui-toolkit/Syncfusion.Maui.Toolkit.Hosting.AppHostBuilderExtensions.html#Syncfusion_Maui_Toolkit_Hosting_AppHostBuilderExtensions_ConfigureSyncfusionToolkit_Microsoft_Maui_Hosting_MauiAppBuilder_" aria-label="Go to ConfigureSyncfusionToolkit()">ConfigureSyncfusionToolkit()</a></td>
  <td>Configures the implemented handlers in <code>Syncfusion.Maui.Toolkit</code>.</td>
</tr>