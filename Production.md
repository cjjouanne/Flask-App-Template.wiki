## Nginx

 Change the current configuration on `nginx-conf/nginx.conf`to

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

	ssl_certificate /etc/letsencrypt/live/localhost/fullchain.pem;
	ssl_certificate_key /etc/letsencrypt/live/localhost/privkey.pem;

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

## docker-compose
Uncomment line 24 to enable production server for the flask app, and comment on the line 22
```
    command:
      # Development (comment production line and uncomment development line)
      # "python3 run.py"
      # Production (comment development line and uncomment production line)
      "gunicorn --bind 0.0.0.0:5000 wsgi:app"
``` 

Uncomment lines 44-50 to enable **certbot** service:

```
  ...
    logging:
      driver: json-file
  certbot:
    image: certbot/certbot
    volumes:
      - ./data/certbot/conf:/etc/letsencrypt
      - ./data/certbot/www:/var/www/certbot
    entrypoint:
      - "/bin/sh -c 'trap exit TERM; while :; do certbot renew; sleep 12h & wait $${!}; done;'"
  redis:
  ...
```

##