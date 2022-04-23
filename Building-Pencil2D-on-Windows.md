Instructions for building Pencil2D on a Windows PC.

This guide is primarily targeted towards developers. If you just want to use the latest version, download it from our [nightly builds](https://www.pencil2d.org/download/#nightlybuild). This tutorial was made with Windows 10 in mind, however this will work with Windows 7 and up.

There are 3 steps in total:

1. Install dependencies
2. Get the source code
3. Configure and compile Pencil2D

## TL;DR

If you are an *experienced Qt developer*, compiling Pencil2D would be extremely easy for you. Just open up `pencil2d.pro` in Qt Creator and compile, that's it.

## Install Dependencies

Pencil2D is built upon Qt. In order to compile Pencil2D, you need to install Qt and a C++ toolchain.

On Windows, two C++ toolchains are available: MSVC (Microsoft Visual C++) and MinGW (Minimalist GNU for Windows). MSVC is the toolchain maintained by Microsoft and is used by official Pencil2D builds, however MinGW doesn't require nearly as much disk space and is more convenient to install. Both are suitable for building Pencil2D.

### Install MSVC (Optional)

This step is only needed if you want to use MSVC. If you want to use MinGW or if you have compiled C++ applications using Visual Studio before, you can skip this step and jump ahead to the next section (**Install Qt**).

- Go to the [Visual Studio download page](https://visualstudio.microsoft.com/downloads/#build-tools-for-visual-studio-2019) and download the **Build Tools for Visual Studio 2019** from the **Tools for Visual Studio 2019** section near the bottom of the page.
- Run the installer, click continue. The installer might take a few moments to get everything ready.
- For building Pencil2D, you need to select `Individual components → Compilers, build tools, and runtimes → MSVC vx - VS 2019 C++ x64/x86 build tools (vx.x)` and `Individual components → SDKs, libraries, and frameworks → Windows 10 SDK (10.x)`.
  - If you want to *develop* Pencil2D, it is highly recommended that you also select `Individual components → Debugging and testing → Testing tools core features - Build Tools`
  - For a more complete installation, you can also select `Workloads → Desktop & Mobile → C++ build tools` instead, but this is not strictly necessary to build Pencil2D.
- Click Install and wait for the installation to complete. This might take a while, so be patient. Once the installation is complete, you must restart your computer.

### Install Qt

- Download the **Qt Online Installer** from [Qt Downloads](https://www.qt.io/download-qt-installer)
- Open up the installer and log in to your Qt Account, or create a new account if you don’t have one. Don't worry, creating a Qt account won't cost you a penny.
- Continue through the next few steps until you are asked for the installation folder. Make sure to select **Custom installation** and click next.
- In the next step, choose the latest version of Qt 5 according to the toolchain you want to use:
  - If you want to use MSVC, select `Qt → Qt 5.15.x → MSVC 2019 64-bit`.
  - If you want to use MinGW, select `Qt → Qt 5.15.x → MinGW 8.x 64-bit` and `Developer and Designer Tools -> MinGW 8.x 64-bit`.
- Agree to the licenses and start the installation. It will take a long time to download all of the files, so be patient. When the installation is complete, press `Done` and it will launch Qt Creator for you.

## Get Source Code

- Simply download the [source code archive](https://github.com/pencil2d/pencil/archive/master.zip).
- Or using [Git](https://github.com/pencil2d/pencil.git) if you know Git. (better if you plan to contribute to Pencil2D)

## Building the application

Now it's time to build the application.

### With Qt Creator (recommended)

- Open up the Qt Creator.
- From the menu bar select **File** and then **Open File or Project**. Navigate to Pencil2D's root source folder and open `pencil2d.pro`.
- Next, you'll be asked to configure your `kits` for the project. Kits determine compilers, target environment, and various build settings among other things. The Desktop option should be the only one checked. Click Configure Project to complete the kit selection.
- Now all you have to do is clicking the **green arrow** in the bottom left corner (or `Ctrl+R` keyboard shortcut). A small progress bar will show up on the bottom right and you will see console outputs.
- If everything goes well, Qt Creator will launch the Pencil2D application automatically and you're done!

If you see any errors, the issues tab at the bottom will display error messages. Please search the [Pencil2D Issue tracker](https://github.com/pencil2d/pencil/issues) or create an issue if you can't find anything. Be sure to include as much detail as you can in your report!

### With Visual Studio

Follow these steps if you prefer Visual Studio:

1. Have a Visual Studio with C++ compiler installed. (VS2015 or later)
2. Install Qt SDK that matches your VS version (e.g. Qt 5.15.x msvc2019 64bit if you use VS2019).
3. Download and install the [Qt Visual Studio Add-in](http://doc.qt.io/archives/vs-addin/index.html).
4. Open Visual Studio, from the Menu bar -> **Qt VS Tools** -> **Open Qt Project File (.pro)**, navigate to the Pencil2D source folder and select `pencil2d.pro`.
- Build & run the project.

## Next steps

Now that you can build Pencil2D, the next step is to learn about [navigating the source code](dive-into-code).
