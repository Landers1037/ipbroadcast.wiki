Welcome to the ipbroadcast wiki!
# 这是我的毕业设计进展报告
### 2019-2020
基于PACB智能硬件的vue+flask前后端分离式web管理系统设计<br>
### 设计工具
* Pycharm
* Vue@4.1.1
* Visual studio code
* ElementUI
* Bootstrap
<br>

## 进展报告2020.1.8
完成对后端api的基本设计，使用Restful api实现。测试通过Flask对硬件平台的api调用基本完成。目前准备完成对返回的数据类型进行设计和判断
### 思路
目前的框架结构为三层分离式结构，vue前端>Flask中间层后端>硬件服务器
所有的前端vue请求都发送到flask后端处理，经过验证后再向底层硬件层api发送请求数据。保证用户的交互和底层数据完全分离。也保证api的设计全部在flask完成方便测试和迁移扩展api。<br>

🎈目前问题：硬件层服务器的请求响应保持每5分钟就会掉线一次，这不利于管理员的操作要反复登录。<br>
🔑解决：所有的用户登录和用户操作都在flask完成，使用Flask-login完成用户的认证和cookie的管理。<br>当vue发送请求到flask并登录成功后，登录状态会一直保留直到手动登出，flask检测到用户登录后会自动向后台硬件服务器发送用户认证请求，并且每隔1min发送一次保持连接。<br>
&emsp;&emsp;用户登录和硬件用户登录操作实现分离，当网页用户认证不通过时，flask不会向硬件服务器发送认证请求。

## 进展报告2020.1.13
Flask-Restful的api设计是无状态的，也就是说使用Flask-login的方法保存用户状态来完成登录已经不能使用，于是使用token验证方式登录
### 思路
自定义一个Auth脚本，生成token后在每次的api请求header里添加token数据，后台进行验证。对于每次请求通过后才允许访问api
### 🔨实现
[axios跨域](http://lrenj.top/blog/post/vue-flask1/)
[使用token验证登录](http://lrenj.top/blog/post/vue-flask2/)