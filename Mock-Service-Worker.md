## Introduction

[Mock Service Worker (msw)](https://mswjs.io/) is an API mocking library that allows us to write reusable mock responses and use them across any frameworks, tools, and environments. It does this by intercepting http(s), graphql, and ws requests and handling responses.

## How We Are Using It

Our mocks are contained inside the `mocks` directory. We have handlers to mock all of the front-end calls to the API and all the back-end calls to 3rd party services (AWS services, OpenSearch, Kafka, etc). The front-end, back-end, and email tests set up the mock servers in their test setup script, that way they can be used in the tests without additional set up. This reduces the amount of code needed for tests, eliminating the need to recreate the same mocks over and over again for different tests. It also prevents the tests from simply testing the mocks. Often the mocks are written too close to the actual code being tested which can cause the tests to deviate from the actual functionality. 

## Mock Data

We have mock data created for users, items, changelogs, etc. The handlers return this data based on the request. That allows us to have tailored responses for different use cases. 

## Introduction to msw Handler

```typescript
const defaultOSMainDocumentHandler = http.get(
  `https://vpc-opensearchdomain-mock-domain.us-east-1.es.amazonaws.com/test-namespace-main/_doc/:id`,
  async ({ params }) => {
    const { id } = params;

    if (id == GET_ERROR_ITEM_ID) {
      return new HttpResponse("Internal server error", { status: 500 });
    }
    const itemId = id && Array.isArray(id) ? id[0] : id;
    const item = items[itemId] || null;
    return item
      ? HttpResponse.json(item)
      : HttpResponse.json({
          found: false,
        });
  },
);
```

## Testing Errors



## Helper Functions

