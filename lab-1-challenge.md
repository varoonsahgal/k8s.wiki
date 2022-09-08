## Part 2 - Challenge mode - adding MySQL DB for Wordpress

1. You’ll need a MySQL Docker container to be the DB for WP site
2. Containers are isolated by default, so you can put them in a docker network to
share access

```js
docker network create my-wp
```

3. Create the MySQL container and specify some setup like DB name and login info

```js
docker run --name wp-mysql -e MYSQL_ROOT_PASSWORD=root
-e MYSQL_DATABASE=wp -e MYSQL_USER=user
-e MYSQL_PASSWORD=admin --net=my-wp -d mysql:latest
```

4. Run a WP container that connects to that container:

```js
docker run --name wordpress -e WORDPRESS_DB_HOST=wp-mysql:3306
-e WORDPRESS_DB_USER=user -e WORDPRESS_DB_PASSWORD=admin
-e WORDPRESS_DB_NAME=wp --net=my-wp -p 8081:80
-d wordpress:latest
```

5. Finish setting up the site and confirm you can make posts!
6. Remember: the DB data is (currently) only stored in the container, so if you delete
the container your data goes away!