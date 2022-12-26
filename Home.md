Welcome to the FireQL wiki!

# Example SQL queries

1. Simple select

```sql
select Id from users
```

2. Select nested map
```sql
select Id, Email, `Address.City` from users
```