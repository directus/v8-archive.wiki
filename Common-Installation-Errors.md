### Problem
`Undefined class constant 'MYSQL_ATTR_USE_BUFFERED_QUERY'`

### Reason
PDO MySQL client is not installed/enabled

### Solution

Install PHP MySQL client

```shell
# PHP 5
sudo apt-get install php5-mysql

# PHP 7
sudo apt-get install php7.0-mysql