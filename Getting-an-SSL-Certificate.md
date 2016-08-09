# Let's Encrypt #

1. You must have ports 80 and 443 directed to your host and docker container. NO OTHER ports are allowed (for security reasons) (I was able to get it working using ONLY port 443...)
2. Modify your local_vip.env file to contain

    ```
    export VIP_ADMIN_EMAIL=email@example.com
    KEY_DIR=/etc/letsencrypt/live/domainname.com
    if [ -e ${KEY_DIR}/cert.pem ]; then
      export VIP_HTTPD_SSL_CERT=${KEY_DIR}/cert.pem
      export VIP_HTTPD_SSL_KEY=${KEY_DIR}/privkey.pem
      export VIP_HTTPD_SSL_CHAIN=${KEY_DIR}/chain.pem
      unset KEY_DIR
    fi
    ```

    Both the domain name and email address are important. The email address is required to retrieve a lost cert, and the domain name must point to the host machine.

3. By running `./just le-cert` you are agreeing to the [Let's Encrypt Terms of Service](https://letsencrypt.org/documents/LE-SA-v1.0.1-July-27-2015.pdf). Run `./just le-cert` to get an ssl cert (that is stored internally in the ssl volume)

4. Every 60-90 days, run `./just le-renew` to get an updated cert. Make this a cron job maybe.
