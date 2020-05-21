# SQL query examples to retrieve data for reports

Here are a few examples, you should just need to change the WHERE clause and maybe ORDER BYs.

You can also search for bookings made after/before certain dates by adding a section to the WHERE clause.

```sql
AND bookings.date >='2019-09-01'
```

## Find all ssingle bookings by individual user

```sql
SELECT 
	bookings.date, 
	bookings.notes, 
	rooms.name AS room,
	users.username AS username
FROM bookings 
LEFT JOIN users ON bookings.user_id=users.user_id 
LEFT JOIN rooms ON bookings.room_id=rooms.room_id
WHERE users.username='joe.bloggs'
AND bookings.date IS NOT NULL 
ORDER BY bookings.date ASC, rooms.name ASC
```

## Find all single bookings in the room "ICT 32" that have been made by users

```sql
SELECT 
	bookings.date, 
	bookings.notes, 
	rooms.name AS room,
	users.username AS username
FROM bookings 
LEFT JOIN users ON bookings.user_id=users.user_id 
LEFT JOIN rooms ON bookings.room_id=rooms.room_id 
WHERE rooms.name='ICT 32' 
AND bookings.date IS NOT NULL 
ORDER BY users.username
```

## Find all bookings made by members of the Science department

```sql
SELECT 
	bookings.date, 
	bookings.notes, 
	rooms.name AS room,
	users.username AS username,
	departments.name AS department
FROM bookings
LEFT JOIN users ON bookings.user_id=users.user_id 
LEFT JOIN rooms ON bookings.room_id=rooms.room_id 
LEFT JOIN departments ON users.department_id=departments.department_id 
WHERE departments.name='Science' 
AND bookings.date IS NOT NULL
ORDER BY date ASC, room ASC, username ASC
```


## Summary of Rooms and bookings by Department

```sql
SELECT 
	rooms.name AS Room,
	IF(departments.name IS NULL, "No department", departments.name) AS Department,
	COUNT(bookings.booking_id) AS Total
FROM bookings
LEFT JOIN users ON bookings.user_id = users.user_id 
LEFT JOIN rooms ON bookings.room_id = rooms.room_id 
LEFT JOIN departments ON users.department_id = departments.department_id 
WHERE bookings.date IS NOT NULL
/* Change the date range: */ 
AND bookings.date BETWEEN '2016-09-01' AND '2017-07-31'
GROUP BY rooms.room_id, departments.department_id
ORDER BY rooms.name ASC, departments.name ASC
```