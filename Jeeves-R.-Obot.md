# Welcome to the Jeeves wiki!

## Getting Started

1) Set up the Raspberry Pi Device for .NET Core
https://blogs.msdn.microsoft.com/david/2017/07/20/setting_up_raspian_and_dotnet_core_2_0_on_a_raspberry_pi/


## Device.FaceDetection.Console
Uses the OpenCv framework for face detection through the [OpenCvSharp](https://github.com/shimat/opencvsharp) .NET wrapper, which is installed as a Nuget package.
When faces are detected, the Azure Face API service is called to determine face attributes.

### To get started
1) Clone the repository
2) Log in to the Azure Portal and create a Face API service.
3) After the service has been created, go to its **Resource Management** / **Keys** section and copy-paste **Key 1** (or Key 2) to the **SubscriptionKey **in **Program.cs**