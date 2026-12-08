# Aero Store
In this repository is the App Store data for my separate project AeroOS.
## What's In It?
AeroOS Home is currently built on 100% vanilla HTML, CSS, and JavaScript to run in your browser and on any web server. The files you're seeing here (.aer) are files NOT meant to be used separately and are just on GitHub so AeroOS' App Store can fetch them from a web server.
## What If I Want To Make An App?
Every AeroOS app can be edited the same way, using AstralIDEA, the code editor for making AeroOS apps. As of writing this, AstralIDEA is only available for AeroOS (on the App Store), so creation is very limited. Every AeroOS app has the same strucure too! There is a certain set of files it REQUIRES to run.
### App Structure
AeroOS apps always contain at least two files:
```text
Icon.png
Application.html
```
Icon.png shown above can be ANYTHING (as long as it is a PNG), and the name of this file is used to determine the name of the app in AeroOS (NOT the name of the AER file). On the other hand, Application.html MUST keep its name and IS case sensitive, it contains the code that AeroOS runs in the application.
## The AER File Type
Believe it or not, I created the AER file type on the bus in about 10 minutes. No idea how, but it works. The secret to it is that it's a ZIP file containing the app icon as a PNG file, the HTML for AeroOS to run, and any other dependencies the app needs, for example, if you download "Super Mario 64.aer" and open it in AstralIDEA, you'll notice it contains the "Super_Mario_64.z64" ROM file (yes, it is the original, the "last modification" date says 1986).
