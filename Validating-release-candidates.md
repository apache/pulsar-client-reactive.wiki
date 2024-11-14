# Validating release candidates

This page contains manual instructions for reviewing and verifying a release candidate.

## Validating Source

The source code should be validated that it matches the voted hash.

Download the source artifacts
```
VERSION=0.5.3
RC=1
mkdir source-comparison
cd source-comparison
curl -L -O https://dist.apache.org/repos/dist/dev/pulsar/pulsar-client-reactive-$VERSION-candidate-$RC/pulsar-client-reactive-$VERSION-src.tar.gz
curl -L -O https://dist.apache.org/repos/dist/dev/pulsar/pulsar-client-reactive-$VERSION-candidate-$RC/pulsar-client-reactive-$VERSION-src.tar.gz.asc
curl -L -O https://dist.apache.org/repos/dist/dev/pulsar/pulsar-client-reactive-$VERSION-candidate-$RC/pulsar-client-reactive-$VERSION-src.tar.gz.sha512
```

Validate sha512 checksum
```
shasum -a 512 -c pulsar-client-reactive-$VERSION-src.tar.gz.sha512
```

Validate signature
```
gpg --verify pulsar-client-reactive-$VERSION-src.tar.gz.asc
```

> [!TIP]  
> If the key is missing in your local key ring, you can import all Apache Pulsar committer keys with this command:
> ```
> gpg --import <(curl https://dist.apache.org/repos/dist/release/pulsar/KEYS)
> ```

Extract the sources
```
tar zxvf pulsar-client-reactive-$VERSION-src.tar.gz
```

Checkout the source from GitHub for comparison
```
# checkout with the tag in the vote email
git clone --depth 1 -b v$VERSION-candidate-$RC https://github.com/apache/pulsar-client-reactive pulsar-client-reactive-$VERSION-candidate-$RC-source
# validate the the hash matches the revision mentioned in the vote email
( cd pulsar-client-reactive-$VERSION-candidate-$RC-source && git rev-parse HEAD )
```

Compare
```
diff -r pulsar-client-reactive-$VERSION pulsar-client-reactive-$VERSION-candidate-$RC-source
```

## Validating Binaries
In addition, it's necessary to validate the binaries that will be published to Maven central if the vote passes.

The [validate_staging_repo.sh](https://github.com/apache/pulsar-client-reactive/blob/main/scripts/validate_staging_repo.sh) script can be executed to validate that the staging repo contains the expected artifacts by building a simple application with Gradle that uses the artifacts.

example of using the `validate_staging_repo.sh` script:
```
VERSION=0.5.3
# check the release vote email for the staging repo url
STAGING_REPO=https://repository.apache.org/content/repositories/orgapachepulsar-1266
./scripts/validate_staging_repo.sh $VERSION $STAGING_REPO
```


#### Validating Binaries Manually
If you prefer to validate the binaries manually, follow these steps.

Here is an example of setting Gradle or Maven build to use to release staging repository:

With Gradle:

```groovy
repositories {
    mavenCentral()
    maven {
        url 'https://repository.apache.org/content/repositories/orgapachepulsar-1195/'
    }
}

dependencies {
    implementation "org.apache.pulsar:pulsar-client-reactive-adapter:0.5.3"
    implementation "org.apache.pulsar:pulsar-client-reactive-producer-cache-caffeine:0.5.3"
}
```

With Maven:

```xml
<repository>
	<id>apache.release.staging</id>
	<name>Apache Release Staging Repository</name>
	<url>https://repository.apache.org/content/repositories/orgapachepulsar-1195/</url>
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
        <version>0.5.3</version>
    </dependency>
    <dependency>
        <groupId>org.apache.pulsar</groupId>
        <artifactId>pulsar-client-reactive-producer-cache-caffeine</artifactId>
        <version>0.5.3</version>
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
        // docker run -it -p 8080:8080 -p 6650:6650 apachepulsar/pulsar:3.1.1 /pulsar/bin/pulsar standalone -nss -nfw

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