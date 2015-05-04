BroadCast
adb shell
am broadcast -a com.android.vending.INSTALL_REFERRER -n com.vishnu.sample.refer/.AppReferalReceiver

https://play.google.com/store/apps/details?id=com.painless.pc
&referrer=abcdef

adb shell am broadcast -a com.android.vending.INSTALL_REFERRER "com.vishnu.sample.refer" --e  "referrer" "utm_source=testSource&utm_medium=testMedium&utm_term=testTerm&utm_content=testContent&utm_campaign=testCampaign"

am broadcast -a com.android.vending.INSTALL_REFERRER -n com.vishnu.sample.refer/com.google.analytics.tracking.android.CampaignTrackingReceiver --es  "referrer" "utm_source=testSource&utm_medium=testMedium&utm_term=testTerm&utm_content=testContent&utm_campaign=testCampaign"

am broadcast -a com.android.vending.INSTALL_REFERRER -n com.vishnu.sample.refer/.AppReferalReceiver --es "referrer" "utm_source=Game Analytics Test&utm_medium=Test broadcast"

adb shell am broadcast -a com.vishnu.sample.refer --es referrer "test from adb"