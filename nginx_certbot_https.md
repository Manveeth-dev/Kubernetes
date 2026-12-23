# NGINX and Certbot -- HTTPS Configuration

## Step 1: Install NGINX

``` bash
sudo apt update && sudo apt install -y nginx
```

## Step 2: Configure NGINX

Create a configuration file using `conf.txt` in
`/etc/nginx/sites-enabled/`.

## Step 3: Stop NGINX

``` bash
sudo systemctl stop nginx
```

## Step 4: Map the domain

Create an A record in the hosted zone pointing to the public IP of the
EC2 machine.

## Step 5: Install Certbot and create an SSL certificate

``` bash
sudo apt install -y certbot
sudo certbot certonly --standalone \
  -d example.com \
  --staple-ocsp \
  -m info@example.com \
  --agree-tos \
  --noninteractive
```

## Step 6: Validate NGINX configuration

``` bash
sudo nginx -t
```

## Step 7: Open ports in the EC2 security group

  Protocol     Port
  ---------- ------
  HTTP           80
  HTTPS         443

## Step 8: Start NGINX

``` bash
sudo systemctl start nginx
```

## Important notes

-   Replace `example.com` with your domain and `info@example.com` with
    your actual email address (it need not belong to your domain).
-   Keep NGINX stopped during standalone certificate generation. The
    screenshot also shows the start command under Step 3; it has been
    placed under Step 8 instead.
-   `--staple-ocsp` is reproduced from the screenshot but is obsolete
    for current Let's Encrypt certificates. Remove it if unsupported.
-   An A record maps to an IP address, not a port.
-   The screenshot does not include the contents of `conf.txt`;
    configure the certificate paths after issuance before validating the
    HTTPS configuration.
-   Step 8's command is inferred from the visible heading and earlier
    start command because the bottom of the screenshot is obscured.
