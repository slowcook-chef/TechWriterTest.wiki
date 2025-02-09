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
- C++ for Desktop Development
## Getting Started
### Prerequisites
- An Epic Games **account**: 
  - ***If*** you already have an Epic Games account, you can reuse it, you do not need to set up a new one.
  - You set up an Epic Games account in the Epic Games [Developer Portal](http://dev.epicgames.com/portal). 
  - As part of this you must set up an organization in the Epic Games Developer Portal. The organization can be whatever name you choose.
  - You do not need to configure the organization.
  
- A **product** in the Epic Games [Developer Portal](http://dev.epicgames.com/portal).
  - You will need the various IDs associated with your product and organization for EOS SDK configuration.
  - These IDs are available from your product’s Product Settings page in the [Developer Portal](http://dev.epicgames.com/portal).
  - You do not need to configure the product.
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
  - Unzip the ```EOS_DevAuthTool-win32-x64-1.2.1.zip``` file *into* your cloned repository folder *StubGame -> StubGame -> sdk -> Tools*.
    - If there is no Tools folder, make one.
- Open the *StubGame ->* ```StubGame.sln``` file with Visual Studio 2022. This will open a project in the editor which will compile the code.
  - Run the debugger
    - When it crashes, exit the debugger.
    - Go to the directory *StubGame -> StubGame -> sdk -> Bin* and copy the ```EOSSDK-Win64-Shipping.dll```
      - Paste the file in the StubGame -> X64 -> Debug folder

### Building the Project

