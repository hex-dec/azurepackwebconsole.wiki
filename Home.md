# Install IIS on server. You can use your RD Gateway server or use new.
* powershell -
* Install-WindowsFeature Web-WebServer,Web-Filtering,Web-Health,Web-Common-Http,Web-Performance,Web-App-Dev,Web-Asp-Net45,Web-WebSockets,Web-ISAPI-Ext,Web-Net-Ext45,Web-ISAPI-Filter -IncludeManagementTools

# Create AD Account for VMM and SPF connect.
* Create new UserRole in VMM "Read Only Administrator". Add the AD Acount to this role.
* Add the AD Account to local group in VMM server "Remote Management Users"
* Add the AD Account to "SPF VMM Group" (Service Provider Foundation). To AD group or to local SPF group.


# Create 2 application pools. First for VMMHelper and second for WEBConsole Site.
* Set "Identity" for VMMHelper apppool to AD Account, that was created later.
* Create 2 new site for VMMHelper and WEBConsole site.
//// later tomorrow, i want to sleep )