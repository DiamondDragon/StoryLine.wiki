Scenario consists of the following main constructs:
* **Given** block which describes setup (e.g. preparation) actions which needs to happen.
* **When** block which describes actions which perform actions to test.
* **Then** block which describes expected outcome of test scenario.
Here is example of REST service test scenario:
```c#
            Scenario.New()
                .Given()
                    .HasPerformed<CreateTransaction>()
                .When()
                    .Performs<HttpRequest, TransactionDocument>((x, t) => x
                        .Method("GET")
                        .Url($"/v1/transactions/{t.Id}"))
                .Then()
                    .Expects<HttpResponse>(x => x
                        .Status(HttpStatusCode.OK))
                .Run();
```
In this test scenario **Given** block specifies the transaction must be created before actions in **When** block are executed.