# rpi
-----
### kor font
```
sudo apt-get install fonts-unfonts-core -y
sudo apt-get install ibus ibus-hangul -y
sudo reboot
```
## influxDB inst
1. dl key using wget
```
wget -q https://repos.influxdata.com/influxdata-archive_compat.key
echo '393e8779c89ac8d958f81f942f9ad7fb82a25e133faddaf92e15b16e6ac9ce4c influxdata-archive_compat.key' | sha256sum -c && cat influxdata-archive_compat.key | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/influxdata-archive_compat.gpg > /dev/null
echo 'deb [signed-by=/etc/apt/trusted.gpg.d/influxdata-archive_compat.gpg] https://repos.influxdata.com/debian stable main' | sudo tee /etc/apt/sources.list.d/influxdata.list
```
2. packages update & **install influxdb**
```
sudo apt-get update && sudo apt-get install influxdb -y
```
3. influxdb (as a background) serv on startup
```
sudo service influxdb start
```
4. influxdb status (service)
```
sudo service influxdb status
```
### create db
```
$ influx
>create database <name>
확인 : show databases
```
## Grafana inst
-----
1. install packages
```
sudo apt-get install -y apt-transport-https software-properties-common wget
```
2. import gpg key
```
sudo mkdir -p /etc/apt/keyrings/
wget -q -O - https://apt.grafana.com/gpg.key | gpg --dearmor | sudo tee /etc/apt/keyrings/grafana.gpg > /dev/null
```
3. command to add a repo
```
echo "deb [signed-by=/etc/apt/keyrings/grafana.gpg] https://apt.grafana.com stable main" | sudo tee -a /etc/apt/sources.list.d/grafana.list
```
4. update available packages
```
sudo apt-get update && sudo apt-get install grafana -y
```
5. start server in rpi to connect website ip
```
sudo systemctl start grafana-server
```
+ ifconfig (to check ip & port)
```
ifconfig
```
