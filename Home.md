## Welcome to Mako!

`macpro-mako` (also known as Mako or Micro) is a project by the CMS MACPRO Platform Team. The software is responsible for Medicaid, CHIP, and Waiver submissions, which are essential for customizing healthcare programs to meet state-specific needs. States submit these documents for review and approval by CMS, ensuring compliance with federal regulations while addressing their unique healthcare priorities. While `macpro-mako` is a redesign of MACPRO OneMac, the mission to be a modern submission and review portal for CMS and the States remains the same. 

***

### Brief Overview of Architecture

`macpro-mako` is built around a software pattern known as Command Query Responsibility Segregation ([CQRS](https://www.confluent.io/learn/cqrs/)), where reading and writing submissions are handled by separate systems:

- **Write**: Data is written to [Kafka](https://kafka.apache.org/documentation/#gettingStarted) in form of events.
- **Read**: Data is read from [AWS OpenSearch](https://docs.aws.amazon.com/opensearch-service/).

The endpoints are "serverless," relying on [AWS Lambdas](https://docs.aws.amazon.com/lambda), and the infrastructure is provisioned by [AWS CDK](https://docs.aws.amazon.com/cdk/v2/guide/home.html) (Cloud Development Kit). 

The stack, front to back, is written in [TypeScript](https://www.typescriptlang.org/). 

On the user-facing side of things, the frontend is built with [React](https://react.dev/), [Vite](https://vite.dev/) for bundling, and [TailwindCSS](https://tailwindcss.com/) for styling.

---

#### Contributions to the Wiki

Given the ever-evolving specifications of an active project, this Wiki is always a work in progress. If you have extra time, you're more than welcome to contribute!

