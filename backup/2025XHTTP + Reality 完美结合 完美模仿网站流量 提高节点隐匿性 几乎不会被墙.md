XHTTP（传输方式） + Reality（协议） 完美模拟正常访问网站过程、全面提升隐匿性，突破检测，实现无痕访问！

1、购买vps
丽莎主机 双ISP  2天可退 https://lisahost.com/aff.php?aff=1461
CloudCone价格便宜  SC2按时计费 https://app.cloudcone.com/?ref=14934
BandwagonHost(搬瓦工）三网优化 30天可退款 https://bandwagonhost.com/aff.php?
六六云服 双ISP 2天可退  https://666clouds.com/aff.php?aff=1128
vultr按时计费 https://www.vultr.com/?ref=9580630
狗云 https://www.dogyun.com/?ref=bage13

2、FinalShell SSH工具下载
https://www.hostbuf.com/t/988.html

3、必要更新操作(Debian/Ubuntu)
```PYTHON
apt update -y && apt install -y curl socat wget
```
*注意：**如果是centos系统，则分别运行yum update -y和yum install -y curl socat wget

4、关闭防火墙
```PYTHON
sudo ufw disable
```
5、安装3xui
3X-UI开源项目地址：https://github.com/MHSanaei/3x-ui

一键安装依赖包
```PYTHON
apt update -y&&apt install -y curl&&apt install -y socat
```
一键搭建脚本
```PYTHON
bash <(curl -Ls https://raw.githubusercontent.com/mhsanaei/3x-ui/master/install.sh)
```
开启BBRv3加速
```PYTHON
bash <(curl -s https://raw.githubusercontent.com/opiran-club/VPS-Optimizer/main/bbrv3.sh --ipv4)
```
6、配置节点
SNI最佳推荐
cdn.yahoo.com （与 yahoo.com 同属一家）
www.microsoft.com （微软大流量站点）
cdn.jsdelivr.net （常见的公共 CDN）

7、
v2r客户端下载
https://github.com/2dust/v2rayN/releases
安卓下载
https://github.com/Kejifaxian/welcome/