< [home](home)

# mysql

changing password

https://www.techrepublic.com/article/how-to-set-change-and-recover-a-mysql-root-password/

    ALTER USER 'root'@'localhost' IDENTIFIED BY 'PASSWORD';

IGNORE sudo: unable to resolve host racknerd-sitebuilt: Name or service not known    

    CREATE TABLE test.todo_list (
        item_id INT AUTO_INCREMENT,
        content VARCHAR(255),
        PRIMARY KEY(item_id)
    );

    INSERT INTO test.todo_list (content) VALUES ("My first important item");

    SELECT * FROM test.todo_list;

https://www.itzgeek.com/how-tos/linux/ubuntu-how-tos/install-phpmyadmin-with-nginx-on-ubuntu-22-04.

$cfg['blowfish_secret'] = 'CfX1la/aG83gx1{7rADus,iqz8RzeV8x'; /* YOU MUST FILL IN THIS FOR COOKIE AUTH! */

sudo ln -s /usr/share/phpMyAdmin/ /var/www/html/phpmyadmin

    mkdir /usr/share/phpMyAdmin/config
    chown www-data:www-data /usr/share/phpMyAdmin/config
    chmod 750 /usr/share/phpMyAdmin/config

    CREATE USER 'root'@'localhost' IDENTIFIED BY 'xxxxx';
    GRANT ALL PRIVILEGES ON *.* TO 'root'@'localhost';
    FLUSH PRIVILEGES;

    GRANT ALL PRIVILEGES ON `%`.* TO 'root'@'localhost';
    

    CREATE USER 'tim'@'localhost' IDENTIFIED BY 'xxxxx';
    GRANT ALL PRIVILEGES ON *.* TO 'tim'@'localhost';
    FLUSH PRIVILEGES;

    GRANT ALL PRIVILEGES ON `%`.* TO 'tim'@'localhost';
    
    ALTER USER 'root'@'localhost' IDENTIFIED BY 'xxxxx';
    ALTER USER 'tim'@'localhost' IDENTIFIED BY 'xxxxx';

    sudo systemctl stop mysql
    sudo systemctl start mysql

    NOTE: root access through phpmyadmin does not work on racknerd