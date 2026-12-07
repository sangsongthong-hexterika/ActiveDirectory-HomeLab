# Active Directory Home Lab V2

I installed Windows Server 2025 on VMWare from the ISO file normally. Then, I rename the server so I can recognize it easily. This is the 2026 update edition from my previous version in the archived.

## Rename The Server

I navigated to System, changed its name to **Hexterika-Cyberlab-DC** as shown in the screenshots below. Of course, the DC part means Domain Controller, not DC in the USA. "Insert Laughing Emoji."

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

![1]()

As you can see in the screenshot below, I named the forest as **HEXTERIKA_CYBERLAB.lab**.

Note that I tried to use **HEXTERIKA-CYBERLAB.lab** but the installation wizard did not allow me to. Witht the current name **HEXTERIKA_CYBERLAB.lab**, it is long and it got truncate in the NetBios step.

![2]()

![3]()

![4]()

As you can see in the below screenshot, NetBios cut my forest name short.

![5]()