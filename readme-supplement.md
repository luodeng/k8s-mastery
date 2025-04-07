# 使用问题汇总
## nltk_data下载失败
`python -m textblob.download_corpora`

提示下载失败,先下载，然后再安装资源

`pip install nltk -i https://pypi.tuna.tsinghua.edu.cn/simple` 

手动下载nltk_data(https://github.com/nltk/nltk_data) 可下载zip然后使用迅雷云盘加速

使用packages里的文件放在nltk_data目录下
```
from nltk import data
data.find('.')
# 返回结果如下
# ...
# LookupError:
# **********************************************************************
#   Resource  not found.
#   Please use the NLTK Downloader to obtain the resource:
#
#   >>> import nltk
#   >>> nltk.download('')
#
#   Attempted to load ./
#
#   Searched in:
#     - 'C:\\Users\\Administrator/nltk_data'
#     - 'E:\\Anaconda3\\envs\\NLP\\nltk_data'
#     - 'E:\\Anaconda3\\envs\\NLP\\share\\nltk_data'
#     - 'E:\\Anaconda3\\envs\\NLP\\lib\\nltk_data'
#     - 'C:\\Users\\Administrator\\AppData\\Roaming\\nltk_data'
#     - 'C:\\nltk_data'
#     - 'D:\\nltk_data'
#     - 'E:\\nltk_data'
# **********************************************************************
```
放在一个搜索目录下，或者手动指定
```
from nltk import data
data.path.append(r"G:\nltk_data")
```
由于无法下载，容器打包时将nltk也copy进去，需要使用相对路径
COPY nltk_data /usr/local/nltk_data

## 启动报错-jinja2
运行报错：ImportError: cannot import name 'Markup' from 'jinja2'

版本不匹配，pip show jinja2

可以降级：pip install jinja2==2.x.x

或者升级：pip show flask    pip install --upgrade flask

## 运行报错-punkt_tab
FileNotFoundError: [Errno 2] No such file or directory: 'C:\\Users\\Administrator\\nltk_data\\tokenizers\\punkt_tab.zip\\punkt_tab\\english/collocations.tab'

解压tokenizers里面的punkt_tab.zip解决

# centos 
## Cannot find a valid baseurl for repo: base/7/x86_64
Since CentOS 7 reached end-of-life, you'll need to use vault repositories:
```
sudo sed -i 's/mirrorlist/#mirrorlist/g' /etc/yum.repos.d/CentOS-*
sudo sed -i 's|#baseurl=http://mirror.centos.org|baseurl=http://vault.centos.org|g' /etc/yum.repos.d/CentOS-*
```
yum update


## WARNING: bridge-nf-call-iptables is disabled
```
vi /etc/sysctl.conf
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
sysctl -p
lsmod | grep br_netfilter
```

## 国内中介 hub.docker已无法直接访问
```
sudo mkdir -p /etc/docker
sudo tee /etc/docker/daemon.json <<EOF
{
  "registry-mirrors": ["https://docker.1ms.run", "https://docker.xuanyuan.me"]
}
EOF
sudo systemctl daemon-reload && sudo systemctl restart docker
```
## Docker
```
docker --version
卸载（已安装过）
yum remove docker \
                  docker-client \
                  docker-client-latest \
                  docker-common \
                  docker-latest \
                  docker-latest-logrotate \
                  docker-logrotate \
                  docker-selinux \
                  docker-engine-selinux \
                  docker-engine \
                  docker-ce

sudo yum update
yum install -y yum-utils \
           device-mapper-persistent-data \
           lvm2 --skip-broken
sudo yum install -y yum-utils device-mapper-persistent-data lvm2
sudo yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
# 设置docker镜像源
yum-config-manager \
    --add-repo \
    https://mirrors.aliyun.com/docker-ce/linux/centos/docker-ce.repo
    
sed -i 's/download.docker.com/mirrors.aliyun.com\/docker-ce/g' /etc/yum.repos.d/docker-ce.repo

yum makecache fast
sudo yum install docker-ce
sudo systemctl start docker
开机自启
sudo systemctl enable docker
sudo docker run hello-world
# 关闭
systemctl stop firewalld
# 禁止开机启动防火墙
systemctl disable firewalld
#查看是否关闭防火墙
systemctl status firewalld
```



## Docker Desktop
```
docker build -f Dockerfile -t luodeng/sentiment-analysis-frontend .
docker build -f Dockerfile -t luodeng/sentiment-analysis-logic .
docker build -f Dockerfile -t luodeng/sentiment-analysis-web-app . 
 
docker run -d -p 80:80 luodeng/sentiment-analysis-frontend
docker run -d -p 5050:5000 luodeng/sentiment-analysis-logic
docker run -d -p 8080:8080 -e SA_LOGIC_API_URL=http://192.168.1.4:5050 luodeng/sentiment-analysis-web-app
```
此命令会出错
docker run -d -p 8080:8080 $DOCKER_USER_ID/sentiment-analysis-web-app -e SA_LOGIC_API_URL='http://localhost:5050'

1.容器内部不能使用localhost,要用ip
2.--env 这类参数要放在镜像名之前，而不是之后，否则会报错

## k8s
除了启用Kubernetes集群外，如果电脑上之前没有安装过 kubectl （客户端命令工具）的话还会为你自动安装上kubectl，并配置连接到刚才启动的本地集群上。如果是本地之前安装过kubectl 和 存在其他Kubernetes集群，想要连接到Docker桌面应用内嵌的集群则需要切换一下 kubectl 的上下文。

```
$ kubectl config get-contexts
$ kubectl config use-context docker-desktop
```


```
# Pod 由一个或者一组共享相同运行环境的容器组成。一般用不到，会直接用Deployment部署应用
kubectl create -f sa-frontend-pod.yaml
    # 端口转发
    kubectl port-forward sa-frontend 88:80
kubectl apply -f sa-frontend-pod.yaml

kubectl create -f sa-frontend-pod2.yaml
kubectl apply -f sa-frontend-pod2.yaml

kubectl delete pod sa-frontend
kubectl delete pod sa-frontend2

# Kubernetes的Service资源为提供相同功能服务的一组Pod充当入口。负责发现服务和负载平衡。
kubectl create -f service-sa-frontend-lb.yaml

kubectl apply -f service-sa-logic.yaml --record
kubectl apply -f service-sa-web-app-lb.yaml --record

# Deployment资源可以自动迁移应用程序版本，实现零停机，并且可以在失败时快速回滚到前一版本
kubectl apply -f sa-frontend-deployment.yaml
    #滚动更新
kubectl apply -f sa-frontend-deployment-green.yaml --record
    #回滚
kubectl rollout status deployment sa-frontend
kubectl rollout history deployment sa-frontend
kubectl rollout undo deployment sa-frontend --to-revision=1

kubectl apply -f sa-logic-deployment.yaml
kubectl apply -f sa-web-app-deployment.yaml

#由于我们没有公网IP,service-sa-web-app-lb.yaml需要生成外部IP,因此不能用LoadBalancer模式，需要修改为NodePort或者Ingress
此处使用NodePort演示,用端口映射方式见文件service-sa-web-app-np.yaml

1.修改sa-frontend项目端口: http://localhost:8080/sentiment  ->  http://localhost:30080/sentiment
npm run build
2.镜像添加np标签
docker build -f Dockerfile -t luodeng/sentiment-analysis-frontend:np .
如何未修改容器标签，可以使用重启应用新镜像
kubectl rollout restart deployment/sa-frontend
3.修改sa-frontend-deployment.yaml中image为 luodeng/sentiment-analysis-frontend:np
kubectl apply -f sa-frontend-deployment.yaml
4.添加NodePort类型service
kubectl apply -f service-sa-web-app-np.yaml --record

```

winget install Helm.Helm
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update


## Idea配置连接Linux环境的docker服务
确认是否已经开放Docker的默认端口【2375端口】，运行命令【netstat -nlpt】
输入命令【systemctl status docker.service】， 查询docker服务
可以看到docker.service的路径：/usr/lib/systemd/system/docker.service
```
vim docker.service
添加在ExecStart行后面追加以下内容
-H tcp://0.0.0.0:2375
systemctl daemon-reload
systemctl restart docker.service