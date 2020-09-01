```python
#! /usr/bin/env python
# -*- coding: utf-8 -*-
# vim:fenc=utf-8

"""
test db impl:

- sqlite
- gdbm

Inspired by: http://eliang.blogspot.com/2011/07/python-shelve-vs-sqlite3.html
"""

import shelve, sqlite3

n = 8000000

def test_sqlite3():
    conn = sqlite3.connect('test.s3db')
    cur = conn.cursor()
    cur.execute("""CREATE TABLE IF NOT EXISTS [mydict] (
    [key] VARCHAR(255) PRIMARY KEY NOT NULL, 
    [value] VARCHAR(255) NOT NULL)""")
    for i in range(n):
        cur.execute("INSERT INTO [mydict] (key, value) VALUES (?, ?)", (str(i), str(i*2)))

    conn.commit()
    cur.close()
    conn.close()

def test_shelve():
    d = shelve.open("test.shlv")
    for i in range(n):
        d[str(i)] = str(i*2)
    d.close()


def read_shelve():
    d = shelve.open("test.shlv")
    for i in range(n):
        assert d[str(i)] == str(i*2)
    d.close()


def read_sqlite3():
    conn = sqlite3.connect('test.s3db')
    cur = conn.cursor()
    for i in range(n):
        res = cur.execute("SELECT [value] from [mydict] where [key] = ?", (str(i),))
        for row in res:
            assert row[0] == str(i *2)
    cur.close()
    conn.close()
```

Ipython gives me:

```
In [94]: %time test_shelve()
CPU times: user 24.1 s, sys: 24.5 s, total: 48.6 s
Wall time: 50.6 s

In [95]: %time test_sqlite3()
CPU times: user 24.8 s, sys: 444 ms, total: 25.3 s
Wall time: 26.4 s

In [96]: %time read_shelve()
CPU times: user 26 s, sys: 9.17 s, total: 35.1 s
Wall time: 35.1 s

In [97]: %time read_sqlite()
CPU times: user 32.1 s, sys: 15 s, total: 47.1 s
Wall time: 47.1 s

```

And

```
$ ls -lah
-rw-r--r--  1 jack users 322M 9月   1 22:46 test.s3db
-rw-r--r--  1 jack users 746M 9月   1 22:46 test.shlv
```