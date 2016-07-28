Frequently Asked Questions

- **How do I set up cloud synchronization?**  
Please have a look at the [[Cloud Synchronization]] page for detailed description and instructions.

- **My local currency is not available in <a href="Home">MoneyManagerEx for Android</a> . How do I use it?**  
In <a href="Home">MoneyManagerEx for Android</a> the main world currencies have been inserted. However you can add a new currency at any time. <a href="User Manual#Currencies">See the instructions on currencies</a>

- **Can I use the encrypted database in <a href="Home">MoneyManagerEx for Android</a>?**  
It is still not possible to use the encrypted database. See the explanation [here](Database)

- **How can I help the development team to translate <a href="Home">MoneyManagerEx for Android</a> in my language?**  
You can help the development team by participating in the project <a href="Home">MoneyManagerEx for Android</a> on <a href="https://crowdin.net/project/android-money-manager-ex">Crowdin.net</a>, and translating the strings in your language.

# Synchronization

- **I can not connect with Dropbox, or MoneyManagerEx does not sync?**  
The first thing you need to do is send us an email at <a href="android.money.manager.ex@gmail.com">android.money.manager.ex@gmail.com</a> describing the problem. In the meantime, if you want to synchronize your database with MoneyManagerEx for Android, you will need to use other applications for this purpose, like <a href="http://play.google.com/store/apps/details?id=dk.tacit.android.foldersync.lite">FolderSync</a>, <a href="http://play.google.com/store/apps/details?id=com.ttxapps.dropsync">Dropsync</a> or search an application <a href="https://play.google.com/store/search?q=dropbox+synchronization&c=apps&price=0">Google Play</a>.
<li>
**I want to synchronize MoneyManagerEx for Android with other cloud services. How can I do it?**  
MoneyManagerEx for Android currently supports the four most popular cloud storage providers:
<ul>
  <li>Dropdox</li>
  <li>Google Drive</li>
  <li>OneDrive</li>
  <li>Box</li>
</ul>
If you want to use the database with other cloud storage services, you'll want to locate on Google Play the application that allows you to synchronize with your service. The database will be saved in the external memory of the device, and then open with MoneyManagerEx for Android
- <b>Q. </b>After a sync I no longer see my data. I lost all the data in my database?<br><b>A. </b>Do not worry, you have not lost anything! In rare cases it is possible that, when you synchronize the database, the file is not downloaded properly and it is no longer readable by MoneyManagerEx for Android. In these cases, you will need to force a download of the database from dropbox. If the database still does not open, we recommend that you delete the files in /com.money.manager.ex/dropbox/ and retry the forced download of the files from Dropbox.
- <b>Q. </b>Can I restore a previous version of the database?<br><b>A. </b>Of course I do. Dropbox keeps all versions of all your files. <a href="https://www.dropbox.com/help/11/">Here you can find the Dropbox guide on how restore file</a>
