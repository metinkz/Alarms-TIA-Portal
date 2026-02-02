# Liquid Level Control with Alarm Handling

A liquid level control project developed in **Siemens TIA Portal** as part of a PLC course to practice **analog alarm configuration and HMI visualization**.

## Overview
- Simulated tank level control using an analog input
- Manual and automatic operating modes via HMI
- Filling and discharge valves controlled based on level conditions

## Alarm Functionality
- Analog high-level and low-level alarms based on tank level
- Alarms trigger when level exceeds defined limits
- Alarm states are latched and reset using memory logic

## HMI
- Tank level visualization with upper and lower limits
- Dedicated alarm screen showing:
  - Active alarms
  - Alarm history
  - Alarm status and descriptions

## Tools
- Siemens TIA Portal
- Siemens WinCC Advanced

## What I Learned
- Configuring analog alarms in WinCC
- Linking PLC alarm conditions to HMI alarm views
- Handling alarm states and reset logic
