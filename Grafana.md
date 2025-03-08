
Instalar grafana
tee /etc/yum.repos.d/grafana.repo<<EOF

 

[grafana]

nome=grafana

baseurl=https://packages.grafana.com/oss/rpm

repo_gpgcheck=1

habilitado=1

gpgcheck=1

gpgkey=https://packages.grafana.com/gpg.key

sslverify=1

sslcacert=/etc/pki/tls/certs/ca-bundle.crt

 

EOF


dnf update -y


dnf install grafana


systemctl start grafana-server

systemctl enable grafana-server


sudo dnf update

sudo dnf install firewalld

  

firewall-cmd --add-port=3000/tcp --permanent

firewall-cmd --add-port=80/tcp --permanent

firewall-cmd --add-port=389/tcp --permanent

firewall-cmd --add-port=443/tcp --permanent

firewall-cmd --add-port=10051/tcp --permanent



firewall-cmd --reload


 

http://your-server-ip-address:3000/

admin

admin (pede pra alterar) Colocar zabbix



Instalar plugin zabbix
<<Instalar plugin zabbix>>

https://grafana.com/grafana/plugins/alexanderzobnin-zabbix-app/?tab=installation

 

grafana-cli plugins install alexanderzobnin-zabbix-app

 

systemctl restart grafana-server

 

 URL

 http://localhost/api_jsonrpc.php

Configurar grafana






LDAP Grafana
cd /etc/grafana

 

cp ldap.toml  ldap.bkp

 

Vi ldap.toml





 

Vi grafana.ini



systemctl restart grafana-server 


BKP Grafana
Acessar pasta da base do grafana

 cd /var/lib/grafana/

 

Depois é só copiar o arquivo grafana.db para onde quiser

cp grafana.db /zabbix/Grafana/

 


Acessar pasta das configurações do grafana

cd /etc/grafana/

Copiar arquivos de configuração e autenticação

cp grafana.ini /zabbix/Grafana/

cp ldap.toml /zabbix/Grafana/


Início																																		https://sites.google.com/view/felipesdavila