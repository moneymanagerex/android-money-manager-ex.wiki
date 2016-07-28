The database that <a href="Home">MoneyManagerEx for Android</a> generates and uses, known as the <strong>.mmb</strong> file, becomes an important file for you to maintain. 

On the first run, the app will create a database in the Internal Storage on the device. The purpose for this location is that
- it is accessible to the user
- it is accessible to other apps and scripts, for creating an automated backup, for example.

The exact location in the directory `MoneyManagerEx` in the Internal Storage.

## <a name="Encrypted_Database">Encrypted Database</a>

Depending on circumstances, security features such as encryption can be employed, which is recognized as a <strong>.emb</strong> file. This is where we can attach a password to the database, and will require a password every time <a href="Home">MoneyManagerEx for Android</a> is opened.
<strong><em>Unfortunately, the encryption features of the database <span style="color:red;background-color:yellow;">WIKI PARSE WARNING: unterminated '_'!</span></em></strong>.emb* is not yet available for the Android version_<strong></strong>

<strong>Important: <em><a href="Home">MoneyManagerEx for Android</a> is not currently able to open the encrypted database (. Emb). Why? Android SQLite does not provide  encryption of databases, and unfortunately is not yet available a porting library wxSQLite on Android.</em></strong><br>
As a temporary solution, <a href="Home">MoneyManagerEx for Android</a>, has a feature that allows you to enter a Passcode to protect the data on your device.