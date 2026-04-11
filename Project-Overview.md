# Overview

A new application will be added to a RPI zero w buildroot linux image. The application is called reaction time measurement app. It measures the user reaction time in nanoseconds. The user application waits a random time, then writes to the device driver so the kernel driver turns on an external GPIO LED. The user presses an external button so the kernel device driver turns off the LED and calculates the delta time. The user app connects to Adafruit IO via MQTT and publishes the time delta. A live graph can be viewed on the Adafruit IO dashboard.

## Motivation

The primary motivation behind this project is to demonstrate a complete Embedded Linux device lifecycle. This project also includes cloud connectivity through communications with Adafruit IO platform using MQTT. It also addresses the secure remote signed Over-The-Air (OTA) updates.

## Goals

1. Implement a custom Linux Kernel Module (LKM) to handle hardware interrupts and measure time deltas in kernel space.
2. Demonstrate efficient process scheduling by putting the user-space application to sleep until hardware events occur.
3. Utilize the MQTT protocol to offload local sensor data (reaction times) to the (Adafruit IO) cloud for visualization and analysis.
4. Implement a secure software supply chain using Buildroot, UBoot, SWUpdate and dual partition A/B strategy, ensuring that only cryptographically signed update artifacts can be installed on the device.

## System Architecture
The following diagram illustrates the data flow from the physical button press, through the kernel driver, up to the user application, and finally to the cloud.

```mermaid
graph TD
    subgraph "External Hardware"
        BTN[Push Button]
        LED[LED Indicator]
    end

    subgraph "Raspberry Pi 0 w (Buildroot Linux)"
        subgraph "Kernel Space"
            GPIO_H[GPIO Subsystem]
            IRQ_H[IRQ Handler]
            K_TIMER[High-Res Kernel Timer]
            
            DRIVER["React Device Driver<br/>(miscdevice)"]
            
            %% Define GPIO Nodes inside Kernel Space
            GPIO17[GPIO 17 Output]
            GPIO27[GPIO 27 Input]
            
            GPIO27 --> GPIO_H
            GPIO_H --> IRQ_H
            IRQ_H -- "Stop Timer & Wake Up" --> DRIVER
            DRIVER -- "Control" --> GPIO17
        end

        subgraph "User Space"
            APP[React App]
            MQTT_LIB[Paho MQTT Lib]
            SW_AGENT[SWUpdate Agent]
            
            APP -- "write('start')" --> DRIVER
            DRIVER -- "read() returns ns" --> APP
            APP -- "Publish Data" --> MQTT_LIB
        end
        
        subgraph "Storage"
            PUB_KEY["Public Key<br/>(public.pem)"]
        end
        
        SW_AGENT -- "Verify Signature" --> PUB_KEY
    end

    subgraph "Cloud / Remote"
        CLOUD[Adafruit IO MQTT Broker]
        DEV_PC["Developer PC<br/>(Buildroot + Private Key)"]
        
        MQTT_LIB -- "TCP/IP (Port 1883)" --> CLOUD
        DEV_PC -- "Signed .swu Update" --> SW_AGENT
    end

    %% Hardware Connections
    BTN -- "Rising Edge (IRQ)" --> GPIO27
    GPIO17 -- "On/Off Signal" --> LED
```

The following photo shows the Raspberry pi zero W connected to the push button and the LED.

![20260411_113252](https://github.com/user-attachments/assets/82b35bc7-23b1-4934-903d-ddf259545f42)


# Target Build System

I will use buildroot to build the Linux image for the target HW.

# Hardware Platform

I will use my own Raspberry pi 0 w board.

# Open Source Projects Used

1. Buildroot https://github.com/buildroot/buildroot.
2. MQTT https://github.com/eclipse/paho.mqtt.c.
3. UBoot https://github.com/u-boot/u-boot

# Previously Discussed Content

1. Linux kernel module development
2. Character device drivers
3. Blocking I/O using wait queues
4. User-space and kernel-space communication
5. Cross-compilation using Buildroot

# New Content

The new content is the reaction measurement app.

# Shared Material

No shared material is used in this project.

# Source Code Organization

Buildroot will be added as a submodule to the application repository https://github.com/ahmedwefky/final-project-ahmedwefky.

# Project members

Ahmed Wefky

# Student Video Demos

https://github.com/ahmedwefky/final-project-ahmedwefky/wiki/Project-Video

# Schedule Page

https://github.com/users/ahmedwefky/projects/3