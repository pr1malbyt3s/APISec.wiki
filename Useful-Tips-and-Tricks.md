# APISec Wiki
### Create a Secret Key:
```python
python -c 'import secrets; print(secrets.token_hex())
```
## Install PostgreSQL:
### Download psycopg2:
```sh
pip install psycopg2-binary
```
### Install latest PostgreSQL version:
```sh
sudo apt-get -y install postgresql postgresql-contrib
```
### Assign a password to `postgres` user:
```sh
sudo passwd postgres
```
### Start PostgreSQL Service:
```sh
sudo service postgresql start
```
### Change PostgreSQL super user password:
```sh
sudo -u postgres psql postgres
\password postgres
```