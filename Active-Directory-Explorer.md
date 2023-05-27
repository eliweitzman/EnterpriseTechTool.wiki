The Active Directory explorer tool is a tool that abstracts the three main Get-AD queries from PowerShell. 

<p align="center">
  <img src="https://raw.githubusercontent.com/eliweitzman/EnterpriseTechTool/main/ImageAssets/ADExplorerSC.png?token=GHSAT0AAAAAACAWBLWHP2SNR5AZKSLR5AWSZDSTTBQ" alt="A screenshot of the Active Directory Explorer window." width=30% height=30%/>
</p>

## **_Get-ADUser_**

The Get-ADUser query retrieves the following properties: 
- Name
- SamAccountName
- Description
- DistinguishedName
- Enabled
- GivenName
- Surname
- SID
- UserPrincipalName

## **_Get-ADComputer_**

The Get-ADComputer query retrieves the following properties:
- Description
- DistinguishedName
- DNSHostName
- Enabled
- LastLogonDate
- LockedOut
- Name
- ObjectClass
- ObjectGUID
- OperatingSystem
- OperatingSystemVersion
- SamAccountName
- SID
- WhenChanged
- WhenCreated
- WhenCreated

## **_Get-ADGroup_**

The Get-ADGRoup query retrieves the following properties: 
- DistinguishedName
- GroupCategory
- GroupScope
- Name
- SamAccountName
- Description
- Members
