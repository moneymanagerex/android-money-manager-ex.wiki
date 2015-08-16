Here we describe how MMEX for Android works with Dropbox to synchronize the database with MMEX running on other platforms or other devices.

After the [initial setup](Dropbox-synchronization), you should end up with one or more devices connected to Dropbox service.

There is a basic difference in how the Dropbox client works on Android in comparison to how it works on the desktop platforms. On Android it requires an explicit notification from an application, while on desktop it will do the job all by itself. 

When you make a change on the phone and the data is uploaded to Dropbox, it will be picked up by the desktop Dropbox in a matter of seconds. You can then open MoneyManagerEx on the PC and see the data just updated from the phone.
The opposite direction is similar. As soon as you make a change on desktop, it will be recognised by Dropbox and uploaded to the cloud. Opening the app on your phone will notify you of a newer version being available on Dropbox. If you have an app already open, you can manually synchronise via side menu.

One tip would be to close the desktop application while synchronising to the PC as in some cases the database on the PC is locked by the system and can result in conflicting updates.