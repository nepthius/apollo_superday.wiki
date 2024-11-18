# Welcome to the apollo_superday wiki!

## Overview

This project is built with flask and a PostgreSQL db, and hosted on AWS.

Flask is used to create api endpoints

Psycopg2 is used to connect Flask with PostgreSQL

### Flask

Api endpoints:

1. /vehicle [GET]: returns all vehicles currently stored in the database

   input -> none || output -> json representation of all vehicles

2. /vehicle [POST]: creates a vehicle with the specified vin 

   input -> json representation of a vehicle || output -> json representation of created vehicle

3. /vehicle/<str:vin> [GET]: returns a vehicle with the specified vin

   input -> none || output -> json representation of vehicle with specified vin

4. /vehicle/<str:vin> [DELETE]: deletes a vehicle with the specified vin

   input -> none || output -> none

5. /vehicle/<str:vin> [PUT]: updates a vehicle with the specified vin 

   input -> full json representation of vehicle || output -> json representation of vehicle with specified vin

6. /vehicle/<str:vin> [PATCH]: updates a vehicle with the specified vin

   input -> json representation of an attribute of vehicle || output -> json representation of vehicle with specified vin



