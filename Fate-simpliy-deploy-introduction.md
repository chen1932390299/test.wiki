# About cluster deploy for fate and fast run it :**
= </br>cd /data/projects/fate</br>
 sh services.sh all stop</br>
 sudo ps -ef|grep java | awk '{print $2}'|sudo xargs kill -9</br>
 sudo ps -ef|grep python |awk '{print $2}'|sudo xargs kill -9</br>
 sudo ps -ef|grep process |awk '{print $2}'|sudo xargs kill -9</br>
 sudo ps -ef|grep redis |awk '{print $2}'|sudo xargs kill -9</br>
 sudo ps -ef|grep storage-serv |awk '{print $2}'|sudo xargs kill -9</br>
 sudo ps -ef|grep mysqld |awk '{print $2}'|sudo xargs kill -9</br>=

# clean stop eggroll and clear remained egg's processor  in case 
=</br>cd   /data/projects/fate/eggroll</br>
sh services.sh all stop </br>
ps -ef |grep processor</br>
ps -ef |grep processor |awk '{print $2 }'|xargs kill -9</br>=

Now,while deploy clueter success ,to show status of all service like:fate_flow ,eggroll,proxy,fateboard,faderation etc.
=cd /data/projects/fate
sh services.sh all start 
sh services.sh all status =

how to fast run first demo :
 
1. first, login host party upload host data_set 👍:
1. sudo su - app && source /data/projects/fate/init_env.sh
1. cd /data/projects/fate/python/fate_flow 
1. vi examples/upload_host.json,change "work_mode":1, "party_id": 10000,then execute command to uplaod host party data_set :
1. python fate_flow_client.py -f upload -c examples/upload_host.json 

1. secondly, you need login guest party 👍: ssh guest_ip  
1. sudo su - app && source /data/projects/fate/init_env.sh
1. cd /data/projects/fate/python/fate_flow 
1. vi examples/upload_guest.json,change "work_mode":1, "party_id": 9999,then execute command to uplaod guest party data_set :
1. python fate_flow_client.py -f upload -c examples/upload_guest.json 
1. finnaly submit_job like following:
1. python fate_flow_client.py -f submit_job -d  examples/test_heterolr_job_dsl.json -c examples/test_heterolr_job_config.json

**==============================================**
# About docker stanalone deploy 👍 </br>
=</br>cd /data/projects/fate</br>
sh services.sh all stop</br>
sudo ps -ef|grep java | awk '{print $2}'|sudo xargs kill -9</br>
sudo ps -ef|grep python |awk '{print $2}'|sudo xargs kill -9</br>
sudo ps -ef|grep process |awk '{print $2}'|sudo xargs kill -9</br>
sudo ps -ef|grep redis |awk '{print $2}'|sudo xargs kill -9</br>
sudo ps -ef|grep storage-serv |awk '{print $2}'|sudo xargs kill -9</br>
sudo ps -ef|grep mysqld |awk '{print $2}'|sudo xargs kill -9</br>=
检查docker在 本机是否安装
[root@hostuser1 standalone-deploy]# which docker
docker  启动：
systemctl start docker
查看所有镜像使用
docker images 
docker 查看所有容器

docker ps  -a 

docker 查看所有running 容器：

docker ps 

docker 停止全部容器：

docker stop $(docker ps -aq)

docker 批量删除所有容器：

docker rm $(docker ps -aq)

docker 删除image:

docker rmi $(docker images -q)

注意事项：在删除容器前必须先停掉容器才可以删除

其次删除image 镜像时必须先stop与之关联的容器 然后再删

对于有tag的镜像采用  docker  rm   repoitory名字或者imageid 进行删除1镜像,如：
docker rm  maven:3.6-jdk-8

# in the end,if your server of linux has not docker installed you can found answer in these blogs : 
centos install docker💯  
1. [[https://www.cnblogs.com/SunshineKimi/p/11719131.html][https://www.cnblogs.com/SunshineKimi/p/11719131.html]]
1. Ubuntu install docker**:
1. [[https://www.cnblogs.com/SunshineKimi/p/12290916.html][https://www.cnblogs.com/SunshineKimi/p/12290916.html]]