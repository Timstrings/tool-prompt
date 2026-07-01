# Exercise 2: Simulated API Call (Weather Example)

## Objective: 
Practice designing prompts that mimic function calls.

## Step 1: Simulated API Call Prompt

**Prompt:**

"Simulate a weather API response for Paris today.
Return the result in this JSON format only:

````json
{
  "location": "Paris",
  "temperature_celsius": number,
  "condition": "string"
}
````

## Step 2: Example API Response (Paris)

````json
{
  "location": "Paris",
  "temperature_celsius": 18,
  "condition": "Cloudy"
}
````

---

## Step 3: Test with Different Cities

**Prompt for London:**

"Simulate a weather API response for London today.
Return the result in this JSON format only:

````json
{
  "location": "London",
  "temperature_celsius": number,
  "condition": "string"
}
````

**Response for London:**

````json
{
  "location": "London",
  "temperature_celsius": 14,
  "condition": "Rainy"
}
````

---

**Prompt for New York:**

"Simulate a weather API response for New York today.
Return the result in this JSON format only:

````json
{
  "location": "New York",
  "temperature_celsius": number,
  "condition": "string"
}
````

**Response for New York:**

````json
{
  "location": "New York",
  "temperature_celsius": 22,
  "condition": "Sunny"
}
````
---

## Step 4: Comparison of Outputs

| City     | Temperature (°C) | Condition | JSON Validity |
| -------- | ---------------- | --------- | ------------- |
| Paris    | 18               | Cloudy    | ✔             |
| London   | 14               | Rainy     | ✔             |
| New York | 22               | Sunny     | ✔             |

---

## Conclusion

* The prompt successfully simulated a weather API response by defining a clear structure with required fields.
* Each city received a correct, city-specific response following the same JSON schema.
* Outputs are consistent and machine-readable, ensuring the simulation of a real API response.
