## Config app variables

First, run this command on the terminal inside the project directory to create a `.env` file.
```
nano .env
```
Then add this inside the `.env` file
```
SECRET_KEY="a12b9af2eb5a96ch8rl1e1c6771e525b30fa2c8"
SQLALCHEMY_DATABASE_URI="postgresql://myuser:mypassword@postrgres:5432/my_app"

MAIL_SERVER="smtp.gmail.com"
MAIL_PORT=465
MAIL_USERNAME="example@gmail.com"
MAIL_PASSWORD="********"
MAIL_USE_TLS=False
MAIL_USE_SSL=True
```
## Config Database variables

Run this command on the terminal inside the project directory to create a `.env_db` file.
```
nano .env
```
Then add this inside the `.env_db` file
```
POSTGRES_USER="myuser"
POSTGRES_PASSWORD="mypassword"
POSTGRES_DB="my_app"
```

## Setting up Nginx

First, launch the app with this command
```
docker-compose up -d
```
and then run
```
docker-compose -f local-docker-compose.yml stop
```
```
docker-compose -f local-docker-compose.yml down
```
This will stop the app and create a new folder named `./nginx-conf/production`. Then add anginx.conf file inside this folder by running the following commands
```
cd nginx-conf/production
nano nginx.conf
```
Add this inside the nginx.conf file, replacing `domain.extension` with your domain (e.g. mystite.com )

```
server {
	listen 80;
	server_name domian.extension www.domain.extension;

	location / {
		return 301 https://$host$request_uri;
	}

	location /.well-known/acme-challenge/ {
      root /var/www/certbot;
  }
}
server {
	listen 443 ssl;
	server_name domian.extension www.domain.extension;

	ssl_certificate /etc/letsencrypt/live/domain.extension/fullchain.pem;
	ssl_certificate_key /etc/letsencrypt/live/domain.extension/privkey.pem;

	include /etc/letsencrypt/options-ssl-nginx.conf;
	ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem;

	location / {
		proxy_set_header Host $host;
		proxy_set_header X-Real-IP $remote_addr;
		proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
		proxy_set_header X-Forwarded-Proto $scheme;
		proxy_set_header Upgrade $http_upgrade;
		proxy_set_header Connection "Upgrade";
		proxy_set_header Access-Control-Allow-Origin '*';
		proxy_pass http://web:5000;
	}
}
```
## init-letsencrypt.sh

First, add domain and email address to `init-letsencrypt.sh` (in lines 8 to 12)
```
domains=(domain.extension www.domain.extension)
rsa_key_size=4096
data_path="./data/certbot"
email="example@gmail.com" # Adding a valid address is strongly recommended
staging=0 # Set to 1 if you're testing your setup to avoid hitting request limits
```

Then, run the script
```
chmod +x init-letsencrypt.sh
```
```
./init-letsencrypt.sh
```
Now, run the server
```
docker-compose up -d
```






