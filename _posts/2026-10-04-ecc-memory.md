---
layout: post
title: "Error Correcting Code Memory"
---

## ECC
On desktop PCs we use standard **RAM**, and it is perfectly enough for us. But in servers, which can be mission critical, **ECC** is basically the standard.

Why do we need it? Well, electricity is a tricky thing. There is something called **electrical noise**, which can interfere with the **memory cells** that store our bits. It can cause a **0** to flip to a **1**, for example. This is called a **bit flip**. Bit flips can also be caused by **voltage spikes**, **cosmic rays** (high-energy particles hitting the chip), and so on.

## 2D parity (the idea behind Hamming code)
This scheme is **SEC-DED**. We will come back to these words later.

![2D parity grid with row parity]({{ '/assets/images/s09-i01.webp' | relative_url }})

Take a look at this picture.

The idea here is to look at each **row** first. We count how many 1s there are in each byte (8 bits).
For example, the first row has **4** 1s, so the 'P' bit, which we call the parity bit, will be 0, because **4** is **even**. Now take a look at the third row. There are **5** 1s, which is **odd**, so the parity bit will be 1, which brings the count up to **6**.

But to pinpoint the exact bit, we also need to count the **columns**.

![2D parity grid with column parity]({{ '/assets/images/s09-i02.webp' | relative_url }})

Now let's look at the second row, for example.

In the second row there are **3** 1s, which is **odd**, so the parity bit will be 1, which brings the count up to 4 (even). You get the point.

Now, SEC (not security in this case :)) stands for Single Error Correction, and DED stands for Double Error Detection.
This grid layout is called **2D parity**. It can correct one flipped bit in the whole block and detect two. Modern ECC doesn't use this exact layout anymore, but it uses the same idea: parity bits that each cover a group of data bits. That is what a real **Hamming code** does, just in a smarter way that needs fewer extra bits. In practice, most errors are single-bit errors, so dealing with 2 or more errors at the same time is much less common.

## Let's corrupt a bit somewhere

![Grid with one flipped bit]({{ '/assets/images/s09-i03.webp' | relative_url }})

Let's say that in row 5, column 8, one of our bits changed because of a voltage spike.

To detect this, we count the 1s in **row 5** again. We will see that there are now **5** 1s instead of 4. Of course, we didn't know there should be 4, but because of the parity bit, we know something is wrong in row 5. We also check the columns: by recounting each column's parity, we see that **column 8** now has 5 1s too, so its parity doesn't match either.

## Change it back!

![Locating and fixing the flipped bit]({{ '/assets/images/s09-i04.webp' | relative_url }})

We can easily locate the wrong bit and **flip it back**. It's basically a coordinate grid.

We want to flip the bit in **row 5, column 8**. THAT'S IT!!
I'm sure many of you have played Torpedo (Battleship). It's very similar :D.

## What enforces this principle?
This is not software. We need a CPU and a motherboard that support ECC, plus ECC memory modules. The work is done by the **memory controller**, which sits inside the **CPU** on modern systems. It calculates the check bits when writing, verifies them when reading, corrects an error if there is one, and also alerts us if there are a lot of errors, because that usually means something is wrong with our **memory**.

Server and workstation CPUs like **AMD EPYC, AMD Threadripper, and Intel Xeon** support it officially. Many desktop **AMD Ryzen** CPUs support it too (with unbuffered ECC memory), but only if the motherboard supports it as well, so always check the motherboard specs.

## Sources
- <https://www.youtube.com/watch?v=qyxbKGVY-7o>
- <https://www.youtube.com/watch?v=5sskbSvha9M>
- <https://www.youtube.com/watch?v=X8jsijhllIA>
- <https://en.wikipedia.org/wiki/ECC_memory>
