**Welcome to the api_testing wiki!**

Facing issue with database

Issue:-psycopg2.errors.InsufficientPrivilege: permission denied for relation django_migrations

Ans:-First install 
python -m pip install psycopg2

then use below command

grant all privileges on database db_movie to admin;
GRANT ALL PRIVILEGES ON ALL TABLES IN SCHEMA public to admin;
GRANT ALL PRIVILEGES ON ALL SEQUENCES IN SCHEMA public to admin;
GRANT ALL PRIVILEGES ON ALL FUNCTIONS IN SCHEMA public to admin;

