---
title: "Android tooling versions"
description: "Choose Android SDK and JDK versions for stable .NET 11, and query the defaults in your installed Android workload."
ms.date: 12/08/2026
---
# Android tooling versions

For stable .NET 11, use the Android tooling versions selected by your installed
Android workload. Run the
[`InstallAndroidDependencies`](dependencies.md#using-installandroiddependencies-target)
target to install the dependencies for your project. The newest Android tools
are not required.

This article describes stable .NET 11, based on the
[`release/11.0.1xx` branch](https://github.com/dotnet/android/tree/release/11.0.1xx)
of `dotnet/android`. The repository's `main` branch tracks .NET 12 development
and is not the source of version requirements for stable .NET 11.

## Defaults and supported limits

The following installer defaults are from `Xamarin.Installer.Common.props` on
`release/11.0.1xx` as of December 8, 2026. Servicing releases can change them.
Query your installed workload before you configure a development machine or CI
agent.

| Component | .NET 11 installer default | How the version is used |
|---|---|---|
| Android SDK Build-Tools | `37.0.0` | `AndroidSdkBuildToolsVersion` is the preferred version, not a minimum or maximum. The build searches it first, then other installed versions in descending version order if the required tools are not found. |
| Android SDK Platform-Tools | `37.0.1` | `AndroidSdkPlatformToolsVersion` is the version requested by the installer. It is not a build-time minimum or maximum. Tools such as `adb` are used from the SDK's `platform-tools` directory. |
| Android SDK Command-Line Tools | `21.0` | `AndroidCommandLineToolsVersion` is the installer version and the preferred version for tool discovery. It is not a build-time minimum or maximum. Discovery can fall back to `cmdline-tools/latest`, other installed versions, and the legacy `tools` directory. |
| Android NDK | `27.2.12479018` (r27c) | `AndroidNdkVersion` is used only by the installer. Unless you set `AndroidNdkDirectory`, the build uses the newest installed NDK with a major version from 16 to 28, and ignores newer NDKs such as r29. To use the installer default, set `AndroidNdkDirectory` to its path. |
| Microsoft OpenJDK | `21.0.13.1` (JDK 21) | `JavaSdkVersion` is the installer default. Build validation uses separate limits: `MinimumSupportedJavaVersion` is `21.0`, and `LatestSupportedJavaVersion` is `25.0.99`. |

Build-Tools and SDK platforms have separate version numbers. The platform package,
such as `platforms;android-37.0`, supplies the Android APIs for the project's target
platform. Installing newer Build-Tools does not change the Android API level that
your project targets.

The JDK has build-time limits: a JDK outside them produces an error. For the NDK
range, see the table. Build-Tools, Platform-Tools, and Command-Line Tools have no
build-time minimum or maximum, but versions other than the installer defaults
are not guaranteed to work.

## Query your installed workload

Run these commands from the directory of your Android application project, with
the .NET SDK that you use to build it:

```dotnetcli
dotnet --version
dotnet workload list
dotnet msbuild -p:TargetFramework=net11.0-android -getProperty:AndroidSdkBuildToolsVersion,AndroidSdkPlatformToolsVersion,AndroidCommandLineToolsVersion,AndroidNdkVersion,JavaSdkVersion,MinimumSupportedJavaVersion,LatestSupportedJavaVersion
```

For a multi-targeted project, select its Android target framework. If it uses an
explicit Android platform version, use that full target framework in the
command. Add your project file name if the directory contains more than one
project.

The property query reports the evaluated defaults and any project overrides.
It does not list the versions of tools actually installed on disk, or run the
build's tool discovery. For example, `AndroidSdkBuildToolsVersion` can report
`37.0.0` even when a build falls back to another installed version. Use
`sdkmanager --list_installed` to inspect installed Android SDK packages and the
selected JDK's `java -version` command to inspect Java.

For repeatable CI builds, select the same .NET SDK, Android workload version, and
tooling versions on each agent. Recheck these values when you update the workload.

## What InstallAndroidDependencies installs

The target calls
[`GetAndroidDependencies`](../../building-apps/build-targets.md#getandroiddependencies)
to calculate dependencies from your project. For stable .NET 11, these include:

- The Android SDK platform required by the project's target platform and manifest.
- Build-Tools, Platform-Tools, and Command-Line Tools at the requested versions.
- The NDK when `EnableLLVM` is `true`, or when `PublishAot` is `true` and the
  build does not use the workload's native linker. NativeAOT uses the workload's
  native linker by default only in an optimized build, such as `Release`. For a
  `PublishAot` project, add `-c Release` to the command below, or the target also
  installs the NDK.
- The JDK, unless `AndroidInstallJavaDependencies` is set to `false`.

The target does not install an emulator or system image. Install those separately
if you need an emulator.

For example, run the following command on Windows. Use absolute paths suitable
for your machine:

```dotnetcli
dotnet build -t:InstallAndroidDependencies -f net11.0-android "-p:AndroidSdkDirectory=C:\android-sdk" "-p:JavaSdkDirectory=C:\jdk" -p:AcceptAndroidSdkLicenses=True
```

The target installs or updates components in the specified directories. It does
not remove other installed SDK versions or lock all tools to the table above.
In particular, the JDK installer skips installation if it detects an existing JDK
with the requested major version or a newer major version. It does not force an
existing JDK to the exact `JavaSdkVersion` patch version. The build still checks
that JDK against its supported limits.

Run the target again after you change the target Android platform, enable a
feature that needs an NDK, or update your workload. For installation options,
see [Install .NET for Android dependencies](dependencies.md).

## Find the matching source

The installed workload is the source of defaults for your build. If you need to
inspect the source, use the tag or release branch that matches that workload:

- [Xamarin.Installer.Common.props](https://github.com/dotnet/android/blob/release/11.0.1xx/src/Xamarin.Installer.Build.Tasks/Xamarin.Installer.Common.props)
  defines the installer defaults.
- [CalculateProjectDependencies.cs](https://github.com/dotnet/android/blob/release/11.0.1xx/src/Xamarin.Android.Build.Tasks/Tasks/CalculateProjectDependencies.cs)
  and [Xamarin.Android.Common.targets](https://github.com/dotnet/android/blob/release/11.0.1xx/src/Xamarin.Android.Build.Tasks/Xamarin.Android.Common.targets)
  define the dependency list and when the NDK is needed.
- [Xamarin.Android.Common.props.in](https://github.com/dotnet/android/blob/release/11.0.1xx/src/Xamarin.Android.Build.Tasks/Xamarin.Android.Common.props.in)
  and [Microsoft.Android.Sdk.Tooling.targets](https://github.com/dotnet/android/blob/release/11.0.1xx/src/Xamarin.Android.Build.Tasks/Microsoft.Android.Sdk/targets/Microsoft.Android.Sdk.Tooling.targets)
  define the JDK validation limits and checks. The minimum is generated from
  `MinimumSupportedJavaSdkVersion` in `Configuration.props`.

`Configuration.props` configures builds of the `dotnet/android` repository
itself, and its tool versions can differ. Do not use that file, or the `main`
branch, as a version list for your installed workload.
