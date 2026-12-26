# NGINX and Certbot --- HTTPS Configuration

This guide configures NGINX as a reverse proxy for an application
running locally on port `8090`, and secures the domain with a Let's
Encrypt TLS certificate issued by Certbot.

> Replace `example.com` with your domain and `info@example.com` with an
> email address you can access.

## Step 1: Install NGINX

``` bash
sudo apt update
sudo apt install -y nginx
```

## Step 2: Create the NGINX site configuration

Create a configuration file:

``` bash
sudo nano /etc/nginx/sites-available/example.com
```

Add the following configuration. Replace the domain names as required.

``` nginx
server {
    listen 80;
    server_name example.com www.example.com;
    client_max_body_size 250m;

    location ^~ /.well-known/acme-challenge/ {
        root /var/www/certbot;
    }

    location / {
        return 301 https://$host$request_uri;
    }
}

server {
    listen 443 ssl;
    server_name example.com www.example.com;
    client_max_body_size 250m;

    ssl_certificate     /etc/letsencrypt/live/example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/example.com/privkey.pem;

    location / {
        proxy_pass http://127.0.0.1:8090;
        proxy_http_version 1.1;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Enable the site:

``` bash
sudo ln -s /etc/nginx/sites-available/example.com /etc/nginx/sites-enabled/
```

If the default site conflicts with this configuration, disable it:

``` bash
sudo rm -f /etc/nginx/sites-enabled/default
```

The HTTPS server block refers to certificate files that do not exist
until Certbot issues the certificate. Therefore, do not start or
validate this full configuration until the certificate has been issued.
Alternatively, temporarily use an HTTP-only configuration for the
initial certificate request.

## Step 3: Configure DNS and the EC2 security group

In your DNS hosted zone, create A records for:

-   `example.com` → your EC2 instance's public IPv4 address.
-   `www.example.com` → the same public IPv4 address, if you want the
    `www` hostname.

An A record maps a hostname to an IP address, not to a port.

Allow these inbound ports in the EC2 security group:

  Protocol     Port Purpose
  ---------- ------ -----------------------------------------
  TCP            80 HTTP and HTTP-01 certificate validation
  TCP           443 HTTPS traffic

Make sure the DNS records have propagated and point to the correct
public IP before requesting the certificate.

## Step 4: Install Certbot

``` bash
sudo apt update
sudo apt install -y certbot
```

## Step 5: Obtain the SSL/TLS certificate

The standalone Certbot mode temporarily starts its own web server on
port `80`. Stop NGINX first so it does not occupy that port:

``` bash
sudo systemctl stop nginx
```

Request the certificate:

``` bash
sudo certbot certonly --standalone \
  -d example.com \
  -d www.example.com \
  -m info@example.com \
  --agree-tos \
  --non-interactive
```

If you are not using the `www` hostname, remove the second
`-d www.example.com` option.

Certbot should create the certificate files under:

``` text
/etc/letsencrypt/live/example.com/fullchain.pem
/etc/letsencrypt/live/example.com/privkey.pem
```

The `--staple-ocsp` option is intentionally omitted because OCSP
stapling is not applicable to current Let's Encrypt certificates.

## Step 6: Validate the NGINX configuration

After the certificate has been issued and the certificate paths in the
HTTPS server block are correct, test the configuration:

``` bash
sudo nginx -t
```

If the test succeeds, continue. If it fails, review the error output
before starting NGINX.

## Step 7: Start and enable NGINX

``` bash
sudo systemctl start nginx
sudo systemctl enable nginx
```

Check its status:

``` bash
sudo systemctl status nginx
```

## Step 8: Verify HTTPS

Open the following URL in a browser:

``` text
https://example.com
```

The application should be reachable through NGINX, which proxies
requests to `http://127.0.0.1:8090`.

You can also test the response from the EC2 instance:

``` bash
curl -I https://example.com
```

## Certificate renewal

Let's Encrypt certificates are short-lived. Certbot typically installs a
systemd timer or scheduled renewal job. Check renewal readiness with:

``` bash
sudo certbot renew --dry-run
```

After renewal, NGINX may need to reload to use the renewed certificate.
A deploy hook can automate this:

``` bash
sudo certbot renew --deploy-hook "systemctl reload nginx"
```

## Important notes

-   The email address supplied with `-m` does not need to use your
    domain; it should be an address you can access.
-   With `certbot certonly --standalone`, NGINX must be stopped while
    Certbot uses port `80`.
-   The `/.well-known/acme-challenge/` location shown above is for the
    webroot validation method. It is not used by the standalone command.
    If you later switch to `--webroot`, create `/var/www/certbot` and
    ensure NGINX can serve that directory.
-   Do not run `nginx -t` against an HTTPS configuration that references
    certificate files that have not yet been created.
-   The reverse-proxy target `127.0.0.1:8090` assumes the application is
    listening on port `8090` on the same EC2 instance. Change it if your
    application uses a different address or port.
-   Keep the application port private; normally only ports `80` and
    `443` need to be exposed publicly.
