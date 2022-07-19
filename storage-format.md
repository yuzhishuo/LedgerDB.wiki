
# storage format
## ledger

key:
ledger_db_{{ledger_name}}

value:

```proto
message Ledger{
    string name = 1;
    uint32 id = 2;
    string Onwer=3;
}
```
## user

key:

ledger_user_{{user_name}}

value:

```proto
message User
{
    int64 id = 1;
    string name = 2;
    string password = 3;
    string public_key = 4;
    string attachment_ledger =5;
    Role role = 6;
}
```



