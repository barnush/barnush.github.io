---
layout: post
title: "Representing Negative Numbers in Binary"
---

Hello guys & gals, it's barnus. After some vacations it is time to get back to learning about interesting stuff. We will take a look at how we represent negative numbers in binary and how we do math with them.

## Signal bit
If I'm not wrong this was the first solution for this kind of problem, but it has some problems, although it is pretty easy. Simply, we take the **first bit** and if it is a **1**, then we have a negative number, but if it is a **0**, we have a positive number. Problem solved easily, right? **No, not really**.

![Signal bit representation]({{ '/assets/images/s06-i01.webp' | relative_url }})

As you can see, we have some strange things going on here. First, we have a **negative zero -0**, which would go into a fight with math. Secondly, let's try to do math with it. Let's **subtract 2 from 2**, which should be 0 **according to my math**. Now if we perform this subtraction in binary, we get 1100, which is -4 in binary. Nice try, go next.

```text
 0010
-1010
-------
 1100 → -4
```

## One’s Complement
We approach this problem by simply **inverting each bit**, so for example:

```text
1010 – becomes - 0101
```

So let's look at my beautiful drawing:

![One's complement representation]({{ '/assets/images/s06-i02.webp' | relative_url }})

We still have this kind of **signal bit behaviour**, even after we flipped the bits, there is still a -0. BUT, now let's try math with this one too. Do the same as before.

```text
 0010
-1101
-------
 1111 → -0
```

Almost perfect, we are getting **close!** Let's try with something else:

```text
 2
+(-1)
-------
 1

 0010
-1110
-------
1|0000 → 0
```

Again, **pretty close**. Now, if you see the pattern, we always have to **add 1** to the result to get the final correct result. So we made some progress. With these also comes more complex ALUs to manufacture, which is the case with signal bit too.

## Two’s Complement
After progress was made in this field, there were some bright minds, like **John von Neumann** (I'm a proud Hungarian, btw), who came up with two's complement. Again, we still have this signal bit behaviour, but way smarter.

![Two's complement representation]({{ '/assets/images/s06-i03.webp' | relative_url }})

As you can see, we got **rid of** the negative zero, instead we have **-8**, which does the math perfectly, if we take **-8, 4, 2, 1,** then we realise that all numbers can be calculated easily. For example **(-8)+4+2 = -2**.
Also, if we do some math again:

```text
3
+(-2)
------
1

 0011
-1110
-------
10001 → ignoring the carry bit leaves us with 0001, which is → 1. Finally.
```

As a downside, converting is a **bit tricky**. First, we have to invert the bits, like we would do in the one's complement. Then we need to add 1 to it, and then we get the final result.

I hope you guys can now represent and understand negative numbers in binary. :)
