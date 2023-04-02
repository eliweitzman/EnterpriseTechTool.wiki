The "Update Apps" function is an extremely simple command, but does have prerequisites. This command runs on [Winget](https://learn.microsoft.com/en-us/windows/package-manager/winget/), the Windows Package Manager. On newer Windows builds, this is already installed, so long as the "[App Installer](https://apps.microsoft.com/store/detail/app-installer/9NBLGGH4NNS1?hl=en-us&gl=us&rtc=1)" application is installed on the machine. 

The function first checks to see if Windows Package Manager is installed, then runs a simple `winget upgrade --all`

There are other [modifications](https://learn.microsoft.com/en-us/windows/package-manager/winget/upgrade) that can be appended, however I kept the basic one for now as every organizational preference is different.