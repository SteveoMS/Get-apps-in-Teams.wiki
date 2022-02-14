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
<image>
9. In the PowerShell window type Connect-MgGraph -Scopes $scopes and hit "Enter"

10. Logon-in with your Global Administrator credentials when prompted
