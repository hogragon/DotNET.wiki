## WINFORM VS WPF
I tried Winform and WPF. Basically, the life cycle of the application is same for both. We still need to start with the main method and keep continue with initializing the UI components. The difference between Winform and WPF is Winform use C# (or supporting dotNet languages) code for creating UI components while WPF uses XAML to define the layout. With WPF, at the initializing component step, the framework will load the XAML (resource layout file, which is similar to the NIB file in iOS or the XML file in Android).

WPF has more advantages than Winform because the developer can do more programming with the graphic element on the Page ( or the form if you still miss Winform). WPF also support navigate between pages with built-in functions (which similar NavigationController in iOS)

Another thing is we can control the style of UI elements like the way we handle the CSS style in web development. That's easier than adjusting every control on the form like we did in Winform.

About data binding, I tried the XMLProvider inside the Grid and realized that we need to put those markup code before any UI components which will use those data for binding. I guess that happened because the compiler process line by line from top to the bottom, and it can not find the definition of data binding if we don't put that information before the component.

I think Microsoft wants to build the UI layout definition standard for every device which uses Window OS in the future. That's a good choice to avoid the fragment in the market and reduce a ton of work for developers.

## SOLID PRINCIPLE
## NAMING CONVENTION