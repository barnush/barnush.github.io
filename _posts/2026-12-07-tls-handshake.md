---
layout: post
title: "The TLS Handshake"
---

Before reading this article, I would recommend reading about the [TLS 1.2 Handshake](https://tls12.xargs.org/) first.

## Shake your hands!

If you connect to a website using **HTTPS**, your phone or whatever electronic device that is capable of connecting to a website will **"shake its hands with the website's server itself."**

You may also have heard about **SSL**. It was the original protocol used to secure **HTTP**, but it is now deprecated and has been replaced by TLS. People still say SSL, but nowadays we really mean TLS.
TLS IS NOT ONLY USED FOR WEBSITES!! It is also used for DNS over HTTPS etc.

## Before the handshake

Before TLS can even start, the client and the server need a connection between them.

- **SYN** (synchronize): the client sends a SYN packet to the server, saying "I want to open a connection" and telling it the starting sequence number it will use.
- **SYN-ACK** (synchronize-acknowledge): the server answers with its own SYN and an ACK, meaning "I got your request, and here is my starting sequence number."
- **ACK** (acknowledge): the client acknowledges the server's SYN, and the TCP connection is open.

Only after this does the TLS handshake begin.

## TLS handshake

So we have a **client** and a **server**. First, the client sends a **Client Hello** message:

![Client Hello]({{ '/assets/images/tls-i01.webp' | relative_url }})

Yeah, it really says hello.

On the left, you can see what this "hello" message contains.
First, we have the TLS version(s) that the client supports. Keep in mind that it is always the **server** that decides which TLS version will be used.
Then we have the cipher suites. TLS 1.3 only supports 5 cipher suites, such as **TLS_AES_128_GCM_SHA256**.
The client also generates a random string of 32 bytes called the **client random**, which will be used later in the handshake.
And the key share, which is basically a list of public keys (one for each key exchange method, for example x25519) that the server might find suitable.

![Server Hello]({{ '/assets/images/tls-i02.webp' | relative_url }})

The server, like a gentleman, also sends back a **Server Hello** message.

- The TLS version the server has chosen
- The selected cipher suite
- A public key for the key exchange
- A _server random_, another 32 random bytes

Then the server sends its **certificate**, which the client uses to authenticate the server through the **certificate authority**.
Based on this information, both the server and the client can calculate the session key.

The server calculates it from:

- the client's public key
- the server's private key
- a hash of the previous hello messages

Then the client calculates it from:

- the server's public key
- the client's private key
- a hash of the previous hello messages

This is because of the **Diffie-Hellman key exchange**. Combining your own private key with the other side's public key gives both sides the **same** shared secret, without ever sending it over the network. [Diffie-Hellman](https://en.wikipedia.org/wiki/Diffie%E2%80%93Hellman_key_exchange)

Because both sides can calculate the keys right after the hello messages, everything after the Server Hello is already encrypted.
After they have calculated the session key, which is symmetric, they both send a **Finished** message. The server sends its Finished first. This contains a hash of all the previous handshake messages, which proves that nobody tampered with the handshake. The server and the client should both land on the **same** session key.

After the handshake has finished successfully, the client can send its first GET or whatever request it wants, and it will be encrypted. There is no way for a middleman to know what these keys are (as of 2026-10-11 :)).

![Encrypted request]({{ '/assets/images/tls-i03.webp' | relative_url }})

## Error

If there is a problem with the hello message, then the server will send a hello retry message to try to negotiate a new connection with the client. If they can't find a common ground and don't love each other, the server is forced to abort the connection.

## Sources
- <https://tls12.xargs.org/>
- <https://www.cloudflare.com/learning/ssl/what-happens-in-a-tls-handshake/>
- <https://tls13.xargs.org/#server-handshake-finished>
- <https://en.wikipedia.org/wiki/Diffie%E2%80%93Hellman_key_exchange>
- <https://www.youtube.com/watch?v=yPdJVvSyMqk&t>
- <https://www.youtube.com/watch?v=86cQJ0MMses>
