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
### Create the file respository configuration:
```sh
sudo sh -c 'echo "deb http://apt.postgresql.org/pub/repos/apt $(lsb_release -cs)-pgdg main" > /etc/apt/sources.list.d/pgdg.list'
```
### Import the repository signing key:
```sh
wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -
```
### Update the package lists:
```sh
sudo apt-get update
```
### Install latest PostgreSQL version:
```sh
sudo apt-get -y install postgresql
```
### Change PostgreSQL super user password:
```sh
sudo -u postgres psql postgres
\password postgres
```