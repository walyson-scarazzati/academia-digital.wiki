# Postgres Course Setup

## Docker Postgres Setup

Create Docker container with Postgres database:

    docker create --name gym_db -e POSTGRES_PASSWORD=root-p 5432:5432 postgres:13.1-alpine

Start container:

    docker start gym_db

Stop container:

    docker start gym_db

Connection Info:

    JDBC URL: `jdbc:postgresql://localhost:5432/postgres`

    Username: `postgres`

    Password: `Welcome`

Note: This stores the data inside the container - when you delete the container, the data is deleted as well.

## Application Database Setup

Create the Database:

    psql> create database conference_app;

Setup the Tables:

    psql -d conference_app -f create_tables.sql

Install the Data:

    psql -d conference_app -f insert_data.sql

## Docker commands

- Stop container: ```docker-compose down```

- List running containers: ```docker container ps```

- List stopped containers: ```docker container ps```

- To remove the container ```docker rm idContainer```

- List images: ```docker images```

- Remove images: ```docker rmi idImagem```

