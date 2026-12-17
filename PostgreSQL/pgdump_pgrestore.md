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
pg_restore -h 127.0.0.1 -p 5432 -U 用户名 -d 数据库 -w -1 -v ".\source.dump"

# Linux Bash 可以把 PGPASSWORD='你的密码' 直接写在命令前面，密码只对这一条命令生效。
# bash
PGPASSWORD='你的密码' pg_restore -h 127.0.0.1 -p 5432 -U 用户名 -d 数据库 -w -1 -v ./source.dump


# 注意：--no-owner（大写 -O）的作用是跳过恢复备份里记录的对象所有者。新建的普通表、schema 和函数会归执行还原的角色所有。
pg_restore -h 127.0.0.1 -p 5432 -U 用户名 -d 数据库 -w -1 -v --no-owner ".\source.dump"
PGPASSWORD='你的密码' pg_restore -h 127.0.0.1 -p 5432 -U 用户名 -d 数据库 -w -1 -v --no-owner ./source.dump
```

同一个 PowerShell 窗口、两个库用同一账号密码时，第二段可以省掉给 `PGPASSWORD` 赋值的那一行。密码里的 `$`、`&`、空格可以直接粘贴。如果密码本身有单引号 `'`，在命令里写成两个 `''`。例如密码 `abc'def` 写成 `'abc''def'`



## 执行完清掉临时密码

```powershell
# powershell 
# 生产环境的密码写进命令可能留在 PowerShell 历史里
Remove-Item Env:PGPASSWORD
```



## 宝塔安装的用法

如果是通过宝塔「PostgreSQL 管理器」装在服务器本机的，通常可以在 `/www/server/pgsql/bin/` 找到 `pg_dump` 和 `pg_restore`。你之前那台服务器的 PG 日志就在 `/www/server/pgsql/logs`，可以先查这个目录。

在宝塔终端或 SSH 里执行：

```bash
/www/server/pgsql/bin/pg_dump --version
/www/server/pgsql/bin/pg_restore --version
```

**两条都能输出版本号，就可以直接用。** 如果只输入 `pg_dump` 报 `command not found`，但完整路径能运行，把之前备份命令里的 `pg_dump` 换成 `/www/server/pgsql/bin/pg_dump` 即可，还原同理。

如果完整路径也提示文件不存在，可以查一下宝塔目录下的实际位置：

```bash
find /www/server -maxdepth 4 \( -name pg_dump -o -name pg_restore \) -print
```

