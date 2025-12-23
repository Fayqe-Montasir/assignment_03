## sql queries

### query 1: retrieve booking details with customer and vehicle information
```sql
select booking_id, u.name as customer_name, v.name as vehicle_name, start_date, end_date, b.status 
from bookings b
join vehicles v on b.vehicle_id = v.vehicle_id
join users u on u.user_id = b.user_id;
```

**Explanation:** This query uses joins to bring together related data from three tables—bookings, users, and vehicles—into a single result.It clearly shows which customer made a booking, which vehicle was booked, and the booking time period along with its status.Such a query is especially helpful for tracking reservations, assisting customer support, and preparing detailed booking reports.

### query 2: find vehicles that have never been booked
```sql
select v.*
from vehicles v
left join bookings b on v.vehicle_id = b.vehicle_id
where b.vehicle_id is null
order by v.vehicle_id;
```

**Explanation:** This query finds vehicles that have never been booked by checking for vehicles without any related booking records.It uses a LEFT JOIN to include all vehicles and then filters out those that do not have matching entries in the bookings table.This is useful for identifying underutilized vehicles and making better decisions about fleet management and resource allocation.

### query 3: find available vehicles of specific type
```sql
select * 
from vehicles
where status = 'available' and type = 'car';
```

**Explanation:** This query selects vehicles by applying conditions on their availability status and vehicle type.It displays only those cars that are currently available for rent.This helps both customers and staff quickly check real-time availability and make rental decisions easily.

### query 4: find frequently booked vehicles
```sql
select v.name as vehicle_name, count(b.booking_id) as total_bookings
from vehicles v
join bookings b on v.vehicle_id = b.vehicle_id
group by v.vehicle_id, v.name
having count(b.booking_id) > 2;
```

**Explanation:** This query examines booking trends by calculating how many times each vehicle has been rented.It groups booking records by vehicle and filters the results to include only vehicles with more than two bookings.This helps identify popular and high-demand vehicles, which is useful for fleet planning and business decisions.