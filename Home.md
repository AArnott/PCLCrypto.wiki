## Introduction
Most of the API is modeled after the WinRT crypto API. If you're familiar with that, you'll immediately feel at home with PCLCrypto. Instead of reusing the `Windows.Security.Cryptography` namespace, PCLCrypto functionality is available through the `PCLCrypto.WinRTCrypto` class.

In some cases, a .NET Framework API is emulated, which is available under the `PCLCrypto.NetFxCrypto` class.

API documentation: [[C# recipes|Crypto-Recipes]]