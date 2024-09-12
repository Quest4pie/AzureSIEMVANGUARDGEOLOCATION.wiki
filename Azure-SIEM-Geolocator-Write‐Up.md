# Micrsoft Azure and Sentinel with Geolocation API Project

## Introduction
For my first my first project here on github, I’m doing a Microsoft Azure with Sentinel and log analytics. Using a purposefully vulnerable machine, we were able to gather an API geolocation collection by using a PowerShell script by [Josh Madakor](https://www.youtube.com/@JoshMadakor)and [IPGeolocation ](https://ipgeolocation.io/)
Note: We only had 1000 API's to work with here. This is important for later


## The Bait-- A Vulnerable Machine 

![Screenshot 2024-08-19 122640](https://github.com/user-attachments/assets/ef2ad3c7-1668-4f2e-b93c-66e870d7dce9)

First, we create the vulnerable VM on Azure. We create VM, use an older version on Windows, and, finally, create the WAF rules. We specifically opened all ports using ANY/ANY rules on the firewall. Upon RDP into the machine, we then turned off Microsoft Defender and any safeguards in place. We pinged it to ensure that it could be found by our home PC. The only thing protecting us was a strong password and a prayer. 

![Screenshot 2024-08-21 105301](https://github.com/user-attachments/assets/e5d78958-747c-473d-8cf8-56c6c945db35)

## The Trap -- Logs, Sentinel, a Geolocator, and Powershell

We then moved on to create both the LAW and the Microsoft Sentinel SIEM. 

![Screenshot 2024-08-19 123313](https://github.com/user-attachments/assets/4fc05a9c-8b5e-497d-8940-9bd86ace14d2)

![Screenshot 2024-08-19 124743](https://github.com/user-attachments/assets/921726c8-9eb0-4bda-b6bc-40b3f42a0562)

We made a log analytics workspace and connected with the Microsoft Sentinel to get all events before connecting them to the vulnerable VM. **For this project, we are specifically looking at the Event 4625 or failed authentication**. I kept them all just to see if there were other interesting events. 

We then pasted Josh's Powershell [script ](https://github.com/joshmadakor1/Sentinel-Lab/blob/main/Custom_Security_Log_Exporter.ps1) and connected it to the [IP Geolocator ](https://ipgeolocation.io/). We simply changed the API key at the beginning of the script to do so. Once a 4625 event was logged, it would ping on the powershell and reveal the IP and location of the attacker.

![Screenshot 2024-08-19 133315](https://github.com/user-attachments/assets/b9b6a0c5-bf32-401b-8719-eea94c9ba4a9)

Now, we wait...


## The Attacks-- Brute Force Bots

I read that sometimes it takes awhile for attackers to find our poor vulnerable VM. Well, that didn't happen for us. 

![Screenshot 2024-08-19 133042](https://github.com/user-attachments/assets/be5cd65e-0698-4b36-a0a4-1a4af832b0c1)

We were immediately under a Brute-Force attack by 3 different IP addresses from Kyviv, Ukraine. Within an hour, they had burned through our precious API limit of 1000. It was exciting to see our first attack happen in real time, but, unfortunately, our hope to see a diverse group of attackers was diminished due to our API limitations. 

![Screenshot 2024-08-20 164136](https://github.com/user-attachments/assets/dd2e113d-2776-49ab-ae68-66eb7b94da04)

So, we blocked them. I know, not exactly in the spirit of this project, but I really did want to see other attackers come in on the following day. And did they ever show up!

![Screenshot 2024-08-20 173422](https://github.com/user-attachments/assets/74246a2d-25e0-4975-ac63-06ec38a55b58)

By the end of the day, we had over 13,000 attempts! Super cool.
 

## A Successful Hunt-- Conclusion

![Screenshot 2024-08-22 132422](https://github.com/user-attachments/assets/4aaed049-f4db-46da-8b0e-50db43475208)

To add some extra flair, I decided to use Azure's Sentinel and LAW to make a geolocation heat map to see where each attack was coming from on the 2nd day. Despite the big bot attack from Ukraine, I feel we got a lot of great hits. As someone who is just emerging into the cybersecurity space, I'd highly recommend any one interested in Blue Team security to check this one out! 

Thanks for dropping by!
