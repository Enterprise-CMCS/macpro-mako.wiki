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

## The 10,000ft View

The macpro-mako project is a redesign of MACPRO Onemac. The mission to be a modern submission and review portal for select CMS data remains the same, but the architecture is different in some important ways.
Architecture

A diagram is often the best way to communicate the architecture:

![image](https://github.com/user-attachments/assets/a2305c3a-3f4f-42a4-a95d-f2c3c4c632d6)

## Development Metrics (DORA)

We programmatically publish a set of Development metrics that align to the DevOps Research and Assesment (DORA) standards. Those metrics can be viewed [here](https://enterprise-cmcs.github.io/macpro-mako/metrics/dora).

## AWS Resources

You can view and download a list of all aws resources this project uses for higher environments [here](https://enterprise-cmcs.github.io/macpro-mako/metrics/aws).

## Contingency and restore

Operational guidance for rebuilding the OneMAC / Mako AWS environment after loss of deployed infrastructure:

- [[OneMAC Complete AWS Environment Contingency Plan]]
- [[Complete AWS Environment Restore]]

---

## OneMAC to SMART

The Architecture for the connectio to smart illustrated the design of 

<img width="1377" height="768" alt="image" src="https://github.com/user-attachments/assets/f3d9b50a-9876-41ea-a247-40baad9bf8ec" />


