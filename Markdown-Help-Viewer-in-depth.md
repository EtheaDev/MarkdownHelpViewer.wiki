# Markdown Help Viewer in depth

The application is divided into two sections:

**The Right Side** is the **Content Viewer** and allows you to view the content of the help file.

**The Left Side** is the **Index/Search Panel** and allows you to view the contents of the help index and perform search operations.

## The Content Viewer

It allows you to view the contents of the help file which can be in Markdown or HTML format

* In case of **Markdown** the file is transformed into HTML and can subsequently be viewed on the screen, the transformation can take place in two
different dialects (DaringFireball or CommonMark) selectable via drop-down menu.

* In case of **HTML** the file is directly displayed on the screen.

## The Index/Search Panel

is divided into 3 sections:

* **Content/Index**
* **Working Dir**
* **Search**

### Content/Index:
   * Show the **indexed** contents of the **open help file**

![ContentPageImh](https://raw.githubusercontent.com/EtheaDev/MarkdownHelpViewer/main/Images/ContentPage.png)

### Working Director:
* Shows **all files** readable by the application **present in the folder of the open file** and the ability to **search** for them **using the search bar** at the top of the window

![WorkingDirImg](https://raw.githubusercontent.com/EtheaDev/MarkdownHelpViewer/main/Images/WorkingDir.png)

### Search:
* allows a **keyword search within the file list** and the ability to **search for keywords**
  within the displayed file
  via the search bar at the top of the window

![Img](https://raw.githubusercontent.com/EtheaDev/MarkdownHelpViewer/main/Images/Search.png)

## Toolbar/Actions

In the **Toolbar** located at the top on the page we find **8 tools:**
* ![Img](https://raw.githubusercontent.com/EtheaDev/MarkdownHelpViewer/main/Images/page-next-outline.png) **Hide:**
  * **hides the Index/Search Panel** just described

![ContentPageHide](https://raw.githubusercontent.com/EtheaDev/MarkdownHelpViewer/main/Images/ContentPageHide.png)

* ![Img](https://raw.githubusercontent.com/EtheaDev/MarkdownHelpViewer/main/Images/page-previous-outline.png) **Shows:**
  * present only if the section is hidden, **demonstrates the latter**

* ![Img](https://raw.githubusercontent.com/EtheaDev/MarkdownHelpViewer/main/Images/folder-open.png) **Open:**
  * if pressed, it opens a **dialog window** that allows you to **select a markdown or html file** to load and show in the Viewer

![OpenImg](https://raw.githubusercontent.com/EtheaDev/MarkdownHelpViewer/main/Images/Open.png)

* ![Img](https://raw.githubusercontent.com/EtheaDev/MarkdownHelpViewer/main/Images/home.png) **Home:**
  * active only if we are not on the first screen, it allows
    to **return to the starting screen** (Home)

* ![Img](https://raw.githubusercontent.com/EtheaDev/MarkdownHelpViewer/main/Images/arrow-left-thick.png) **Previous:**
  * active only if more than one document is open, allows
    to **return to the document opened just before**

* ![Img](https://raw.githubusercontent.com/EtheaDev/MarkdownHelpViewer/main/Images/arrow-right-thick.png) **Next:**
  * active only if the last document is not displayed,
    allows you to **go to the next open document**

* ![Img](https://raw.githubusercontent.com/EtheaDev/MarkdownHelpViewer/main/Images/file-pdf-outline.png) **Save PDF:**
  * if pressed **saves the document in PDF format** (.pdf)

* ![Img](https://raw.githubusercontent.com/EtheaDev/MarkdownHelpViewer/main/Images/tools.png) **Settings:**

  **It contains five sub-windows:**

* ![Img](https://raw.githubusercontent.com/EtheaDev/MarkdownHelpViewer/main/Images/eye-settings.png) **Preview:**
    * allows **selecting the Dialect** in which the document will be displayed (CommonMark default)
    * three selectable **settings for Images**
    * two selectable **settings for Toolbar style**

![PreviewImg](https://raw.githubusercontent.com/EtheaDev/MarkdownHelpViewer/main/Images/Preview.png)

*  ![Img](https://raw.githubusercontent.com/EtheaDev/MarkdownHelpViewer/main/Images/theme-light-dark.png) **Theme:**
    * allows **choosing which** of the available **themes** to display the **application with**
    * **for each of the three main themes**, the color can be further customized by selecting **four additional themes** below the main ones.

![ThemeImg](https://raw.githubusercontent.com/EtheaDev/MarkdownHelpViewer/main/Images/Theme.png)

  * ![Img](https://raw.githubusercontent.com/EtheaDev/MarkdownHelpViewer/main/Images/alphabetical-variant.png) **Font:**
    * allows **choosing the style and size** to display the **text** within the application.

![FontImg](https://raw.githubusercontent.com/EtheaDev/MarkdownHelpViewer/main/Images/Font.png)

  * ![Img](https://raw.githubusercontent.com/EtheaDev/MarkdownHelpViewer/main/Images/pdf-box.png) **PDF Layout:**
    * allows **customizing the PDF saving** of the document through **orientation and page size**, in addition to modifying various sizes using **indicators, arrows, or entering the value from the keyboard**.

![PDFLayoutImg](https://raw.githubusercontent.com/EtheaDev/MarkdownHelpViewer/main/Images/PDFLayout.png)

  * ![Img](https://raw.githubusercontent.com/EtheaDev/MarkdownHelpViewer/main/Images/arrow-left.png) **Back:**
    * allows **closing the window.**

* ![Img](https://raw.githubusercontent.com/EtheaDev/MarkdownHelpViewer/main/Images/information-outline.png) **About:**
  * when pressed, displays a window **containing information about the application.**

![AboutImg](https://raw.githubusercontent.com/EtheaDev/MarkdownHelpViewer/main/Images/About.png)

* **Transformation:**
  * Through the **dropdown menu**, it allows **choosing the dialect in which the document will be displayed.**
![DialectImg](https://raw.githubusercontent.com/EtheaDev/MarkdownHelpViewer/main/Images/Dialect.png)