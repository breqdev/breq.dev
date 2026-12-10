---
title: Building a CHVRCHES keyboard
description: How I made a replica of the keyboard from the "How Not to Drown" music video
tags: [music, keyboard]
image: keyboard.png
---

Ever since I saw the music video for the CHVRCHES song "How Not to Drown," I knew I wanted to build the keyboard from it. Today, that dream finally came true!

![](./keyboard.png)

If you aren't familiar with the song and its music video, the rest of this post probably won't make much sense to you. But just look how cool it looks (keyboard shown at 2:02):

<iframe src="https://www.youtube.com/embed/7U_LhzgwJ4U?start=122"" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" class="w-full aspect-video rounded-2xl overflow-clip"></iframe>

<br />

## Zener Symbols

The symbols are from [Zener cards](https://en.wikipedia.org/wiki/Zener_cards), which were cards used to conduct experiments for extra-sensory perception in the 1930s. There are five symbols, and the star appears twice in the keyboard in the music video.

![](<./Zener_cards_(color).svg>)

<div class="caption">

Zener card symbols, from [Wikimedia Commons](<https://commons.wikimedia.org/wiki/File:Zener_cards_(color).svg>).

</div>

## Keyboard Design

The music video never shows the right half of the keyboard, so we can't know if there are actually symbols present on that half. I interpreted that the pattern getting less frequent from the left to the right side of the keyboard meant that the right side did not have any additional symbols on it. I was unsure of this going into the project, but I really like the resulting asymmetrical look!

I spent a long time researching keyboard models to find one that matched the provided layout (like a 75%, but with no gaps between sections). Eventually, I found the [Keychron K2](https://www.keychron.com/products/keychron-k2-wireless-mechanical-keyboard) which had the correct layout. When I mentioned this to my girlfriend [Ava](https://avasilver.dev/) and complained about them being out of stock, she said that she thought she had one in her closet somewhere -- and amazingly, she did! I love when there's an easy answer to my procurement problems.

## Keycaps

While I did find some Zener symbol keycaps on the [Adafruit shop](https://www.adafruit.com/product/5104), all of them have an R4 profile (typical for keys in the "number row" and above). To get the correct look, I needed to use an R1x2.25 keycap for the "wave" symbol (to get the right width for the shift key), an R1 keycap for the first star, R2 keycaps for the circle, plus, and square, and an R3 keycap for the second star.

![](./plan.png)

I ultimately decided to custom-order the needed keycaps. I found one website, [Max Keyboard](https://maxkeyboard.com/custom-backlight-compatible-keycap-for-backlit-keyboard.html), that would make custom backlit keycaps for \$10 each. Adding in a set of blank keycaps for the other keys, the total project cost ended up at \$99 including shipping.

I was worried a bit about if the keycaps would be manufactured correctly, so I included a link to the YouTube video in the order notes as a reference. After a week went by, I was getting nervous, since I hadn't heard anything from them. Thankfully, when the package arrived, all of the symbols were exactly as I had envisioned them!

![](./custom_keycaps.jpg)

Funnily enough, I think they didn't quite understand what I was going for with the shift key, because they also sent me a version with the symbol scaled up and rotated 90 degrees:

![](./rotated_shift.jpg)

Admittedly, it is a cool pattern. If any readers of this blog want it for their own keyboard, let me know.

## Assembly

![](./assembly.jpg)

Almost all of the keycaps fit perfectly on the first try! Unfortunately, the set of blank keycaps I ordered had a right shift key that was slightly too wide. I ended up stealing one from one of Ava's old keycap sets -- the color matches well, but it has "shift" as transparent text. I think it's fine, as it doesn't have to match the other shift key since that one has a symbol on it.

Ava had linear switches on the board (Gateron Yellows I believe?) -- I think I would prefer tactile ones, so I might switch those out at some point.

## Results

![](./assembled.jpg)

This was my first time doing anything with a mechanical keyboard! I have been loosely aware of the "mechanical keyboard world" for many years but have never dabbled in it myself. Putting this together was a lot of fun, and I'm really happy with the way it came together.

I'm writing this post on the same day that I assembled the keyboard, and so far, I intend to daily-drive it at home, replacing my Logitech MX Keys. It's definitely a different feel compared to the low-travel keyboards I'm used to. It's also my first time using a keyboard without the letters, and it feels a lot like riding a bike without training wheels for the first time -- as long as I'm looking at the screen and not the keyboard, everything's great, but the moment my eyes drift down to what my hands are doing my typing turns into a clumsy mess. I'm sure practice will make this a lot better.

![](./monkeytype.png)

<div class="caption">

My first run trying [Monkeytype](https://monkeytype.com/) on the new board!

</div>

The keyboard already feels right at home on my desk. Although I picked the layout based on the music video, it ended up being perfect for fitting on my desk -- I'm very glad to lose the numpad I never used and regain some desktop space.
