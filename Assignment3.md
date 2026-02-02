### Subquery

## 1) Display all customer details who have made more than 5 payments

```sql
SELECT c.*
FROM customer c
JOIN payment p ON p.customer_id = c.customer_id
GROUP BY c.customer_id
HAVING COUNT(p.payment_id) > 5;
```

## 2) Find the names of actors who have acted in more than 10 films

```sql
SELECT
  a.first_name,
  a.last_name,
  COUNT(fa.film_id) AS film_count
FROM actor a
JOIN film_actor fa ON fa.actor_id = a.actor_id
GROUP BY a.actor_id, a.first_name, a.last_name
HAVING COUNT(fa.film_id) > 10
ORDER BY film_count DESC;
```

## 3) Find the names of customers who never made a payment

```sql
SELECT c.first_name, c.last_name
FROM customer c
LEFT JOIN payment p ON p.customer_id = c.customer_id
WHERE p.payment_id IS NULL;
```

## 4) List all films whose rental rate is higher than the average rental rate of all films

```sql
SELECT film_id, title, rental_rate
FROM film
WHERE rental_rate > (SELECT AVG(rental_rate) FROM film)
ORDER BY rental_rate DESC;
```
## 5) List the titles of films that were never rented
```sql
SELECT f.title
FROM film f
LEFT JOIN inventory i ON i.film_id = f.film_id
LEFT JOIN rental r ON r.inventory_id = i.inventory_id
WHERE r.rental_id IS NULL
GROUP BY f.film_id, f.title
ORDER BY f.title;
```
## 6) Display the customers who rented films in the same month as customer with ID 5
```sql 
SELECT DISTINCT
  c.customer_id,
  c.first_name,
  c.last_name
FROM customer c
JOIN rental r ON r.customer_id = c.customer_id
WHERE DATE_FORMAT(r.rental_date, '%Y-%m') IN (
  SELECT DISTINCT DATE_FORMAT(r2.rental_date, '%Y-%m')
  FROM rental r2
  WHERE r2.customer_id = 5
)
ORDER BY c.customer_id;
```
## 7) Find all staff members who handled a payment greater than the average payment amount

```sql
SELECT DISTINCT
  s.staff_id,
  s.first_name,
  s.last_name
FROM staff s
JOIN payment p ON p.staff_id = s.staff_id
WHERE p.amount > (SELECT AVG(amount) FROM payment);
```

## 8) Show the title and rental duration of films whose rental duration is greater than the average

```sql 
SELECT title, rental_duration
FROM film
WHERE rental_duration > (SELECT AVG(rental_duration) FROM film)
ORDER BY rental_duration DESC, title;
```
## 9) Find all customers who have the same address as customer with ID 1
```sql 
SELECT c.customer_id, c.first_name, c.last_name, c.address_id
FROM customer c
WHERE c.address_id = (SELECT address_id FROM customer WHERE customer_id = 1)
  AND c.customer_id <> 1;
```

## 10) List all payments that are greater than the average of all payments

```sql 
SELECT *
FROM payment
WHERE amount > (SELECT AVG(amount) FROM payment)
ORDER BY amount DESC, payment_date;
```