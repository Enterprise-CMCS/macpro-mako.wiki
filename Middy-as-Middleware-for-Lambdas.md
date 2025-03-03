## Context and Problem Statement

The current lambda code has a lot of duplication and at the same time uses a lot of different ways to accomplish the same thing. The code is also hard to follow and uses a lost of custom code that could be streamlined and improved by using a third-party tool.

## Considered Options

* [Middy](https://middy.js.org/)
* [Laconia](https://laconiajs.io/)
* [Lambda API](https://github.com/jeremydaly/lambda-api)

## Decision Outcome

Chosen options: Middy, because it seems to be the industry standard option. It is well documented, there are a lot of tutorials featuring it, and it’s similar to Express.js, so it should be the easiest for the developers to start using quickly.

### Consequences

* All options are going to require a refactor of the code

## Pros and Cons of the Options

### Middy

|GitHub stars|Last updated|NPM weekly downloads|
|:---:|:---:|:---:|
|3.8k|2 days ago|31,997|

* Good, well documented
* Good, recommended by AWS
* Good, a lot of people seem to be using it and writing tutorials on it
* Good, similar to Express, which developers have experience with
* Neutral, more flexible
* Good, being actively updated

### Laconia

|GitHub stars|Last updated|NPM weekly downloads|
|:---:|:---:|:---:|
|328|6 months ago|250|

* Good, well documented
* Neutral, more structured
* Neutral, strong point of view
* Bad, doesn't seem to have been updated recently

### Lambda API

|GitHub stars|Last updated|NPM weekly downloads|
|:---:|:---:|:---:|
|1.4k|3 weeks ago|42,924|

* Bad, the documentation is broken
* Good, actively being updated
* Good, seems to be popular
