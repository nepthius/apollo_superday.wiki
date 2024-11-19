(q) How to interact with PostgreSQL without pgadmin?

(a) To access postgres on the command-line:
psql -h <hostname> -U <username> -d <database>

You will then be prompted for the rds password (located in your .env file!)