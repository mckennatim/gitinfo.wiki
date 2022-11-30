<[home](Home)
# racknerd-Sitebuil


## setup
https://www.digitalocean.com/community/tutorials/how-to-install-linux-nginx-mysql-php-lemp-stack-on-ubuntu-22-04


    sudo scp -r /home/ root@107.175.134.21:/
copy sites-available from sitebuilt.net(old) to 107.75.134.21 keeping default and `		fastcgi_pass unix:/run/php/php8.1-fpm.sock;`

    sudo scp -r /etc/nginx/sites-available/ root@107.175.134.21:/etc/nginx/


sudo mongodump --db soauth --out /var/backups/mongo/$(date +'%m-%d-%y')
sudo mongodump --db demiot --out /var/backups/mongo/$(date +'%m-%d-%y')

sudo scp -r /home/services/iot/broker/node_modules root@107.175.134.21:/home/services/iot/broker

sudo scp -r /var/backups/s3/mongo root@107.175.134.21:/var/backups/s3

sudo scp -r /usr/local/lib/tm/scripts/vendor root@107.175.134.21:/usr/local/lib/tm/scripts

rsync -avz /var/lib/mysql/* root@apps.sitebuilt.net:/var/backups/sitebuilt/mysql