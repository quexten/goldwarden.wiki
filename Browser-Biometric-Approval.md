Goldwarden implements Bitwarden's browser extensions' biometrics login protocol.
This means that you can use Goldwarden to unlock your browser extension using Linux biometrics.

In order to set this up, run:
`goldwarden setup browserbiometrics`
or, if you have the flatpak:
`flatpak run --filesystem=home --command=goldwarden com.quexten.Goldwarden setup browserbiometrics`


~~Then, enable biometrics in your browser extension.
**This currently only works with browsers that are not running inside of flatpak/snap sandboxes.**~~

## Browser extension 2024.04.01 and newer
Since the browser extension now doesn't show the "enable biometrics" button in the settings anymore on Linux, you need to open the browser extension's console, and paste the following 2 lines:
`bitwardenMain.biometricStateService.setBiometricUnlockEnabled(true)
bitwardenMain.biometricStateService.setFingerprintValidated(true)`
and hit enter.

### Firefox
<img src="https://github.com/quexten/goldwarden/assets/11866552/42c36f1f-a82a-4c82-a4c7-a81e4ec04b1d" width="500" />
<br>
<img src="https://github.com/quexten/goldwarden/assets/11866552/cd81e89d-4d62-41e8-a9d8-41775418d15e" width="500" />
<br>
<img src="https://github.com/quexten/goldwarden/assets/11866552/682c60f4-b5e4-4ed0-bd3c-d5bb9b2b6665" width="500" />

### Chrome
<img src="https://github.com/quexten/goldwarden/assets/11866552/766f3447-8be4-420c-ae0e-6fd9b826e8ab" width="500" />
<br>
<img src="https://github.com/quexten/goldwarden/assets/11866552/d7d2e3de-9c73-499a-92b9-f7cdd5663b3e" width="500" />
<br>
<img src="https://github.com/quexten/goldwarden/assets/11866552/fabba501-8cc6-478b-989b-c0b9595d445e" width="500" />



### Native messaging host, manual setup
Sometimes, automatic detection of your browser might fail. To fix this, create a "nativemessaginghosts" folder, for mozilla based browsers this is in a directory such as:
`~/.mozilla/native-messaging-hosts/`, `~/.librewolf/native-messaging-hosts/` and so on.

For chromium based browsers, this is a path such as: `.config/chromium/NativeMessagingHosts/`.

Then, re-run the setup. If this does not work, please file a bug report.