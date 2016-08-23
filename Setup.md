The ImMan could run on any hardware, we like to run it on [DigitalOcean](https://m.do.co/c/9e592545f7b6) Droplets. We even created an [Interactive Set Up Tool](https://github.com/CloudCluster/imman-tools) which will create the droplets, set ImMan up on each node, and create [CloudFlare](https://www.cloudflare.com/) DNS records for you. But read farther if you'd like to do everything yourself.

Assuming you have accounts on [Amazon AWS](https://aws.amazon.com/), [DigitalOcean](https://m.do.co/c/9e592545f7b6), and [CloudFlare](https://www.cloudflare.com/), and got all API tokens for each service, you need to do following:

1. You need to decide how many nodes your cluster will have and how much storage you'll attach to each node. Usually we have a 1Gb Memory droplet per 1-1.5 Tb of traffic from from ImMan to CloudFlare. For example, if your monthly traffic is 30Tb, CloudFlare CDN would cache files and save you about 17Tb of traffic, so your ImMan would need to handle about 13Tb. That means you'd need to run 10 nodes ImMan Cluster.
2. Create 10 droplets of 1Gb Memory each. Any OS is good, as long as you can run Java 1.8 on it, pick one of your taste. We'd select the latest CentOS. Make sure you enabled private IP.
3. Create 10 SSD Block Storage Volumes, one for each Droplet. Larger volumes you create more files you could cache, more traffic from AWS you'd save, more money you'd save. You have to decide on your usage pattern, we allocated 300Gb volumes per each Droplet.
4. Attach a storage volume to a droplet. Follow [DigitalOcean](https://m.do.co/c/9e592545f7b6) instructions how to mount and format them.
5. Run IP Tables to secure access to your droplets. Leave HTTP (80) and SSH (22) ports open for everybody, and everything open only for the droplets of your cluster.
6. Set up the latest version of Java on each droplet.
7. Copy [ImMan Node JAR](https://github.com/CloudCluster/imman-node/blob/master/src/main/bin/imman-node.jar) to **/opt** on each droplet.
8. Configure ImMan application and logs:

Create those two files:

- **/opt/ccio-imman-logback.xml** - configures logs 
- **/opt/ccio-imman.properties** - application properties

**ccio-imman-logback.xml** example: 

```xml
<?xml version="1.0" encoding="UTF-8" ?>
<included>

	<appender name="STDOUT" class="ch.qos.logback.core.ConsoleAppender">
		<encoder>
			<pattern>%d{yyyy-MM-dd HH:mm:ss} [%thread] %-5level %logger{36} - %msg%n</pattern>
		</encoder>
	</appender>

	<appender name="FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">
		<file>/opt/logs/ccio-image.log</file>
		<rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">
			<fileNamePattern>/opt/logs/ccio-imman.%d{yyyy-MM-dd}.log.zip</fileNamePattern>
			<maxHistory>30</maxHistory>
		</rollingPolicy>
		<encoder>
			<pattern>%d{yyyy-MM-dd HH:mm:ss} [%thread] %-5level %logger{36} - %msg%n</pattern>
		</encoder>
	</appender>

<!-- if you don't want to get emails about errors, comment the following tag up -->
	<appender name="EMAIL" class="ch.qos.logback.classic.net.SMTPAppender">
		<smtpHost>localhost</smtpHost>
		<!-- Change the emails -->
		<from>no-reply@email.com</from>
		<to>your@email.com</to>
		<subject>[CCIO ImMan] %logger{20} - %m</subject>
		<layout class="ch.qos.logback.classic.html.HTMLLayout" />
		<filter class="ch.qos.logback.classic.filter.ThresholdFilter">
			<level>ERROR</level>
		</filter>
	</appender>
<!-- the changes in this file are dynamically picked up by the app, if you need to debug, uncomment this block
	<logger name="ccio.imman" level="DEBUG" additivity="false">
		<appender-ref ref="STDOUT" />
	</logger>
-->
	<root level="INFO">
		<appender-ref ref="STDOUT" />
		<appender-ref ref="FILE" />
		<appender-ref ref="EMAIL" />
	</root>

</included>
```

**ccio-imman.properties** example:

```properties
# public IP of the droplet
http.ip=177.15.89.22
http.port=80

# private IP of the droplet
transport.ip=10.10.12.11
transport.port=9900
# comma-separated list of all private IPs of all the droplets of your cluster
transport.seeds=10.10.12.11:9900,10.10.12.13:9900

# once the cache fill up all the space of your hard drives, reaching the free space limit, the system will start kicking out least recently used files
files.space.reserved=1000000000
# locations where your files will be cached, you could have more than one location, one on the mounted volume, and one on the droplet's file system
files.locations=/opt/ccio/store1,/mnt/fldr/store2

# just a rundom string, but the same on each droplet.
secret=SomeRandomSecretTokenForStatAccess
# if you ran more than 1 cluster, you can name them diferently. 
name=ccio-imman

# allowed resized image widths
image.width=100,300
# allowed resized image heights
image.height=350

# how to access AWS S3 Bucket
aws.s3.access=S3_ACCESS_KEY
aws.s3.secret=S3_SECRET_TOKEN
aws.s3.bucket=S3_BUCKET_NAME
```

9. Create **/opt/logs** folder, and start ImMan on each node:

```
nohup java -Xmx750m -jar imman-node.jar
```

10. Create DNS A records in CloudFlare, use the public IPs of your droplets.

You should be good to go:

```
http://yourCloudFlareDns.name/path/to/file/in/s3/bucket/filename.jpg?iw=100
```

Also, it is a good idea to set up ImMan as a service, and NTP service for clock synchronization on each node.

And if this is too much for you, just use [the Interactive Set Up Tool](https://github.com/CloudCluster/imman-tools).