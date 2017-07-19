# Main directions/themes
1.	Basis, technology and cross-platform.
2.	Multi-format
3.	Tests of the existing implementation.
4.	Design and attractiveness, convenience.
5.	Plugins.
6.	Advanced visualization.
7.	Data, detail for research. Databases and search.
8.	Statistics, charts and processing.
9.	Localization and internationalization.
10.	Advanced data export.
11.	Multimedia.

## 1. Basis and cross-platform
In the direction of porting, I was invested very much forces. Because the most important thing is to ensure a stable course for development for a very long distance. In order to be independent of one platform (OS) and have the freedom to develop the program on any other, which is more convenient and in which it is better to deal with the main hobby.

I considered several options. Avalonia, Xwt, Eto. The first one did not suit me by the fact that there is a binding to XAML, which I do not like and which strictly binds developers to specific capabilities. At any time, if circumstances force you to search for migration paths, an interface that is not encoded in the code but is described and interpreted from xml will create a huge number of problems.

Xwt was created by developers who developed on the basis of Gtk and their structure of components (widgets), as well as a set of primitives for drawing is very strange to those who started on Windows. This is a huge adjustment of the interface code and a one-way road.

I chose Eto and spent at least a month and a half refactoring and breaking the program into two parts: the kernel and the application (UI), and then another month and a half to port the application to Eto. The porting is complete, but the framework is fairly raw, with a lot of flaws in the most unpleasant places. In the end, even if you completely bring to the mind the application port - it still can not be offered to users. Simply indecent. And you either need to take an active part in the developement of Eto, or look for another way. The first choice is difficult, because The development goes on the mailstones of the main maintainer and even potentially solved problems apparently do not fall into the nearest version. In addition, in recent months the development of the framework has been very slow, with large gaps. Perhaps this choice was a mistake.

To expect the development of mainstream technologies, WinForms / WPF / Xamarin.Forms is pointless in my opinion. First, MS is now not interested to desktop applications - it has been tearing for many years on mobile and server platforms, so Xamarin and .NET CORE will for many years be in the foreground and expect that there will be a cross-platform dotnet UI framework on Win / Linux / Mac from MS is a silly occupation, it will be a long wait.
And secondly, even if MS hands reach this topic - 100% that it will be another new solution, regardless of the current available alternatives. It is doubtful that this will be the finalization of WinForms / WPF. The first tightly tied to GDI & WinAPI, the second on DirectX.

Recently I spent five evenings on an experimental attempt to port to Java (only GKCommon assembly). Despite the knowledge of the features of such porting (I have already done this for two other programs), preliminary work has been done poorly. Before GKCommon began to be ported, only cases of using unsigned types (not everywhere) were eliminated, but ref / out arguments were not eliminated, cases of multiple links to stream types, instances of using specific dotnet techniques, instances of using third-party libraries, etc. were not eliminated. Despite the fact that for five evenings the GKCommon assembly was ported to 60-70%, the process had to be interrupted, because the code began to turn into spaghetti. And the discrepancies with GKCore began, which would create a lot of problems in the future.

Regardless of the decision - to switch to Java or not, the following will be done for the future development of projects. GKCommon and GKCore assemblies are now merged. Also, CLSCompliant mode is included everywhere, which in soft form forces to use the most common solutions for the types of variables (requires the exclusion of unsigned types and some interfaces). In the near future, refactoring will begin to destroy the ref / out arguments. Reading / writing files must be concentrated in several key classes in order to facilitate the manageability of such code.

## 2. The direction of multiformat.
This assumes in my presentation the following. I believe that the set of entities and structures of the standard GEDCOM is the most perfect for storing genealogical data. Therefore, I want to turn the GEDCOM namespace into my program into a future SDK of program that will cover all of its functions in its entirety, and also serve as the main data container (in-memory). I want to get a real SDK on the output. But read and write GEDCOM, as well as any other formats in the future - to design as a set of providers that will load data into a unified container. For all this, I need a huge refactoring of the program core and, first of all, separation of the read / write functions from their current objects. Prototype for the provider was created when the separation of the core from the application began, but it stalled because we need a continuous study, so as not to lose anything from the existing functional and not to lose reliability.

## 3. Direction of tests.
There is a direction to develop and reorganize the tests of Core. Now the core and UI (based on WinForms, NUnitForms) are not too well covered in the tests, and since often the tests were created in a hurry - they are rather chaotic. On the one hand, the development of tests will allow you to study the core of the program well and find points for its improvement, on the other - it will probably be a boring occupation. On the third hand, this is now one of the safest directions, because does not depend on which UI framework will be selected in the future.