Certainly! Here's a GitHub Wiki description for the code's features using GitHub Wiki syntax:

# Discount Code Feature

The discount code feature allows users to generate and apply discount codes for price reductions. This feature includes two functions: `generate` and `applyDiscountCode`. Let's explore each function in detail.

## Generate Function

The generate function is responsible for generating a discount code and inserting it into the database.

### Usage

```javascript
generate(req, res)
```

### Request Body

- `amount` (number): The discount amount.
- `expiration` (string): The expiration date of the discount code.

### Response

If the discount code is generated successfully and inserted into the database, the function returns a JSON response with a status code of 200 and the message "Discount created successfully."

If the discount code generation fails, the function returns a JSON response with a status code of 404 and the message "Generate discount fail."

If any server error occurs during the process, the function returns a JSON response with a status code of 500 and the message "Server Error."

## applyDiscountCode Function

The applyDiscountCode function applies a discount code to a price and calculates the discounted price.

### Usage

```javascript
applyDiscountCode(req, res)
```

### Request Body

- `discountCode` (string): The discount code to apply.
- `price` (number): The original price.

### Response

If the discount code is found in the database and has not expired, the function calculates the discounted price and returns a JSON response with a status code of 200 and the discounted price.

If the discount code has expired, the function returns a JSON response with a status code of 400 and the message "Discount code has expired."

If the discount code is not found in the database, the function returns a JSON response with a status code of 404 and the message "Discount code not found."

If any server error occurs during the process, the function returns a JSON response with a status code of 500 and the message "Server Error."

---

Please note that this code may be susceptible to SQL injection attacks. It is recommended to use parameterized queries or prepared statements to sanitize user inputs before executing SQL queries in order to mitigate this vulnerability.