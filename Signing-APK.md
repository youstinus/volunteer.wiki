# Signing APKs
### Generate keystore
`keytool -genkey -v -keystore key.keystore -alias alias -keyalg RSA -keysize 2048 -validity 10000`
### Sign APK
`jarsigner -verbose -sigalg SHA1withRSA -digestalg SHA256 -keystore key.keystore app-release-unsigned.apk alias -storepass pass`
### Pack APK
`%LocalAppData%\Android\Sdk\build-tools\28.0.3\zipalign -v 4 app-release-unsigned.apk app-release-signed.apk`
### Verify APK
`%LocalAppData%\Android\Sdk\build-tools\28.0.3\apksigner verify app-release-signed.apk`