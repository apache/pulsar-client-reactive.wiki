
# Release process for pulsar-client-reactive

## Preparations

### Setting the version

The version in the build must be set to the version that will be used after publishing.

### Tagging the revision

```
# display the git revision
git rev-parse HEAD
# tag HEAD
git tag v0.1.0-candidate-1
# push the tag to origin (GitHub)
git push origin v0.1.0-candidate-1
```

### Staging the source artifact

```
cd $HOME
mkdir pulsar-client-reactive-releases
cd pulsar-client-reactive-releases
svn mkdir -m "Add directory for pulsar-client-reactive 0.1.0-candidate-1 release" https://dist.apache.org/repos/dist/dev/pulsar/pulsar-client-reactive-0.1.0-candidate-1
cd pulsar-client-reactive-0.1.0-candidate-1
curl -L -o pulsar-client-reactive-0.1.0-candidate-1.tar.gz https://github.com/apache/pulsar-client-reactive/archive/refs/tags/v0.1.0-candidate-1.tar.gz
gpg --armor --output pulsar-client-reactive-0.1.0-candidate-1.tar.gz.asc --detach-sig pulsar-client-reactive-0.1.0-candidate-1.tar.gz
shasum -a 512 pulsar-client-reactive-0.1.0-candidate-1.tar.gz > pulsar-client-reactive-0.1.0-candidate-1.tar.gz.sha512
svn add pulsar-client-reactive-0.1.0-candidate-1.tar.gz{,.asc,.sha512}
svn commit -m "Add files for pulsar-client-reactive 0.1.0-candidate-1 release"
```


### Commands to stage the maven artifacts

This process is for MacOS and Linux.

```bash
# start the following command with a space to skip adding the command to shell history
 ./gradlew -PasfUsername=<your asf username> "-PasfPassword=<your asf password>" -Psigning.keyId=<your signing keyid> "-Psigning.password=<your signing password>" -Psigning.secretKeyRingFile=$HOME/.gnupg/secring.gpg publish
```



## Voting

TBD
Send the vote email to the dev mailing list.

## Release Validation

The source code should be validated that it matches the voted hash.

In addition, it's necessary to validate the binaries that will be published to Maven central if the vote passes.

Example of setting Gradle or Maven build to use to release staging repository:

With Gradle:

```groovy
repositories {
    maven {
        url 'https://repository.apache.org/content/repositories/orgapachepulsar-1194/'
    }
}

dependencies {
    implementation "org.apache.pulsar:pulsar-client-reactive-adapter:0.1.0"
    implementation "org.apache.pulsar:pulsar-client-reactive-producer-cache-caffeine:0.1.0"
}
```

With Maven:

```xml
<repository>
	<id>apache.release.staging</id>
	<name>Apache Release Staging Repository</name>
	<url>https://repository.apache.org/content/repositories/orgapachepulsar-1194/</url>
	<releases>
		<enabled>true</enabled>
	</releases>
	<snapshots>
		<enabled>false</enabled>
	</snapshots>
</repository>

<dependencies>
    <dependency>
        <groupId>org.apache.pulsar</groupId>
        <artifactId>pulsar-client-reactive-adapter</artifactId>
        <version>0.1.0</version>
    </dependency>
    <dependency>
        <groupId>org.apache.pulsar</groupId>
        <artifactId>reactive-pulsar-producer-cache-caffeine</artifactId>
        <version>0.1.0</version>
    </dependency>
</dependencies>
```

It is useful to validate the usage of pulsar-client-reactive with a simple test application.

```java
import org.apache.pulsar.client.api.PulsarClient;
import org.apache.pulsar.client.api.PulsarClientException;
import org.apache.pulsar.client.api.Schema;
import org.apache.pulsar.reactive.client.adapter.AdaptedReactivePulsarClientFactory;
import org.apache.pulsar.reactive.client.api.MessageSpec;
import org.apache.pulsar.reactive.client.api.ReactiveMessagePipeline;
import org.apache.pulsar.reactive.client.api.ReactiveMessageSender;
import org.apache.pulsar.reactive.client.api.ReactivePulsarClient;
import reactor.core.publisher.Mono;

public class HelloPulsarClientReactive {

    public static void main(String[] args) throws PulsarClientException, InterruptedException {
        // Before running this, start Pulsar within docker with this command:
        // docker run -it -p 8080:8080 -p 6650:6650 apachepulsar/pulsar:2.10.2 /pulsar/bin/pulsar standalone -nss -nfw

        try (PulsarClient pulsarClient = PulsarClient.builder().serviceUrl("pulsar://localhost:6650").build()) {

            ReactivePulsarClient reactivePulsarClient = AdaptedReactivePulsarClientFactory.create(pulsarClient);

            ReactiveMessagePipeline reactiveMessagePipeline = reactivePulsarClient.messageConsumer(Schema.STRING)
                    .subscriptionName("sub").topic("testreactive").build().messagePipeline()
                    .messageHandler(message -> Mono.fromRunnable(() -> {
                        System.out.println("Received message:" + message.getValue());
                    })).build().start();

            ReactiveMessageSender<String> messageSender = reactivePulsarClient.messageSender(Schema.STRING)
                    .topic("testreactive").cache(AdaptedReactivePulsarClientFactory.createCache()).build();

            messageSender.sendOne(MessageSpec.of("Hello world!")).block();
            messageSender.sendOne(MessageSpec.of("Hello Pulsar!")).block();
            messageSender.sendOne(MessageSpec.of("Hello Pulsar Client Reactive!")).block();

            Thread.sleep(10000L);
            reactiveMessagePipeline.stop();
        }
    }

}
```






