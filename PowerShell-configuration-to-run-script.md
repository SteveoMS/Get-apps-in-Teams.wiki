The following prerequisites are need in the PowerShell shell for the script to run successfully.

1. Run PowerShell with the "Run as Administrator.
2. Set the Microsoft PSGallery as trusted repository with the following command **Set-PSRepository -Name 'PSGallery' -InstallationPolicy Trusted**
3. If you would like to see all the dependent packages that will install related to Graph use the following command **Find-Module Microsoft.Graph**
4. In the PowerShell window type **Install-Module Microsoft.Graph** **-AllowClobber -Force** and hit enter
5. In the PowerShell window type **Select-MgProfile -Name "v1.0"**
6. In the PowerShell windows type **Import-Module Microsoft.Graph**
7. Copy the following information to create a variable called "$scopes". One you have pasted the entire text in the PowerShell window hit "Enter"
$scopes =@(
"User.Read.All",
"TeamsAppInstallation.ReadForUser",
"TeamsAppInstallation.ReadWriteSelfForUser",
"TeamsAppInstallation.ReadWriteForUser",
"Group.ReadWrite.All",
"GroupMember.ReadWrite.All",
"openid",
"profile",
"TeamMember.ReadWrite.All",
"TeamsApp.ReadWrite.All",
"TeamsAppInstallation.ReadWriteForTeam",
"TeamsAppInstallation.ReadWriteSelfForTeam",
"TeamSettings.ReadWrite.All",
"TeamsTab.ReadWrite.All",
"email",
"AppCatalog.Read.All"
)
8. Verify the permissions scopes are loaded in the variable before proceeding. Type "**$scopes**" in the PowerShell windows and hit "Enter"
9. In the PowerShell window type **Connect-MgGraph -Scopes $scopes** and hit "Enter"
10. When prompted, login with a Global Administrator account
11. Accept the permissions we need to run the script
12. Verify you can list the functions we will be calling Get-Command -Module Microsoft.Graph* "*team*"
13. If you would like to view the scope of permission's we are granting to the Graph run the following command **(Get-MgContext).Scopes**
14. In PowerShell navigate to the directory where you placed the **GetAppsInTeams.ps1** and the **ExcludeApps.csv** file
15. type **.\GetAppsInTeams.ps1** and hit enter  