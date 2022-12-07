
# Release process for pulsar-client-reactive

## Preparations

### Setting the version

The version in the build must be set to the version that will be used after publishing.

### Commands to stage the artifacts

This process is for MacOS and Linux.

```bash
# start the following command with a space to skip adding the command to shell history
 ./gradlew -PasfUsername=<your asf username> "-PasfPassword=<your asf password>" -Psigning.keyId=<your signing keyid> "-Psigning.password=<your signing password>" -Psigning.secretKeyRingFile=$HOME/.gnupg/secring.gpg publish
```

