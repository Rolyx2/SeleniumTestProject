# How to Add Tests in Postman

This document explains how to add and use tests in Postman for API testing.

## Table of Contents
1. [What is Postman](#what-is-postman)
2. [Importing the Collection](#importing-the-collection)
3. [How to Add Tests in Postman](#how-to-add-tests-in-postman)
4. [Test Examples](#test-examples)
5. [Running Tests](#running-tests)

## What is Postman

Postman is a popular tool for API testing. It allows you to:
- Send HTTP requests (GET, POST, PUT, DELETE, etc.)
- Automate API testing
- Create request collections
- Write tests to validate responses

## Importing the Collection

This project includes a ready-to-use collection with test examples (`Postman_Collection.json`).

### Steps to Import:
1. Open Postman
2. Click the **Import** button in the top left corner
3. Select the `Postman_Collection.json` file from this repository
4. The "Example API Test Collection" will appear in your workspace

## How to Add Tests in Postman

### Method 1: Through the Tests Tab in a Request

1. Open a request in Postman
2. Navigate to the **Tests** tab (below the request URL)
3. Write JavaScript code for your tests
4. Save the request

### Method 2: Through Scripts in a Collection

1. Right-click on the collection
2. Select **Edit**
3. Navigate to the **Tests** tab
4. Add tests that will execute for all requests in the collection

## Test Examples

### Basic Tests

#### Check Status Code
```javascript
pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});
```

#### Check Response Time
```javascript
pm.test("Response time is less than 500ms", function () {
    pm.expect(pm.response.responseTime).to.be.below(500);
});
```

#### Check Content Type
```javascript
pm.test("Response is JSON", function () {
    pm.response.to.be.json;
});
```

### Validating Response Data

#### Check Field Existence
```javascript
pm.test("Response has 'data' field", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData).to.have.property('data');
});
```

#### Check Field Value
```javascript
pm.test("User ID is 1", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.userId).to.eql(1);
});
```

#### Check Data Type
```javascript
pm.test("ID is a number", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.id).to.be.a('number');
});
```

### Working with Environment Variables

#### Saving Data
```javascript
pm.test("Save user ID", function () {
    var jsonData = pm.response.json();
    pm.environment.set("userId", jsonData.id);
});
```

#### Using Variables in Tests
```javascript
pm.test("Check saved user ID", function () {
    var savedId = pm.environment.get("userId");
    var jsonData = pm.response.json();
    pm.expect(jsonData.id).to.eql(parseInt(savedId));
});
```

### JSON Schema Validation

```javascript
const schema = {
    "type": "object",
    "required": ["id", "name", "email"],
    "properties": {
        "id": { "type": "number" },
        "name": { "type": "string" },
        "email": { "type": "string" }
    }
};

pm.test("Response matches schema", function () {
    var jsonData = pm.response.json();
    pm.expect(tv4.validate(jsonData, schema)).to.be.true;
});
```

### Array Validation

```javascript
pm.test("Response is an array", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData).to.be.an('array');
});

pm.test("Array is not empty", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData.length).to.be.above(0);
});

pm.test("First item has id", function () {
    var jsonData = pm.response.json();
    pm.expect(jsonData[0]).to.have.property('id');
});
```

### Header Validation

```javascript
pm.test("Content-Type is application/json", function () {
    pm.response.to.have.header("Content-Type");
    pm.expect(pm.response.headers.get("Content-Type")).to.include("application/json");
});
```

## Running Tests

### Running a Single Request
1. Select a request in the collection
2. Click the **Send** button
3. Test results will appear in the **Test Results** tab

### Running the Entire Collection
1. Click on the collection
2. Click the **Run** button (or use Runner)
3. Select the requests to execute
4. Click **Run [collection name]**
5. View all test results

### Using Collection Runner
1. Open Collection Runner (via menu or Runner button)
2. Select the collection
3. Configure parameters:
   - Number of iterations
   - Delay between requests
   - Data file (for data-driven testing)
4. Click **Run**

## Useful Postman Commands

### Common Checks
- `pm.response.to.have.status(code)` - check status code
- `pm.response.to.be.ok` - check successful response (2xx)
- `pm.response.to.be.json` - check JSON format
- `pm.expect(value).to.eql(expected)` - exact equality
- `pm.expect(value).to.include(substring)` - check inclusion

### Working with Environment
- `pm.environment.set("name", value)` - set variable
- `pm.environment.get("name")` - get variable
- `pm.globals.set("name", value)` - set global variable
- `pm.globals.get("name")` - get global variable

### Working with Response
- `pm.response.json()` - get JSON from response
- `pm.response.text()` - get response text
- `pm.response.code` - get status code
- `pm.response.responseTime` - get response time
- `pm.response.headers.get("header-name")` - get header

## Additional Resources

- [Official Postman Documentation](https://learning.postman.com/)
- [Postman Test Scripts Examples](https://learning.postman.com/docs/writing-scripts/script-references/test-examples/)
- [Chai Assertion Library](https://www.chaijs.com/api/bdd/) - used in Postman for assertions

## Integration with Existing Project

This project uses Selenium for UI testing. You can use Postman for:
- Testing APIs used by the web application
- Preparing test data before Selenium tests
- Verifying backend after UI operations
- Comprehensive testing (API + UI)

It's recommended to use both approaches for complete test coverage.
