# Welcome to the Jeeves wiki!

## Getting Started

1) Set up the Raspberry Pi Device for .NET Core
https://blogs.msdn.microsoft.com/david/2017/07/20/setting_up_raspian_and_dotnet_core_2_0_on_a_raspberry_pi/

## Device.FaceDetection.Console
Uses the OpenCv framework for face detection through the [OpenCvSharp](https://github.com/shimat/opencvsharp) nuget package.
When faces are detected, the Azure Face API (part of Cognitive Services) is called to determine face attributes.
