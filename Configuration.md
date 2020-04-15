ch.sourcemotion.vertx.kinesis.consumer.orchestra.VertxKinesisOrchestraOptions if the point you could / should configure VKCO. The mosts of those options have default values, so you should be able to directly consume records from a single shard of a stream. But nevertheless, some values cannot be guessed or even told by crystal ball :)

The properties you have to provide mandatory are described here (All properties have Javadoc too)

#### applicationName
The name of your application, that deploys VKCO and consumes records. The main use is as a discriminator to identify and separate independent VKCO deployments. E.g. on local development you may want to consume from the same streams and shards as your common deployed application does at the same time. So you could append a suffix to the application name locally and you get your own VKCO (shard iterator) state.

#### streamName
Simple, the stream VKCO should consume records from.

#### region (semi optional)
AWS region VKCO will run on. `eu-west-1` is default

#### credentialsProviderSupplier (semi optional)
AWS credentials provider to get access to Kinesis and may on Redis as well. `DefaultCredentialsProvider.create()` is default

#### redisOptions
Original Vert.x Redis options to connect to Redis.

#### consumerVerticleClass
Fully qualified class name of your own consumer verticle class.
Java: `ch.sourcemotion.vertx.kinesis.consumer.orchestra.consumer.AbstractKinesisConsumerVerticle`
Kotlin: `ch.sourcemotion.vertx.kinesis.consumer.orchestra.consumer.AbstractKinesisConsumerCoroutineVerticle`

##### consumerVerticleConfig
On common Vert.x, Verticles are configured by providing an instance of `io.vertx.core.json.JsonObject`. This can be done same way for consumer verticles. But there is one point to note: This provided configuration will get merged with the VKCO internal options. Therefore, if you deserialize your provided options later in the verticle, you should annotate your options class with `com.fasterxml.jackson.annotation.JsonIgnoreProperties#ignoreUnknown`, respectively configured to allow unknown properties.