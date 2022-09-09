# About Assam-Solid
This document is a simple overview about Assam-Solid Cloud.

## Background story
The old Assam server (AKA `assam.dankook.ac.kr`) was a SSH server ran in 'a' physical server. 

<img src=https://user-images.githubusercontent.com/49092508/189318080-03b51244-e6bb-4aa9-945d-34f8b8e3bd23.png width="800">

Multiple users sharing a single Ubuntu server environment on a single machine caused several issues:
#### 1. No root permission
To protect our Assam server, root permission was limited only to server operators and maintainers. This meant following things:
- No `sudo apt-get install` for normal users, could not install packages they needed.
- No access to files they wanted to take a look if they did not have permission (system files or some stuff).
- Less freedom of using Linux environment. They just had permission of `vim` and `gcc`ing their source code.

#### 2. Non isolated environment
Since all users were using a single server environment, they did not have an isolated working environment. This meant following things:
- If other user's file was set as permission `777`, anybody could do whatever they wanted to do.
- If somebody screwed up the server, everybody had to suffer as well.

#### 3. Scalability 
Since Assam was just one physical server that had multiple users, Assam is packed with too many users. Assam server now currently has 423 active users and 558 home directories. Also Assam is kind of running out of disk spaces as well. 

## Assam-Solid Cloud
To solve problems with Assam, we had made a [Kubernetes](https://kubernetes.io/) cluster of 10 physical servers. (9 Worker nodes and 1 Master node). Assam server will provide SSH connection and will redirect each users into their containers. *(Yes, this is very simplified explanation)*

<img src=https://user-images.githubusercontent.com/49092508/189321717-f38610c3-3eac-4172-bb63-6b20d4eb0dbb.png width="800">

Using Assam-Solid is far better than just using Assam due to following reasons.

#### 1. Isolated container
Each user gets an Ubuntu container that is isolated. 
- Your Ubuntu environment is 100% yours.
- You can `sudo` and do whatever you would like to do.
- Screwing up your server would not affect other student's environment.
- Nobody has access to your files but you.
- More freedom of using Linux.

#### 2. Scalability 
Just adding more physical servers into our cluster will make it possible for more students and users to use our Assam-solid cloud.