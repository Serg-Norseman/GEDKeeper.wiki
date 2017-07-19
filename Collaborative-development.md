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

## 4. The direction of design.
Currently, the program has an excessive number of dialogues, which irritates many of those who have tried or worked in the program. Theoretically, a possible solution to this problem has been developed, but it can not be started before the final decision on the UI framework. However, current wishes for the development of the current design are accepted.

## 5. Direction of plug-ins.
This is a good option to implement in the program personal ideas for expanding the functionality. Also allows you to better understand the structure and logic of the program. And in addition, writing plug-ins very quickly allows you to identify weaknesses in architecture and public APIs.

Currently, all available plugins of the program have hung in an undefined state, because It is not known which framework / platform will be used in the future. Existing plugins are tied to WinForms. A number of them will be moved to a new basis later, some will be left in the old version.

## 6. Advanced visualization.
The development of any new forms of visualization will greatly increase the attractiveness for users and the convenience of using the program. However, one must take into account such a moment that for practical everyday use of the program for serious research, and not for temporary entertainment, all necessary diagrams have already been implemented. Practice shows that any other form of displaying diagrams or trees has a weak practical value. Moreover, with the increase in the database, even up to 10-15 thousand people, even the use of classical trees is reduced. First of all, there becomes important are ways to navigate, search and filter data.

On this point, you also need to take into account that any form of visualization should be developed immediately in the Java style, as now the mechanisms TreeChart and CircleChart are implemented. The actual window component must be separated from the data processing and display model (which must be independent of WinForms / SystemDrawing). In order for any changes in the approach, technology or UI framework to port as little code as possible.
For a block of tree diagrams, we need to choose the way to export the chart to SVG format, regardless of the UI framework chosen.

## 7. Data, detail for research. Databases and search.
Currently, there is an urgent need to implement the built-in database of various directories from the Internet, as well as a primary search for them. The database should be replenished at least by developers. The primary search engine should bypass the directories that match the user's language and output a preliminary result with the ability to go to the browser for a more detailed search.

## 8. Statistics, charts and processing.
Depending on the UI framework chosen, either for Eto or for Java / Swing, we need to select a relatively lightweight, but not to the detriment of functionality, library for outputting "business" graphs (linear trends, bar charts). Because This is necessary for working with data statistics. Currently, the WinForms version of the program uses ZedGraph, which has not been updated for many years and for which there is no port for Eto. If Java / Swing is selected for further development, JFreeChart will probably be selected, which is really quite heavy.

## 9. Localization and internationalization.
Currently, the program is based on its own, not very well-developed engine of internationalization, which in the future must take into account a lot of specific national, linguistic or ethnic features of processing dates and names. Any assistance in the area of finalizing this area is accepted.

## 10. Advanced data export.


## 11. Multimedia.


# Summary
Preliminary outline of the development directions for the next six months or a year, based on the situation analysis:
1. Start the process of maximum unification of all parts of the program, so that platform-dependent things are isolated from the basic functionality. In particular, take out all external dependencies in a separate assembly, find solutions to eliminate the use of ref / out arguments, eliminate the use of unsigned types, etc. (work out).
2. Merge GKCommon & GKCore into one, start creating a single SDK. Solve the issue with separating the read / write GEDCOM from the future SDK.
3. Arrange and improve the coverage of the tests.
4. Finish the main implementation of UI on Eto, despite the possible deadlock of this port. The main reason is the future behind UI implementations on the basis of layout-frameworks. If circumstances allow porting to Java, the new UI will be ported; with it closer and easier than with the old WinForms.
