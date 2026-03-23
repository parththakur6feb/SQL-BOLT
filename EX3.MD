# Exercise-3

---

## 1. Find all the Toy Story movies
```sql
SELECT * FROM film
WHERE title LIKE 'Toy Story%';
```

---

## 2. Find all the movies directed by John Lasseter
```sql
SELECT * FROM film
WHERE director = 'John Lasseter';
```

---

## 3. Find all the movies (and director) not directed by John Lasseter
```sql
SELECT title, director FROM film
WHERE director != 'John Lasseter';
```

---

## 4. Find all the WALL-* movies
```sql
SELECT * FROM film
WHERE title LIKE 'WALL-_';
```

---