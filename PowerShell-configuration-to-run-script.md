The following prerequisites are needed in the PowerShell shell for the script to run successfully.

1. Run PowerShell with the "Run as Administrator.
2. Set the Microsoft PSGallery as trusted repository with the following command **Set-PSRepository -Name 'PSGallery' -InstallationPolicy Trusted**
3. If you would like to see all the dependent packages that will install related to Graph use the following command **Find-Module Microsoft.Graph**
4. In the PowerShell window type **Install-Module Microsoft.Graph** **-AllowClobber -Force** and hit enter
5. In the PowerShell window type **Select-MgProfile -Name "v1.0"**
6. In the PowerShell windows type **Import-Module Microsoft.Graph**.
Make sure your **Graph Module version is 1.9.5** or higher to not get an error running the script. Type **Get-InstalledModule Microsoft.Graph** to check and Update-Module Microsoft.Graph to update to the latest version
7. Copy the following information to create a variable called "**$scopes**". Once you have pasted the entire text below in the PowerShell window hit "Enter"  
_$scopes =@(_
_"User.Read.All",_
_"TeamsAppInstallation.ReadForUser",_
_"TeamsAppInstallation.ReadWriteSelfForUser",_
_"TeamsAppInstallation.ReadWriteForUser",_
_"Group.ReadWrite.All",_
_"GroupMember.ReadWrite.All",_
_"openid",_
_"profile",_
_"TeamMember.ReadWrite.All",_
_"TeamsApp.ReadWrite.All",_
_"TeamsAppInstallation.ReadWriteForTeam",_
_"TeamsAppInstallation.ReadWriteSelfForTeam",_
_"TeamSettings.ReadWrite.All",_
_"TeamsTab.ReadWrite.All",_
_"email",_
_"AppCatalog.Read.All"_
_)_
8. (Optional)Verify the permissions scopes are loaded in the variable before proceeding. Type "**$scopes**" in the PowerShell windows and hit "Enter"
9. In the PowerShell window type **Connect-MgGraph -Scopes $scopes** and hit "Enter"
10. When prompted, login with a Global Administrator account
11. Accept the permissions we need to run the script
12. (Optional)Verify you can list the functions we will be calling Get-Command -Module Microsoft.Graph* "*team*"
13. (Optional)If you would like to view the scope of permission's we are granting to the Graph run the following command **(Get-MgContext).Scopes**
14. In PowerShell navigate to the directory where you placed the **GetAppsInTeams.ps1** and the **ExcludeApps.csv** file
15. type **.\GetAppsInTeams.ps1** and hit enter 
16. Select **"R"** to approve the script to run once