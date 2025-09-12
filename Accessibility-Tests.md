## Our Accessibility Testing Philosophy

Accessibility tests ensure our application is usable by everyone.

We use the following rulesets to verify accessibility:
- [WCAG 2.0 Level A & AA Rules](https://github.com/dequelabs/axe-core/blob/develop/doc/rule-descriptions.md#wcag-20-level-a--aa-rules)
- [WCAG 2.1 Level A & AA Rules](https://github.com/dequelabs/axe-core/blob/develop/doc/rule-descriptions.md#wcag-21-level-a--aa-rules)
- [Best Practices Rules](https://github.com/dequelabs/axe-core/blob/develop/doc/rule-descriptions.md#best-practices-rules)

## Tools We Use
| Tool | Purpose |
| :--- | :--- |
| **Storybook** | a framework for building, testing, and documenting components, learn more about it [here](https://storybook.js.org/) |
| **Playwright** | a framework used by Storybook to run tests on the stories |
| **axe-core** | a test engine used by Storybook to run accessibility tests on the stories |
| **Mock Service Worker (MSW)** | Intercepts network requests and provides mocked data, acting as a fake backend for development and testing. To read more about our mock service worker strategy, please follow the [wiki](https://github.com/Enterprise-CMCS/macpro-mako/wiki/Mock-Service-Worker). |

## How to Write Stories





## How to Run Accessibility Tests

### CLI

To execute the accessibility tests on the command line, run the following command from the root directory of the project:

```sh
run test --storybook
```

### UI

To start the Storybook UI, run the following command from the the root directory of the project:

```sh
run storybook
```

This will start the Storybook server and open the browser to the Storybook page on http://localhost:6006, and it should look like this. 

<img alt="Storybook home screen" src="https://github.com/user-attachments/assets/2d6ba90e-0326-4dfb-a260-6c89b00b6979" />
