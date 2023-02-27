## The optimal size of commits in Git is a matter of personal preference and depends on the specific project and team you're working with. However, as a general guideline, it's recommended to keep each commit small and focused on a specific change or feature. This helps to keep the commit history clear and makes it easier to understand the changes that were made.

Here are a few tips to consider when deciding on the size of your commits:

Each commit should contain a logical unit of work that can be easily reviewed and tested by other team members.
Try to keep the changes within a single commit related to a specific feature or bug fix.
Avoid making too many changes in a single commit, as this can make it harder to track down bugs or revert changes if necessary.
Consider breaking up larger changes into multiple smaller commits, each with a clear and focused purpose.
Commit frequently to keep a clear and accurate history of the changes made to the project over time.
Ultimately, the optimal size of commits will depend on the specific needs of your project and team, and you may need to experiment with different approaches to find what works best for you.


## name a feature branch in Git:

feature/add-login-page
feature/update-user-profile
feature/implement-payment-gateway
feature/fix-bug-in-shopping-cart
feature/refactor-product-search-function
In general, it's a good idea to include a brief description of the feature or task that the branch is meant to address. You may also want to include a prefix like "feature/" or "bugfix/" to help differentiate between different types of branches. It's also a good practice to use lowercase letters and hyphens instead of spaces or special characters in branch names.


## Database
Use a connection pool: Use a connection pool to manage database connections and reuse existing connections where possible. This can help to improve performance and reduce the number of open connections.

Use prepared statements: Use prepared statements to prevent SQL injection attacks and improve performance.

Use transactions when necessary: Use transactions when necessary to ensure data consistency.

Set appropriate timeouts: Set appropriate timeouts for database operations to avoid blocking the application for too long in case of network or database issues.

Use SSL/TLS: Use SSL/TLS to encrypt communication with the database server to protect sensitive data.

Use connection retry mechanism: Use connection retry mechanism in case of connection lost.

Use connection pool with timeout: Use connection pool with timeout to avoid connection leak

Use appropriate isolation level: Use appropriate isolation level, such as SERIALIZABLE or READ COMMITTED, to control the level of data consistency.

Optimize queries: Optimize queries for performance and scalability.

Use a monitoring tool: Use a monitoring tool, such as Prometheus or Grafana, to monitor the performance and health of the database and the application.

It's also important to test your database configuration and code with different loads and scenarios to ensure that it can handle the expected traffic and load, and adjust settings as needed.

## Logging
Use a structured logging format: Instead of logging plain strings, use a structured logging format such as JSON, which can be easily parsed and analyzed.

Include context in log messages: Include relevant information such as request IDs, user IDs, and other metadata in log messages to make it easier to trace requests through the system.

Use different log levels: Use different log levels, such as debug, info, warning, and error, to indicate the severity of log messages.

Use a logging library: Use a logging library, such as "logrus" or "zap", that provides advanced features such as automatic log rotation and log level configuration.

Use a middleware to log all the requests and responses of your service.

Use logger that support async logging to avoid delay in logging and improve performance

Always make sure to include trace Id in the logs to help trace a request through the system

## Unit Testing
Use the built-in testing package: Go provides a built-in package called testing that includes a lot of useful functions and types for writing unit tests, such as the testing.T struct for handling test state and the testing.B struct for benchmark tests.

Write tests for every function: It's important to write a test for every function in your code. This ensures that your code is thoroughly tested and that changes won't break existing functionality.

Use table-driven tests: Table-driven tests allow you to test multiple inputs and expected outputs with a single test function. This helps to keep your test code concise and easy to read.

Isolate your tests: Your tests should be isolated from each other and from any external dependencies. This makes it easy to run tests in any order and to understand the results of a test failure.

Use test coverage: Go provides built-in support for test coverage, which allows you to see how much of your code is covered by tests. Use this feature to check that your tests are covering all the important parts of your code.

Test for errors: Make sure to test for errors and edge cases that could cause your code to panic or return unexpected results.

Test with different inputs: Test your functions with different inputs, including valid and invalid inputs, to ensure they work as expected and they don't have any bugs.

Test concurrently: Test your code concurrently to make sure it works properly under heavy loads and also to catch race conditions.

Refactor your test often: As your codebase evolves, your tests will need to change too. Make sure to refactor your tests when you make changes to your code so that they continue to be effective.


## Resilience/Scaling

Implement circuit breaking to prevent cascading failures.
Use graceful shutdown to ensure that resources are properly cleaned up during application termination.
Use load balancing and failover to distribute incoming requests and provide high availability.
Use retries with exponential backoff for failed requests.
Use timeouts to prevent requests from taking too long.
Use rate limiting to control the rate of incoming requests.
Implement health checks to monitor the health of the application.
Use a reverse proxy, such as NGINX, for SSL termination, load balancing, and routing.
Store configuration information in environment variables.
Use containerization, such as Docker, to provide environment consistency and make it easy to deploy the application.
Use a monitoring solution, such as Prometheus and Grafana, to monitor the performance and health of the application.
Implement proper error handling and logging to diagnose issues.
Use a disaster recovery plan to ensure that data is safe and that the application can recover from failures.

## HTTP Client
Use a third-party HTTP client library, such as the standard library's "net/http" or "github.com/go-resty/resty", instead of writing your own HTTP client code.
Use a connection pool to reuse existing connections and reduce overhead.
Implement timeouts to prevent requests from taking too long.
Implement retries with exponential backoff for failed requests.
Use appropriate HTTP methods (GET, POST, PUT, DELETE, etc.) for each endpoint.
Use HTTP status codes to understand the outcome of an API request.
Implement error handling to handle unexpected responses or network errors.
Use SSL/TLS for secure communication.
Use HTTP compression (e.g., gzip) to reduce bandwidth usage.
Use proper caching headers to cache API responses.
Log API requests and responses for debugging purposes.

## Pull Request Checklist
Rebase to the current parent branch before submitting your pull request.
Commits should be as small as possible. Each commit should follow the checklist below:
For code changes, add tests relevant to the fixed bug or new feature.
Pass the compile and tests - includes spell checks, formatting, etc.
Commit header (first line) should convey what changed.
Commit body should include details such as why the changes are required and how the proposed changes.

## Code Review
Identify the right developers to review your code.
Include relevant design and requirement documents with the review, and set up a meeting to provide sufficient background information if needed.
If your PR is not getting reviewed, please follow up or request another reviewer.

## Code Comments
At a minimum every function must be commented with its intended purpose and any assumptions that it makes
Function comments must always begin with the name of the function per [Effective Go](http://golang.org/doc/effective_go.html)
Function comments should be complete sentences since they allow a wide variety of automated presentations such as [godoc.org](https://godoc.org/)
The general rule of thumb is to look at it as if you were completely unfamiliar with the code and ask yourself, would this give me enough information to understand what this function does and how I'd probably want to use it?
Exported functions should also include detailed information the caller of the function will likely need to know and/or understand: