Once you have obtained the binaries for HEART or you have compiled them from the source code, it's time to get a HEART address and start using it.

1. Getting a HEART address

In order to get a HEART address, you first have to have a HEART daemon working. Go to the build/release/src folder and run the ./heartd daemon that will establish your communication with the HEART network.

On a different terminal*, call ./simplewallet to run the wallet for the first time. Say that you want to "Generate new wallet file" and set a password. It is important that you save this password safely. Loosing this password will prevent you from accessing the wallet and the balance inside. 

You will be given an address similar to "heUN4RgBayJH1NkNMbhQ7SWYWRBVD6qQdeFVX7WZWfXXUEE3HPgN8XmYiCWagbqP1tfz5MoPrjFDnbZ6xA6BmoJ82VrHXXPj5" and a view key. HEART addresses start with "he" and they are used to receive payments from others.

* Alternatively you can use the "screen" command to run the heartd daemon first and then detach it using CTRL + A and D. This will detach the heartd daemon from your terminal and make it run in the background. After that you can run the wallet from the same screen. 

2. Starting mining

Once the HEART daemon is working and you have established a wallet, you can call start_mining from the wallet to start mining to your account. You can follow your progress from the daemon screen and your wallet will report that funds have been added to your account.  