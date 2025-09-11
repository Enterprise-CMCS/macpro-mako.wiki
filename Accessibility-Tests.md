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

<img alt="Storybook home screen" src="https://github.com/user-attachments/assets/2d6ba90e-0326-4dfb-a260-6c89b00b6979" />

To run the tests in the Storybook UI, click on the up arrow in the Run tests panel.

<img alt="Click the up arrow in the Run tests panel" src="https://github.com/user-attachments/assets/124848e5-57d8-4a26-ad48-9fa3c3a94460" />

Make sure the checkbox next to Accessibility is checked.

<img alt="Check the Accessibility checkbox" src="https://github.com/user-attachments/assets/7e09d06b-958a-4274-ba06-87494218ad6b" />

Click the Run tests button.

<img alt="Click the Run tests button" src="https://github.com/user-attachments/assets/cd8dfccc-9b6b-4736-89ee-aee590162782" />

The test results will show up in the testing panel.

<img alt="See results in the testing panel" src="https://github.com/user-attachments/assets/5addcdaa-43a4-4e93-97f5-6b27cf75e63b" />

#### Handling Accessibility Errors

If there is an accessibility error, it will show up in the testing panel and the story list panel.

<img alt="accessibility error" src="https://github.com/user-attachments/assets/6e09159b-8f0b-45d7-b2bb-c3a7ac9a469a" />

Open the failing story and then click the Accessibility tab in the Add-on panel.

<img alt="accessibility panel" src="https://github.com/user-attachments/assets/bac16a70-7648-4af6-ab07-5ceae7232321" />

