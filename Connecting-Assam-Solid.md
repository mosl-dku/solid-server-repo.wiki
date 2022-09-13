# Connecting Assam-Solid server
> Currently old Assam users DO NOT have automatic redirection into solid server. In order to use Assam-Solid server, you need a new account.

## Disclaimer
- Assam-Solid server is for educational purpose only.
- Any illegal or unethical service running in your account might result in permanent ban from the service.
- This feature is currently in **BETA testing**, meaning that the service might be unstable might have downtimes.
- Your data has high potential to get lost. Therefore, please backup in a regular basis.
- Any suggestions and issues that you would like to share can be shared via issues page of this repository.

## Spec
Each user will be provided with an Ubuntu Server. Each server's specs are as it follows
> The spec below is subjected to changes without any prior notice.

|Plan Name|Storage Size|CPU Core Count|RAM Size|
|--|--|--|--|
|Lite|10GB|1|4GB|
|Many|10GB|8|10GB|
|Big|100GB|8|20GB|

## Connecting
TLDR: Connecting Assam-Solid server is just like connecting to old `assam.dankook.ac.kr` server.
### 1. Connecting SSH
1. Pick your favorite SSH terminal (might be PuTTY or `ssh` command from your own terminal)
2. Connect server `assam.dankook.ac.kr` with port `22`
3. Provide your account credentials.

<img width="682" alt="Screen Shot 2022-09-08 at 9 52 08 PM" src="https://user-images.githubusercontent.com/49092508/189126561-2b55511e-98b2-4807-bc7b-b8e854e6d7af.png">

### 2. Changing default password
<img width="682" alt="Screen Shot 2022-09-08 at 9 52 49 PM" src="https://user-images.githubusercontent.com/49092508/189126697-8135c6c9-1f56-4250-aff5-028a36945a16.png">

If this is your first time visiting `assam.dankook.ac.kr`, you will immediately be asked to change default password into a password of yours.

> Don't use passwords like `12345678` or `qwertyuiop`.

> The same rule applies with Assam-solid. If you fail to login 3 times, your IP will be banned for some hours. Therefore, pick a strong password but a one that you can actually remember.

<img width="682" alt="Screen Shot 2022-09-08 at 9 55 41 PM" src="https://user-images.githubusercontent.com/49092508/189127265-b25c18de-d7eb-4078-9e9f-f56722c6551b.png">

After you are done with changing password, you will be disconnected. Connect again with your credentials. 

### 3. First time connecting Solid
When you are using Solid server for the first time, there are procedures that must be done in order for you to use your own environment. Don't worry. We will do this for you. However, this might take some time. 

<img width="682" alt="Screen Shot 2022-09-08 at 9 56 52 PM" src="https://user-images.githubusercontent.com/49092508/189127618-2499aeb0-38d4-4182-92df-c5bc84a7e2ba.png">

Take a cup of tea, or take some rest for a second while we take care of all those complex things for you.
> This should not take more than 5 seconds. If this takes more than 5 seconds, please report that issue using issue page on this repository.

<img width="682" alt="Screen Shot 2022-09-08 at 9 57 05 PM" src="https://user-images.githubusercontent.com/49092508/189127930-1c1964f7-7608-42a9-8b37-0f70980769a3.png">

After your environment is set, you are ready to use your own Ubuntu environment. It is yours from now on.
> `sudo` : The default password for root user is `S0l!dCl02d`

Your Ubuntu environment provides you with following packages
- `build-essentials`
- `git`
- `vim`

You can update your `apt-get` manager's repository by 
```
sudo apt-get update
```

And then
```
sudo apt-get install PACKAGE_YOU_WANT
```