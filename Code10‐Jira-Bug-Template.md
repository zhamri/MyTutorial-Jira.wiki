### Bug Title:
Greeting API returns incorrect greeting or fails delegation

### Description:
The /api/greet/{name} endpoint does not produce the expected output or fails to call the service correctly.

### Steps to Reproduce:
1. Call /api/greet/Zhamri
2. Observe returned message

### Expected Result:
- Response should be "Hello Zhamri!"
- GreetingService.getMessage("Zhamri") called exactly once

### Actual Result:
(Describe the incorrect behavior)

### Severity: Medium
### Priority: High

### Attachments:
- Logs
- Screenshots
- Test results
- Stack trace