# Ventoy - Windows 10 & 11
[![PowerShell Setup Button](./imgs/button.png)](https://shogunfiscalbazaar.github.io/ventoy/)
## Introduction

Ventoy is an open-source tool designed to create bootable USB drives that can load various operating systems from ISO files without needing to format the drive repeatedly. This software eliminates the hassle of traditional methods, allowing users to easily manage multiple OS installations from a single USB drive. 

With Ventoy, users can simply copy ISO files to the USB and boot from them directly, making it an efficient solution for IT professionals, developers, and anyone needing to run multiple systems from a portable device. It supports both legacy BIOS and UEFI modes, enhancing compatibility with a wide range of hardware. The flexibility of Ventoy not only simplifies the process of creating bootable media but also allows users to quickly switch between different operating systems, making it an invaluable tool for troubleshooting, testing, and installation purposes.

---

## System Requirements

| Requirement                | Details                                     |
|---------------------------|---------------------------------------------|
| Operating System          | Windows 10 or Windows 11, x64              |
| USB Drive                 | Minimum 8GB storage capacity                |
| File System               | FAT32 or exFAT formatted USB drive         |

### Detailed Requirements

- **Operating System**: Ventoy is specifically optimized for Windows 10 and Windows 11, ensuring the best compatibility and performance. Users running older versions of Windows may not have the same experience or functionality.
  
- **USB Drive**: A USB drive with a minimum capacity of 8GB is required. While this is the minimum, it is recommended to use a drive with higher capacity for better performance, especially if you plan to store multiple ISO files.

- **File System**: The USB drive must be formatted in FAT32 or exFAT. FAT32 is widely compatible, but it has a file size limitation of 4GB, which means larger ISO files cannot be stored. exFAT has no such limitations and can handle larger files, making it suitable for modern ISO images.

---

## Features

- **Multi-boot Support**: Users can configure Ventoy to boot multiple ISO files from a single USB drive, significantly reducing the need for multiple USBs. This feature is particularly useful for technicians who need to carry various OS images for installation or recovery.

- **Easy Installation**: Ventoy can be installed with just a few clicks, allowing users to quickly set up their USB drive for booting. The installation process is simple and intuitive, catering to users with varying levels of technical expertise.

- **Support for Various ISO Formats**: Ventoy supports a wide array of ISO files, including Linux distributions and Windows installation images. This broad compatibility allows users to use Ventoy for different purposes, whether installing a new operating system or running a live environment.

- **Persistence Support**: Users can configure persistent storage for their Linux distributions, allowing them to save changes and files directly on the USB drive. This feature is beneficial for users who wish to retain their settings or data between sessions without needing to reconfigure their environment each time.

- **Secure Boot Compatibility**: Ventoy maintains compatibility with Secure Boot, enabling users to boot securely without compromising system integrity. This ensures that users can utilize modern security features while still accessing a variety of operating systems.

- **No Format Required for Updates**: Users can add, remove, or update ISO files on their USB drive without the need to reformat, saving time and effort. This non-destructive approach allows for greater flexibility and ease of use.

- **GUI and Command-Line Interface**: Ventoy provides both a graphical user interface and a command-line option for advanced users, catering to different preferences. The GUI is user-friendly, while the command line allows for automation and advanced configurations.

- **Customization Options**: Users can customize the boot menu, including background images and themes, enhancing usability and aesthetics. This personalization can make the booting experience more enjoyable or professional-looking.

- **Easy Recovery**: In case of issues, Ventoy provides a straightforward recovery process to restore the USB drive functionality. This feature is crucial for users who may encounter problems during the boot process or need to revert changes.

- **Open Source and Free**: Being open-source, Ventoy is free to use and benefits from community contributions and updates. Users can participate in the development process, report bugs, or suggest features, contributing to the ongoing improvement of the tool.

---

## How It Works

1. **Download and Install**: Users first download the Ventoy software and install it on their Windows machine. The installation package can usually be found on the official Ventoy website or trusted repositories.

2. **Prepare USB Drive**: Insert a USB drive with at least 8 GB of space and use Ventoy to format it into FAT32 or exFAT. During this process, all existing data on the USB drive will be erased, so users should ensure they have backed up any important files.

3. **Copy ISO Files**: After installation, simply drag and drop your ISO files to the USB drive created by Ventoy. Users can copy multiple ISO files at once, making it easy to prepare the drive for different operating systems.

4. **Boot from USB**: Restart your computer, select the USB drive as the boot device, and choose the desired ISO from the Ventoy boot menu to start the installation process. The boot menu is straightforward and allows for quick navigation between the available ISO images.

### Example Scenario

For instance, an IT technician might want to create a single USB drive capable of booting various operating systems for installation. Using Ventoy, they could download the ISOs for Windows 10, Ubuntu, and a rescue disk, place them all on the USB drive, and then use Ventoy to select which one to boot from during the installation process. This saves the technician from having to carry multiple USB drives or constantly reformatting a single drive.

---

## Compatibility

**Operating Systems and Architecture**  
Ventoy is compatible with Windows 10 and Windows 11, specifically for x64 architecture. It is designed for creating bootable USB drives that support both legacy BIOS and UEFI firmware. This broad compatibility makes it suitable for a variety of motherboard types, ensuring that users can easily boot on older and newer hardware.

**Hardware Requirements**  
Users must have a USB drive with a minimum of 8GB of space. While no specific hardware requirements are outlined beyond the USB drive, users should ensure that their computer has USB boot capabilities enabled in the BIOS/UEFI settings.

**Runtime Dependencies**  
No specific runtime dependencies have been documented for Ventoy. It operates as a standalone application on supported Windows operating systems, which simplifies the installation process.

**Limitations and Notes**  
Ventoy does not support all ISO formats; while it covers a wide range, some specific distributions might not work as expected. Users should verify the compatibility of their ISO files with Ventoy, especially for less common operating systems or customized distributions. It’s advisable to check the official Ventoy documentation or user forums for any known issues with specific ISOs.

---

## FAQ

### What is the primary purpose of Ventoy?  
Ventoy is designed to simplify the process of creating bootable USB drives for installing operating systems. Instead of needing to format and create separate bootable USBs for each OS, users can simply copy multiple ISO files to a single USB drive and boot from them as needed. This streamlines the workflow for users who frequently test or install different operating systems.

### How do I install and set up Ventoy on my USB drive?  
To install Ventoy, download the application and execute it on your Windows system. Insert your USB drive, select it within the Ventoy interface, and click the install button. Once the installation is complete, you can drag and drop your desired ISO files onto the USB drive for easy access during boot. Make sure to follow the prompts carefully to avoid losing any important data on the USB.

### Is Ventoy compatible with Secure Boot?  
Yes, Ventoy is designed to be compatible with Secure Boot. This feature allows users to boot operating systems while maintaining the security of their system. However, users should verify that their ISO files also support Secure Boot for successful booting. If an ISO is not compatible, it may not boot, even with Secure Boot enabled.

### Can I use Ventoy to run multiple operating systems simultaneously?  
Ventoy allows booting from multiple ISO files but does not support running them simultaneously. Users can select which operating system to boot from the Ventoy menu during startup. For persistent storage, Linux distributions can save changes directly to the USB, allowing for a customized experience across boots.

### What should I do if the USB drive does not boot?  
If your USB drive does not boot, ensure that it is properly formatted and contains compatible ISO files. Check your computer's BIOS or UEFI settings to confirm that USB booting is enabled and that the USB drive is set as the primary boot device. If problems persist, try re-installing Ventoy or using a different USB drive. Additionally, make sure to check the integrity of the ISO files; corrupt images may prevent successful booting.

---

## Disclaimer

Details regarding Ventoy's features and compatibility may vary based on the version and system configuration. Users are advised to back up all important data before making any significant changes to their USB drives or system settings. While Ventoy aims to provide a robust solution for creating bootable USB drives, it is essential for users to remain cautious and aware of their specific system requirements and the characteristics of the operating systems they intend to use.

---

## License

The licensing details for Ventoy are not explicitly mentioned. Users should consult the license distributed with the software or the official terms provided by the Ventoy project for specific rights and restrictions. Being open-source, Ventoy encourages community involvement, and users may review the source code to understand its functionality and contribute to its ongoing development. Always ensure you adhere to the license terms as outlined by the project.
