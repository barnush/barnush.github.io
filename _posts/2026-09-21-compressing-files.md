---
layout: post
title: "Compressing Files"
---

## Lossless vs Lossy algorithms
I'm sure we've seen images that were sent over the internet, especially over messenger that didn't look as good as it was on the phone. Well, welcome to **lossy algorithms.** One of the most used algorithms for things like pictures is **.jpeg**.

![Lossy compression]({{ '/assets/images/s07-i01.webp' | relative_url }})

Source: [Cyberhoot](https://cyberhoot.com/wp-content/uploads/2022/03/video-compression-1000x700.jpeg)

On the other hand we have lossless algorithms we use for files 99% of the time. For example if you have a code you want to send over the internet, you would like to choose a lossless algorithm preferably such as **gzip known as .gz** [GNU gzip](https://www.gnu.org/software/gzip/) combined with tar if we talk about folders. gzip cannot compress a folder, so we have **tar** for that, that's why you see **.tar.gz**. We will look at how the gzip compression algorithm works, because that's one of the most used ones, and it is a beautiful GNU project also. I would also recommend looking at the **7z** compression algorithm.

![tar and gzip]({{ '/assets/images/s07-i02.webp' | relative_url }})

Source: [Wikipedia](https://upload.wikimedia.org/wikipedia/commons/4/42/Targzip.svg?utm_source=en.wikipedia.org&utm_campaign=index&utm_content=original)

Speaking at a high level, a lossy algorithm basically **removes data** from the file. For example if we have an image with sky in it, there is a lot of blue. JPEG will take snippets of the sky and instead of leaving it as 1000 different blue colors, it will choose a **similar blue color** and apply that to **multiple pixels** and so on. A lossless algorithm uses repeated patterns in a file and tries to **"describe"** it as **efficiently** as possible.

## The gzip algorithm
It was released in 1992 by the GNU Project. The original authors were Jean-Loup Gailly and Mark Adler.
As with almost everything by GNU it was written in C.

It uses the DEFLATE algorithm to compress files, which uses a combination of LZ77 and Huffman coding. It is important that gzip is also a **file format** and a **file compression tool** also. The file format has a 10-byte header, the DEFLATE compressed data and an 8-byte trailer.

Let's take a look at my file (note):

![My note]({{ '/assets/images/s07-i03.webp' | relative_url }})

We have a table, where we write out what the most sold phone brand was.

You might say, oh okay so compress it with let's say S=Samsung, A=Apple....

![Brands replaced with letters]({{ '/assets/images/s07-i04.webp' | relative_url }})

Not a bad idea, but this way only we know what these letters mean, so we would use some describing like this:

![Letters with descriptions]({{ '/assets/images/s07-i05.webp' | relative_url }})

We are getting closer, instead let us try the Huffman encoding and binary tree.

What we will do is to count how many times each word occurs and put them into the binary tree, you will see why we need it and why it is a beautiful, yet simple idea.

![Binary tree]({{ '/assets/images/s07-i06.webp' | relative_url }})

I know, I know, Mona Lisa might be better.

Anyway, let's say we want to represent and compress Apple. Take a look at the binary tree. Every time we will have **2 choices**, **0** or **1**. So represent Apple -> **0**, easy.
Now represent Xiaomi. We go down to the left to Apple which is **0**, then also down to the left which is also **0**. So Xiaomi -> **00**. Let's take a look at Google. We go down to the right to Samsung -> **1**, then we go down again now to the left -> **0**, so Google becomes -> **10**. Samsung -> **1**.

Now why this matters is that we have words that occur often in a file, with this binary tree we can represent these words with just a 0 or 1... and the least occurring words with **more bytes** 10, 01, 10011001, 100101010101101010101 .... We don't care because they are occurring less often or maybe once in our file, whereas we represent more usual words in **much fewer bytes**.

So now if we apply this to my note:

![Compressed note]({{ '/assets/images/s07-i07.webp' | relative_url }})

We could do this also with the months etc. Just so you understand. This looks much lighter than the previous ones, right? It is.

**Now you can compress files!!!**

## Decompressing
Huffman decodes this by simply traversing the binary tree. It begins at the root node (the top) and for every **0 bit it moves left**, for every **1 bit it moves right**. After this it gets passed to the LZ77 algorithm.

## What about the LZ77 algorithm?
Well, it just takes the input, it identifies repeated sequences and it will replace them with [length, distance] pairs like coordinates or it just passess through unique data in bytes. So Huffman takes this stream and applies the binary tree to it. Then at decompression first Huffman decodes it, then it goes through the LZ77 "back-references".

[LZ77](https://learn.microsoft.com/en-us/openspecs/windows_protocols/ms-wusp/fb98aa28-5cd7-407f-8869-a6cef1ff1ccb)

## Sources
- [Gzip (Wikipedia)](https://en.wikipedia.org/wiki/Gzip)
- [File compression (HowStuffWorks)](https://computer.howstuffworks.com/file-compression.htm)
