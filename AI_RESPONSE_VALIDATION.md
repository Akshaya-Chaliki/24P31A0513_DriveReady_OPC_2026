# AI Response Validation

## Python Example

```python
import json

response = '{"status": "success", "message": "Task completed"}'

try:
    data = json.loads(response)

    if "status" in data and "message" in data:
        print("Valid response structure")
    else:
        print("Missing required fields")

except json.JSONDecodeError:
    print("Invalid JSON response")
