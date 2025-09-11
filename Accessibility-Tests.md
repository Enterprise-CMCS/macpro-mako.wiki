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

## How to Run Accessibility Tests

### CLI

To execute the accessibility tests on the command line, run the following command from the root directory of the project:

```
run test --storybook
```

### UI

To start the Storybook UI, run the following command from the the root directory of the project:

```
run storybook
```

This will start the Storybook server and open the browser to the Storybook page on http://localhost:6006.

<img width="1259" height="930" alt="Storybook home screen" src="https://github.com/user-attachments/assets/2d6ba90e-0326-4dfb-a260-6c89b00b6979" />

To run the tests in the Storybook UI, click on the up arrow in the Run tests panel.

<img width="1337" height="932" alt="Click the up arrow in the Run tests panel" src="https://github.com/user-attachments/assets/2b145b02-6146-4158-82fb-60048fc1a716" />

Make sure the checkbox next to Accessibility is checked.

<img width="1428" height="927" alt="Check the Accessibility checkbox" src="https://github.com/user-attachments/assets/2a59a287-d35c-4586-8aa0-5b26b1ef1538" />

Click the Run tests button.

<img width="1383" height="930" alt="Click the Run tests button" src="https://github.com/user-attachments/assets/eaca67f6-772e-47e3-a028-c9eb1f99c14b" />

The test results will show up in the testing panel.

<img width="1387" height="929" alt="View the test results in the panel" src="https://github.com/user-attachments/assets/1eb4bbc6-950f-4b9e-b366-a031e05297e4" />
