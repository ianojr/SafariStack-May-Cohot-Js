# Smart Profile & Financial Dashboard System (SPFDS v2)
### Prepared by SafariStack — Student Assignment

---

## 1. Project Overview

You are tasked with building a browser-based **Human Resources and Financial Dashboard Engine**.  
This system simulates real-world applications such as:

- HR onboarding portals  
- Payroll management dashboards  
- Basic fintech eligibility verification systems  

The application must:

- Collect user data via browser prompts  
- Process salary and eligibility rules using JavaScript  
- Render a fully styled dashboard using `document.write()` as the sole output mechanism  

---

## 2. Technology Stack

Strict stack — no external frameworks or libraries allowed.

| Layer        | Technology        | Purpose |
|--------------|------------------|---------|
| Structure    | HTML             | Foundation and document structure |
| Presentation  | CSS              | Advanced styling and layout |
| Logic        | JavaScript       | Computation, type conversion, business rules |
| Input        | prompt()         | User data collection |
| Output       | document.write() | Exclusive rendering method |

---

## 3. Input Requirements

Collect the following via `prompt()`:

| Field | Type | Description |
|------|------|-------------|
| Full Name | String | User identity |
| Age | String → Number | Convert using `parseInt()` or `Number()` |
| Monthly Salary | String → Number | Convert using `parseFloat()` or `Number()` |
| Marital Status | String → Boolean | `"true"` → true, else false |
| Favorite Football Team | String | Team preference |

---

## 4. Processing Engine

### 4.1 Type Conversion Rules

| Field | Conversion Rule |
|------|----------------|
| Age | Number conversion |
| Salary | Float conversion |
| Marital Status | Boolean conversion |

---

### 4.2 Financial Engine

Constants:

| Constant | Value |
|----------|------|
| Allowance | 5,000 |
| Tax Rate | 10% |

Calculations:

- Gross Income = Monthly Salary + Allowance  
- Tax = 10% of Gross Income  
- Net Income = Gross Income − Tax  

---

### 4.3 Business Rules Engine

| Condition | Output |
|----------|--------|
| Age ≥ 18 | Eligible to Vote |
| Age ≥ 60 | Senior Benefit Applied |
| Favorite team = "arsenal" (case-insensitive) | Performance risk detected |
| Any other team | Team registered successfully |

---

## 5. Output Requirements

### 5.1 Rendering Rule

- Only `document.write()` allowed  
- No `console.log()`  
- No DOM manipulation  

---

### 5.2 Dashboard Requirements

Your output must simulate a **professional analytics dashboard** including:

- Embedded `<style>` block  
- Card-based layout  
- KPI highlights  
- Color-coded sections  
- Clean typography hierarchy  

---

## 6. UI Structure

### 6.1 Header Card
- System title: **Smart Profile & Financial Dashboard**
- User name prominently displayed  

### 6.2 Personal Information Card
- Age  
- Marital Status  
- Voting Eligibility  

### 6.3 Financial Summary Card (Priority Section)

| Metric | Description |
|--------|-------------|
| Monthly Salary | User input |
| Allowance | Fixed value |
| Gross Income | Salary + Allowance |
| Tax Amount | 10% deduction |
| Net Income | Highlighted KPI |

---

### 6.4 Business Insight Card
- Favorite team  
- Registration message  
- Risk classification  

---

## 7. CSS Design Rules

### 7.1 Layout

- Centered dashboard container  
- Card-based grid layout  
- Flexbox or block structure  

---

### 7.2 Styling

| Element | Style |
|---------|------|
| Background | #f4f6f8 |
| Cards | Shadow + rounded corners (10–16px) |
| Typography | Arial / Inter fallback |
| Income Values | Green |
| Tax Values | Red/Orange |
| Headers | Dark blue / black |

---

## 8. Deliverables

Submit:

- Single `.html` or `.js` file  
- Fully working prompt flow  
- Accurate calculations (2 decimal precision where needed)  
- Clean dashboard rendering  
- No external dependencies  

---

## 9. Evaluation Criteria

| Criterion | Weight |
|----------|--------|
| prompt() + document.write() usage | 15% |
| Type conversion accuracy | 20% |
| Business rules correctness | 15% |
| UI completeness | 25% |
| CSS quality | 20% |
| Code structure | 5% |

---

## End of Specification
Build it like a real production-grade dashboard system.
