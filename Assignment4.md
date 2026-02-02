### JOINs

## 1) List all customers along with the films they have rented
```sql
SELECT
  c.customer_id,
  CONCAT(c.first_name, ' ', c.last_name) AS customer_name,
  f.film_id,
  f.title AS film_title,
  r.rental_date
FROM customer c
JOIN rental r       ON r.customer_id = c.customer_id
JOIN inventory i    ON i.inventory_id = r.inventory_id
JOIN film f         ON f.film_id = i.film_id
ORDER BY c.customer_id, r.rental_date;
```

## 2) List all customers and show their rental count (include customers with 0 rentals)
```sql
SELECT
  c.customer_id,
  CONCAT(c.first_name, ' ', c.last_name) AS customer_name,
  COUNT(r.rental_id) AS rental_count
FROM customer c
LEFT JOIN rental r ON r.customer_id = c.customer_id
GROUP BY c.customer_id, customer_name
ORDER BY rental_count DESC, c.customer_id;
```

## 3) Show all films along with their category (include films with no category)
```sql
SELECT
  f.film_id,
  f.title,
  c.name AS category_name
FROM film f
LEFT JOIN film_category fc ON fc.film_id = f.film_id
LEFT JOIN category c       ON c.category_id = fc.category_id
ORDER BY f.title;
```

## 4) Full outer join of customer + staff emails (simulate with LEFT + RIGHT + UNION)

```sql
SELECT
  c.email AS email,
  'customer' AS source
FROM customer c
LEFT JOIN staff s ON s.email = c.email

UNION

SELECT
  s.email AS email,
  'staff' AS source
FROM staff s
LEFT JOIN customer c ON c.email = s.email;
```
## 5) Find all actors who acted in the film "ACADEMY DINOSAUR"

```sql
SELECT
  a.actor_id,
  a.first_name,
  a.last_name
FROM actor a
JOIN film_actor fa ON fa.actor_id = a.actor_id
JOIN film f        ON f.film_id = fa.film_id
WHERE f.title = 'ACADEMY DINOSAUR'
ORDER BY a.last_name, a.first_name;
```

## 6) List all stores + total staff members in each store (even if store has 0 staff)
```sql 
SELECT
  st.store_id,
  COUNT(sf.staff_id) AS staff_count
FROM store st
LEFT JOIN staff sf ON sf.store_id = st.store_id
GROUP BY st.store_id
ORDER BY st.store_id;
```
## 7) Customers who rented films more than 5 times (name + total rentals)

```sql
SELECT
  c.customer_id,
  CONCAT(c.first_name, ' ', c.last_name) AS customer_name,
  COUNT(r.rental_id) AS total_rentals
FROM customer c
JOIN rental r ON r.customer_id = c.customer_id
GROUP BY c.customer_id, customer_name
HAVING COUNT(r.rental_id) > 5
ORDER BY total_rentals DESC, c.customer_id;
```