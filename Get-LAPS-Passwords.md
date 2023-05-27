LAPS, or Local Administrator Password Solution, is an Active Directory service that creates unique and secure administrative passwords, which are randomly cycled, and readable only by given users. For more information on LAPS, check out [HERE](https://techcommunity.microsoft.com/t5/itops-talk-blog/step-by-step-guide-how-to-configure-microsoft-local/ba-p/2806185). In April 2023, Microsoft rolled out a Windows update that as well introduced Windows LAPS, a new tool that is system-based versus application-based, called Windows LAPS. For more information on Windows LAPS, check out [HERE](https://learn.microsoft.com/en-us/windows-server/identity/laps/laps-overview)

<p align="center">
  <img src="https://github.com/eliweitzman/EnterpriseTechTool/blob/main/ImageAssets/LAPSSC.png" alt="A screenshot of the application window." width=25% height=25%/>
</p>

The default behavior for this function utilizes the LAPS storage location (ms-Mcs-AdmPwd) in Active Directory. 

This will require the following:

* Appropriate AD rights to view the given property
* RSAT Active Directory tools installed on the given machine

The command run on the backend is just a simple Get-ADComputer command, which references the ms-Mcs-AdmPwd AD field.

The command run is `Get-ADComputer $hostname -Properties * -Server $domain -Credential $username | Select-Object -ExpandProperty ms-Mcs-AdmPwd`

For Windows LAPS, the behavior changes slightly. Windows LAPS queries use the Get-LAPSADPassword command. IF you use Azure AD, the query will need to be changed as well (Adding issue soon). 

For now, the Windows LAPS function runs a query using `Get-LapsADPassword -ComputerName $hostname -Credential (Get-Credential -Credential $usernameInput.Text) -AsPlainText | Select-Object -ExpandProperty Password`
