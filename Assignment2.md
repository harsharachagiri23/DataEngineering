## 1) Find duplicates in customer table (don’t use customer_id)
```sql
SELECT
  first_name, last_name, email, store_id, address_id, active, create_date,
  COUNT(*) AS dup_count
FROM customer
GROUP BY first_name, last_name, email, store_id, address_id, active, create_date
HAVING COUNT(*) > 1;
```
## 2) Number of times letter 'a' is repeated in all film descriptions

```sql
SELECT
  SUM(
    LENGTH(description) - LENGTH(REPLACE(LOWER(description), 'a', ''))
  ) AS total_a_count
FROM film;
```
```sql
```

## 3) Number of times each vowel repeats in film descriptions

```sql
SELECT
  SUM(LENGTH(description) - LENGTH(REPLACE(LOWER(description), 'a', ''))) AS a_count,
  SUM(LENGTH(description) - LENGTH(REPLACE(LOWER(description), 'e', ''))) AS e_count,
  SUM(LENGTH(description) - LENGTH(REPLACE(LOWER(description), 'i', ''))) AS i_count,
  SUM(LENGTH(description) - LENGTH(REPLACE(LOWER(description), 'o', ''))) AS o_count,
  SUM(LENGTH(description) - LENGTH(REPLACE(LOWER(description), 'u', ''))) AS u_count
FROM film;
```

## 4) Payments made by each customer
```sql
SELECT
  c.customer_id,
  CONCAT(c.first_name, ' ', c.last_name) AS customer_name,
  YEAR(p.payment_date) AS yr,
  MONTH(p.payment_date) AS mon,
  COUNT(*) AS payments_count,
  SUM(p.amount) AS total_amount
FROM customer c
JOIN payment p ON p.customer_id = c.customer_id
GROUP BY c.customer_id, customer_name, yr, mon
ORDER BY c.customer_id, yr, mon;
```

## 5) Check if a given year is a leap year

```sql
SELECT
  2024 AS given_year,
  CASE
    WHEN (2024 % 400 = 0) OR (2024 % 4 = 0 AND 2024 % 100 <> 0)
      THEN 'Leap Year'
    ELSE 'Not a Leap Year'
  END AS leap_year_check;
```

## 6) Days remaining in the current year from today

```sql
SELECT
  CURDATE() AS today,
  MAKEDATE(YEAR(CURDATE()) + 1, 1) AS next_year_start,
  DATEDIFF(MAKEDATE(YEAR(CURDATE()) + 1, 1), CURDATE()) AS days_remaining;
```

## 7) Quarter number (Q1–Q4) for payment dates

```sql
SELECT
  payment_id,
  payment_date,
  CONCAT('Q', QUARTER(payment_date)) AS quarter
FROM payment;

```

## 8) Age in years, months, days from your DOB

```sql
SELECT
  CONCAT(
    TIMESTAMPDIFF(YEAR, dob, CURDATE()), ' years, ',
    MOD(TIMESTAMPDIFF(MONTH, dob, CURDATE()), 12), ' months, ',
    DATEDIFF(
      CURDATE(),
      DATE_ADD(dob, INTERVAL TIMESTAMPDIFF(MONTH, dob, CURDATE()) MONTH)
    ),
    ' days'
  ) AS age
FROM (SELECT DATE('1999-12-03') AS dob) x;

```