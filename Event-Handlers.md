# Event Handlers
The component model defines `Event Handlers` as a `compute resource` that has been wired to an `event-generator` resource. At almost every [AWS reinvent](https://www.youtube.com/user/AmazonWebServices), AWS announces new kinds of event generators that trigger AWS Lambda's, the compute resource underlying the component model. 

## Types of Event Handlers
`sbt-sam` currently supports the following event handlers:

- [com.github.dnvriend.lambda.annotation.DynamoHandler](https://github.com/dnvriend/sbt-sam/blob/6fc11a7d5de7f5712149442547a92ca1c18dc9c1/sam-lambda/src/main/scala/com/github/dnvriend/lambda/DynamoDBHandler.scala): This annotation wires DynamoDB stream events to a [com.github.dnvriend.lambda.DynamoDBHandler](https://github.com/dnvriend/sbt-sam/blob/6fc11a7d5de7f5712149442547a92ca1c18dc9c1/sam-lambda/src/main/scala/com/github/dnvriend/lambda/DynamoDBHandler.scala).
- [com.github.dnvriend.lambda.annotation.HttpHandler](https://github.com/dnvriend/sbt-sam/blob/6fc11a7d5de7f5712149442547a92ca1c18dc9c1/sam-annotations/src/main/scala/com/github/dnvriend/lambda/annotation/HttpHandler.java): This annotation wires ApiGateway Api Events to an [com.github.dnvriend.lambda.ApiGatewayHandler](https://github.com/dnvriend/sbt-sam/blob/6fc11a7d5de7f5712149442547a92ca1c18dc9c1/sam-lambda/src/main/scala/com/github/dnvriend/lambda/ApiGatewayHandler.scala).
- [com.github.dnvriend.lambda.annotation.DynamoHandler.KinesisConf](https://github.com/dnvriend/sbt-sam/blob/6fc11a7d5de7f5712149442547a92ca1c18dc9c1/sam-annotations/src/main/scala/com/github/dnvriend/lambda/annotation/KinesisConf.java): This annotation wires a Kinesis stream to a [com.github.dnvriend.lambda.KinesisEventHandler](https://github.com/dnvriend/sbt-sam/blob/6fc11a7d5de7f5712149442547a92ca1c18dc9c1/sam-lambda/src/main/scala/com/github/dnvriend/lambda/KinesisEventHandler.scala).
- [com.github.dnvriend.lambda.annotation.DynamoHandler.SNSConf](https://github.com/dnvriend/sbt-sam/blob/6fc11a7d5de7f5712149442547a92ca1c18dc9c1/sam-annotations/src/main/scala/com/github/dnvriend/lambda/annotation/SNSConf.java): This annotation wires a SNS topic to a [com.github.dnvriend.lambda.SNSEventHandler](https://github.com/dnvriend/sbt-sam/blob/6fc11a7d5de7f5712149442547a92ca1c18dc9c1/sam-lambda/src/main/scala/com/github/dnvriend/lambda/SNSEventHandler.scala).
- [com.github.dnvriend.lambda.annotation.DynamoHandler.ScheduleConf](https://github.com/dnvriend/sbt-sam/blob/6fc11a7d5de7f5712149442547a92ca1c18dc9c1/sam-annotations/src/main/scala/com/github/dnvriend/lambda/annotation/ScheduleConf.java): This annotation wires a Scheduled Event to a [com.github.dnvriend.lambda.ScheduledEventHandler](https://github.com/dnvriend/sbt-sam/blob/6fc11a7d5de7f5712149442547a92ca1c18dc9c1/sam-lambda/src/main/scala/com/github/dnvriend/lambda/ScheduledEventHandler.scala).

**Note**: Of course, the annotation must be placed on the appropriate EventHandler to make sense, for example, only annotate a `ScheduledEventHandler` with `@ScheduleConf`.

## Specialized Event handlers
Event handlers are `resource-event-type` specialized, meaning that every AWS resource has a specialized event as payload; there is no generic form. This design decision has implications in that, every event handler must be specialized to handle a resource specific event. This means that a `ScheduledEventHandler` **cannot** handle an `ApiGateway Event`. 

Event handlers are therefor specialized to handle only one type of events. Sbt-sam uses Scala as the expression language for compute. Scala uses functional and type theory to model a problem and solve it. The specialized event handler design of components combined with the `resource-specific-event-generators` of AWS, and the functional/type-theory design of Scala implies that only one, specialized type of event can be handled.

## Handling typed events
To handle resource specialized events, sbt-sam uses [play-json](https://www.playframework.com/documentation/2.6.x/ScalaJson) to capture the type that the event handler will process. The strategy on how to process the event is captured by both the specialized event handler, eg. `ScheduledEventHandler` in combination with a specialized payload in the form of a [play.api.libs.json.Format](https://github.com/playframework/play-json/blob/master/play-json/shared/src/main/scala/play/api/libs/json/Format.scala). Components handle messages in the form of `records`, which are value objects. Scala has support for a `record` in the form of [case classes](https://docs.scala-lang.org/tour/case-classes.html). Case class that have special meaning in the Scala programming language, and are heavily used for defining rules for transformations belonging to the value object by means of a process called `implicit resolution` in combination with the `type class  pattern`. This approach is a perfect fit for the design to handle AWS resource specific events.

## Configuring Event Handlers
Event Handlers can be configured in two ways:
- configuring the resource
- configuring compute

## Configuring Resources
Configuring resources can be done by using one of the supported annotations:

### HttpHandler
The HttpHandler defines the following properties:

The `HttpHandler` defines the following properties:
- path: the path of the Api resource on which compute will be wired to
- method: the method that will be used by the Api resource that will trigger compute
- authorization: whether the Api resource must be protected by Cognito User Pools

Every handler defines common properties for compute like:
- memorySize: the memory size that will be available to compute. This number can be increased by 64MB, from 128MB up to 3008MB. Most simple Scala-based compute need 256MB to operate. 
- timeout: the timeout set for the lambda. It defaults to 300 seconds, which is 5 minutes. The lambda will be shut down after the timeout, and created after the next invocation that follows the timeout. You will be billed for the invocation time, the time it takes for computation to complete, which is limited by the timeout value.
- description: a description for the compute.

```scala
@Retention(RetentionPolicy.RUNTIME)
public @interface HttpHandler {
    String path() default "/";
    String method() default "get";
    boolean authorization() default false;
    int memorySize() default 1024;
    int timeout() default 300;
    String description() default "";
}
```

## DynamoHandler
The `DynamoHandler` defines the following properties:
- tableName: the logical table name that has been used in the `sam.conf` configuration. To be clear, given the following configuration, `People` (uppercase) is the logical table name, and `people` lowercase, is the table name that must be used for creating repositories. Every table exposes a single event stream and the stream is what will be used to subscribe compute to.

```
dynamodb {
  People {
    name = people
    hash-key = {
      name = id
      type = S
    }
    stream = KEYS_ONLY // only the key attributes of the modified item.
    rcu = 1
    wcu = 1
  }
}
```
- batch size: number of messages that will be delivered to compute in a single message
- startingPosition: TRIM_HORIZON or LATEST

Every handler defines common properties for compute like:
- memorySize: the memory size that will be available to compute. This number can be increased by 64MB, from 128MB up to 3008MB. Most simple Scala-based compute need 256MB to operate. 
- timeout: the timeout set for the lambda. It defaults to 300 seconds, which is 5 minutes. The lambda will be shut down after the timeout, and created after the next invocation that follows the timeout. You will be billed for the invocation time, the time it takes for computation to complete, which is limited by the timeout value.
- description: a description for the compute.


```scala
@Retention(RetentionPolicy.RUNTIME)
public @interface DynamoHandler {
    String tableName() default "";
    int batchSize() default 100;
    String startingPosition() default "LATEST";
    boolean enabled() default true;
    int memorySize() default 1024;
    int timeout() default 300;
    String description() default "";
}
```

## KinesisConf
The `KinesisConf` defines the following properties:
- stream: the name of the stream as defined in `sam.conf`
- batch size: number of messages that will be delivered to compute in a single message
- startingPosition: TRIM_HORIZON or LATEST

Every handler defines common properties for compute like:
- memorySize: the memory size that will be available to compute. This number can be increased by 64MB, from 128MB up to 3008MB. Most simple Scala-based compute need 256MB to operate. 
- timeout: the timeout set for the lambda. It defaults to 300 seconds, which is 5 minutes. The lambda will be shut down after the timeout, and created after the next invocation that follows the timeout. You will be billed for the invocation time, the time it takes for computation to complete, which is limited by the timeout value.
- description: a description for the compute.

```scala
@Retention(RetentionPolicy.RUNTIME)
public @interface KinesisConf {
    String stream() default "";
    int batchSize() default 100;
    String startingPosition() default "LATEST";
    int memorySize() default 1024;
    int timeout() default 300;
    String description() default "";
}
```

## SNSConf
The `SNSConf` defines the following properties:
- stream: the name of the topic as defined in `sam.conf`

Every handler defines common properties for compute like:
- memorySize: the memory size that will be available to compute. This number can be increased by 64MB, from 128MB up to 3008MB. Most simple Scala-based compute need 256MB to operate. 
- timeout: the timeout set for the lambda. It defaults to 300 seconds, which is 5 minutes. The lambda will be shut down after the timeout, and created after the next invocation that follows the timeout. You will be billed for the invocation time, the time it takes for computation to complete, which is limited by the timeout value.
- description: a description for the compute.

```scala
@Retention(RetentionPolicy.RUNTIME)
public @interface SNSConf {
    String topic() default "";
    int memorySize() default 1024;
    int timeout() default 300;
    String description() default "";
}
```

## ScheduleConf
The `SNSConf` defines the following properties:
- schedule: self trigger computation by means of [a rate expression](http://docs.aws.amazon.com/AmazonCloudWatch/latest/events/ScheduledEvents.html#RateExpressions)

Every handler defines common properties for compute like:
- memorySize: the memory size that will be available to compute. This number can be increased by 64MB, from 128MB up to 3008MB. Most simple Scala-based compute need 256MB to operate. 
- timeout: the timeout set for the lambda. It defaults to 300 seconds, which is 5 minutes. The lambda will be shut down after the timeout, and created after the next invocation that follows the timeout. You will be billed for the invocation time, the time it takes for computation to complete, which is limited by the timeout value.
- description: a description for the compute.

```scala
@Retention(RetentionPolicy.RUNTIME)
public @interface ScheduleConf {
    String schedule() default "rate(1 minute)";
    int memorySize() default 1024;
    int timeout() default 300;
    String description() default "";
}
```