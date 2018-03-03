# On computer
You can build the application on your computer from the source code (maven and jdk 1.8+ required)
```
mvn clean install
```

# On the raspberry

Install raspbian or any other distribution (no UI needed).
## Java
Install java jre 8+
```
sudo apt-get install oracle-java8-jdk
```
## Mongodb
Install mongodb-server

```
sudo apt-get install mongodb-server
```

## Nginx
```
sudo apt-get install nginx
```

## Backend server

Copy the jar from the `target` folder. You can use scp or filezilla.

```
sudo mv *.jar /opt/bar-o-matic.jar
sudo chmod +x /opt/bar-o-matic.jar
sudo rm -Rf /etc/init.d/bar-o-matic
sudo ln -s /opt/bar-o-matic.jar /etc/init.d/bar-o-matic
```

Start the server using `sudo service start bar-o-matic`.

You can start automatically the service by running `sudo update-rc.d bar-o-matic defaults`

Logs file can be read at `/var/log/bar-o-matic.log`.

The service can take up to 40sec to boot

Work in progress...