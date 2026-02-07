# Overview

TBD: Add your project overview, including goals and motivation. Include at least one block diagram showing all hardware components and interactions.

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
            
            DRIVER[Reflex Device Driver<br/>(miscdevice)]
            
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
            PUB_KEY[Public Key<br/>(public.pem)]
        end
        
        SW_AGENT -- "Verify Signature" --> PUB_KEY
    end

    subgraph "Cloud / Remote"
        CLOUD[ThingSpeak MQTT Broker]
        DEV_PC[Developer PC<br/>(Buildroot + Private Key)]
        
        MQTT_LIB -- "TCP/IP (Port 1883)" --> CLOUD
        DEV_PC -- "Signed .swu Update" --> SW_AGENT
    end

    %% Hardware Connections (Defined last to fix layout)
    BTN -- "Rising Edge (IRQ)" --> GPIO27
    GPIO17 -- "On/Off Signal" --> LED
```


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