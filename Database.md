Storage and retrieval of results to disk is handled by gh_db_manager.

Each parameter is stored under in a separate sqlite3 database named <thread>-<param>.db with all spaces replaced with -.  Each database is owned and managed by a param_db object.  gh_db_manager's constructor takes a list of the threads from IO_thread_manager (an "all_op_desc" structure) and creates/reopens the database for each.

## Database Schema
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

## New Data
The gh_mon thread receives data from the io_q.  It passes a copy of it to gh_db_manager's process_data function.  This looks up the database and writes the data to the raw_data table.

The commit is quite slow (100-200ms on a Windows and probably much slower on RPI).  Inserting data into the table is quick (although the data is then in limbo).  Therefore, the data is only committed to the sqlite3 database once every MAX_COMMIT_DELAY seconds (typically 30 sec).

## Compression
The raw data would quickly become too big for easy browsing of results, and could start to fill the disk up.

Therefore raw_data is compressed into comp_data, containing the average, minimum and maximum values in a compression chunk period (Tchunk).  This chunk defaults to 10 minutes.  The comp_data timestamp is the time at the END of the chunk.

To save having yet another thread doing this data compression, a new chunk is compressed with each commit (see above), typically every 30 seconds.  If there isn't enough new data to process another chunk, the compression cycle is skipped.

The algorithm works as follows:-

* Start at the latest time in comp_data ("Tcl") or zero if there is no comp_data yet
* Find the first time Tstart in raw_data after Tcl
* Find the chunk end time, Tend=Tcl+Tchunk
* Compress the data between Tstart and Tend, timestamping it with Tend
* Repeat until there  is no more data available

![Image of Compression example](https://github.com/amj-git/greenhouse/blob/master/doc/compression1.png)





