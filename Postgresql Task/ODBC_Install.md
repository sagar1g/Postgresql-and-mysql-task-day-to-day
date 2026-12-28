# Install psqlODBC 15.00.0000 from Source (SUSE Linux)

Run all commands as `root`, one at a time.

| Item | Path |
|---|---|
| Source folder | `/home/infra.mg/psqlodbc-15.00.0000` |
| PostgreSQL | `find on server` |
| Driver install location | `/usr/psqlodbc15` |
| ODBC driver config | `/etc/unixODBC/odbcinst.ini` |

> Change these paths if the `find` results on your server are different.

## 1. Check packages

```bash
rpm -q gcc
rpm -q make
rpm -q unixODBC
rpm -q unixODBC-devel
```

Install any that are missing:

```bash
zypper install gcc make unixODBC unixODBC-devel
```

## Source packages

``` sql
wget https://ftp.postgresql.org/pub/odbc/versions.old/src/psqlodbc-15.00.0000.tar.gz

```


## 2. Find the required files

```bash
find / -name pg_config -type f 2>/dev/null
find / -name libpq-fe.h 2>/dev/null
find / -name "libpq.so*" 2>/dev/null
find / -name sql.h 2>/dev/null
find / -type d -name "psqlodbc-15*" 2>/dev/null
```

## 3. Configure

```bash
cd /home/infra.mg/psqlodbc-15.00.0000
make distclean
```

`make distclean` may show an error if nothing was built before. This is safe to ignore.

```bash
./configure --prefix=/usr/psqlodbc15 --with-unixodbc --with-libpq=/opt/postgresql-15.6 LDFLAGS="-Wl,-rpath,/opt/postgresql-15.6/lib"
```

## NOTE:-

```
sometime while we excute configure command we get below error

configure: error: libpq library version >= 9.2 is required

To sloved this we need to install postgresql devel pacakges

```

## 4. Build and install

```bash
make
make install
```

## Note:- 

``` sql
Somtime while we excute make command we get below error

psqlodbc.h:112:10: fatal error: sql.h: No such file or directory
 #include <sql.h>
          ^~~~~~~
solution:- 
rpm -q unixODBC
install unixODBC

```


## 5. Check the driver

```bash
find /usr/psqlodbc15 -name "psqlodbc*.so"
ldd /usr/psqlodbc15/lib/psqlodbcw.so
```

No line should say `not found`.

## 6. Configure ODBC

Back up the file:

```bash
cp -p /etc/unixODBC/odbcinst.ini /etc/unixODBC/odbcinst.ini.bak
```

Edit it:

```bash
vi /etc/unixODBC/odbcinst.ini
```

Set these two lines, then save with `:wq`:

```ini
Driver=/usr/psqlodbc15/lib/psqlodbcw.so
Driver64=/usr/psqlodbc15/lib/psqlodbcw.so
```

## 7. Verify and test

```bash
odbcinst -q -d -n PostgreSQL
odbcinst -q -s
isql -v DSN_NAME DB_USER 'DB_PASSWORD'
```

`Connected!` means the driver is working. Restart your application afterwards.

## Rollback

```bash
cp -p /etc/unixODBC/odbcinst.ini.bak /etc/unixODBC/odbcinst.ini
```

## Troubleshooting

| Error | Fix |
|---|---|
| `libpq library version >= 9.2 is required` | Check the `--with-libpq` path |
| `libpq header not found` | Check that `libpq-fe.h` exists under the PostgreSQL folder |
| `sql.h: No such file or directory` | Install `unixODBC-devel`, then repeat from step 3 |
| `not found` in `ldd` output | Check the `LDFLAGS` path, then repeat from step 3 |
