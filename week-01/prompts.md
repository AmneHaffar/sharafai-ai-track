# Week 01 - Prompt Engineering

## Experiment 1 - OOP Salary Refactoring

**Scope:** One completed prompt experiment. The remaining weekly experiments will be added to this file.

**Provider:** Groq  
**Model:** `openai/gpt-oss-20b`  
**Evidence:** The accompanying notebook `week01_oop_prompts.ipynb` contains both saved model responses and the evaluation notes.

### Experiment setup

Both requests used the same original salary code, model, and generation settings. Each request contained a single user message with the prompt and the original code; no conversation history was shared between the two requests.

```json
{
  "temperature": 0.6,
  "max_completion_tokens": 4000,
  "reasoning_effort": "low",
  "include_reasoning": false
}
```

### Reference code

```python
emp_names = ["Ahmad", "Sarah", "Omar"]
emp_types = ["FullTime", "PartTime", "FullTime"]
emp_hours = [160, 80, 150]

def calc_salaries():
    for i in range(len(emp_names)):
        if emp_types[i] == "FullTime":
            print(emp_names[i], emp_hours[i] * 25 + 500)
        else:
            print(emp_names[i], emp_hours[i] * 20)

calc_salaries()
```

### 1. Weak Prompt

```text
Convert this code to OOP.
```

### 2. Weak Response Summary

Created Employee and EmployeeManager classes and separated calculation from printing. However, salary calculation still used if/else, without an abstract class, inheritance, or polymorphism.

### 3. Improved Prompt

```text
Act as a Python code quality engineer.

Refactor the provided salary calculation code into clean,
object-oriented Python code.

Requirements:
1. Follow the Single Responsibility Principle.
2. Create an abstract Employee class with an abstract
   calculate_salary() method.
3. Implement FullTimeEmployee and PartTimeEmployee using
   inheritance and polymorphism.
4. Allow new employee types to be added without modifying
   the existing salary calculation logic.
5. Preserve the original salary rules and results:
   Ahmad: 4500, Sarah: 1600, Omar: 4250.

Use the provided code as your reference.

Return the complete Python code, followed by a before-and-after
comparison table explaining the main improvements.
```

### 4. Improved Response Summary

Implemented an abstract Employee class, FullTimeEmployee and PartTimeEmployee subclasses, and polymorphic salary calculation. Added a factory that creates employees and rejects unknown types.

### 5. Evaluate

Code review shows that both versions preserve the salary formulas and expected values: Ahmad 4500, Sarah 1600, and Omar 4250. The improved version meets the required class hierarchy. Adding new types still requires editing type_map, although existing salary calculation methods remain unchanged.

| Criterion | Weak prompt response | Improved prompt response |
| --- | --- | --- |
| Salary calculation | `Employee.salary()` branches on the employee type using `if/else`. | Each employee subclass implements `calculate_salary()`. |
| Abstract base class | No abstract base class. | `Employee(ABC)` declares `calculate_salary()` with `@abstractmethod`. |
| Inheritance and polymorphism | No employee subclass hierarchy. | `FullTimeEmployee` and `PartTimeEmployee` implement the shared interface. |
| Responsibilities | `Employee` calculates; `EmployeeManager` manages and prints. | Employee subclasses calculate; a factory creates objects; the caller prints. |
| Unknown employee types | Fall through to the part-time calculation. | The factory raises `ValueError`. |
| Adding a new type | Requires a change to the conditional salary logic. | Requires a new subclass and a change to the factory's `type_map`; existing salary methods stay unchanged. |
| Expected salary values from code review | Ahmad: 4500; Sarah: 1600; Omar: 4250. | The same numerical values. |

**Verification scope:** The evaluation is based on code review and arithmetic. The saved notebook does not include a separate runtime test of the generated salary code. The improved version changes the printed format by adding a colon after each name.

### 6. Iterate

Improved the general prompt by specifying the Python engineering role, SRP, abstraction, inheritance, polymorphism, extensibility, expected salaries, and a before-and-after comparison table.

The documented iteration is the change from the weak prompt to the improved prompt above. The remaining extension issue is the need to edit `type_map` when adding an employee type; no further refactor is documented in this experiment.

### 7. Why is the improved prompt better?

Clear requirements guided the model to replace conditional salary logic with separate employee subclasses. This made the response closer to the task requirements and easier to evaluate and extend.

### T-C-R-E-I mapping

| Component | Application in this experiment |
| --- | --- |
| Task | Refactor salary code into OOP, with a Python code quality engineering role. |
| Context | Preserve the salary rules and expected values, follow SRP, and support extension. |
| References | Supply the original Python code with each request. |
| Evaluate | Compare the actual responses against the requested hierarchy, responsibilities, extension behavior, and salary formulas. |
| Iterate | Replace the generic request with explicit design constraints and an output format. |

---

## Experiment 2 - SQL Optimization

### Models

- `openai/gpt-oss-20b`
- `openai/gpt-oss-120b`

### 1. Weak Prompt

```text
Make this SQL query faster.
```

### 2. Weak Response Summary

Replaced the IN subquery with JOIN and suggested indexes and partitioning. However, it retained YEAR() and SELECT *, included invalid MySQL index syntax, and estimated an unverified performance improvement of 5-10x.

### 3. Improved Prompt

```text
Act as a MySQL database performance engineer.

Optimize the provided SQL query for an orders table
containing approximately 5 million rows.

Use the provided table schemas and original query
as your reference.

Requirements:
1. Replace YEAR(created_at) with a date range to
   allow efficient index usage.
2. Replace the IN subquery with JOIN or EXISTS.
3. Select explicit columns instead of SELECT *.
4. Preserve the original query results and sorting.
5. Recommend suitable indexes and justify their use.

Return:
- The optimized SQL query.
- The CREATE INDEX statements.
- Exactly three bullet points explaining the improvements.

Do not claim measured performance improvements
without actual benchmark results.
```

### 4. Improved Response Summary

Replaced YEAR() with a date range, used INNER JOIN, selected explicit columns, and recommended composite indexes. It followed the requested output format.

### 5. Evaluation

The improved response met the main query requirements and avoided unsupported performance estimates. However, the proposed orders index is not fully covering because customer_id is missing. Actual performance was not tested.

### 6. Iteration

Specified the MySQL expert role, database size, table schemas, query constraints, index requirements, and output format. Also prohibited unverified performance claims.

### 7. Why Better?

The detailed prompt produced a more focused, structured, and technically accurate response with fewer irrelevant suggestions and unsupported claims.

### 8. Second Model Summary

GPT-OSS-120B generated the same optimized query, recommended a descending index on total, and provided more detailed explanations.

### 9. Models Comparison

Both models followed the improved prompt and produced nearly identical SQL solutions. The 120B model provided more detailed explanations, but both incorrectly described the orders index as covering. No clear performance advantage was established for either model.
