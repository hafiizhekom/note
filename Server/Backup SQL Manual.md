# 1. Remote Server
```
ssh <user_server>@<address_server>
```

# 2. List Container
```
docker ps
```

# 3. Dump DB From Container
```
docker exec <container> mysqldump -u <your_user_db> -p'<your_password_db>' <your_db> > <path_temp_server_backup>
```

# 4. Get Backup from Server
```
scp <user_server>@<address_server>:<path_temp_server_backup> <path_local_location>
```

# 5. Restore
```
./vendor/bin/sail mysql <nama_db> < <path_local_location>
```