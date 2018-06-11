마리아 디비에서 

ERROR 1524 (HYOO): Plugin 'unix_socket' is not loaded 가 떴을 때의 대처법


sudo service mariadb stop

sudo mysqld_safe --skip-grant-tables &

mysqld_safe Logging to syslog.

mysql -u root -p
