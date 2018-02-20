### Storing wallet address
**DogeTracker doesn't store any private address, don't try to add any, it won't be accepted.**

Wallet_memory.java is responsible for saving, reading and removing wallet address from our json "database". We save wallet adresses as json transformed to straight string in SharedPreferences, they look like this:
```json
[
  {
    "title": "test",
    "notice": 698.11485157,
    "address": "D8c2fhkh26bLGshWuYChyKNugMZ4nG34uq"
  },
  {
    "title": "test",
    "notice": 698.11485157,
    "address": "D8c2fhkh26bLGshWuYChyKNugMZ4nG34uq"
  }
]
```
During loading from "offline", app converts string to json, and it's working on json with next operations. If user just installed app and have no any wallets added, we create empty json object:
```java
public String readAllWallets() {
    SharedPreferences settings = currentContext.getSharedPreferences(PREFS_FILE, PREFS_MODE);
    walletJsonString = settings.getString(KEY_STRING, "[]");
    return walletJsonString;
}
```