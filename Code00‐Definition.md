## Gherkin
- Gherkin is a simple, structured language used to write clear, human-readable acceptance criteria for software features.
- It is most commonly used in Behavior-Driven Development (BDD) tools like Cucumber, SpecFlow, Behave, and is widely used in Jira user stories.

## Why Gherkin Exists
1. Gherkin makes requirements:
   - Easy to understand
   - Unambiguous
   - Testable
   - Executable (if used with a BDD tool)
2. It bridges communication between:
   - Developers
   - Testers
   - Product owners
   - Business analysts

## Gherkin Keywords
- Feature
- Scenario
- Given
- When
- Then
- And / But

## Gherkin Principles
- One scenario tests one behaviour
- Use __Given → When → Then__ sequence
- Keep sentences short and specific
- Avoid technical implementation details

## Why It's Popular in Jira
Product owners and __QA teams__ use Gherkin because:
- It's simple English
- It forces clarity
- It removes ambiguity
- It can be converted into automated test cases
- Works perfectly as Acceptance Criteria

## Example-1
```sql
Scenario: Successful greeting
  Given the GreetingService returns "Hello Zhamri!"
  When the client calls GET /api/greet/Zhamri
  Then the API must return "Hello Zhamri!"
  And the status must be 200 OK
```

## Example-2 (Business-friendly)
```sql
Scenario: Search product
  Given a customer is on the homepage
  When they search for "iPhone"
  Then the system must show a list of iPhone products
```
1. Business people can read this easily.
2. Developers can turn it into test cases.
3. QA can use it as test scripts.






