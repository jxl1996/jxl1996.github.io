## 备份源库

```powershell
# powershell
$env:PGPASSWORD = '在这里粘贴源库密码'
pg_dump -h 127.0.0.1 -p 5432 -U 用户名 -d 数据库 -w -Fc -f ".\source.dump"

# Linux Bash 可以把 PGPASSWORD='你的密码' 直接写在命令前面，密码只对这一条命令生效。
# bash
PGPASSWORD='你的密码' pg_dump -h 127.0.0.1 -p 5432 -U 用户名 -d 数据库 -w -Fc -f ./source.dump
```

## 还原到已有的目标库

```powershell
# powershell
$env:PGPASSWORD = '在这里粘贴目标库密码'
pg_restore -h 127.0.0.1 -p 5432 -U 用户名 -d 密码 -w -1 -v ".\source.dump"

# Linux Bash 可以把 PGPASSWORD='你的密码' 直接写在命令前面，密码只对这一条命令生效。
# bash
PGPASSWORD='你的密码' pg_restore -h 127.0.0.1 -p 5432 -U 用户名 -d 数据库 -w -1 -v ./source.dump
```

## 执行完清掉临时密码

```powershell
# powershell 
# 生产环境的密码写进命令可能留在 PowerShell 历史里
Remove-Item Env:PGPASSWORD
```

