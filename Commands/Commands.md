# Commands Used

## Update Ubuntu

```bash
sudo apt update
sudo apt upgrade -y
```

## Install Apache

```bash
sudo apt install apache2 -y
```

## Install MariaDB

```bash
sudo apt install mariadb-server -y
```

## Install PHP

```bash
sudo apt install php php-mysql php-gd php-curl php-mbstring php-xml unzip git -y
```

## Clone DVWA

```bash
git clone https://github.com/digininja/DVWA.git
```

## Move DVWA

```bash
sudo mv DVWA /var/www/html/
```

## Permissions

```bash
sudo chown -R www-data:www-data /var/www/html/DVWA
sudo chmod -R 755 /var/www/html/DVWA
```

## Restart Apache

```bash
sudo systemctl restart apache2
```

## MariaDB

```sql
CREATE DATABASE dvwa;
CREATE USER 'dvwa'@'localhost' IDENTIFIED BY 'p@ssw0rd';
GRANT ALL PRIVILEGES ON dvwa.* TO 'dvwa'@'localhost';
FLUSH PRIVILEGES;
```