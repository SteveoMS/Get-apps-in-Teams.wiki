The following prerequisites are need in the PowerShell shell for the script to run successfully.

Run PowerShell with the "Run as Administrator.
Set the Microsoft PSGallery as trusted repository with the following command Set-PSRepository -Name 'PSGallery' -InstallationPolicy Trusted
If you would like to see all the dependent packages that will install related to Graph use the following command Find-Module Microsoft.Graph
In the PowerShell window type Install-Module Microsoft.Graph -AllowClobber -Force and hit enter
In the PowerShell window type Select-MgProfile -Name "v1.0"
In the PowerShell windows type Import-Module Microsoft.Graph
Copy the following information to create a variable called "$scopes". Once you have pasted the entire text in the PowerShell window hit "Enter" $scopes =@( "User.Read.All", "TeamsAppInstallation.ReadForUser", "TeamsAppInstallation.ReadWriteSelfForUser", "TeamsAppInstallation.ReadWriteForUser", "Group.ReadWrite.All", "GroupMember.ReadWrite.All", "openid", "profile", "TeamMember.ReadWrite.All", "TeamsApp.ReadWrite.All", "TeamsAppInstallation.ReadWriteForTeam", "TeamsAppInstallation.ReadWriteSelfForTeam", "TeamSettings.ReadWrite.All", "TeamsTab.ReadWrite.All", "email", "AppCatalog.Read.All" )
Verify the permissions scopes are loaded in the variable before proceeding. Type "$scopes" in the PowerShell windows and hit "Enter"
In the PowerShell window type Connect-MgGraph -Scopes $scopes and hit "Enter"
When prompted, login with a Global Administrator account
Accept the permissions we need to run the script
Verify you can list the functions we will be calling Get-Command -Module Microsoft.Graph* "team"
If you would like to view the scope of permission's we are granting to the Graph run the following command (Get-MgContext).Scopes
In PowerShell navigate to the directory where you placed the GetAppsInTeams.ps1 and the ExcludeApps.csv file
type .\GetAppsInTeams.ps1 and hit enter