# Prepare a database directory

## install PostgreSQL
```
brew install postgresql

# check version
postgres --version
```

## define a directory in which database is created
`echo 'export PGDATA=/usr/local/var/postgres' >> ~/.bash_profile`


## Operation
```
# invoke PostgreSQL server
postgres

# display a list of databases
psql -l

# launch PostgreSQL server
pg_ctl -l /usr/local/var/postgres/server.log


# create a new user
createuser -P findechoes

# check the user was created
psql -q -c 'select * from pg_user' postgres

# create a new database
createdb findechoes-db -O findechoes

# connect the database
psql -U findechoes findechoes-db
```