#Connect to Office 365
The sample provides the code required to display the Office 365 sign in page if there are no tokens available already in the local cache. The sample uses the [Azure Active Directory Library for Android](https://github.com/AzureAD/azure-activedirectory-library-for-android) to manage the tokens required for the app to use Office 365 services.

The [ConnectViewController](https://github.com/OfficeDev/O365-iOS-Unified-API-Connect/blob/master/O365-iOS-Unified-API-Connect/ConnectViewController.h) connects to Office 365 using [AuthenticationManager](https://github.com/OfficeDev/O365-iOS-Unified-API-Connect/blob/master/O365-iOS-Unified-API-Connect/AuthenticationManager.h).

#Send mail
The [SendMailViewController](https://github.com/OfficeDev/O365-iOS-Unified-API-Connect/blob/master/O365-iOS-Unified-API-Connect/SendMailViewController.h) makes a REST call to the Unified API endpoint for Office 365 to send the mail. There are many REST operations available through the Unified API. See [Office 365 unified API overview (preview)](https://msdn.microsoft.com/en-us/office/office365/howto/office-365-unified-api-overview) for more information.