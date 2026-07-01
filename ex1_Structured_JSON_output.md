# Exercise 1: Structured JSON Output

## Objective: 
Create prompts that produce structured machine-readable output.

# Exercise 1: Structured JSON Output

## Objective

Create prompts that produce structured, machine-readable JSON output and verify consistency.

---

## Step 1: Unstructured Prompt

“List three cities with their populations.”

### Example Output (Unstructured)

Tokyo – 14 million
Paris has about 2.1 million people
New York City: 8.5 million

**Issue:**
* Format is inconsistent.
* Population values are written differently (words, abbreviations).
* Not machine-readable.

---

## Step 2: Structured JSON Prompt

“Return the following in valid JSON format only.
Do not include explanations or extra text.
Use this schema:

```json
[
  {
    "city": "string",
    "population": number
  }
]
```

---

## Test 1

**Input:**
“List three cities with their populations.”

**Output:**

```json
[
  {
    "city": "Tokyo",
    "population": 14000000
  },
  {
    "city": "Paris",
    "population": 2100000
  },
  {
    "city": "New York City",
    "population": 8500000
  }
]
```

---

## Test 2

**Input:**
“List three European cities with their populations.”

**Output:**

```json
[
  {
    "city": "Berlin",
    "population": 3700000
  },
  {
    "city": "Madrid",
    "population": 3200000
  },
  {
    "city": "Rome",
    "population": 2800000
  }
]
```

---

## Verification Checklist

| Requirement                        | Result |
| ---------------------------------- | ------ |
| Valid JSON syntax                  | ✔      |
| Correct schema                     | ✔      |
| Numeric population values          | ✔      |
| No extra text outside JSON         | ✔      |
| Consistent formatting across tests | ✔      |

---

## Conclusion

The unstructured prompt produces inconsistent, human-readable text.
The structured prompt enforces strict JSON formatting, ensuring machine-readability and consistency across multiple inputs.
