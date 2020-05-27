Storage and retrieval of results to disk is handled by gh_db_manager.

Each parameter is stored under in a separate sqlite3 database named <thread>-<param>.db with all spaces replaced with -.  Each database is owned and managed by a param_db object.  gh_db_manager's constructor takes a list of the threads from IO_thread_manager (an "all_op_desc" structure) and creates/reopens the database for each.

# Database Schema
There are 3 tables in each database:-

`CREATE TABLE raw_data (`
                            `timestamp integer PRIMARY KEY,`
                            `val integer);`

`CREATE TABLE comp_data (`
                            `timestamp integer PRIMARY KEY,`
                            `avg integer,`
                            `min integer,`
                            `max integer);`

`CREATE TABLE meta_data (`
                            `key text,`
                            `val text);`

raw_data contains the actual data.
comp_data contains a compressed version of the data.
meta_data contains the parameter description (as provided by IO_thread) plus a couple of extra items.  For example:-

| key | val |
|--|--|
|pdesc|Light Illuminance|
|ptype|light|
|pdatatype|float|
|pmin|0|
|pmax|100000|
|punits|lx|
|val_comp_mult|1.000000e+00|
|Tchunk|600000|

The data value is multiplied by val_comp_mult then rounded prior to storage, to reduce the size of the data.  val_comp_mult is chosen based on ptype (there is a lookup table in gh_db_manager).

Tchunk is the length of time of each chunk of compressed data (defaults to 10 minutes, but the thread can override this when the db is created).

