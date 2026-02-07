# Overview

TBD: Add your project overview, including goals and motivation. Include at least one block diagram showing all hardware components and interactions.

A new application will be added to the buildroot linux image. The application is called reaction measurement app. It measures the user reaction time in microseconds. The user application waits a random time, then writes to the device driver so the kernel driver turns on an external GPIO LED. The user presses an external button so the kernel device driver turns off the LED and calculates the delta time. The user app connects to ThingSpeak via MQTT and publishes the time delta. A live graph can be viewed on the ThingSpeak dashboard.

# Target Build System

I will use buildroot to build the Linux image for the target HW.

# Hardware Platform

I will use my own Raspberry pi 4B board.

# Open Source Projects Used

Buildroot

# Previously Discussed Content

I will not use any modules from previous assignments like aesdsocket or aesdchar.

# New Content

The new content is the reaction measurement app.

# Shared Material

No shared material is used in this project.

# Source Code Organization

Buildroot will be added as a submodule to the application repository https://github.com/cu-ecen-aeld/final-project-ahmedwefky.

# Schedule Page

https://github.com/cu-ecen-aeld/final-project-ahmedwefky/wiki/Project-Overview