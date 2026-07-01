# Exercise 3: Chaining Prompts for Agent Flow

## Objective: 
Combine multiple prompts to simulate a tool-using agent.

## Overview of the Agent Flow

1. **User Query** → Capture what the user is asking.
2. **Tool Simulation** → Call a simulated weather API in structured JSON format.
3. **Final Response** → Convert structured data into a natural-language reply.

---

## Step 1: Capture the User Query

**Prompt (User Input Stage):**
“What’s the temperature in Paris today?”

**Extracted Intent:**

* Location: Paris
* Requested data: Temperature

---

## Step 2: Simulate Weather API Call

**Prompt (Tool Simulation Stage):**
Simulate a weather API response for Paris today.
Return only valid JSON with the following schema:

* location (string)
* temperature_celsius (number)
* condition (string)

**Simulated API Response:**

```json
{
  "location": "Paris",
  "temperature_celsius": 17,
  "condition": "Partly Cloudy"
}
```
---

## Step 3: Format Final User Response

**Prompt (Response Formatting Stage):**
Using the JSON data below, generate a natural-language answer for the user.

Input:

```json
{
  "location": "Paris",
  "temperature_celsius": 17,
  "condition": "Partly Cloudy"
}
```

**Final Output to User:**

The current temperature in Paris is 17°C with partly cloudy conditions.

---

# Second Test Case

---

## Step 1: User Query

“What’s the temperature in Tokyo today?”

---

## Step 2: Simulated API Response

```json
{
  "location": "Tokyo",
  "temperature_celsius": 9,
  "condition": "Clear"
}
```

---

## Step 3: Final Answer

The current temperature in Tokyo is 9°C with clear skies.

---

# Chained Process Summary

| Stage  | Purpose                | Output Type      |
| ------ | ---------------------- | ---------------- |
| Step 1 | Understand user intent | Natural language |
| Step 2 | Simulate tool call     | Structured JSON  |
| Step 3 | Format final response  | Natural language |

---

## Conclusion

This chaining method simulates how an agent:

1. Interprets a user request
2. Calls an external tool (API)
3. Transforms structured data into a readable response
