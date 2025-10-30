# Defensive Programming Examples

We added 7 different types of input validation to the signup form:

1. Name validation
2. Age validation with range checks
3. Password complexity requirements
4. Email validation
5. Phone number validation
6. Employer/company name validation
7. Username validation


## 1. Name Validation

**Link to code:** [[validation.ts - validateName function](https://github.com/CSCI-40500-Fall-2025/project-project-10/blob/51ea14cbab29371dff0e8ba08687ae6326d4f9fa/client/src/validation.tsx#L1-L26)

### What it does:
Checks that names follow the rules from Chapter 8 slide 60:
- Must be 2-40 characters long
- Has to start with a letter
- Can only have letters, hyphens, and apostrophes
- Can't have `--` or quoted text like `'name'`

### Examples:
- ✓ "John" - valid
- ✓ "Mary-Jane" - valid
- ✓ "O'Brien" - valid
- ✗ "J" - too short
- ✗ "123John" - can't start with number
- ✗ "John--Doe" - no double hyphens


## 2. Age Validation

**Link to code:** [[validation.ts - validateAge function](https://github.com/CSCI-40500-Fall-2025/project-project-10/blob/51ea14cbab29371dff0e8ba08687ae6326d4f9fa/client/src/validation.tsx#L28-L47)

### What it does:
Makes sure age is a real number and within a realistic range. This prevents crashes from numbers that are too big or too small.

### Why this matters:
The slides say that checking number ranges prevents two problems:
1. Crashes from overflow/underflow
2. Bad data getting into the database

### Examples:
- ✓ 25 - valid
- ✓ "30" - valid (gets converted to number)
- ✗ 17 - too young
- ✗ 150 - unrealistic
- ✗ "abc" - not a number


## 3. Email Validation

**Link to code:** [[validation.ts - validateEmail function](https://github.com/CSCI-40500-Fall-2025/project-project-10/blob/51ea14cbab29371dff0e8ba08687ae6326d4f9fa/client/src/validation.tsx#L49-L66)

### What it does:
Checks if email is in the right format using a regex pattern.

This checks for:
- Letters/numbers before the @
- An @ symbol
- A domain name
- A period and extension (.com, .edu, etc.)

### Examples:
- ✓ "user@example.com" - valid
- ✓ "john.doe@school.edu" - valid
- ✗ "notanemail" - no @
- ✗ "@example.com" - nothing before @
- ✗ "user@" - no domain


## 4. Phone Number Validation

**Link to code:** [[validation.ts - validatePhoneNumber function](https://github.com/CSCI-40500-Fall-2025/project-project-10/blob/9bce9568a1f79d8124488d9e69c26c9f3fdabad8/client/src/validation.tsx#L68-L83)

### What it does:
Makes sure phone numbers are exactly 10 digits with no spaces or dashes.

### Examples:
- ✓ "5551234567" - valid
- ✗ "555-123-4567" - has dashes
- ✗ "(555) 123-4567" - has parentheses
- ✗ "123456789" - only 9 digits


## 5. Password Complexity

**Link to code:** [[validation.ts - validatePasswordComplexity function](https://github.com/CSCI-40500-Fall-2025/project-project-10/blob/9bce9568a1f79d8124488d9e69c26c9f3fdabad8/client/src/validation.tsx#L86-L117)

### What it does:
Makes sure passwords are strong enough by requiring:
- At least 8 characters
- At least one uppercase letter
- At least one lowercase letter
- At least one number
- At least one special character (!@#$%^&* etc.)
- Maximum 128 characters (prevents buffer overflow)

### Examples:
- ✓ "Pass123!" - valid
- ✗ "password" - no uppercase, number, or special char
- ✗ "Pass123" - no special character
- ✗ "Pass1!" - too short


## 6. Employer/Company Name Validation

**Link to code:** [[validation.ts - validateEmployer function](https://github.com/CSCI-40500-Fall-2025/project-project-10/blob/9bce9568a1f79d8124488d9e69c26c9f3fdabad8/client/src/validation.tsx#L120-L139)

### What it does:
Checks that company names are reasonable and don't have weird characters.

### Rules:
- 2-100 characters
- Can have: letters, numbers, spaces, hyphens, &, periods, commas, parentheses

### Examples:
- ✓ "Google" - valid
- ✓ "AT&T Inc." - valid
- ✓ "Smith & Co." - valid
- ✗ "A" - too short
- ✗ "Company$$$" - weird characters


## 7. Username Validation

**Link to code:** [[validation.ts - validateUsername function](https://github.com/CSCI-40500-Fall-2025/project-project-10/blob/9bce9568a1f79d8124488d9e69c26c9f3fdabad8/client/src/validation.tsx#L141-L158)

### What it does:
Checks usernames like how we check names.

### Rules:
- 3-20 characters
- Must start with a letter
- Can have: letters, numbers, underscores
- No double underscores `__`

### Examples:
- ✓ "john_doe" - valid
- ✓ "user123" - valid
- ✗ "ab" - too short
- ✗ "123user" - can't start with number
- ✗ "user__name" - no double underscores


## How It Works

**Link to code:** [[App.tsx - SignupForm component](https://github.com/CSCI-40500-Fall-2025/project-project-10/blob/9bce9568a1f79d8124488d9e69c26c9f3fdabad8/client/src/App.tsx#L357-L573)

### I added validation in two places:

1. **When you leave a field (onBlur):**
   - Checks if what you typed is valid
   - Shows an error message if it's wrong

2. **When you click submit:**
   - Checks all fields
   - Won't let you submit if there are errors
   - Shows which fields need to be fixed
