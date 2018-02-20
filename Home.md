# Welcome to the DogeTracker_Android wiki!
### Disclaimer
I want to keep this documentation as understandable as possible. If you find I messed up something, **please** show me my fault. 

### Installation
* use Android Studio 3.0.1 of newer 
* Check out project from Version Control -> Github
* paste git repo url: https://github.com/avrland/DogeTracker_Android.git
* hit Clone and magic should be performed 

### Short explaination of current set of files/activities:

**DrawerActivity.java** - drawer and reactions on buttons, it's implemented by MainActivity.java, help_doge.java, wallet_list.java

**MainActivity.java** - main activity, showing current Dogecoin rates using doge_rates.java, and calculating total balance of current saved wallets	

**doge_rates.java** - this class gets current Dogecoin rates using coinmarketcap API, saves it to Sharedpreferences file. If somethings wrong and data couldn't be fetched, it returns recent rates.

**help_doge.java** - activity of inapp help view, coming soon

**settings_activity.java** - activity using PreferenceFragement to save our settings

**wallet_add.java** - activity adding new wallet to json object, we can write, paste or scan dogecoin address. Before adding, we check if address is correct (using **wallet_verify.java**) and fetch first time balance.

**wallet_balance.java**	- class fetching wallet balance using dogechain.info API

**wallet_list.java** - activity printing wallets list in ListView, showing total balance on toolbar 

**wallet_list_create.java** - auxiliary class for wallet_list.java activity, we store here ListView related functions

**wallet_memory.java** - class responsible for adding, removing and reading wallet for stored json in string. Head to https://github.com/avrland/DogeTracker_Android/wiki/Storing-wallets for more info.

**wallet_qr_read.java** - auxiliary activity for wallet_add.java, we bring here qr code scanner, coming back to wallet_add if we scan 

**wallet_verify.java** - auxiliary class for wallet_add, checking checksum of DogeCoin address. Based of example find on: https://rosettacode.org/wiki/Bitcoin/address_validation

**wallet_view.java** - last but not least, activity showing single wallet, his balance (in doges and current selected FIAT currency) and qr code. Based on dogechain.info API.