# Tech Writer Exercise Documentation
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
- An Epic Games account: 
  - ***If*** you already have an Epic Games account, you can reuse it, you do not need to set up a new one.
  - You set up an Epic Games account in the Epic Games [Developer Portal](http://dev.epicgames.com/portal). 
  - As part of this you must set up an organization in the Epic Games Developer Portal. The organization can be whatever name you choose.
  - You do not need to configure the organization.
  
- A product in the Epic Games [Developer Portal](http://dev.epicgames.com/portal).
  - You will need the various IDs associated with your product and organization for EOS SDK configuration.
  - These IDs are available from your product’s Product Settings page in the [Developer Portal](http://dev.epicgames.com/portal).
  - You do not need to configure the product.
- The EOS SDK in **C** downloaded from [Epic Games](https://onlineservices.epicgames.com/en-US/sdk#:~:text=Download%20Epic%20Online%20Services%20SDK).
  - The project you are going to work on uses [EOS SDK v1.16.4](https://dev.epicgames.com/docs/epic-online-services/release-notes#1164-cl36651368---2024-oct-08).
### Installation Guide
### Building the Project

