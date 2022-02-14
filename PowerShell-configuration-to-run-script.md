The following prerequisites are need in the PowerShell shell for the script to run successfully.

1. Run PowerShell with the "Run as Administrator.
2. Set the Microsoft PSGallery as trusted repository with the following command **Set-PSRepository -Name 'PSGallery' -InstallationPolicy Trusted**
3. If you would like to see all the dependent packages that will install related to Graph use the following command **Find-Module Microsoft.Graph**
4. In the PowerShell window type **Install-Module Microsoft.Graph** **-AllowClobber -Force** and hit enter
5. In the PowwerShell window type **Select-MgProfile -Name "v1.0"**
6. In the PowerShell windows type **Import-Module Microsoft.Graph**