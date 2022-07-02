Welcome to the question wiki!

### Authenticated User Submitted Question

```
Given I am an authenticated user
When I add a question template with Unit, a List of Topics, baseQuestion, and solutionUnits
Then the template is added to the data base with unit, baseQuestion, solutionUnits, a UUID, and a isApproved set to false 
And the template is associated with topics
```

```
Given I am an admin user
When I update a user submitted template by adding a range of variables
Then the final questions with variables are generated, isApproved is set to true, and the final questions are stored 
```

### Authenticated Admin Submitted Question

```
Given I am an authenticated admin
When I add a question template with Unit, a List of Topics, baseQuestion, solutionUnits, and a range of values for each variable
Then the template is added to the data base with unit, baseQuestion, solutionUnits, a UUID, and a isApproved set to true 
And the template is associated with topics
And the final questions with variables are generated, isApproved is set to true, and the final questions are stored 
```

### Authenticated User Search & Respond Question by Topic

```
Given I am an authenticated user
When I search for a specific topic
Then question with the given topic are displayed
```

```
Given I am an authenticated user
And I search for a specific topic
When I choose a question and respond
Then my response with final answer and explanation is stored
And other user responses are displayed
```

### Admin Responsibilities

```
Given I am an admin user
And a user adds a response that do not adhere to community standard
When I delete the response
Then the response is removed from the system
```

```
Given I am an admin user
When I delete a template
Then all questions generated from the template are deleted
```

```
Given I am an admin
When I am evaluating a question that falls under a unit not yet defined
Then I can add a new unit
```

```
Given I am an admin
When I have a unit
Then I can add multiple topics
```