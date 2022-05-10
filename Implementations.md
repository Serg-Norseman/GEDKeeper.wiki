# Overview

* Legacy (NET4.0 & WinForms based), "[[GEDKeeper2]]"
* Future cross-platform desktop (NET Standard & [Eto.Forms](https://github.com/picoe/eto) based), codenamed "[[GEDKeeper3]]", interface grinding stage
* Future mobile (NET Standard & [Xamarin](https://github.com/xamarin/xamarin.forms) based), codenamed "[[GEDKeeperX]]", initial experience

# Compatibility Matrix

| Implementation | Windows | Linux | Mac OS X |
| --- | --- | --- | --- |
| GEDKeeper2 | fully operational | fully operational | not supported |
| GEDKeeper3 | in process | in process | in process |
| GEDKeeperX | initial experiment | not supported | initial experiment |

# Implementations Detail

### GEDKeeper (GKv1)

last version 1.9.1, Delphi, VCL)

* 08.01.2009 - 31.05.2011, **finalized**
* 01.06.2011 - 20.07.2011, ported from Delphi to C#


### GEDKeeper2 (GKv2)

Development period: **05.08.2011 - present time**.

Specificity: C#, WinForms.
Status: **stable**.

UI framework: WinForms.


### GEDKeeper3 (GKv3)

Development period: **24.05.2017 - present time**.

Specificity: C#, [Eto.Forms](https://github.com/picoe/eto).
Status: **design and functional development**.

UI framework: [Eto.Forms](https://github.com/picoe/eto).


### GEDKeeperJ

(no releases, Java, Swing)
* 24.07.2017 - 23.09.2017, ported from C# to Java, **discarded**


### GEDKeeperX (GKvX)

Development period: **13.10.2018 - present time**.

Specificity: C#, [Xamarin](https://github.com/xamarin/xamarin.forms).
Status: **in developing**.

UI framework: [Xamarin](https://github.com/xamarin/xamarin.forms).


### GEDKeeperU (GKvU)

Development period: **05.11.2018 - 20.05.2021**.

Specificity: C#, UWP.
Status: **discarded**.

UI framework: UWP.

Reason: using the framework (UWP) targeting only one operating system (Windows) has no future for the project.


### GEDKeeperA (GKvA)

Development period: **19.05.2021 - 26.05.2021**.

Specificity: C#, [Avalonia](https://github.com/AvaloniaUI/Avalonia).
Status: **discarded**.

UI framework: Avalonia.

Reason: multiple problems with UI elements. Fully covered by the functionality of Eto.Forms in the absence of the same problems.

Details:
1. No editable ComboBox - hard required, blocked problem;
2. No spacing for grid cells - minor problem;
3. No options for disable minimize/resize buttons in dialogs - minor problem;
4. No masked text box - blocked problem;
5. An obscure and complex way to implement graphics drawing components using pure framework means without diving into specific platform-specific renders.


***
* [[Development history]]