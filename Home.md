########################
#####command list####
########################

##############vagrant################
virtualbox，vagrant，xshell，box
https://atlas.hashicorp.com/bento/boxes/ubuntu-16.04/versions/2.2.9
vagrant init bento/ubuntu-16.04; vagrant up --provider virtualbox

#命令
vagrant up
ssh
halt
destroy
status

#配置
config.vm.network "forwarded_port", guest: 8000, host: 8080
config.vm.network :private_network, ip: "192.168.33.10"

# 打包
vagrant package
vagrant box add hahaha ~/box/package.box
vagrant box list
vagrant box remove aaa
vagrant init hahaha 





#########初次更新##############
apt-get update


pip
pip install requirments.txt





####################nginx################
sudo apt-get install nginx

cd /etc/nginx/sites-available
mv default default.backup
sudo ln -s /vagrant/ng default



sendfile off;#在vagrant中防止静态缓存
server {
     listen 8000;#监听listen

     server_name server_name;#域名
     access_log /vagrant/nglog/access.log;#日志目录
     error_log /vagrant/nglog/error.log;#日志目录

     location / {
         proxy_pass http://127.0.0.1:8001;#django启动
         proxy_set_header Host $host;
         proxy_set_header X-Real-IP $remote_addr;
         proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
     }
}
 

sudo nginx -t #测试配置文件

sudo nginx -s reload #重启更新配置文件









############gunicorn代替runserver##############
sudo pip install gunicorn

#在django的settings INSTALLED_APPS里面加上gunicorn

#在manage.py文件夹中运行
gunicorn ×××.wsgi:application -b 127.0.0.1:8000 --reload
nohup gunicorn ×××.wsgi:application -b 127.0.0.1:8000 --reload&







############supervisor#########
pip install supervisor
echo_supervisord_conf>superconf.backup

#后附
[program:myweb]
command=/vagrant/dja/gunicorn dja.wsgi:application -b 127.0.0.1:8000 --reload
startsecs=0                                                                   
stopwaitsecs=0                                                                  
autostart=false                                                                
autorestart=false                                                                
stdout_logfile=/vagrant/log/gunicorn.log                  
stderr_logfile=/vagrant/log/gunicorn.err


#命令
supervisord -c supervisor.conf    
supervisorctl -c supervisor.conf status                  查看supervisor的状态 
supervisorctl -c supervisor.conf reload                  重新载入 配置文件
supervisorctl -c supervisor.conf start [all]|[appname]   启动指定/所有 supervisor 管理的程序进程
supervisorctl -c supervisor.conf stop [all]|[appname]    关闭指定/所有 supervisor 管理的程序进程











#############page#################
#部署
http://michal.karzynski.pl/blog/2013/06/09/django-nginx-gunicorn-virtualenv-supervisor/