
Performed portscan using rustscan for a faster scan

<img width="723" height="344" alt="image" src="https://github.com/user-attachments/assets/ecac9b8d-62a3-467d-8759-2a82dd9cb148" />


RUnning default scripts using nmap on the open ports 

<img width="1015" height="562" alt="image" src="https://github.com/user-attachments/assets/09da82b5-bebb-4381-8e04-85cac7a311f1" />

Enumeration on port 80 :

<img width="836" height="411" alt="image" src="https://github.com/user-attachments/assets/cfa738c1-8062-4ecc-9d8a-26b0abfb8a4d" />


Says to login on an endpoint ,before that let's inspect source 


<img width="1010" height="282" alt="image" src="https://github.com/user-attachments/assets/7bb3838a-3534-4eaf-8e39-9712a2949ee9" />


It revealed the username and password for the login . So let's login

The passworf is given on ASCII ,so let's decrypt it first

<img width="1151" height="478" alt="image" src="https://github.com/user-attachments/assets/ee7a5a09-e70c-445b-b06e-9924bb760693" />


Let's login 

<img width="1436" height="808" alt="image" src="https://github.com/user-attachments/assets/89483ad5-cf22-4d6e-8637-bab780647b6c" />

The challenge next suggests us to Login on another protocol 

There is no auth available on the SMTP 
So we try to login on the pop3 on port 55007
Looks, like it has another password 
CHallenge suggests to bruteforce using hydra

<img width="1431" height="301" alt="image" src="https://github.com/user-attachments/assets/9eaff138-192d-413a-b548-3a92077eaeaa" />

Let's login and read the messages

<img width="676" height="298" alt="image" src="https://github.com/user-attachments/assets/91b8e34e-833e-4ec4-8773-4e46a865e162" />

USER <username> 
PASS <password>
LIST -> ro list the list of emails
RETR <number>

By this we can read the mails of boris

<img width="683" height="254" alt="image" src="https://github.com/user-attachments/assets/4d14b1d5-6930-4668-9896-cb67e3a10f01" />

The challenge suggests cracking password od other users 
By inspeacting source of the webpage 
The qualified operators are 

Boris and Natalya

So , I attempt to crack Natalya's password

<img width="1440" height="259" alt="image" src="https://github.com/user-attachments/assets/65f8c8b1-ff8c-4676-9f4b-eb00381518f5" />

Once cracked, I read her email ,it said about the secret portal and also gave the credentials to access it

<img width="1440" height="900" alt="image" src="https://github.com/user-attachments/assets/6c5edc08-a5d0-4bd3-b2d8-580427252f9c" />

I logged in using the given credentials

<img width="1440" height="900" alt="image" src="https://github.com/user-attachments/assets/d5602fd0-2933-4b8f-a3a6-cb119fe12e5b" />

There was a calendar file and text file 
The calendar file had no special meta data ,but the text file had said to look for directory image 

<img width="1207" height="511" alt="image" src="https://github.com/user-attachments/assets/f2435104-096c-41b1-bc52-694bfd41e4a1" />

<img width="1440" height="900" alt="image" src="https://github.com/user-attachments/assets/5bbf8709-7ce0-4d99-8a99-371aaab1d60c" />

<img width="1077" height="212" alt="image" src="https://github.com/user-attachments/assets/d6a735ec-56c2-4ec6-ad23-34f9aa50a425" />

found the admin password on the secret directory ,by extracting the meta data 


<img width="562" height="762" alt="image" src="https://github.com/user-attachments/assets/2169d4fc-0f2f-43f5-842f-2047f96b80a2" />


