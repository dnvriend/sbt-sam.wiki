# Component Architecture
The 'component architecture' defines a vocabulary, rules, properties that is used by the component architecture to reason about the model. Components are highly scalable, isolated entities in the model that have a focus on a specific task. Components are composed from a primitive called a 'resource' and components can be integrated by means of these resources. The model also defines 'core' components and 'dynamic' components where 'core' components manage 'dynamic' components.

## Components have focus on a specific task
Components are entities that have a focus on a specific task and are therefore highly specialised. Components do one thing very well, and don't do other things that have nothing to do with the specific task that it does.

For example, a component can have a focus to manage data in context of a domain like 'people'. Its core task is to do CRUD operations on that task and is therefor specialised to do so.

![](https://github.com/dnvriend/sbt-sam/blob/master/img/1_component_focus_on_task.png)

## Components need resources to function
In order to function, a component needs resources. Example resources are 'compute' and 'storage' and can be of any type. 

![](https://github.com/dnvriend/sbt-sam/blob/master/img/2_component_needs_resources_to_function.png)

## Components are composed of resources
A component is composed of resources. This means that a component is a definition of resources like for example, a group of 'compute', a group of 'storage' of any type. 

![](https://github.com/dnvriend/sbt-sam/blob/master/img/3_components_are_composed_of_resources.png)

## Components can expose resources
Components are composed of resources. The component model defines that resources are not exposed to other resources and that by default resources are not available to other components. The resources of a component can optionally be exposed to other components in order to be used by other components. 

![](https://github.com/dnvriend/sbt-sam/blob/master/img/4_components_can_expose_resources.png)

## Components are isolated
Components are task oriented, isolated components that by default have no notion of each other. The design states that 'core' components know of 'dynamic' components but not the other way around. This way component can stay highly specialised components with a focus on a specific task that can operate in isolation.

![](https://github.com/dnvriend/sbt-sam/blob/master/img/5_components_are_isolated_by_default.png)

## Components can integrate by means of resources
Components can be integrated, and the way to do this is by means of resources. Resources can be of any type that support data transportation for example, an API resource that supports synchronous data transportation.

![](https://github.com/dnvriend/sbt-sam/blob/master/img/6_components_integrate_by_means_of_resources.png)

## Components integrate via shared resources
Components integrate by means of shared resources. Components can make use of resources that are exposed by other components. Components that have a focus on managing data, can expose those resources in order to provide an integration path between components. For example, a component can expose a Kinesis resource that the component manages. Other components can use the Kinesis resource in order to publish or consume from it.

![](https://github.com/dnvriend/sbt-sam/blob/master/img/7_component_integration.png)

## Core components and Dynamic components
The model defines 'core' and 'dynamic' component where 'core' components manage 'dynamic' components. Core components create and manage the life cycle of 'dynamic' components.

![](https://github.com/dnvriend/sbt-sam/blob/master/img/8_core_components_manage_dynamic_components.png)

## Generic Component Definition
A generic component consists of `compute`, `storage`, `api` and `security` resources and the model can be extended to use any resources that the component needs to function.

![](https://github.com/dnvriend/sbt-sam/blob/master/img/9_generic_components.png)

## Component Core Resources
A component consists of 'core' resources `compute`, `storage`, `api` and `security`. 

![](https://github.com/dnvriend/sbt-sam/blob/master/img/10_component_core_resources.png)

## Components can consume external resources
A Component is a collection of resources. Components can expose resources. Components can also use/consume external resources like a 'kinesis' resource that is exposed by another component.

![](https://github.com/dnvriend/sbt-sam/blob/master/img/11_components_can_consume_external_resources.png)

## External resources can be consumed by multiple components
Multiple components can use/consume exposed resources like eg. a 'kinesis' resource that has been exposed by another component.

![](https://github.com/dnvriend/sbt-sam/blob/master/img/12_components_can_consume_external_resources.png)

## Components need an event driven runtime
In order to function, a component needs an event driven runtime environment, based on resource oriented composable primitives.

![](https://github.com/dnvriend/sbt-sam/blob/master/img/13_component_requires_event_driven_runtime.png)

## SBT-SAM defines event driven, resource oriented components
sbt-sam, defines event driven, resource oriented components. These components define three APIs:

- Control - (synchronous) - API Gateway
- Notification - (pub/sub) - SNS
- Data Movement - data transport - Kinesis

![](https://github.com/dnvriend/sbt-sam/blob/master/img/14_sbt_sam_defined_resource_oriented_event_driven_components.png)

## SBT-SAM components
sbt-sam components define components that are focused on a task, are composed of resources and use core resources:  `compute`, `storage`, `api` and `security`. 

![](https://github.com/dnvriend/sbt-sam/blob/master/img/15_component_to_sam_model.png)

## Reference SBT-SAM Component - Schema Repository
An example sbt-sam component is eg. the 'schema repository. The schema repository has a single focus, 'managing schema definitions', it is made of lambda, dynamodb, api-gateway, policy and cognito resources. Such a component is viable within 1..3 days.

![](https://github.com/dnvriend/sbt-sam/blob/master/img/16_example_sam_component.png)

## SBT-SAM component implementation details
To map from a 'component' to an 'sbt-sam' component, the following technical choices have been made:

- Compute: Lambda function implemented by means of a Lambda event handler, tagged by annotation
- Storage: Definition of a storage resource in typesafe config preferred DynamoDB,
- API: API gateway composed of http handlers optionally secured by cognito by means of user pools
- Security: Resource security by means of roles and policies, and API security by means of Cognito
- Imports: Resource imports by means of CloudFormation Arn resource exports either on typesafe config resource or annotated event handler,
- Exports: Exports by means of typesafe config by means of attribute of a resource using CloudFormation output.
- Supported non-core resources: S3, Kinesis, SNS, Schedule, by means of typesafe config or annotated event handler.

![](https://github.com/dnvriend/sbt-sam/blob/master/img/17_sam_model.png)

## Translation to the reference schema repo component
The component model translates to the reference 'schema repo' component as follows:

- Compute: Http Handler Lambda annotated with API resource,
- Storage: DynamoDB single table with key/value and JSON payload
- API: Http Handler per path per method
- Security: AWS Managed resource policies and Cognito userpool with 'SRP' and authorized users and clientId
- Imports: None
- Exports: None

![](https://github.com/dnvriend/sbt-sam/blob/master/img/18_sam_example_component.png)