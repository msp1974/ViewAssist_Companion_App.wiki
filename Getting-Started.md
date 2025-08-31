## Installation

There are 2 components to this solution, a HA custom integration and an Android application.

> [!NOTE]
> It is recommended to install the integration first before installing the app on your devices.

> [!IMPORTANT]
> If you have previously used other applications such as Hassmic, Stream Assist, Fully Kiosk etc on your device, it is advisable to remove these first to prevent potential issues caused by apps competing for device resources ie the mic.

> [!NOTE]
> If you intend to use with View Assist, you will need the at least the 2025.7 version of the View Assist integration which has support for VACA to be able to select the microphone entity when setting up the device in View Assist

### Custom Integration

As is common with new custom integrations, it can take a little while to be fully available via HACs. However, you can add this as a custom respository by the following link to then provide the normal HACs install and update experience.

[![Open your Home Assistant instance and open a repository inside the Home Assistant Community Store.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=msp1974&repository=ViewAssist_Companion_App&category=Integration)

### Android Application

> [!IMPORTANT]
> Ensuring the version of the app you are running on your devices and the version of the VACA integration are the same is important for a reliable experience.

> [!NOTE]
> From version v0.4.0, updates will be prompted and can be installed from within the app when updating the integration.

The app is not currently available in the Play store but can be downloaded from assets in the latest release found [here](https://github.com/msp1974/ViewAssist_Companion_App/releases/latest)