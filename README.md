# Chetaphong OS updates

A signed apk repository for Chetaphong OS on the Samsung Galaxy S (GT-I9000).

On the phone:

    cp chetaphong-6b194c98.rsa.pub /etc/apk/keys/
    echo https://neomanstudios.github.io/chetaphong-os-i9000 >> /etc/apk/repositories
    apk update && apk add chetaphong-os
