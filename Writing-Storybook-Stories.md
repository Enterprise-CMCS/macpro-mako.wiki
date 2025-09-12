The basics of writing stories can be found [here](https://storybook.js.org/docs/writing-stories). Our setup has some additional options.

## How to Handle Components with React Router Functionality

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

## How to Handle Components with Authentication

If the component requires the user to have a certain role, you can use one of the user decorators like this:

```typescript
import type { Meta, StoryObj } from "@storybook/react-vite";
import { asCmsRoleApprover, asHelpDesk, asStateSystemAdmin } from "../../../.storybook/decorators";

import { MyComponent } from './MyComponent';
 
const meta = {
  component: MyComponent,
} satisfies Meta<typeof MyComponent>;
 
export default meta;
type Story = StoryObj<typeof meta>;

export const StateUser: Story = {
  name: "State System Admin",
  decorators: [asStateSystemAdmin],
};

export const CmsUser: Story = {
  name: "CMS Role Approver",
  decorators: [asCmsRoleApprover],
};

export const HelpDeskUser: Story = {
  name: "Help Desk User",
  decorators: [asHelpDesk],
};
```

These are the available user role decorators:
- asLoggedOut
- asStateSubmitter
- asStateSystemAdmin
- asDefaultCmsUser
- asCmsReviewer
- asCmsRoleApprover
- asHelpDesk
- asSystemAdmin

This uses the MSW authentication handlers and mock users.