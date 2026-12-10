# Active Directory Home Lab V2

I installed Windows Server 2025 on VMWare from the ISO file normally. Then, I rename the server so I can recognize it easily. This is the 2026 update edition from my previous version in the archived.

## Rename The Server

I navigated to System, changed its name to **HC-DC01** as shown in the screenshots below. Of course, the DC part means Domain Controller, not DC in the USA. "Insert Laughing Emoji."

![win-server-rename-1.png](./images/win-server-rename-1.png)

![win-server-rename-2.png](./images/win-server-rename-2.png)

![win-server-rename-3.png](./images/win-server-rename-3.png)

Then, I restarted the server. I chose unplanned as the reason to restart and clicked restart. The screenshot below shows that my server's name has changed to the one I chose in the above.

![win-server-rename-4.png](./images/win-server-rename-4.png)

## Install Active Directory (AD)

Open the Server Manager, look at the top right corner, click on **Manage**, select **Add Roles and Features**, and follow the guided prompts.

![AD-install-1.png](./images/AD-install-1.png)

![AD-install-2.png](./images/AD-install-2.png)

![AD-install-3.png](./images/AD-install-3.png)

![AD-install-4.png](./images/AD-install-4.png)

![AD-install-5.png](./images/AD-install-5.png)

Now I can see the check mark in front of the correct AD option in the screenshot below. I can click Next.

![AD-install-6.png](./images/AD-install-6.png)

Accept the default and click Next.

![AD-install-7.png](./images/AD-install-7.png)

![AD-install-8.png](./images/AD-install-8.png)

Check the info if it is correct. If so, proceed to the installation as shown in the screenshot below.

![AD-install-9.png](./images/AD-install-9.png)

Once the installation is finished, click close as shown in the screenshot below.

![AD-install-10.png](./images/AD-install-10.png)

Restart the machine to complete the Active Directory installation steps.

## Promote To Domain Controller (DC)

![1](./images/promote-to-DC-1.png)

As you can see in the screenshot below, I named the forest as **To be specified**.

![2](./images/promote-to-DC-2.png)

![3](./images/promote-to-DC-3.png)

![4](./images/promote-to-DC-4.png)

![5](./images/AD-install-5.png)

![6](./images/AD-install-6.png)

![7](./images/AD-install-7.png)

![8](./images/AD-install-8.png)

![9](./images/promote-to-DC-9.png)

![10](./images/promote-to-DC-10.png)

## Check If Promoting To A DC Is A Successful

![check-promote-to-DC-success-1.png](./images/check-promote-to-DC-success-1.png)

![check-promote-to-DC-success-2.png](./images/check-promote-to-DC-success-2.png)

![check-promote-to-DC-success-3.png](./images/check-promote-to-DC-success-3.png)

![check-promote-to-DC-success-4.png](./images/check-promote-to-DC-success-4.png)

## Set The Windows Server Domain Controller A Static IP

![win-server-set-static-ip-1.png](./images/win-server-set-static-ip-1.png)

![win-server-set-static-ip-2.png](./images/win-server-set-static-ip-2.png)

![win-server-set-static-ip-3.png](./images/win-server-set-static-ip-3.png)

![win-server-set-static-ip-4.png](./images/win-server-set-static-ip-4.png)

![win-server-set-static-ip-5.png](./images/win-server-set-static-ip-5.png)

## Kali Static IP Set Up

In this lab I will set the Kali machine to a static IP so the IP does not change when I need it. This will become important for my security relate part of the lab later. For now, this will show how I assigned a static IP to a Linux machine, Kali.

![1](./images/kali-set-static-IP-1.png)

![2](./images/kali-set-static-IP-2.png)

![3](./images/kali-set-static-IP-3.png)

![4](./images/kali-set-static-IP-4.png)

![5](./images/kali-set-static-IP-5.png)

Note that on a Linux machine, the keyword **dynamic** means the network is using DHCP while the **noprefixroute** means it is a manual mode as shown in the below screenshots.

![kali-DHCP-yes.png](./images/kali-DHCP-yes.png)

![kali-DHCP-no.png](./images/kali-DHCP-no.png)
