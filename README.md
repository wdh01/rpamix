# rpamix

这是我最新在使用的一套RPA方案，已经具备了大部分公司日常自动化需要的功能。

## 包含仓库

- [`auto-console`](./auto-console) - AutoConsole：图形化控制台（部署 flow / 启动 worker / 下发代码 / 监控）
- [`rpadashboard`](./rpadashboard) - RPA流程控制台，有管理端和用户端，用户端就是给业务调用的
- [`vlmagent`](./vlmagent) - 自动化库，可以通过插件控制浏览器

## 一键克隆（包含全部子仓库）

```bash
git clone --recurse-submodules https://github.com/wdh01/rpamix.git
```

如果克隆时忘了加 `--recurse-submodules`：

```bash
git submodule update --init --recursive
```

## 更新子仓库

```bash
git submodule update --remote --merge
```

## 使用

> 后续时间足够的话，我会录制视频，也欢迎大家分享自己的使用视频和教程

项目需要使用python和node，请先安装。

- auto-console需要一个服务端，有多少台执行电脑就多少个执行端。先在服务端电脑运行`setup_env.bat runtime`进行初始化环境，初始化完成会多一个runtime文件夹。然后下载一个同步软件[Releases · GermanCoding/SyncTrayzor · GitHub](https://github.com/GermanCoding/SyncTrayzor/releases)，将auto-console整个项目包含runtime一起同步到执行机器。服务端双击AutoConsole.bat，选择第1项；执行端双击start_agent.bat，启动woker进程，用于接受调度任务。该项目基于prefect 3.8.7做调度，prefect默认使用sqlite，建议自己安装postgresql后配置prefect使用pgsql数据库，参考：
  1、D:\Code\AutoConsole\runtime\python\python.exe -m pip install "prefect[postgresql]"

  
  2、用pgadmin创建数据库prefect

  
  3、D:\Code\AutoConsole\runtime\python\python.exe -m prefect config set PREFECT_SERVER_DATABASE_CONNECTION_URL="postgresql+asyncpg://postgres:654321@localhost:5432/prefect"
  <img src="assets\5de292da48d167fddbd88fc00467286684c69275.jpg" title="" alt="" data-align="center" />

- rpadashboard只需要服务端启动，公司内的人只需通过内网ip访问即可。直接双击start.bat，会自行安装完并启动。如果需要用户端能够查看rpa执行数据、修改数据，需要配置`rpadashboard\backend\.env`的MYSQL部分。
  <img src="assets\c3397d6d51c3f993ff69014f1edc572ed9b8055a.jpg" title="" alt="" data-align="center" />

- vlmagent可用可不用。这是我打算用于接入视觉模型做自动化的库，目前只实现了CDP插件部分。里面插件的作用影刀插件一样，只要安装上，就可以自动化操作这个浏览器，具体请看vlmagent的readme。
  <img title="" src="assets\ff7e336d59bd30b5c2e412bee7666e52963ef278.jpg" alt="" width="665" data-align="center" />

## 赞助

在我上传这个仓库的时候，我已经因为肠胃病等问题离职了，工作时长不到三个月，此时离2027年还有十几天。在这个寒冷的冬天里，负债没有还完，经济来源就已经丢失。这两年身体经历过多次心悸（突然间心率100以上），有次我直接走出公司，在路边一张满是灰尘的凳子上坐下，一坐就是几个小时，当时车来车往，我却两眼空空，仿佛生命已到尽头。一晚上拉肚子拉到虚脱，后续几天都是走路无力，说话也乏力，吃不下，睡不好，隔三差五地去医院做检查...

我以为我会一直热爱技术这一行，但是回顾这些年的历程，我对用脑的工作产生了厌倦，可能是因为想得太多，对我造成了很多影响。网上看了很多肠胃病患者，大家都是养病多年，也没见完全治好。这次离职，以后估计也不好找工作了，体质弱的我不知道还能够做什么来维持生活...

如果这个项目对你有帮助或者启发，可以点个免费的Star，当然我十分希望你能赞助我，哪怕只有1元也好...

<img title="" src="assets\6bd6fa35b0b3c10e99ec93bc6b1ecb22080d68a1.jpg" alt="" width="245" /><img title="" src="assets\f8af30712e1255b1cc887f923878f8eec5518426.png" alt="" width="267" />

大家上班都在损耗自己的身体，我们这些坐办公室的，一坐就是几个小时，有的人下班回去也长期坐着，缺乏活动的身体就会日渐虚弱。所以平时大家注意饮食，按时吃饭、规律作息，吃完饭要稍微活动吧。单身独居的伙伴，下班了也不要一直待在出租屋里了，出去散下步也好。

早岁哪知世事艰，当初不懂诗中意，今日已成诗中人...

## 交流群

<img src="assets\f33c07fee8aedefde352af3e9f576ca0a1df68c5.jpg" title="" alt="" width="255" />
