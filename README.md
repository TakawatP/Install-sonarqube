# Install-sonarqube
## Step 1: Set Up a PostgreSQL Database

```
sudo apt install -y postgresql-common postgresql -y
sudo systemctl enable postgresql
sudo systemctl start postgresql
sudo -u postgres psql

# postgres cli
CREATE ROLE sonaruser WITH LOGIN ENCRYPTED PASSWORD 'your_password';
CREATE DATABASE sonarqube;
GRANT ALL PRIVILEGES ON DATABASE sonarqube TO sonaruser;
\c sonarqube
GRANT ALL PRIVILEGES ON SCHEMA public TO sonaruser;
\q
```

## Step 2: Install SonarQube

```
sudo apt update
sudo apt install openjdk-17-jdk -y
sudo apt install unzip
java -version
sudo wget https://binaries.sonarsource.com/Distribution/sonarqube/sonarqube-25.2.0.102705.zip
unzip sonarqube-25.2.0.102705.zip
sudo mv sonarqube-25.2.0.102705/ /opt/sonarqube
sudo adduser --system --no-create-home --group --disabled-login sonarqube
sudo chown -R sonarqube:sonarqube /opt/sonarqube
```

## Step 3: SonarScanner CLI

```
wget https://binaries.sonarsource.com/Distribution/sonar-scanner-cli/sonar-scanner-cli-7.0.1.4817-linux-x64.zip
unzip sonar-scanner-cli-7.0.1.4817-linux-x64.zip
sudo mv sonar-scanner-7.0.1.4817-linux-x64/  /opt/sonarscanner
sudo nano /opt/sonarscanner/conf/sonar-scanner.properties
```

```
...
sonar.host.url=127.0.0.1
...
```

```
sudo chmod +x /opt/sonarscanner/bin/sonar-scanner
sudo ln -s /opt/sonarscanner/bin/sonar-scanner /usr/local/bin/sonar-scanner
sonar-scanner -v
```

## Step 4: Configure SonarQube

```
sudo nano /opt/sonarqube/conf/sonar.properties
```

```
sonar.jdbc.username=sonaruser
sonar.jdbc.password=your_password
sonar.jdbc.url=jdbc:postgresql://localhost:5432/sonarqube
sonar.web.javaAdditionalOpts=-server
sonar.web.host=0.0.0.0
sonar.web.port=9000
```

```
sudo nano /etc/sysctl.conf
```

```
vm.max_map_count=524288
fs.file-max=131072
```

```
sudo nano /etc/security/limits.d/99-sonarqube.conf
```

```
sonarqube   -   nofile   131072
sonarqube   -   nproc    8192
```

## Step 5: Set Up SonarQube as a System Service

```
sudo nano /etc/systemd/system/sonarqube.service
```

```
[Unit]
Description=SonarQube service
After=syslog.target network.target

[Service]
Type=forking

ExecStart=/opt/sonarqube/bin/linux-x86-64/sonar.sh start
ExecStop=/opt/sonarqube/bin/linux-x86-64/sonar.sh stop

User=sonarqube
Group=sonarqube
PermissionsStartOnly=true
Restart=always

StandardOutput=syslog
LimitNOFILE=131072
LimitNPROC=8192
TimeoutStartSec=5
SuccessExitStatus=143

[Install]
WantedBy=multi-user.target
```

```
sudo systemctl daemon-reload
sudo systemctl enable sonarqube
sudo systemctl start sonarqube
sudo systemctl status sonarqube
sudo reboot now
```

Ref: https://docs.vultr.com/how-to-install-sonarqube-on-ubuntu-24-04
