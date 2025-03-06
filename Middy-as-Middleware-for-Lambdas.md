## Context and Problem Statement

The current lambda code has a lot of duplication and at the same time uses a lot of different ways to accomplish the same thing. The code is also hard to follow and uses a lost of custom code that could be streamlined and improved by using a third-party tool.

## Considered Options

|  | Middy | Laconia | Lambda API |
| --- | --- | --- | --- |
| Link                  | [Middy](https://middy.js.org/) | [Laconia](https://laconiajs.io/) | [Lambda API](https://github.com/jeremydaly/lambda-api) |
| License               | MIT                            | Apache-2.0                       | MIT                                                    |
| Last updated          | 3/3/2025                       | 3/3/2025                         | 2/8/2025                                               |
| GitHub stars          | 3.8k                           | 328                              | 1.4k                                                   |
| Dependencies          | 2,155                          | 2,367                            | 0                                                      |
| Dependents            | 8,731                          | 20                               | 551                                                    |
| NPM weekly downloads  | 31,767                         | 158                              | 35,006                                                 |
| Major companies using |                                |                                  |                                                        |
| Sponsors              | fourTheorem, AWS               |                                  |                                                        |
| Documentation         | Good                           | Good                             | README only                                            |
| Tutorials             | Many                           | Some                             | Few                                                    |
| Philosophy            | Flexible                       | Structured                       | Structured                                             |

## Decision Outcome

Chosen options: Middy, because it seems to be the industry standard option. It is well documented, there are a lot of tutorials featuring it, and it’s similar to Express.js, so it should be the easiest for the developers to start using quickly.

### Consequences

* All options are going to require a refactor of the code