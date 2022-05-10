Key assemblies:
* GKCore - platform-independent common core of the program, providing all the main functionality
* GKComponents (2|3|X) - platform-specific set of common components shared between the main application assembly and plugins
* GEDKeeper<2|3|X> - platform-specific main assembly of the application
* [[plugins]] are currently only available for GKv2 implementation (based on WinForms)

[Platform-specific implementations](Implementations):
* [[GEDKeeper2]] (GKv2, WinForms)
* [[GEDKeeper3]] (GKv3, Eto.Forms)
* [[GEDKeeperX]] (GKvX, Xamarin)

UI Principles
* MVP
* [Passive View](https://martinfowler.com/eaaDev/PassiveScreen.html)

User Interface Implementations

* WinForms (versions are lower than 3.0)
* [EtoForms](https://github.com/picoe/Eto) (version 3.0 and higher)
* Xamarin (experimental version GKvX)

Supported Platforms

* MS Windows
* Linux
* OS X (since version 3.0 on the basis of EtoForms)

Considered UI frameworks
* [Eto.Forms](https://github.com/picoe/eto) - supports Windows, Linux, OS X
* [Xamarin](https://github.com/xamarin/xamarin.forms) - supports Windows, iOS, Android and macOS
* [Avalonia](https://github.com/AvaloniaUI/Avalonia) - supports Windows, Linux, macOS
* [XWT](https://github.com/mono/xwt) - supports Windows, Linux, macOS
* UWP - supports only Windows
* [Uno](https://github.com/unoplatform/uno) - supports Windows, iOS, macOS, Android and Linux

***
* [[Development history]]