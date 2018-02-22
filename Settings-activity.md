I'm using PreferenceFragment to manage in-app settings, currently there are added:
* Use DogeTracker logo in background (ON/OFF) - as written, you can turn off background logo to make app look more clearly. In layouts, logo is hidden into **background_logo.xml**. It's included by all other layouts. We check settings in activity onResume():

```java
ImageView logo = findViewById(R.id.imageView);
if(!useBackgroundLogoSetting) logo.setVisibility(View.INVISIBLE);
else logo.setVisibility(View.VISIBLE);
```
# To be continued...

* Auto refresh balances and rates

* Coloured trend rates (1h, 24h, 7d)

* FIAT exchange currency