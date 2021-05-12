Key assemblies:
* GKCore - platform-independent common core of the program, providing all the main functionality
* GKComponents (2|3|U|X) - platform-specific set of common components shared between the main application assembly and plugins
* GEDKeeper<2|3|U|X> - platform-specific main assembly of the application
* [[plugins]] are currently only available for GKv2 implementation (based on WinForms)

[Platform-specific implementations](Implementations):
* [[GEDKeeper2]] (GKv2)
* [[GEDKeeper3]] (GKv3)
* [[GEDKeeperX]] (GKvX)
* [[GEDKeeperU]] (GKvU)

UI
* MVP
* [Passive View](https://martinfowler.com/eaaDev/PassiveScreen.html)

Considered UI frameworks
* [Eto.Forms](https://github.com/picoe/eto) - supports OS X, Linux, Windows
* [Xamarin](https://github.com/xamarin/xamarin.forms) - supports iOS, Android, Windows and macOS
* [Avalonia](https://github.com/AvaloniaUI/Avalonia) - supports Windows, Linux, macOS
* [XWT](https://github.com/mono/xwt) - supports Windows, Linux, macOS

***
* [[Development history]]