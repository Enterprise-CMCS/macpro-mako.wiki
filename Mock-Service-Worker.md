## Introduction

[Mock Service Worker (msw)](https://mswjs.io/) is an API mocking library that allows us to write reusable mock responses and use them across any frameworks, tools, and environments. It does this by intercepting http(s), graphql, and ws requests and handling responses.

## How We Are Using It

Our mocks are contained inside the `mocks` directory. We have handlers to mock all of the front-end calls to the API and all the back-end calls to 3rd party services (AWS services, OpenSearch, Kafka, etc). The front-end, back-end, and email tests set up the mock servers in their `vitest.setup.ts` files, this allows the mocks to be used in the tests without additional set up in each test file. This reduces the amount of code needed for tests, eliminating the need to recreate the same mocks over and over again for different tests. It also prevents the tests from simply testing the mocks. Often the mocks are written too close to the actual code being tested which can cause the tests to deviate from the actual functionality. 

## Mock Data

We have mock data created for data used in the system, e.g. users, items, changelogs, etc. The handlers return this data based on the request. That allows us to have tailored responses for different use cases. 

## Introduction to msw Handler

>[!note]
> The `mocks` directory has a `consts.ts` file with the test specific environment variables. This will override the local environment variables and ensure that the endpoints are always the same. 

A handler is written using the http namespace imported from `msw` and calling a method corresponding to a http method (GET, POST, PUT, etc), which takes in the request path it should be incepting and a callback for what to do once that request is intercepted. The callbacks provide access to the params in the path, the request, and cookies sent with the request.

See the [msw documentation](https://mswjs.io/docs/basics/intercepting-requests) for more information on handling requests.

Here is an example of the handler using the path params:

```typescript
import { http, HttpResponse, PathParams } from "msw";
// ... additional imports

const defaultOSMainDocumentHandler = http.get(
  `https://vpc-opensearchdomain-mock-domain.us-east-1.es.amazonaws.com/test-namespace-main/_doc/:id`,
  async ({ params }) => {
    const { id } = params;

    // ... additional handler code
  },
);
```

Here is an example of the handler using the request body:

>[!note]
>Typescript will require that there is a type specified for the request body or it will complain about trying to access data within the request. The types for the `mocks` directory are contained in `index.d.ts`, add new types there.

```typescript
import { http, HttpResponse, PathParams } from "msw";
// ... additional imports

const defaultOSMainSearchHandler = http.post<PathParams, SearchQueryBody>(
  "https://vpc-opensearchdomain-mock-domain.us-east-1.es.amazonaws.com/test-namespace-main/_search",
  async ({ request }) => {
    const { query } = await request.json();

    // ... additional handler code
  },
);
```

### Conventions

`msw` allows you to specify handlers that the mock server should always be using. In our application, this is indicated by naming the handler `default<mocked endpoint description>Handler`. All of the default handlers are exported in an array at the end of the file. For instance, the handlers for the OpenSearch main endpoints are exported at the end of `handlers/opensearch/main.ts` like this:

```typescript
export const mainSearchHandlers = [
  defaultOSMainDocumentHandler,
  defaultOSMainMultiDocumentHandler,
  defaultOSMainSearchHandler,
  defaultUpdateHandler,
];
```

If the handler file is nested within a directory, the default handlers for each file are imported into an `index.ts` file and exported as a group. For instance, the handlers for all of the OpenSearch endpoints are exported from `handlers/opensearch/index.ts` like this:

```typescript
import { changelogSearchHandlers } from "./changelog";
import { cpocSearchHandlers } from "./cpocs";
import { indexHandlers } from "./indices";
import { mainSearchHandlers } from "./main";
import { securityHandlers } from "./security";
import { subtypeSearchHandlers } from "./subtypes";
import { typeSearchHandlers } from "./types";

export const opensearchHandlers = [
  ...changelogSearchHandlers,
  ...cpocSearchHandlers,
  ...indexHandlers,
  ...mainSearchHandlers,
  ...securityHandlers,
  ...subtypeSearchHandlers,
  ...typeSearchHandlers,
];
```

These handlers are then imported in the `handlers/index.ts` file and used to to create the default handlers for the different types of mock servers we use.

```typescript
import { apiHandlers } from "./api";
import { awsHandlers } from "./aws";
import { countiesHandlers } from "./counties";
import { opensearchHandlers } from "./opensearch";

// Handlers that mock calls to the API (used by the tests in `react-app`)
export const defaultApiHandlers = [...apiHandlers, ...countiesHandlers];

// Handlers that mock calls to 3rd party services from the API (used by the tests in `lib`)
export const defaultServiceHandlers = [...awsHandlers, ...opensearchHandlers, ...countiesHandlers];

// Handlers that mock calls to the API and 3rd party services (used by the tests in `email`)
export default [...apiHandlers, ...awsHandlers, ...opensearchHandlers, ...countiesHandlers];
```

The mock servers are actually created in the `server.ts` file using those exported handlers.

```typescript
import { setupServer } from "msw/node";

import handlers, { defaultApiHandlers, defaultServiceHandlers } from "./handlers";

// mocked server with the API handlers
export const mockedApiServer = setupServer(...defaultApiHandlers);

// mocked server with the 3rd party services handlers
export const mockedServiceServer = setupServer(...defaultServiceHandlers);

// mocked server with all of the handlers
export const mockedServer = setupServer(...handlers);
```

The `vitest.setup.ts` in each group of tests imports the correct mocked server and starts it up, like this example from `lib/vitest.setup.ts`:

```typescript
import { mockedServiceServer as mockedServer } from "mocks/server";
import { afterAll, afterEach, beforeAll, beforeEach, vi } from "vitest";
// ... additional imports

beforeAll(() => {
  // ... addition test setup
  console.log("starting MSW listener for lib tests");
  mockedServer.listen({
    onUnhandledRequest: "warn",
  });
});

beforeEach(() => {
  // ... setting all the test environment variables
});

afterEach(() => {
  // ... additional test tear down
  mockedServer.resetHandlers();
});

afterAll(() => {
  // ... additional test tear down
  mockedServer.close();
});
```

## Testing Errors and Outliers

`msw` also us to override handlers using the `use` method on the mocked server specified in the test setup. This allows us to create handlers to be used on a per test basis. Our application uses these handlers for testing error and outlier conditions. 

See the [msw documentation](https://mswjs.io/docs/best-practices/network-behavior-overrides#one-time-override) for more information on overrides.

Here is an example of an error handlers for returning a 500 error when searching for a CPOC:

```typescript
export const errorOSCpocSearchHandler = http.post(
  "https://vpc-opensearchdomain-mock-domain.us-east-1.es.amazonaws.com/test-namespace-cpocs/_search",
  () => new HttpResponse("Internal server error", { status: 500 }),
);
```

Here is an example of how to use this error handler for a single test:

```typescript
import { emptyOSCpocSearchHandler, errorOSCpocSearchHandler } from "mocks";
import { mockedServiceServer } from "mocks/server"; // must be the same mocked server that is specified in the vitest.setup.ts file
import { describe, expect, it } from "vitest";
import { handler } from "./getCpocs";
// ... additional imports

describe("getCpocs Handler", () => {
  it("should return 500 if an error occurs during processing", async () => {
    // using the same mocked server from the `vitest.setup.ts` tell it to use
    // the error handler for this instance
    mockedServiceServer.use(errorOSCpocSearchHandler);

    const event = { body: JSON.stringify({}) } as APIGatewayEvent;

    const res = await handler(event);

    expect(res.statusCode).toEqual(500);
    expect(res.body).toEqual(JSON.stringify({ message: "Internal server error" }));
  });
});
```

The override is cleared at the end of the test because we specified this in the test setup

```typescript
afterEach(() => {
  // ... additional test tear down
  mockedServer.resetHandlers();
});
```

### Conventions

In our application, the override handler are named `<override result><mocked endpoint description>Handler`, for instance `emptyOSCpocSearchHandler` or `errorOSCpocSearchHandler`. The override handlers are exported directly from the file. 

If the handler file is nested within a directory, the override handlers are exported from an `index.ts` file. For instance, the override handlers for all of the OpenSearch endpoints are exported from `handlers/opensearch/index.ts` like this:

```typescript
export { emptyOSCpocSearchHandler, errorOSCpocSearchHandler } from "./cpocs";
export {
  errorCreateIndexHandler,
  errorUpdateFieldMappingHandler,
  errorBulkUpdateDataHandler,
  rateLimitBulkUpdateDataHandler,
  errorDeleteIndexHandler,
} from "./indices";
export { errorOSMainMultiDocumentHandler } from "./main";
export { errorSecurityRolesMappingHandler } from "./security";
export { errorOSSubtypeSearchHandler } from "./subtypes";
export { errorOSTypeSearchHandler } from "./types";
```

These handlers are then exported from the `handlers/index.ts` file like this.

```typescript
export * from "./api";
export * from "./aws";
export * from "./opensearch";
```

## Helper Functions

