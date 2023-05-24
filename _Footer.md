The clear last login makes three key modifications to the Windows registry, removing information form keys holding login information.

These keys are from `HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Authentication\LogonUI`

* LastLoggedOnSAMUser
* LastLoggedOnUser
* LastLoggedOnUserSID
* Setting these three keys to blank will effectively remove the known user from the list, leading to a clean username/password on the login screen after running.