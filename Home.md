The following prerequisites are need in the PowerShell shell for the script to run successfully.

1. Run PowerShell with the "Run as Administrator.
2. Set the Microsoft PSGallery as trusted repository with the following command **Set-PSRepository -Name 'PSGallery' -InstallationPolicy Trusted**
1. If you would like to see all the dependent packages that will install related to Graph use the following command **Find-Module Microsoft.Graph**
2. In the PowerShell window type **Install-Module Microsoft.Graph** and hit **"Y"** to continue