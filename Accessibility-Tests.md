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

The basics of writing stories can be found [here](https://storybook.js.org/docs/writing-stories). Our setup has some additional options.

### How to Handle Components with React Router Functionality

If the component uses `react-router` you need to use the `withRouter` decorator like this:

```typescript
import type { Meta, StoryObj } from "@storybook/react-vite";
import { reactRouterParameters, withRouter } from "storybook-addon-remix-react-router";

import { MyComponent } from "./MyComponent";

const meta = {
  title: "Feature/MyComponent",
  component: MyComponent,
  decorators: [withRouter],
  parameters: {
    reactRouter: reactRouterParameters({
      routing: {
        path: "/", // this path should match the path in the app
      },
    }),
  },
} satisfies Meta<typeof MyComponent>;
```

If the component uses `useParams` you need to also include `pathParams` when you are setting up the `withRouter` like this:

```typescript
const meta = {
  title: "Form/ActionForm",
  component: ActionForm,
  decorators: [withRouter, asStateSubmitter],
  argTypes: {
    schema: {
      control: false,
    },
  },
  parameters: {
    reactRouter: reactRouterParameters({
      location: {
        pathParams: { id: "NY-23-0007", authority: "Medicaid SPA" },
      },
      routing: {
        path: "/test/:id/:authority",
      },
    }),
  },
} satisfies Meta<typeof ActionForm>;
```

The `pathParams` can also be set per story like this

```typescript
export const Withdraw1915b: Story = {
  name: "Withdraw Package - 1915(b)",
  decorators: [asStateSubmitter],
  parameters: {
    reactRouter: reactRouterParameters({
      location: {
        pathParams: { type: "withdraw-package", authority: "1915(b)", id: TEST_1915B_ITEM._id },
      },
    }),
  },
};

export const Withdraw1915c: Story = {
  name: "Withdraw Package - 1915(c)",
  decorators: [asStateSubmitter],
  parameters: {
    reactRouter: reactRouterParameters({
      location: {
        pathParams: { type: "withdraw-package", authority: "1915(c)", id: TEST_1915C_ITEM._id },
      },
    }),
  },
};
```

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

This will start the Storybook server and open the browser to the Storybook page on http://localhost:6006. Storybook can be used for more than just accessibility tests. It is also a convenient way to develop new front end features in isolation without having to navigate through the application over and over.

<img alt="Storybook home screen" src="https://github.com/user-attachments/assets/2d6ba90e-0326-4dfb-a260-6c89b00b6979" />


To run the tests in the Storybook UI, click on the up arrow in the Run tests panel.

<img alt="Click the up arrow in the Run tests panel" src="https://github.com/user-attachments/assets/124848e5-57d8-4a26-ad48-9fa3c3a94460" />


Make sure the checkbox next to Accessibility is checked.

<img alt="Check the Accessibility checkbox" src="https://github.com/user-attachments/assets/8ad0d134-886f-4786-8d73-adc2657158e6" />


Click the Run tests button.

<img alt="Click the Run tests button" src="https://github.com/user-attachments/assets/4d8839c8-3a30-414b-9fd4-cc1e4c988d86" />


The test results will show up in the testing panel.

<img alt="tests running" src="https://github.com/user-attachments/assets/639c4b1d-1f3a-4dd7-b865-fa1a29222d5a" />


<img alt="test results" src="https://github.com/user-attachments/assets/797ffbdb-d085-4032-9e6e-f840f7350671" />


#### Handling Accessibility Errors

If there is an accessibility error, it will show up in the testing panel and the story list panel.

<img alt="accessibility error" src="https://github.com/user-attachments/assets/6e09159b-8f0b-45d7-b2bb-c3a7ac9a469a" />


Open the failing story and then click the Accessibility tab in the Add-on panel.

<img alt="accessibility panel" src="https://github.com/user-attachments/assets/bac16a70-7648-4af6-ab07-5ceae7232321" />


Click on the error to see more details. Click on the Jump to element button and the failing element will have a pulsing highlight.

<img alt="accessibility error details" src="https://github.com/user-attachments/assets/0661a23c-a719-4ff6-b136-af094168a9ef" />


This should give you the information that you need to resolve the issue. Once you save, it will re-render the story and if the issue is resolved, it will show 0 Violations in the Accessibility tab of the Add-on panel. The results in the story and testing panel won't clear until you run the tests again.

<img alt="violations resolved" src="https://github.com/user-attachments/assets/7c019375-caf8-44f9-bb62-396e4170a623" />


<img alt="after rerunning tests" src="https://github.com/user-attachments/assets/41c5900f-1292-4a35-a438-3f9547855c71" />

