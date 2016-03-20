## <b>MoneyManagerEx for Android</b>

### Database synchronization with the MoneyManagerEx for Windows/Linux/Mac using the Dropbox service.

<p><b>Prerequisite:</b> have a dropbox account. If you still do not have it go to www.dropbox.com and create a new account.</p>

<img src="http://i.imgur.com/6oxdbRI.png" width="200px" />
<img src="http://i.imgur.com/uF1avlq.png" width="200px" />

- Connect MoneyManagerEx for Android with Dropbox. Select "Link to Dropbox." If your device has installed the Dropbox app, it automatically opens and asks you to authorize MoneyManagerEx for Android to access your Dropbox. If you have not installed the Dropbox app on your device, Android open the browser on the login page of Dropbox. After logging in, you will be asked to authorize MoneyManagerEx for Android to access your Dropbox.</li>
- If you authorize MoneyManagerEx for Android, the first time will be created automatically by Dropbox, the folder <i><i>/Apps/MoneyManagerEx Mobile</i></i> within your Dropbox space. The folder should never be created manually!


<ul>
<a name="mmb_exists" style="margin:0px 0px 0px 15px;"><h3><b>I already use a database for the desktop version</b></h3></a>
	<li>If you already have a database (mmb) of MoneyManagerEx Desktop Version, you must copy or move the file (s) inside the folder <i>/Apps/MoneyManagerEx Mobile</i> (recommended use the computer for this operation).</li>
	<li>From the Dropbox settings of MoneyManagerEx for Android, click "Dropbox linked file". Application will open a new window with all the files in the folder <i>/Apps/MoneyManagerEx Mobile</i>. Select the file you want to connect and come back.</li>
	<li>Once you are back in the Dropbox settings of MoneyManagerEx for Android, after about 10 seconds it will start downloading the selected file, you can see the notification that will open in your device. When the download is finished, your device notifies you that the file is ready to use and you must click on "Open Database" to complete the link between MoneyManagerEx for Android and Dropbox.</li>
	
<a name="mmb_not_exists" style="margin:0px 0px 0px 15px;"><h3><b>I've never used the desktop version and I want to synchronize the database on the device</b></h3></a>
	<li>If you do not already have a file of mmb MoneyManagerEx Desktop Version, you must click on "Upload to Dropbox database." After approximately 10 seconds will start upload to Dropbox database currently in use. At the end of the device will notify the completion of the upload, and in the <i>/Apps/MoneyManagerEx Mobile</i> you will find a file named data.mmb.</li>

<a name="other_settings"><h3><b>Other settings</b></h3></a>

- Once you have made the link account and file, MoneyManagerEx for Android automatically syncs with Dropbox every x minutes set in the setting "Syncronization Interval". If you do not want to synchronize automatically set "Syncronization Interval" to zero.
- It is important to set "Upload immediate database on the change". This setup enables MoneyManagerEx for Android to upload the database on Dropbox immediately after you make a change.
- Use "Download database from Dropbox" or "Upload database to Dropbox" to force the operation to Download or Upload the database, in case of malfunctions.
- When you linked your Dropbox account and the file in the main window activates the synchronization functionality on the top toolbar.

