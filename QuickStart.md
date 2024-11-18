# Setup and Installation

## Downloads
- Python 3.8+
- [Docker](https://docs.docker.com/desktop/setup/install/mac-install/)
- AWS CLI (can use homebrew to download)
- PostgreSQL client (psql is a good one! You can also use homebrew to download here)

## Recommended
- Postman (helps for API testing)
- PgAdmin4 (GUI for PostgreSQL)

----

## Installation Steps
1. Clone the repository:
    ```
    git clone https://github.com/nepthius/apollo_superday.git
    cd apollo_superday
    ```
2. Save the necessary vars in a .env file:
    ```
    AWS_ACCESS_KEY_ID={val}
    AWS_SECRET_ACCESS_KEY={val}
    AWS_DEFAULT_REGION={val}
    POSTGRES_USER={val}
    POSTGRES_PW={val}
    POSTGRES_HOST={val}
    POSTGRES_DB={val}
    ```
   NOTE: You can set just the 4 PostgreSQL vars if you want db access only

3. Set the vars as env variables in the terminal:
   ```
    set AWS_ACCESS_KEY_ID={val}
    AWS_SECRET_ACCESS_KEY={val}
    AWS_DEFAULT_REGION={val}
    POSTGRES_USER={val}
    POSTGRES_PW={val}
    POSTGRES_HOST={val}
    POSTGRES_DB={val}
   ```
4. Install the necessary packages
   ```
   pip install -r requirements.txt
   ```
5. Apply Migrations
   ```
   flask db upgrade
   ```

6. Start the app:
   ```
   docker-compose up --build
   ```

7. Access the app:
   http://localhost:5000/

8. Deploying Changes to ECR:

   Commit the code you have written
   ```
   git add .
   git commit -m "adding an sql injection vulnerability" [please don't actually do this]
   git push
   ```
   Once pushed, go to the apollo_superday repo. Then, click actions and select: "Deploy to Amazon ECS."
   Manually trigger the workflow - your code is now being deployed on AWS :)




