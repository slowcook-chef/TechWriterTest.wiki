# Tech Writer - Exercise Documentation
By Tomas
## Introduction
Hello, you *wonderful* developer who will understand my **code** & **intentions** after reading this WIKI.
### Project Overview
I was assigned a task that goes as follows:
> You are provided with a project to work on. The project is a simple C++ console application that already implements the EOS SDK for authentication. You are to configure and implement EOS achievements in the project... [(continue)](https://github.com/slowcook-chef/TechWriterTest/blob/main/README.md#task)

Basically, I implemented the [EOS SDK](https://dev.epicgames.com/docs/epic-online-services/eos-overview) achievement interface.
### Key Features
- Send a request to manually unlock an achievement
- Ingest a stat to eventually unlock an achievement
- Receive a notification when an achievements unlocks
### Technologies Used
I used:
- MacBook running a [Windows virtual machine](https://www.parallels.com/) with [Visual Studio 2022](http://visualstudio.microsoft.com/) installed, *but* I recommend using a regular Windows PC.
- Box.com, to download the original [project files](https://epicgames.box.com/s/kbancx9f7obfel0pfjyhyha8vqo5gv4b)
- Visual Studio 2022 Community, with *C++ for Desktop Development* package installed.
## Getting Started
### Prerequisites
- An Epic Games **account**: 
  - ***If*** you already have an Epic Games account, you can reuse it, you do not need to set up a new one.
  - You set up an Epic Games account in the Epic Games [Developer Portal](http://dev.epicgames.com/portal). 
  - As part of this you must set up an organization in the Epic Games Developer Portal. The organization can be whatever name you choose.
  - You do not need to configure the organization.
  
- A **product** in the Epic Games [Developer Portal](http://dev.epicgames.com/portal).
  - You will need the various IDs associated with your product and organization for [EOS SDK](https://dev.epicgames.com/docs/epic-online-services/eos-get-started/eos-introduction) configuration.
  - These IDs are available from your product’s Product Settings page in the [Developer Portal](http://dev.epicgames.com/portal).
  - You do need to configure the product.
    - First, create an Achievement that DOESNT take a stat. Name it whatever you want. 
    - Secondly, create an Stat named "Pancakes" of aggregation type SUM
    - Thirdly, create an Achievement that takes the Pancakes stat.
- The EOS SDK in **C** [downloaded](https://onlineservices.epicgames.com/en-US/sdk#:~:text=Download%20Epic%20Online%20Services%20SDK) from Epic Games.
  - The project you are going to work on uses [EOS SDK v1.16.4](https://dev.epicgames.com/docs/epic-online-services/release-notes#1164-cl36651368---2024-oct-08).
- A basic understanding of [Git & GitHub](https://training.github.com/downloads/github-git-cheat-sheet.pdf)
  - [Git](https://git-scm.com/downloads/win) downloaded and installed
### Installation Guide
- Clone the [GitHub repository](https://github.com/slowcook-chef/TechWriterTest) into your local Windows machine:
  - Create a folder for your repository files
  - Right click the *empty* folder, and open the terminal
  - Type in your terminal:
    - ```git clone https://github.com/slowcook-chef/TechWriterTest.git```
  - You now have the project files congrats!
    - *If something went wrong reach out to my email at* trodri@slowcook.games *and help me help you*!
- Locate the EOS SDK in *C* you [downloaded](https://onlineservices.epicgames.com/en-US/sdk#:~:text=Download%20Epic%20Online%20Services%20SDK). Unzip it, and navigate to *SDK -> Tools*
  - Unzip the ```EOS_DevAuthTool-win32-x64-1.2.1.zip``` file into your cloned repository folder *StubGame -> StubGame -> sdk -> Tools*.
    - If there is no Tools folder, make one.
    - Run the ```EOS_DevAuthTool.exe```
    - Login to Epic and set the Port to something like *1115*. You will need to have this tool running while Debugging the project.
- Create a new header file in the *StubGame -> StubGame* folder, name it ```SDKConfig.h```, and copy-paste the following code into it.
```c++
#pragma once
// Copyright Epic Games, Inc. All Rights Reserved.
#pragma once
//DO NOT COMMIT THIS FILE WITH REAL CREDENTIALS
struct SDKConfig
{
	/** The product id for the running application, found on the dev portal */
	static constexpr char ProductId[] = ".1.";
	/** The sandbox id for the running application, found on the dev portal */
	static constexpr char SandboxId[] = ".2.";
	/** The deployment id for the running application, found on the dev portal */
	static constexpr char DeploymentId[] = ".3.";
	/** Client id of the service permissions entry, found on the dev portal */
	static constexpr char ClientCredentialsId[] = ".4.";
	/** Client secret for accessing the set of permissions, found on the dev portal */
	static constexpr char ClientCredentialsSecret[] = ".5.";
	/** Game name */
	static constexpr char GameName[] = "StubGame";
	/** Encryption key */
	static constexpr char EncryptionKey[] = "1111111111111111111111111111111111111111111111111111111111111111";
	/** Credential name in the DevAuthTool */
	static constexpr char CredentialName[] = ".6.";
	/** Host name in the DevAuthTool */
	static constexpr char Port[] = ".7.";
};
```
  - Now, find the SDK configuration **credentials** in the [Developer Portal](http://dev.epicgames.com/portal) from the product you setup earlier.

![image](https://github.com/user-attachments/assets/f2985895-7260-4c66-ae9a-2117b3dd78c6)

  - Now, copy and replace the credentials numbered *1-5* in your ```SDKConfig.h```

![image](https://github.com/user-attachments/assets/a3b6cbbc-5f20-4e8d-a162-cbf629f3c296)

  - For credentials 6 & 7, you can find those when you run the ```EOS_DevAuthTool.exe```, login, and copy the values on the left.

![image](https://github.com/user-attachments/assets/e92a66ab-d04c-4489-8b97-d45092ce7aa5)


***
#### Finally

- Open the *StubGame ->* ```StubGame.sln``` file with Visual Studio 2022. This will open a project in the editor which will compile the code.
  - Run the debugger.
    - When it crashes, exit the debugger, we have generated a Debug folder, but we still need .dll file in it.
    - Go to the directory *StubGame -> StubGame -> sdk -> Bin* and copy the ```EOSSDK-Win64-Shipping.dll```
      - Paste the ```EOSSDK-Win64-Shipping.dll``` file into the *StubGame -> X64 -> Debug* folder
    - Run the program once more, and voila it will work!

Have fun eating pancakes 🥞!

### Notes

It took me a while to understand the [documentation ](https://dev.epicgames.com/docs/game-services/achievements) for the first time, but after understanding the design patterns that the SDK developers intended it became easier to write my own functions. I do believe there is an opportunity for improvement of the EOS SDK documentation by adding visual aides, code examples, and color coding some of the text, its too gray. 
