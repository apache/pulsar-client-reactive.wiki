
# Release process for pulsar-client-reactive



### Commands to stage the artifacts

This process is for MacOS and Linux.

```bash
# start the following command with a space to skip adding the command to shell history
 ./gradlew -Pversion=<version number to use> -PasfUsername=<your asf username> "-PasfPassword=<your asf password>" -Psigning.keyId=<your signing keyid> "-Psigning.password=<your signing password>" -Psigning.secretKeyRingFile=$HOME/.gnupg/secring.gpg publish
```

