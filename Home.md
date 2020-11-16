Welcome to the PhotoSite wiki!

### Intro & Purpose

Hi, I am creating an Ruby on Rails Application that will be Dockerized and deployed to an Amazon EC2.
An S3 bucket that will be used to store images.

The website will having two links, the main site and the User's Photos. Photos will have comments from the User or other users.

### Demonstration 

https://youtu.be/H0LkznVnMDk

### Problems

I could not deploy it to Docker because of installation problems with RubyMine. I need to re install programs to have docker to have it deploy it.

###  YouTube Link for Demo

https://youtu.be/H0LkznVnMDk

### Special Issue 1

What happens when an instance stops running?

You lose everything that was setup including your Environment and Data. to prevent this problem you need to create an AMI image of your project through the Amazon console

### Special Issue 2

What happens when you reboot an instance and what can you done?

When you reboot an instance, you lose your Ipv4 IP address. The solution to this problem is establishing an elastic IP address for your instance


