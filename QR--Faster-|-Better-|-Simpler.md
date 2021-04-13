# Why QR?
1. Because QR could save a lot of information in a small pieces image.
2. Easy to use for customers, they just need to scan QR image to get others' information.

# How to implement?
1. For QR generator, we get UID from user and generate that UID in QR generator and put it in UI layer.
2. For QR scanner, We obtain information from QR image. Pass the UID to UI layer and Database to get information of that UID.

# Hurdles of implementing
1. Libraries only support the newest SDK. You need to do extra work to make the library work on old SDK version.
2. You cannot test QR scanner function on emulator, because the camera is faked on emulator.