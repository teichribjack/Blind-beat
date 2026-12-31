# Blind Beat for Android: start here

This is the whole Android project. GitHub can build it for you, so you don't need Android Studio.

## A. Try it on an Android phone (free, no Google Play account)
1. Make a free GitHub account and a new PRIVATE repository.
2. Upload everything in this folder, including the hidden `.github` folder, to the `main` branch.
3. Open the Actions tab > "2 - Build the app". When it finishes, download `blind-beat-test-apk`.
4. Unzip it on the phone and open the .apk. Android will ask you to allow the install.

## B. Get the Google Play version
1. Decide the app ID first. It is `com.blindbeatgame.app`, and it can never change after the first upload.
2. In the repository: Settings > Secrets and variables > Actions > New repository secret.
   Name `KEY_PASSWORD`; value: a new password that only you know. Save it in a password manager. Letters and numbers are safest.
3. Actions > "1 - Make upload key (run once)" > Run workflow. Download `upload-key` and open `upload-key.txt`.
4. Add a second secret named `UPLOAD_KEY` and paste in all of that text. Keep a private backup. Never share either one.
5. Run "2 - Build the app" again and download `blind-beat-google-play`. Unzip it to get the .aab file.

## C. Put it on Google Play as an internal test
1. Create a Play Console developer account, pay the fee and verify your identity.
2. Create app > Game > Free.
3. Test and release > Testing > Internal testing > create a release and upload the .aab. Accept Play App Signing.
4. Add testers by the email on their Google account, then send them the opt-in link.

## D. Later: closed test and public launch
Use `store/` for the icon, feature graphic, screenshots, listing text and form answers.
Fill in the blanks in `store/privacy-policy.html` and put it at a public web address.

Every upload needs a higher version number. The build does that for you.
