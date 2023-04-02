This function utilizes the LAPS storage location (ms-Mcs-AdmPwd) in Active Directory. 

This will require the following:

* Appropriate AD rights to view the given property
* RSAT Active Directory tools installed on the given machine

The command run on the backend is just a simple Get-ADComputer command, which references the ms-Mcs-AdmPwd AD field.

The command run is `Get-ADComputer $hostname -Properties * -Server $domain -Credential $username | Select-Object -ExpandProperty ms-Mcs-AdmPwd`