# Tiivistetyt asennusohjeet

Jos palvelinta ollaan asentamassa aimmin luotuun virtuaalikoneeseen, asennus voidaan tehdä tämän tiivistetyn ohjeen mukaisesti. Ohjeessa ne tehdään `sudo`-komennon avulla.

## Käyttäjän luominen

Tehdään ensimmäisestä käyttäjästä `sudoers`-ryhmän jäsen. Jos olet kirjautunut pääkäyttötunnuksella (`root`) voit tehdä luonnin suoraan. Jos olet tavallisena käyttäjänä, vaihda pääkäyttäjäksi ensin. Korvaa `mikav` käyttämälläsi tunnuksella.

```
su -l
```
```
usermod -aG sudo user
```
Käynnistä kone uudelleen ja kirjaudu ensimmäisen käyttäjän tunnuksella.

## Tarvittavien pakettien asennus
Asenna tarvittavat kirjastot:

```
sudo apt-get install postgresql postgresql-contrib
```

```
sudo apt-get install nginx
```
```
sudo apt install git
```
```
sudo apt install python3-pip
```
```
sudo apt install python3-venv
```
## Tietokannan luonti
Aseta `postgres`-käyttäjän salasana:
```
sudo passwd postgres
```
Vaihda käyttäjäksi `postgres`
```
sudo su postgres
```
Käynnistä SQL-tulkki:
```
psql
```
Luo tietokanta `varasto` ja käyttäjä `stockuser` sekä määrittele käyttöoikeudet:
```sql
CREATE USER stockuser WITH PASSWORD 'Q2werty7';
CREATE DATABASE varasto;
ALTER DATABASE varasto OWNER TO stockuser;
GRANT ALL PRIVILEGES ON DATABASE varasto TO postgres;
```
Poistu tulkista ja palaa takaisin ensimmäiseksi käyttäjäksi:
```
\q
```
```shell
exit
```
```shell
exit
```
## Repositorion kloonaus
Varmista, että olet ensimmäisenä käyttäjänä (`user`) kotihakemistossa.

Kloonaa **Githubista** sovelluksen repositorio:
```
git clone https://github.com/dildorababaerova/varasto
```
Siirry `varasto`-hakemistoon:
```shell
cd varasto
```
## Virtuaaliympäristön luonti
Luo Python-virtuaaliympäristö:
```
python3 -m venv .venv
```
Aktivoi virtuaaliympäristö:
```shell
source .venv/bin/activate
```
## Django
Asenna Djangoprojektin riippuvuudet:
```
pip install -r requirements.txt
```
Avaa `.env`-tiedosto nano editorilla:
```
nano .env
```
Tee tiedostoon seuraavat asetukset:
```
DB_NAME=varasto
DB_USER=stockuser
DB_PASSWORD=Q2werty7
DB_HOST=localhost
DB_PORT=5432
```
Tallenna ja poistu `ctrl`+`o` , `enter`, `ctrl`+`x`

Suorita migraatio:
```
python manage.py migrate
```
Luo staattiset elementit:
```
python manage.py collectstatic
```
## Gunicorn-asennus
Asenna Gunicorn-palvelin:
```
pip install gunicorn
```
## Palveluiden automaattinen käynnistys

Siirry hakemistoon `/etc/systemd/system/`
```shell
cd /etc/systemd/system/
```
Luo tiedosto `gunicorn.socket`:
```
sudo nano gunicorn.socket
```
Lisää tiedostoon seuraavat rivit:
```
[Unit]
Description=gunicorn socket

[Socket]
ListenStream=/run/gunicorn.sock
# Our service won't need permissions for the socket, since it
# inherits the file descriptor by socket activation.
# Only the nginx daemon will need access to the socket:
SocketUser=www-data
SocketGroup=www-data
# Once the user/group is correct, restrict the permissions:
SocketMode=0660

[Install]
WantedBy=sockets.target
```
Tallenna muutokset `ctrl`+`o`, `enter`, `ctrl`+`x`

Luo tiedosto `gunicorn.service`
```
sudo nano gunicorn.service
```
Lisää tiedostoon seuraavat rivit:
```
[Unit]
Description=gunicorn daemon
Requires=gunicorn.socket
After=network.target

[Service]
# gunicorn can let systemd know when it is ready
Type=notify
NotifyAccess=main
# the specific user that our service will run as
User=user
Group=user
# this user can be transiently created by systemd
# DynamicUser=true
RuntimeDirectory=varasto
WorkingDirectory=/home/user/varasto
ExecStart=/home/user/varasto/.venv/bin/gunicorn order_from_stock.wsgi
ExecReload=/bin/kill -s HUP $MAINPID
KillMode=mixed
TimeoutStopSec=5
PrivateTmp=true
# if your app does not need administrative capabilities, let systemd know
# ProtectSystem=strict

[Install]
WantedBy=multi-user.target
```
Tallenna muutokset `ctrl`+`o`, `enter`, `ctrl`+`x`

Tee symbolinen linkki soketille
```shell
sudo systemctl enable --now gunicorn.socket
```

## NGINX-konfiguraatio
Siirry hakemistoon `/etc/nginx/sites-enabled/`:
```shell
cd /etc/nginx/sites-enabled/
```
Muokkaa tiedostoa `default`:
```
sudo nano default
```
Muokkaa oletussivun lataus `location /` muotoon:
```
        # Redirect home to Gunicorn server's socket defined in etc/systemd/system/gunicorn.sock
	location / {
        	proxy_pass http://unix:/run/gunicorn.sock;
    	}
```
Luo määritys staattisille tiedostoille:
```shell
        # Redirect path to static files to correct directory
        location /static/ {
                alias /home/user/varasto/staticfiles/;
        }
```
Tallenna muutokset `ctrl`+`o`, `enter`, `ctrl`+`x`

Anna tarvittavat oikeudet ensimmäisen käyttäjän kotihakemistoon:
```
sudo chmod 711 /home/user
```
Anna tarvittavat oikeudet ensimmäisen käyttäjän varastohakemistoon:
```
sudo chmod 711 /home/user/varasto
```
Anna tarvittavat oikeudet ensimmäisen staattisiin tiedostoihin:
```
sudo chmod 755 /home/user/varasto/staticfiles
```
Käynnistä kone uudelleen ja testaa toimivatko sivut oikein.
