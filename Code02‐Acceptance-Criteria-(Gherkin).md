## Acceptance Criteric for implementing Greeting API 

### AC1 — Delegation to Service
```
Given the GreetingService is mocked
When a client calls GET /api/greet/Zhamri
Then GreetingService.getMessage("Zhamri") must be called exactly once
```

### AC2 — Correct Response
```
Given GreetingService returns "Hello Zhamri!"
When GET /api/greet/Zhamri is invoked
Then response body must be "Hello Zhamri!"
And status code must be 200 OK
```

### AC3 — Correct Name Forwarding
```
When GET /api/greet/{name} is called
Then the same {name} must be passed to GreetingService.getMessage(name)
```

### AC4 — Error Handling
```
Given GreetingService throws an exception
When GET /api/greet/Aiman is invoked
Then the API must return 500 Internal Server Error
And the response must not contain internal system details
```

### AC5 — No Extra Calls
```
When GET /api/greet/{name} is invoked
Then no other service methods should be called except getMessage(name)
```

