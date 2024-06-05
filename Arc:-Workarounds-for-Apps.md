### AME Workaround
* Select random Serial/Mac (or use Arc Patch) while configure the Loader
* Add "amepatch" and "codecpatch" to get AME working.
* Do not login to your Account!
* Install AME in DSM.
* Reboot to DSM.

`There is possiblity that AME Patch will fail if you are already logged in with your Syno Account`

### QC Workaround
* Decrypt Arc Patch (If you are eligible to get the decryption key) and reconfigure the loader with Arc Patch settings.

### Surveillance Workaround
* Use correct Surveillance Version
* The Patch is build for [Surveillance Station 9.1.2](https://global.synologydownload.com/download/Package/spk/SurveillanceStation/9.1.2-10854/SurveillanceStation-x86_64-9.1.2-10854.spk) and non DVA Models (Feed will reload every hour, needed to bypass Security/Timebomb in DSM)