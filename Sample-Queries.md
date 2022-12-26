Please note that fields names are case sensitive.

# Select
1. Simple select

```sql
select Id from users
```

2. Select field alias
```sql
select EmailId as email from users
```

3. Select nested map
```sql
select Id, Email, `Address.City` as city from users
```
Notice Backtick (`) when using field path

# Where

# Limit