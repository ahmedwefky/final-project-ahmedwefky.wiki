# Overview

A new application will be added to a RPI 4 buildroot linux image. The application is called reaction measurement app. It measures the user reaction time in microseconds. The user application waits a random time, then writes to the device driver so the kernel driver turns on an external GPIO LED. The user presses an external button so the kernel device driver turns off the LED and calculates the delta time. The user app connects to ThingSpeak via MQTT and publishes the time delta. A live graph can be viewed on the ThingSpeak dashboard.

## Motivation

The primary motivation behind this project is to demonstrate a complete Embedded Linux device lifecycle. This project also includes cloud connectivity through communications with ThingSpeak platform. It also addresses the secure remote signed Over-The-Air (OTA) updates.

## Goals

### Implement a custom Linux Kernel Module (LKM) to handle hardware interrupts and measure time deltas in kernel space.
### Demonstrate efficient process scheduling by putting the user-space application to sleep until hardware events occur.
### Utilize the MQTT protocol to offload local sensor data (reaction times) to the (ThingSpeak) cloud for visualization and analysis.
### Implement a secure software supply chain using Buildroot and SWUpdate, ensuring that only cryptographically signed update artifacts can be installed on the device.

## System Architecture & Hardware Interactions
The following diagram illustrates the data flow from the physical button press, through the kernel driver, up to the user application, and finally to the cloud.

```mermaid
graph TD
    subgraph "External Hardware"
        BTN[Push Button]
        LED[LED Indicator]
    end

    subgraph "Raspberry Pi 4B (Buildroot Linux)"
        subgraph "Kernel Space"
            GPIO_H[GPIO Subsystem]
            IRQ_H[IRQ Handler]
            K_TIMER[High-Res Kernel Timer]
            
            DRIVER["Reflex Device Driver<br/>(miscdevice)"]
            
            %% Define GPIO Nodes inside Kernel Space
            GPIO17[GPIO 17 Output]
            GPIO27[GPIO 27 Input]
            
            GPIO27 --> GPIO_H
            GPIO_H --> IRQ_H
            IRQ_H -- "Stop Timer & Wake Up" --> DRIVER
            DRIVER -- "Control" --> GPIO17
        end

        subgraph "User Space"
            APP[Reflex Game App]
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
        CLOUD[ThingSpeak MQTT Broker]
        DEV_PC["Developer PC<br/>(Buildroot + Private Key)"]
        
        MQTT_LIB -- "TCP/IP (Port 1883)" --> CLOUD
        DEV_PC -- "Signed .swu Update" --> SW_AGENT
    end

    %% Hardware Connections
    BTN -- "Rising Edge (IRQ)" --> GPIO27
    GPIO17 -- "On/Off Signal" --> LED
```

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