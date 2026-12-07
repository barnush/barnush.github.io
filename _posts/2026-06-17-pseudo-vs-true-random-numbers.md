---
layout: post
title: "Pseudo vs True Random Numbers"
---

Please be aware, that I suffered some data loss so pictures are not available.

## Park Miller formula
This is an old one but still a standard. Look at this like the MD5 hash. Old ones, we do not really use them nowadays, but they laid out the foundations.

```text
Formula: (16807 * current number) mod 2147483647
```

We use **2147483647** because the modulus has to be **prime** for the math to even allow a full period multiplicative generator. When you work modulo a prime number, the set of nonzero remainders forms a cyclic group, meaning there exists a special set of multipliers (primitive roots) that will cycle through every single nonzero value before repeating. If the modulus were not prime, that guarantee falls apart and you tend to get much shorter cycles or repeated patterns far sooner. Also, this is the biggest prime number that fits in **32 bits**.

**16807** just turned out to be the most scattered and fair pattern, and it also happened to be the fifth power of 7.

This algorithm is pretty straightforward. We will need to pick a seed first. This can be any number. I picked **3** for ease of demonstration. So let **seed = 3**.

Now multiply **16807** by **3**. We get **50421**, and since that is already smaller than 2147483647, no reduction is needed.

Then go on. We multiply **16807** by **50421**. We get **847,425,747**, again smaller than the modulus, so it stays as is.

Then for X3, **16807 × 847425747** = **14,242,684,529,829**. This time it is bigger than the modulus, so divide it by **2,147,483,647**, which fits **6632** times, using up **14,242,111,546,904**, leaving a remainder of **572,982,925**. **X3 = 572982925**

## Lets predict this with the computer using Ruby as the programming language (doesn't matter in this case)
This is the generator:

```ruby
seed = 3
m = 2_147_483_647 # 2^31 - 1
a = 16_807
current = seed
2.times do
        current = (a * current) % m
        puts current
end
```

Ruby is pretty understandable even for non-coders.

So we will calculate this 2 times, getting a result of:

```text
50421
847425747
```

Just as we calculated for **x1** and **x2**.

Now let's write a prediction script to calculate x3, which we already calculated by hand in the **first section**.

```ruby
last_known = 847425747
m = 2_147_483_647
a = 16_807
current = last_known
5.times do
        current = (a * current) % m
        puts current
end
```

We insert the **last known** ""random"" number the previous script generated for us based on the formula. We know everything else. Then we iterate through this formula 5 times, getting the results of:

```text
572982925
807347327
1284843143
1410633816
303082632
```

We can see the number **572982925**, which aligns with the number we calculated earlier for x3. The next numbers will be **x4**, **x5**, and so on. So if we run the generator script again with more iterations, we will see these numbers the prediction script calculated for us.

## Python and modern standards
Many of us use Python for this stuff. We would need to import the **random module** for this. This default Python module uses the Mersenne Twister algorithm, specifically the variant called MT19937. This stores an array of 624 numbers. And if we do not set a seed (I believe there is a function called **setseed()** for this), then Python calls the **OS kernel**. Our kernel has a module which collects randomness from **physical noise**. This noise can be your mouse movement, the microseconds from a key press, electronic noise, etc. These are pretty **unguessable**.

In order to crack the Mersenne Twister algorithm, the rookie way is to brute-force the seed. C'mon. The more professional way is to just get the algorithm to generate you **624 outputs** while it is running. Then you can mathematically **reverse** the tempering on each one and then **rebuild** the original 624 numbers, so you basically **get the seed**. From there, you can guess **every next** number the program will generate.

## True random numbers
For these, we use **physically unguessable** movements, events, etc. For instance, Cloudflare uses a wall of lava lamps to generate their hash. The lava lamps have unpredictable movements inside, and a camera watches them and then calculates the numbers. You can also go in and see them, and stand in front of them, contributing to the **randomness** of these **lava lamps**.

This is the same with **mouse movement**, **electronic noise** from heat in the current, etc.

## Sources
- <https://en.wikipedia.org/wiki/AI_bubble>
- <https://www.youtube.com/watch?v=IhWkBmFWU64&t=1775s>
- <https://www.youtube.com/watch?v=-qbylbEek-M>
- <https://www.youtube.com/watch?v=zv5EFLq7KXo>
