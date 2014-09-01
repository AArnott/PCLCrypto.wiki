### Create a buffer filled with cryptographically strong random data

    uint length = 15;
    byte[] cryptoRandomBuffer = WinRTCrypto.CryptographicBuffer.GenerateRandom(length);
