# Sample Queries

## Select
```sql
-- Simple select
select Id from users
```

```sql
-- Select field alias
select EmailId as email from users
```

```sql
-- Select all fields
select * from users
```

```sql
-- Select nested map
select Id, Email, `Address.City` as city from users
-- Notice Backtick (`) when using field path
```

```sql
-- Select expressions
select id, (age > 100) as centenarian from users
```

## Where
```sql
select * from users where Id > 20
```
```sql
select * from users where Id > 20 AND Id > 100 
```
```sql
select * from users where `Address.Country` = 'India'
```

## Order By
```sql
select * from users where Id > 50 order by Id DESC
```

```sql
select * from users where Id > 20 order by `Address.Country` ASC
```

## Limit

```sql
select * from users limit 15
```

```sql
select * from users where Id > 20  limit 15
```
```sql
select * from users where Id > 20 order by `Address.Country` DESC limit 15
```