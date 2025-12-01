## Sub-Tasks for implementing Greeting API

1. Create Controller
   - Implement /api/greet/{name}
   - Return service output via ResponseEntity

2. Update Service Logic (if needed)
   - Ensure service returns a string
   - Add any necessary null checks

3. Write Unit Tests (Mockito + TestNG)
   - Mock service
   - Stub responses
   - Add verification (verify(service, times(1)))
   - Add error scenario test

4. Add Negative/Edge Tests
   - Null input
   - Empty string
   - Special characters

5. Add CI Test Execution
   - Ensure TestNG runs in pipeline
   - Ensure coverage passes threshold

6. Code Review & Refactoring
   - Push to repo
   - Reviewer approvals