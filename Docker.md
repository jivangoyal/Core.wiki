**Runing docker**

* `[ec2-user]$ sudo yum update -y`
* `[ec2-user]$ sudo yum install -y docker`
* `[ec2-user]$ sudo service docker start`

To allow execute commands without `sudo`, add user to Docker group, then log out and log back in to for the settings to take effect

e.g.: 
* `[ec2-user]$ sudo usermod -a -G docker ec2-user`
* `[ec2-user]$ exit`

Now verify, docker installed by executing command:

* `[ec2-user]$ docker info`

if all correct, it will return lot of information about docker install without any errors.


[Step by step: ASP.NET Core on Docker](https://carlos.mendible.com/2016/09/26/step-by-step-asp-net-core-on-docker/)