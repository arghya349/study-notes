---
summary: The map before the journey. What a backend is, why we start with Node.js but aim much further, and how every part of this course — from JavaScript to system design — fits into one picture.
---

# The Journey Ahead

This course teaches you to build the part of software that nobody sees and everybody depends on: the backend. It begins with Node.js, a way of running JavaScript on a server, and steadily widens into the whole discipline of backend engineering — data, security, architecture, deployment and scale. Before any of that, this chapter draws the map: what we are going to build, why each part exists, and how the parts fit together.

<figure class="sketch">
<svg viewBox="0 0 460 262" role="img" aria-label="Before the first step, we unfold the map: where we start, where we’re going, and why each stop is on the way.">
<g class="washes">
<circle class="w-yellow" cx="392" cy="54" r="17"/><path class="w-green" d="M0 176Q110 128 230 162T460 146V262H0Z"/><path class="w-green" d="M0 206Q140 176 270 200T460 188V262H0Z"/><path d="M300 262C300 236 318 214 322 196S332 168 346 152" style="fill:none;stroke:rgba(194,146,74,.32);stroke-width:18;stroke-linecap:round"/><path class="w-paper" d="M354 150 L357 116 L365 116 L368 150 Z"/><rect class="w-red" x="355" y="128" width="12" height="6"/><rect class="w-yellow" x="357" y="108" width="8" height="8" rx="1"/><path class="w-paper" d="M96 128 L166 128 L176 137 L166 146 L96 146 Z"/><path class="w-paper" d="M96 152 L34 152 L24 161 L34 170 L96 170 Z"/><path class="w-paper" d="M96 176 L166 176 L176 185 L166 194 L96 194 Z"/><path class="w-paper" d="M96 200 L34 200 L24 209 L34 218 L96 218 Z"/><path class="w-yellow" d="M84.8 109.2Q87.3 99.3 97.2 99.9Q107.2 100.6 107.8 109.2Q105.9 116.7 96 116.7Q87.3 116.7 84.8 109.2Z"/><path class="w-orange" d="M92.3 106.8Q94.8 94.4 103.4 96.8Q97.2 101.8 98.5 110.5Q94.8 109.2 92.3 106.8Z"/><path class="w-orange" d="M85.5 108L76.8 102.4L78 112.3Z"/><path class="w-blue" d="M223.9 190.7 Q236 183.7 248.1 190.7 L254.7 225.6 Q236 230.6 217.3 225.6 Z"/><rect class="w-red" x="225.1" y="187.7" width="21.8" height="5" rx="2"/><rect class="w-paper" x="244" y="186" width="52" height="38" rx="2"/>
</g>
<g class="ink">
<circle cx="392" cy="54" r="15"/><path class="thin" d="M413 54L418 54M406.8 68.8L410.4 72.4M392 75L392 80M377.2 68.8L373.6 72.4M371 54L366 54M377.2 39.2L373.6 35.6M392 33L392 28M406.8 39.2L410.4 35.6"/><path class="thin" d="M280 44q6 -6 11 0q5 -6 11 0M310 56q5 -5 9 0q4 -5 9 0"/><path class="thin" d="M60 60q-2.2 -12.1 11 -12.1q4.4 -11 17.6 -6.6q11 -3.3 14.3 7.7q11 1.1 7.7 11Z"/><path class="thin" d="M0 176Q110 128 230 162T460 146"/><path class="thin" d="M0 206Q140 176 270 200T460 188"/><path class="dash" d="M300 262C300 236 318 214 322 196S332 168 346 152"/><path d="M354 150 L357 116 L365 116 L368 150 Z"/><rect x="356" y="108" width="10" height="8" rx="1"/><path class="thin" d="M352 104l-12-5M370 104l12-5"/><path class="thick" d="M96 232V120"/><path d="M96 128 L166 128 L176 137 L166 146 L96 146 Z"/><path d="M96 152 L34 152 L24 161 L34 170 L96 170 Z"/><path d="M96 176 L166 176 L176 185 L166 194 L96 194 Z"/><path d="M96 200 L34 200 L24 209 L34 218 L96 218 Z"/><path d="M84.8 109.2Q87.3 99.3 97.2 99.9Q107.2 100.6 107.8 109.2Q105.9 116.7 96 116.7Q87.3 116.7 84.8 109.2Z"/><path d="M92.3 106.8Q94.8 94.4 103.4 96.8Q97.2 101.8 98.5 110.5Q94.8 109.2 92.3 106.8Z"/><path d="M85.5 108L76.8 102.4L78 112.3Z"/><path d="M107.8 106.1L112.7 108L107.8 109.9"/><circle class="solid" cx="102.8" cy="105.5" r="1"/><path class="thin" d="M94.1 116.7v3.7M99.1 116.7v3.7"/><circle cx="236" cy="177.4" r="9.4"/><path d="M223.9 190.7 Q236 183.7 248.1 190.7 L254.7 225.6 Q236 230.6 217.3 225.6 Z"/><path d="M230 227.6V240M242 227.6V240M230 240h5M242 240h5"/><circle class="solid" cx="239.9" cy="176.2" r="1.3"/><path class="thin" d="M244.9 177.9q2.6 1.6 0 3.4"/><path class="thin" d="M225.7 188.7Q236 192.7 246.3 188.7"/><path d="M246.9 195.7Q258.7 201.7 267.8 196.7"/><circle cx="267.8" cy="196.7" r="2.6"/><rect x="244" y="186" width="52" height="38" rx="2"/><path class="thin" d="M261 186V224M278 186V224"/><path class="dash" d="M250 216Q262 200 270 206T290 194"/><path class="thin" d="M286 191l6 6M292 191l-6 6"/><path class="thin" d="M0 240H460"/>
</g>
<text class="t-hand" x="132" y="141.5" text-anchor="middle" style="font-size:12.5px;">JavaScript</text><text class="t-hand" x="60" y="165.5" text-anchor="middle" style="font-size:12.5px;">Node.js</text><text class="t-hand" x="132" y="189.5" text-anchor="middle" style="font-size:12.5px;">databases</text><text class="t-hand" x="60" y="213.5" text-anchor="middle" style="font-size:12.5px;">Docker</text>

</svg>
<figcaption>Before the first step, we unfold the map: where we start, where we’re going, and why each stop is on the way.</figcaption>
</figure>

## Behind a single tap

Open a shopping app and log in. You type an email address and a password, tap a button, and a moment later your account appears. It feels like a single action. It isn’t.

Your password doesn’t live inside the button, or even inside your phone. When you tap, the app packs your email and password into a message and sends it across the internet to another computer. That computer runs a program which reads the message, looks up the account that matches your email, checks the password, and — if everything is right — creates some proof that you are now logged in. It sends that answer back. Only then does your screen change.

Several separate pieces cooperated in that moment:

- **the app** you were touching, running on your phone;
- **the network**, which carried the message there and back;
- **a computer** somewhere else, waiting for messages like yours;
- **the software** on that computer, which decided what to do;
- **a database**, where your account was stored;
- **the rules** that decided whether you were allowed in.

That hidden machinery is what this course is about.

## What backend engineering is

Software that people use is usually split into two halves. The **frontend** is the part you see and touch: the screens, buttons and forms in your browser or on your phone. The **backend** is everything that runs out of sight, on other computers, to make those screens work: it receives messages, makes decisions, stores and fetches information, enforces the rules, and talks to other systems.

The two halves meet through a simple pattern you will see everywhere in this course. The device you use is the **client**: it asks. The computer that answers is the **server**. Every exchange has the same shape:

1. the client sends a **request** — “log me in”, “show me my orders”;
2. the server receives it and works out what it means;
3. the server may consult a **database** or other services;
4. the server sends back a **response**;
5. the client shows you the result.

> [!DEFINITION] Backend
> The software that runs on servers to receive requests, apply an application’s rules, manage its data and send back responses.

A backend, then, is not a folder of code files. It is a *system*: a set of cooperating parts that receives information, makes decisions, keeps data safe and communicates with the world. Learning to build one means learning how each part works and, just as importantly, how the parts work together.

## The tool and the craft

On the surface this is a Node.js course, and Node.js really is the technology we use from start to finish. But there is an important difference between learning a technology and learning to build software with it.

<figure class="sketch is-wide">
<svg viewBox="0 0 490 252" role="img" aria-label="Knowing how to swing a hammer isn’t the same as knowing how to build a house.">
<g class="washes">
<g transform="rotate(-20 100 150)"><rect class="w-ochre" x="94" y="96" width="12" height="112" rx="5"/><rect class="w-grey" x="64" y="80" width="72" height="24" rx="4"/></g><path class="w-red" d="M214 112 L306 52 L398 112 Z"/><rect class="w-paper" x="226" y="112" width="160" height="92"/><rect class="w-grey" x="214" y="204" width="184" height="14" rx="2"/><rect class="w-sky" x="240" y="124" width="26" height="22" rx="1"/><circle class="w-yellow" cx="340" cy="135" r="6"/><rect class="w-ochre" x="346" y="170" width="26" height="34" rx="1"/>
</g>
<g class="ink">
<g transform="rotate(-20 100 150)"><rect x="94" y="96" width="12" height="112" rx="5"/><rect x="64" y="80" width="72" height="24" rx="4"/><path d="M64 86q-14-4-20-18M64 98q-16 0-24-10"/><path class="thin" d="M98 196h4M98 186h4M98 176h4"/></g><path d="M40 216H170"/><path d="M214 112 L306 52 L398 112 Z"/><path class="thin" d="M240 98l10-7M262 84l10-7M346 82l10 7M368 96l10 7"/><rect x="366" y="64" width="14" height="30" rx="1"/><rect x="226" y="112" width="160" height="92"/><path d="M226 160H386"/><rect x="214" y="204" width="184" height="14" rx="2"/><path class="thin" d="M232 204v14M262 204v14M292 204v14M322 204v14M352 204v14M382 204v14"/><rect x="240" y="124" width="26" height="22" rx="1"/><path class="thin" d="M253 124v22M240 135h26"/><path class="c-yellow" d="M374 112V118H340V129"/><circle cx="340" cy="135" r="6"/><path class="c-blue thick" d="M234 204V178H262V186"/><path d="M252 188h22q0 10-11 10q-11 0-11-10z"/><rect x="346" y="170" width="26" height="34" rx="1"/><circle class="solid" cx="366" cy="188" r="1.6"/><path class="thin" d="M300 160v44M300 176h20M310 176v28"/><path class="thin" d="M382 96L404 90"/><path class="thin" d="M378 118L404 118"/><path class="thin" d="M374 188L404 188"/><path class="thin" d="M398 212L404 212"/><path class="thin" d="M232 186L208 186"/>
</g>
<text class="t-hand" x="104" y="242" text-anchor="middle" style="font-size:16px;">the tool</text><text class="t-hand" x="408" y="92" text-anchor="start" style="font-size:15px;">roof</text><text class="t-hand" x="408" y="122" text-anchor="start" style="font-size:15px;">wiring</text><text class="t-hand" x="408" y="192" text-anchor="start" style="font-size:15px;">door</text><text class="t-hand" x="408" y="216" text-anchor="start" style="font-size:15px;">foundation</text><text class="t-hand" x="204" y="190" text-anchor="end" style="font-size:15px;">pipes</text><text class="t-hand" x="306" y="244" text-anchor="middle" style="font-size:16px;">the house</text>

</svg>
<figcaption>Knowing how to swing a hammer isn’t the same as knowing how to build a house.</figcaption>
</figure>

Someone can teach you how to use a hammer: how to hold it, strike a nail, pull one out, choose between different hammers. That knowledge is real and useful. It still doesn’t tell you how to build a house. A house needs foundations, a frame, plumbing, wiring, doors, windows, the right materials, attention to safety — and an understanding of how all of those depend on one another.

Software has the same two layers, and this course teaches both:

- **Learning Node.js** means understanding the tool itself: how it runs your code, its built-in modules, the filesystem, events, its HTTP capabilities, and its execution model.
- **Learning software engineering** means learning to build with it: designing applications, managing data, structuring code, securing systems, testing, deploying, scaling, and maintaining software as it grows.

The first layer gives us tools. The second teaches us to construct something meaningful with them. As the course goes on, the balance shifts steadily from the first towards the second.

> [!REMEMBER] The central idea
> Node.js is the starting point. The real subject is learning to build software systems.

## The map of the course

Here is the whole course drawn as one journey. Each stop is a group of related topics, and each depends on the ones before it. Tap a pin to see what it contains; the link on each card jumps to the part of this chapter that introduces it.

<figure class="sketch explore is-tall" data-hint="Tap a numbered pin, or a stop above, to see what happens there.">
<svg viewBox="0 0 420 1100">
<g class="washes">
<path class="w-sky" d="M176 940C250 906 336 912 420 902V1100H0V1070C60 1060 120 1074 176 1060Z"/><path d="M214 26 C212.7 36.7 209.7 66.3 206 90 C202.3 113.7 190.3 143.7 192 168 C193.7 192.3 209.3 214.7 216 236 C222.7 257.3 235 273.3 232 296 C229 318.7 205 348.3 198 372 C191 395.7 185.3 416.7 190 438 C194.7 459.3 219 479.7 226 500 C233 520.3 236.7 539.7 232 560 C227.3 580.3 205 601.3 198 622 C191 642.7 186 663.7 190 684 C194 704.3 215 723.7 222 744 C229 764.3 235 786 232 806 C229 826 205 847 204 864 C203 881 216.3 898 226 908 C235.7 918 256 921.3 262 924" style="fill:none;stroke:rgba(194,146,74,.28);stroke-width:22;stroke-linecap:round"/><path class="w-red" d="M232 14 L252 20 L232 26 Z"/><path class="w-yellow" d="M181 35Q183 27 191 27.5Q199 28 199.5 35Q198 41 190 41Q183 41 181 35Z"/><path class="w-orange" d="M187 33Q189 23 196 25Q191 29 192 36Q189 35 187 33Z"/><path class="w-orange" d="M181.5 34L174.5 29.5L175.5 37.5Z"/><circle class="w-yellow" cx="364" cy="52" r="15"/><circle class="w-green" cx="34" cy="241.2" r="12"/><circle class="w-green" cx="388" cy="129.2" r="12"/><circle class="w-green" cx="392" cy="355.9" r="12.8"/><circle class="w-green" cx="30" cy="480.5" r="11.2"/><circle class="w-green" cx="394" cy="589.2" r="12"/><circle class="w-green" cx="34" cy="697.2" r="12"/><circle class="w-green" cx="390" cy="812.5" r="11.2"/><circle class="w-green" cx="60" cy="238.4" r="9"/><rect class="w-ochre" x="59" y="96" width="92" height="54"/><path class="w-red" d="M51 98 L105 60 L159 98 Z"/><rect class="w-paper" x="96" y="46" width="18" height="16"/><rect class="w-slate" x="155" y="120" width="26" height="18" rx="2"/><rect class="w-grey" x="273" y="212" width="84" height="50"/><path class="w-grey" d="M273 212l14 -14v14l14 -14v14l14 -14v14l14 -14v14l14 -14v14l14 -14v14Z"/><rect class="w-red" x="361" y="158" width="14" height="104"/><circle class="w-orange" cx="257" cy="236" r="22"/><rect class="w-sky" x="61" y="318" width="88" height="56"/><path class="w-paper" d="M55 318 L105 296 L155 318 Z"/><path class="w-red" d="M157 374V346a7 7 0 0 1 14 0V374Z"/><rect class="w-green" x="271" y="434" width="88" height="52"/><path class="w-ochre" d="M263 436 L315 402 L367 436 Z"/><rect class="w-grey" x="293" y="448" width="44" height="38"/><rect class="w-ochre" x="61" y="540" width="88" height="46"/><path class="w-paper" d="M51 532 L105 506 L159 532 Z"/><rect class="w-grey" x="53" y="592" width="104" height="6"/><rect class="w-paper" x="65" y="540" width="8" height="46"/><rect class="w-paper" x="89" y="540" width="8" height="46"/><rect class="w-paper" x="113" y="540" width="8" height="46"/><rect class="w-paper" x="137" y="540" width="8" height="46"/><path class="w-grey" d="M265 710V630h5v6h5v-6h6v6h5v-6h5V710Z"/><path class="w-grey" d="M339 710V630h5v6h5v-6h6v6h5v-6h5V710Z"/><rect class="w-grey" x="291" y="648" width="48" height="62"/><path class="w-slate" d="M301 710V680a14 14 0 0 1 28 0V710Z"/><path class="w-red" d="M277 606 L295 612 L277 618 Z"/><path class="w-blue" d="M374.3 684.4 Q381 677.4 387.7 684.4 L391.4 702 Q381 707 370.6 702 Z"/><path class="w-blue" d="M375.8 673.4Q380 666.4 386.2 673.4Z"/><rect class="w-ochre" x="65" y="798" width="52" height="24"/><rect class="w-yellow" x="141" y="704" width="8" height="118"/><rect class="w-yellow" x="75" y="730" width="26" height="10"/><rect class="w-grey" x="161" y="704" width="12" height="12"/><rect class="w-grey" x="243" y="926" width="92" height="8"/><path class="w-blue" d="M333 940H413L403 958H341Z"/><rect class="w-red" x="247" y="910" width="28" height="16" rx="1.5"/><rect class="w-blue" x="277" y="910" width="28" height="16" rx="1.5"/><rect class="w-green" x="262" y="894" width="28" height="16" rx="1.5"/><rect class="w-yellow" x="345" y="924" width="28" height="16" rx="1.5"/><rect class="w-red" x="373" y="924" width="28" height="16" rx="1.5"/><rect class="w-green" x="359" y="908" width="28" height="16" rx="1.5"/><path class="w-grey" d="M65 1050Q75 1030 99 1034Q125 1024 143 1050Z"/><path class="w-paper" d="M92 1034 L97 954 L113 954 L118 1034 Z"/><path class="w-red" d="M93 1012 L94 996 L116 996 L117 1012 Z"/><path class="w-red" d="M95 982 L95.6 968 L114.4 968 L115 982 Z"/><rect class="w-yellow" x="98" y="934" width="14" height="16" rx="1"/>
</g>
<g class="ink">
<path class="thin" d="M176 940C250 906 336 912 420 902"/><path class="thin" d="M250 990q8-5 16 0t16 0M330 1030q8-5 16 0t16 0M220 1056q8-5 16 0t16 0M360 970q8-5 16 0t16 0M40 1084q8-5 16 0t16 0"/><path class="dash" d="M214 26 C212.7 36.7 209.7 66.3 206 90 C202.3 113.7 190.3 143.7 192 168 C193.7 192.3 209.3 214.7 216 236 C222.7 257.3 235 273.3 232 296 C229 318.7 205 348.3 198 372 C191 395.7 185.3 416.7 190 438 C194.7 459.3 219 479.7 226 500 C233 520.3 236.7 539.7 232 560 C227.3 580.3 205 601.3 198 622 C191 642.7 186 663.7 190 684 C194 704.3 215 723.7 222 744 C229 764.3 235 786 232 806 C229 826 205 847 204 864 C203 881 216.3 898 226 908 C235.7 918 256 921.3 262 924"/><path d="M232 40V12"/><path d="M232 14 L252 20 L232 26 Z"/><path d="M181 35Q183 27 191 27.5Q199 28 199.5 35Q198 41 190 41Q183 41 181 35Z"/><path d="M187 33Q189 23 196 25Q191 29 192 36Q189 35 187 33Z"/><path d="M181.5 34L174.5 29.5L175.5 37.5Z"/><path d="M199.5 32.5L203.5 34L199.5 35.5"/><circle class="solid" cx="195.5" cy="32" r="0.8"/><path class="thin" d="M188.5 41v3M192.5 41v3"/><circle cx="364" cy="52" r="13"/><path class="thin" d="M383 52L388 52M377.4 65.4L381 69M364 71L364 76M350.6 65.4L347 69M345 52L340 52M350.6 38.6L347 35M364 33L364 28M377.4 38.6L381 35"/><path class="thin" d="M40 66q-2 -11 10 -11q4 -10 16 -6q10 -3 13 7q10 1 7 10Z"/><path class="thin" d="M300 82q4.8 -4.8 8.8 0q4 -4.8 8.8 0M324 91.6q4 -4 7.2 0q3.2 -4 7.2 0"/><path d="M34 262V249.2M34 254l-4 -6M34 251.6l4 -5"/><path d="M22.8 244.4Q21.2 228.4 34 229.2Q47.6 230 45.2 244.4Q34 251.6 22.8 244.4Z"/><path d="M388 150V137.2M388 142l-4 -6M388 139.6l4 -5"/><path d="M376.8 132.4Q375.2 116.4 388 117.2Q401.6 118 399.2 132.4Q388 139.6 376.8 132.4Z"/><path d="M392 378V364.4M392 369.5l-4.2 -6M392 366.9l4.2 -5"/><path d="M380.1 359.3Q378.4 342.3 392 343.1Q406.4 344 403.9 359.3Q392 366.9 380.1 359.3Z"/><path d="M30 500V488M30 492.5l-3.8 -6M30 490.2l3.8 -5"/><path d="M19.5 483.5Q18 468.5 30 469.2Q42.8 470 40.5 483.5Q30 490.2 19.5 483.5Z"/><path d="M394 610V597.2M394 602l-4 -6M394 599.6l4 -5"/><path d="M382.8 592.4Q381.2 576.4 394 577.2Q407.6 578 405.2 592.4Q394 599.6 382.8 592.4Z"/><path d="M34 718V705.2M34 710l-4 -6M34 707.6l4 -5"/><path d="M22.8 700.4Q21.2 684.4 34 685.2Q47.6 686 45.2 700.4Q34 707.6 22.8 700.4Z"/><path d="M390 832V820M390 824.5l-3.8 -6M390 822.2l3.8 -5"/><path d="M379.5 815.5Q378 800.5 390 801.2Q402.8 802 400.5 815.5Q390 822.2 379.5 815.5Z"/><path d="M60 254V244.4M60 248l-3 -6M60 246.2l3 -5"/><path d="M51.6 240.8Q50.4 228.8 60 229.4Q70.2 230 68.4 240.8Q60 246.2 51.6 240.8Z"/><rect x="59" y="96" width="92" height="54"/><path d="M51 98 L105 60 L159 98 Z"/><rect x="96" y="46" width="18" height="16"/><path d="M93 46 L105 33 L117 46 Z"/><path d="M101 58q4-9 8 0z"/><path d="M96 150V130a9 9 0 0 1 18 0V150"/><rect x="67" y="106" width="18" height="15" rx="1"/><path class="thin" d="M76 106v15M67 113.5h18"/><rect x="125" y="106" width="18" height="15" rx="1"/><path class="thin" d="M134 106v15M125 113.5h18"/><rect x="155" y="120" width="26" height="18" rx="2"/><path class="thin" d="M161 138l-3 12M175 138l3 12"/><rect x="273" y="212" width="84" height="50"/><path d="M273 212l14 -14v14l14 -14v14l14 -14v14l14 -14v14l14 -14v14l14 -14v14"/><rect x="361" y="158" width="14" height="104"/><path class="thin" d="M361 172h14M361 186h14"/><circle class="thin" cx="371" cy="146" r="6"/><circle class="thin" cx="381" cy="133" r="8"/><circle class="thin" cx="397" cy="122" r="9"/><circle cx="257" cy="236" r="22"/><circle cx="257" cy="236" r="4"/><path class="thin" d="M261 236L279 236M259 239.5L268 255.1M255 239.5L246 255.1M253 236L235 236M255 232.5L246 216.9M259 232.5L268 216.9"/><path class="thick" d="M279 236H305"/><rect x="313" y="232" width="22" height="30" rx="1"/><rect class="thin" x="283" y="222" width="18" height="14" rx="1"/><rect x="61" y="318" width="88" height="56"/><path d="M55 318 L105 296 L155 318 Z"/><rect class="thin" x="83" y="322" width="44" height="10" rx="1"/><path d="M95 374V352a10 10 0 0 1 20 0V374"/><rect x="68" y="336" width="16" height="16" rx="1"/><rect x="126" y="336" width="16" height="16" rx="1"/><path d="M157 374V346a7 7 0 0 1 14 0V374Z"/><path class="thick" d="M160 350h8"/><rect x="271" y="434" width="88" height="52"/><path d="M263 436 L315 402 L367 436 Z"/><rect x="293" y="448" width="44" height="38"/><path d="M298 470H332M301 470V486M329 470V486"/><path class="thin" d="M307 452v10M303 462h8"/><path class="thin" d="M359 442h12v4"/><rect class="thin" x="361" y="446" width="20" height="13" rx="2"/><path class="thin" d="M365 453h8l2 -3"/><circle class="thin" cx="315" cy="422" r="5"/><rect x="53" y="592" width="104" height="6"/><rect x="57" y="586" width="96" height="6"/><rect x="55" y="532" width="100" height="8"/><path d="M51 532 L105 506 L159 532 Z"/><path class="thin" d="M97 524q4-3 8 0q4-3 8 0v-8q-4-3-8 0q-4-3-8 0z"/><rect x="65" y="540" width="8" height="46"/><rect x="89" y="540" width="8" height="46"/><rect x="113" y="540" width="8" height="46"/><rect x="137" y="540" width="8" height="46"/><path d="M265 710V630h5v6h5v-6h6v6h5v-6h5V710Z"/><path d="M339 710V630h5v6h5v-6h6v6h5v-6h5V710Z"/><path d="M291 648H339"/><path d="M301 710V680a14 14 0 0 1 28 0V710"/><path class="thin" d="M308 670V710M315 666V710M322 670V710M301 690h28M301 700h28"/><path d="M277 630V604"/><path d="M277 606 L295 612 L277 618 Z"/><rect class="thin" x="273" y="654" width="10" height="12" rx="1"/><rect class="thin" x="347" y="654" width="10" height="12" rx="1"/><circle cx="381" cy="675.2" r="5.2"/><path d="M374.3 684.4 Q381 677.4 387.7 684.4 L391.4 702 Q381 707 370.6 702 Z"/><path d="M377.6 704V710M384.4 704V710M377.6 710h-5M384.4 710h-5"/><circle class="solid" cx="378.8" cy="674.6" r="1.3"/><path class="thin" d="M376.1 675.7q-2.6 1.6 0 3.4"/><path d="M375.8 673.4Q380 666.4 386.2 673.4Z"/><path d="M380 673.1h-6.8"/><path d="M65 822V752M91 822V752M117 822V752M65 798H117M65 774H117M65 752H117"/><path class="thin" d="M65 798L91 774M91 774L117 752"/><rect x="141" y="704" width="8" height="118"/><path class="thin" d="M141 818l8 -9M141 809l8 -9M141 800l8 -9M141 791l8 -9M141 782l8 -9M141 773l8 -9M141 764l8 -9M141 755l8 -9M141 746l8 -9M141 737l8 -9M141 728l8 -9M141 719l8 -9M141 710l8 -9"/><path d="M55 704H173M55 710H141"/><path class="thin" d="M145 704L145 690L55 704M145 690L173 704"/><rect x="161" y="704" width="12" height="12"/><path class="thin" d="M88 710V730"/><rect x="75" y="730" width="26" height="10" rx="1"/><rect x="243" y="926" width="92" height="8"/><path d="M333 940H413L403 958H341Z"/><rect x="247" y="910" width="28" height="16" rx="1.5"/><path class="thin" d="M253 913V923"/><path class="thin" d="M260 913V923"/><path class="thin" d="M267 913V923"/><rect x="277" y="910" width="28" height="16" rx="1.5"/><path class="thin" d="M283 913V923"/><path class="thin" d="M290 913V923"/><path class="thin" d="M297 913V923"/><rect x="262" y="894" width="28" height="16" rx="1.5"/><path class="thin" d="M268 897V907"/><path class="thin" d="M275 897V907"/><path class="thin" d="M282 897V907"/><rect x="345" y="924" width="28" height="16" rx="1.5"/><path class="thin" d="M351 927V937"/><path class="thin" d="M358 927V937"/><path class="thin" d="M365 927V937"/><rect x="373" y="924" width="28" height="16" rx="1.5"/><path class="thin" d="M379 927V937"/><path class="thin" d="M386 927V937"/><path class="thin" d="M393 927V937"/><rect x="359" y="908" width="28" height="16" rx="1.5"/><path class="thin" d="M365 911V921"/><path class="thin" d="M372 911V921"/><path class="thin" d="M379 911V921"/><path class="thick" d="M307 926V860M325 926V860M301 860H399M307 874H325"/><path class="thin" d="M371 860V888"/><rect class="thin" x="365" y="888" width="12" height="6" rx="1"/><path d="M65 1050Q75 1030 99 1034Q125 1024 143 1050"/><path d="M92 1034 L97 954 L113 954 L118 1034 Z"/><path class="thin" d="M93 1012H117M94 996H116M95 982H115M95.6 968H114.4"/><rect x="93" y="950" width="24" height="4" rx="1"/><rect x="98" y="934" width="14" height="16" rx="1"/><path d="M97 934q8-12 16 0"/><path class="dash" d="M115 942l28 -8M115 944l28 4M95 942l-24 -8"/>
</g>
<text class="t-hand" x="258" y="36" text-anchor="start" style="font-size:14px;">start here</text><text class="t-code t-chalk" x="168" y="133" text-anchor="middle" style="font-size:7.5px;">ABC</text><text class="t-hand" x="105" y="168" text-anchor="middle" style="font-size:15px;">Language</text><text class="t-hand" x="315" y="280" text-anchor="middle" style="font-size:15px;">Runtime</text><text class="t-code" x="105" y="329.5" text-anchor="middle" style="font-size:7px;">POST</text><text class="t-hand" x="105" y="392" text-anchor="middle" style="font-size:15px;">Web</text><text class="t-hand" x="315" y="504" text-anchor="middle" style="font-size:15px;">Applications</text><text class="t-hand" x="105" y="616" text-anchor="middle" style="font-size:15px;">Data</text><text class="t-hand" x="315" y="728" text-anchor="middle" style="font-size:15px;">Security</text><text class="t-hand" x="105" y="840" text-anchor="middle" style="font-size:15px;">Projects</text><text class="t-hand" x="281" y="970" text-anchor="middle" style="font-size:15px;">Infrastructure</text><text class="t-hand" x="105" y="1064" text-anchor="middle" style="font-size:15px;">Systems</text>
<rect class="hit" x="39" y="922" width="132" height="148" rx="8" data-hot="systems"/><rect class="hit" x="249" y="810" width="132" height="148" rx="8" data-hot="infra"/><rect class="hit" x="39" y="698" width="132" height="148" rx="8" data-hot="projects"/><rect class="hit" x="249" y="586" width="132" height="148" rx="8" data-hot="security"/><rect class="hit" x="39" y="474" width="132" height="148" rx="8" data-hot="data"/><rect class="hit" x="249" y="362" width="132" height="148" rx="8" data-hot="apps"/><rect class="hit" x="39" y="250" width="132" height="148" rx="8" data-hot="web"/><rect class="hit" x="249" y="138" width="132" height="148" rx="8" data-hot="runtime"/><rect class="hit" x="39" y="26" width="132" height="148" rx="8" data-hot="lang"/><g class="pin" data-hot="lang" transform="translate(155 70)"><circle class="pin-ring" r="11"/><circle class="pin-dot" r="11"/><text class="pin-num" y="4.2" text-anchor="middle">1</text></g><g class="pin" data-hot="runtime" transform="translate(261 182)"><circle class="pin-ring" r="11"/><circle class="pin-dot" r="11"/><text class="pin-num" y="4.2" text-anchor="middle">2</text></g><g class="pin" data-hot="web" transform="translate(155 294)"><circle class="pin-ring" r="11"/><circle class="pin-dot" r="11"/><text class="pin-num" y="4.2" text-anchor="middle">3</text></g><g class="pin" data-hot="apps" transform="translate(261 406)"><circle class="pin-ring" r="11"/><circle class="pin-dot" r="11"/><text class="pin-num" y="4.2" text-anchor="middle">4</text></g><g class="pin" data-hot="data" transform="translate(155 518)"><circle class="pin-ring" r="11"/><circle class="pin-dot" r="11"/><text class="pin-num" y="4.2" text-anchor="middle">5</text></g><g class="pin" data-hot="security" transform="translate(261 630)"><circle class="pin-ring" r="11"/><circle class="pin-dot" r="11"/><text class="pin-num" y="4.2" text-anchor="middle">6</text></g><g class="pin" data-hot="projects" transform="translate(155 742)"><circle class="pin-ring" r="11"/><circle class="pin-dot" r="11"/><text class="pin-num" y="4.2" text-anchor="middle">7</text></g><g class="pin" data-hot="infra" transform="translate(261 854)"><circle class="pin-ring" r="11"/><circle class="pin-dot" r="11"/><text class="pin-num" y="4.2" text-anchor="middle">8</text></g><g class="pin" data-hot="systems" transform="translate(155 966)"><circle class="pin-ring" r="11"/><circle class="pin-dot" r="11"/><text class="pin-num" y="4.2" text-anchor="middle">9</text></g>
</svg>
<div class="explore-dock">
<div class="explore-card" data-card="lang" data-chip="1 Language"><p class="explore-title"><span class="explore-num">1</span>Stop 1 · Language</p><p>JavaScript itself: values, primitive types, functions and higher-order functions. The foundation the rest is written in.</p><p><a href="#javascript-the-language-underneath">Go to this part</a></p></div>
<div class="explore-card" data-card="runtime" data-chip="2 Runtime"><p class="explore-title"><span class="explore-num">2</span>Stop 2 · Runtime</p><p>Node.js: what it is, why it suits servers, how it differs from the browser, packages, the filesystem, events, buffers, and its architecture: the event loop and the thread pool.</p><p><a href="#node-js-javascript-outside-the-browser">Go to this part</a></p></div>
<div class="explore-card" data-card="web" data-chip="3 Web"><p class="explore-title"><span class="explore-num">3</span>Stop 3 · Web</p><p>HTTP, servers, requests and responses, routing and endpoint testing, built by hand with Node’s own <code>http</code> module.</p><p><a href="#web-servers-from-first-principles">Go to this part</a></p></div>
<div class="explore-card" data-card="apps" data-chip="4 Applications"><p class="explore-title"><span class="explore-num">4</span>Stop 4 · Applications</p><p>Express, REST API design, middleware, modules, MVC and refactoring, through a bookstore project.</p><p><a href="#express-and-the-bookstore">Go to this part</a></p></div>
<div class="explore-card" data-card="data" data-chip="5 Data"><p class="explore-title"><span class="explore-num">5</span>Stop 5 · Data</p><p>SQL, PostgreSQL, Docker-hosted databases, the Drizzle ORM, foreign keys and indexes; then MongoDB, CRUD and aggregation.</p><p><a href="#storing-data-relational-databases">Go to this part</a></p></div>
<div class="explore-card" data-card="security" data-chip="6 Security"><p class="explore-title"><span class="explore-num">6</span>Stop 6 · Security</p><p>Authentication and authorization: sessions, JWTs and role-based access control.</p><p><a href="#authentication-and-authorization">Go to this part</a></p></div>
<div class="explore-card" data-card="projects" data-chip="7 Projects"><p class="explore-title"><span class="explore-num">7</span>Stop 7 · Projects</p><p>A URL shortener, then a large project-management application where every idea is combined.</p><p><a href="#project-the-url-shortener">Go to this part</a></p></div>
<div class="explore-card" data-card="infra" data-chip="8 Infrastructure"><p class="explore-title"><span class="explore-num">8</span>Stop 8 · Infrastructure</p><p>Docker: images, containers, networking, volumes, builds, Compose and debugging; then deployment to AWS with ECR and ECS.</p><p><a href="#docker-and-deployment">Go to this part</a></p></div>
<div class="explore-card" data-card="systems" data-chip="9 Systems"><p class="explore-title"><span class="explore-num">9</span>Stop 9 · Systems</p><p>System design: architecture, patterns, and vertical and horizontal scaling.</p><p><a href="#system-design">Go to this part</a></p></div>
<div class="explore-card" data-card="git" data-chip="Git"><p class="explore-title">Alongside · Git</p><p>Version control: keeping the history of your code so it can be understood, shared and recovered.</p><p><a href="#git">Go to Git</a></p></div>
</div>
<figcaption>The whole course as one journey. Each stop builds on the ones before it.</figcaption>
</figure>

The order is deliberate. A server is written in a language, so we learn the language first. It runs inside Node.js, so we learn how Node.js works. It talks over HTTP, so we learn HTTP by hand before letting a framework hide it. Real applications need data and security, so those come next. Then two projects pull everything together, Docker and the cloud show where applications actually live, and system design asks how all of it behaves at scale. Git runs alongside the whole journey.

## The anatomy of a backend

A modern backend is never one isolated program. It is a collection of cooperating components, and it helps to give each of them a picture before we study them properly. Think of an online bookshop as a real bookshop, cut open so we can see inside.

<figure class="sketch explore is-wide" data-hint="Tap a numbered pin to look inside each part of the shop.">
<svg viewBox="0 0 460 440">
<g class="washes">
<rect class="w-ochre" x="0" y="320" width="150" height="120"/><rect class="w-ochre" x="446" y="320" width="14" height="120"/><path class="w-red" d="M140 202 L301 102 L456 202 Z"/><rect class="w-grey" x="392" y="126" width="16" height="36"/><circle class="w-sky" cx="301" cy="160" r="10"/><rect class="w-red" x="160" y="212" width="6" height="24" rx="1"/><rect class="w-blue" x="167.5" y="217" width="8" height="19" rx="1"/><rect class="w-ochre" x="177" y="214" width="10" height="22" rx="1"/><rect class="w-green" x="188.5" y="219" width="7" height="17" rx="1"/><rect class="w-orange" x="197" y="216" width="9" height="20" rx="1"/><rect class="w-sky" x="207.5" y="213" width="6" height="23" rx="1"/><rect class="w-red" x="215" y="218" width="8" height="18" rx="1"/><rect class="w-blue" x="224.5" y="215" width="10" height="21" rx="1"/><rect class="w-ochre" x="236" y="212" width="7" height="24" rx="1"/><rect class="w-green" x="244.5" y="217" width="9" height="19" rx="1"/><rect class="w-orange" x="255" y="214" width="6" height="22" rx="1"/><rect class="w-sky" x="262.5" y="219" width="8" height="17" rx="1"/><rect class="w-red" x="272" y="216" width="10" height="20" rx="1"/><rect class="w-green" x="160" y="251" width="7" height="15" rx="1"/><rect class="w-orange" x="168.5" y="248" width="9" height="18" rx="1"/><rect class="w-sky" x="179" y="245" width="6" height="21" rx="1"/><rect class="w-red" x="186.5" y="250" width="8" height="16" rx="1"/><rect class="w-blue" x="196" y="247" width="10" height="19" rx="1"/><rect class="w-ochre" x="207.5" y="244" width="7" height="22" rx="1"/><rect class="w-green" x="216" y="249" width="9" height="17" rx="1"/><rect class="w-orange" x="226.5" y="246" width="6" height="20" rx="1"/><rect class="w-sky" x="234" y="251" width="8" height="15" rx="1"/><rect class="w-red" x="243.5" y="248" width="10" height="18" rx="1"/><rect class="w-blue" x="255" y="245" width="7" height="21" rx="1"/><rect class="w-ochre" x="263.5" y="250" width="9" height="16" rx="1"/><rect class="w-green" x="274" y="247" width="6" height="19" rx="1"/><rect class="w-orange" x="281.5" y="244" width="8" height="22" rx="1"/><path class="w-green" d="M222.3 247.1 Q232 240.1 241.7 247.1 L247.1 286 Q232 291 216.9 286 Z"/><rect class="w-yellow" x="223.2" y="244.1" width="17.5" height="5" rx="2"/><rect class="w-ochre" x="176" y="284" width="96" height="36" rx="2"/><rect class="w-grey" x="248" y="274" width="18" height="10" rx="1"/><path class="w-ochre" d="M304 252L322 258V318L304 320Z"/><rect class="w-yellow" x="292.5" y="234.5" width="15" height="11.2" rx="2.2"/><rect class="w-red" x="332" y="214" width="12" height="24" rx="1"/><rect class="w-blue" x="347" y="214" width="12" height="24" rx="1"/><rect class="w-green" x="362" y="214" width="12" height="24" rx="1"/><rect class="w-ochre" x="377" y="214" width="12" height="24" rx="1"/><rect class="w-blue" x="392" y="214" width="12" height="24" rx="1"/><rect class="w-red" x="407" y="214" width="12" height="24" rx="1"/><path class="w-orange" d="M382.6 252.6 Q392 245.6 401.4 252.6 L406.6 290 Q392 295 377.4 290 Z"/><rect class="w-ochre" x="338" y="288" width="96" height="6" rx="1"/><path class="w-paper" d="M352 284 L372 282 L390 286 L372 288 Z"/><path class="w-yellow" d="M418 262 L432 262 L436 272 L414 272 Z"/><rect class="w-ochre" x="171" y="342.1" width="22" height="15.8" rx="2"/><rect class="w-grey" x="205" y="342.1" width="22" height="15.8" rx="2"/><rect class="w-ochre" x="239" y="342.1" width="22" height="15.8" rx="2"/><rect class="w-blue" x="273" y="342.1" width="22" height="15.8" rx="2"/><rect class="w-ochre" x="307" y="342.1" width="22" height="15.8" rx="2"/><rect class="w-grey" x="341" y="342.1" width="22" height="15.8" rx="2"/><rect class="w-ochre" x="375" y="342.1" width="22" height="15.8" rx="2"/><rect class="w-ochre" x="172" y="378" width="10" height="24" rx="1"/><rect class="w-green" x="183.5" y="383" width="7" height="19" rx="1"/><rect class="w-orange" x="192" y="380" width="9" height="22" rx="1"/><rect class="w-sky" x="202.5" y="377" width="6" height="25" rx="1"/><rect class="w-red" x="210" y="382" width="8" height="20" rx="1"/><rect class="w-blue" x="219.5" y="379" width="10" height="23" rx="1"/><rect class="w-ochre" x="231" y="376" width="7" height="26" rx="1"/><rect class="w-green" x="239.5" y="381" width="9" height="21" rx="1"/><rect class="w-orange" x="250" y="378" width="6" height="24" rx="1"/><rect class="w-sky" x="257.5" y="383" width="8" height="19" rx="1"/><rect class="w-red" x="267" y="380" width="10" height="22" rx="1"/><rect class="w-blue" x="278.5" y="377" width="7" height="25" rx="1"/><rect class="w-ochre" x="287" y="382" width="9" height="20" rx="1"/><rect class="w-green" x="297.5" y="379" width="6" height="23" rx="1"/><rect class="w-orange" x="305" y="376" width="8" height="26" rx="1"/><rect class="w-sky" x="314.5" y="381" width="10" height="21" rx="1"/><rect class="w-red" x="326" y="378" width="7" height="24" rx="1"/><rect class="w-blue" x="334.5" y="383" width="9" height="19" rx="1"/><rect class="w-ochre" x="345" y="380" width="6" height="22" rx="1"/><rect class="w-green" x="352.5" y="377" width="8" height="25" rx="1"/><rect class="w-orange" x="362" y="382" width="10" height="20" rx="1"/><rect class="w-sky" x="373.5" y="379" width="7" height="23" rx="1"/><rect class="w-red" x="382" y="376" width="9" height="26" rx="1"/><rect class="w-green" x="114" y="210" width="36" height="18" rx="2"/><path class="w-blue" d="M57.9 270.7 Q70 263.7 82.1 270.7 L88.7 305.6 Q70 310.6 51.3 305.6 Z"/><rect class="w-red" x="59.1" y="267.7" width="21.8" height="5" rx="2"/><rect class="w-paper" x="4" y="132" width="162" height="38" rx="12"/>
</g>
<g class="ink">
<path class="thin" d="M8 340l10-10M28 360l10-10M8 392l10-10M48 410l10-10M88 352l10-10M110 400l10-10M60 380l10-10"/><path d="M140 202 L301 102 L456 202 Z"/><rect x="392" y="126" width="16" height="36"/><circle cx="301" cy="160" r="10"/><path class="thin" d="M291 160h20M301 150v20"/><path class="thin" d="M190 182l10-7M220 164l10-7M250 145l10-7M352 145l10 7M380 162l10 7M412 182l10 7"/><circle class="thin" cx="398" cy="112" r="5"/><circle class="thin" cx="408" cy="100" r="7"/><rect x="150" y="200" width="296" height="120"/><rect x="150" y="320" width="296" height="100"/><path d="M300 200V252"/><rect class="thin" x="160" y="212" width="6" height="24" rx="1"/><rect class="thin" x="167.5" y="217" width="8" height="19" rx="1"/><rect class="thin" x="177" y="214" width="10" height="22" rx="1"/><rect class="thin" x="188.5" y="219" width="7" height="17" rx="1"/><rect class="thin" x="197" y="216" width="9" height="20" rx="1"/><rect class="thin" x="207.5" y="213" width="6" height="23" rx="1"/><rect class="thin" x="215" y="218" width="8" height="18" rx="1"/><rect class="thin" x="224.5" y="215" width="10" height="21" rx="1"/><rect class="thin" x="236" y="212" width="7" height="24" rx="1"/><rect class="thin" x="244.5" y="217" width="9" height="19" rx="1"/><rect class="thin" x="255" y="214" width="6" height="22" rx="1"/><rect class="thin" x="262.5" y="219" width="8" height="17" rx="1"/><rect class="thin" x="272" y="216" width="10" height="20" rx="1"/><path d="M157 236H291"/><rect class="thin" x="160" y="251" width="7" height="15" rx="1"/><rect class="thin" x="168.5" y="248" width="9" height="18" rx="1"/><rect class="thin" x="179" y="245" width="6" height="21" rx="1"/><rect class="thin" x="186.5" y="250" width="8" height="16" rx="1"/><rect class="thin" x="196" y="247" width="10" height="19" rx="1"/><rect class="thin" x="207.5" y="244" width="7" height="22" rx="1"/><rect class="thin" x="216" y="249" width="9" height="17" rx="1"/><rect class="thin" x="226.5" y="246" width="6" height="20" rx="1"/><rect class="thin" x="234" y="251" width="8" height="15" rx="1"/><rect class="thin" x="243.5" y="248" width="10" height="18" rx="1"/><rect class="thin" x="255" y="245" width="7" height="21" rx="1"/><rect class="thin" x="263.5" y="250" width="9" height="16" rx="1"/><rect class="thin" x="274" y="247" width="6" height="19" rx="1"/><rect class="thin" x="281.5" y="244" width="8" height="22" rx="1"/><path d="M157 266H291"/><circle cx="232" cy="235.5" r="7.5"/><path d="M222.3 247.1 Q232 240.1 241.7 247.1 L247.1 286 Q232 291 216.9 286 Z"/><circle class="solid" cx="228.8" cy="234.6" r="1.3"/><path class="thin" d="M224.8 236q-2.6 1.6 0 3.4"/><path class="thin" d="M223.7 245.1Q232 249.1 240.3 245.1"/><rect x="176" y="284" width="96" height="36" rx="2"/><path class="thin" d="M182 300h84"/><rect x="248" y="274" width="18" height="10" rx="1"/><path d="M300 252H304V320M304 252L322 258V318L304 320"/><circle class="solid" cx="318" cy="290" r="1.5"/><rect x="292.5" y="234.5" width="15" height="11.2" rx="2.2"/><path d="M295.5 234.5V230.8a4.5 4.5 0 0 1 9 0V234.5"/><circle class="solid" cx="300" cy="239.4" r="1.2"/><rect class="thin" x="332" y="214" width="12" height="24" rx="1"/><rect class="thin" x="347" y="214" width="12" height="24" rx="1"/><rect class="thin" x="362" y="214" width="12" height="24" rx="1"/><rect class="thin" x="377" y="214" width="12" height="24" rx="1"/><rect class="thin" x="392" y="214" width="12" height="24" rx="1"/><rect class="thin" x="407" y="214" width="12" height="24" rx="1"/><path d="M328 238H426"/><circle cx="392" cy="241.3" r="7.3"/><path d="M382.6 252.6 Q392 245.6 401.4 252.6 L406.6 290 Q392 295 377.4 290 Z"/><circle class="solid" cx="388.9" cy="240.4" r="1.3"/><path class="thin" d="M385.1 241.8q-2.6 1.6 0 3.4"/><rect x="338" y="288" width="96" height="6" rx="1"/><path d="M344 294V320M428 294V320"/><path class="thin" d="M352 284L372 282L390 286L372 288ZM372 282V288"/><path d="M425 288V272"/><path d="M418 262 L432 262 L436 272 L414 272 Z"/><path d="M166 362H404"/><path d="M166 402H404"/><rect x="171" y="342.1" width="22" height="15.8" rx="2"/><path class="thin" d="M182 342.1V357.9M171 350H193"/><rect x="205" y="342.1" width="22" height="15.8" rx="2"/><path class="thin" d="M216 342.1V357.9M205 350H227"/><rect x="239" y="342.1" width="22" height="15.8" rx="2"/><path class="thin" d="M250 342.1V357.9M239 350H261"/><rect x="273" y="342.1" width="22" height="15.8" rx="2"/><path class="thin" d="M284 342.1V357.9M273 350H295"/><rect x="307" y="342.1" width="22" height="15.8" rx="2"/><path class="thin" d="M318 342.1V357.9M307 350H329"/><rect x="341" y="342.1" width="22" height="15.8" rx="2"/><path class="thin" d="M352 342.1V357.9M341 350H363"/><rect x="375" y="342.1" width="22" height="15.8" rx="2"/><path class="thin" d="M386 342.1V357.9M375 350H397"/><rect class="thin" x="172" y="378" width="10" height="24" rx="1"/><rect class="thin" x="183.5" y="383" width="7" height="19" rx="1"/><rect class="thin" x="192" y="380" width="9" height="22" rx="1"/><rect class="thin" x="202.5" y="377" width="6" height="25" rx="1"/><rect class="thin" x="210" y="382" width="8" height="20" rx="1"/><rect class="thin" x="219.5" y="379" width="10" height="23" rx="1"/><rect class="thin" x="231" y="376" width="7" height="26" rx="1"/><rect class="thin" x="239.5" y="381" width="9" height="21" rx="1"/><rect class="thin" x="250" y="378" width="6" height="24" rx="1"/><rect class="thin" x="257.5" y="383" width="8" height="19" rx="1"/><rect class="thin" x="267" y="380" width="10" height="22" rx="1"/><rect class="thin" x="278.5" y="377" width="7" height="25" rx="1"/><rect class="thin" x="287" y="382" width="9" height="20" rx="1"/><rect class="thin" x="297.5" y="379" width="6" height="23" rx="1"/><rect class="thin" x="305" y="376" width="8" height="26" rx="1"/><rect class="thin" x="314.5" y="381" width="10" height="21" rx="1"/><rect class="thin" x="326" y="378" width="7" height="24" rx="1"/><rect class="thin" x="334.5" y="383" width="9" height="19" rx="1"/><rect class="thin" x="345" y="380" width="6" height="22" rx="1"/><rect class="thin" x="352.5" y="377" width="8" height="25" rx="1"/><rect class="thin" x="362" y="382" width="10" height="20" rx="1"/><rect class="thin" x="373.5" y="379" width="7" height="23" rx="1"/><rect class="thin" x="382" y="376" width="9" height="26" rx="1"/><path d="M169 402H395"/><path class="thin" d="M444 322l-12 14h10l-12 14h10l-12 14h10l-12 14h10l-12 14h10l-12 14"/><path d="M0 320H150"/><path d="M150 206H120"/><path class="thin" d="M124 206V210M146 206V210"/><rect x="114" y="210" width="36" height="18" rx="2"/><circle cx="70" cy="257.4" r="9.4"/><path d="M57.9 270.7 Q70 263.7 82.1 270.7 L88.7 305.6 Q70 310.6 51.3 305.6 Z"/><path d="M64 307.6V320M76 307.6V320M64 320h5M76 320h5"/><circle class="solid" cx="73.9" cy="256.2" r="1.3"/><path class="thin" d="M78.9 257.9q2.6 1.6 0 3.4"/><path class="thin" d="M59.7 268.7Q70 272.7 80.3 268.7"/><path d="M16 132H154Q166 132 166 144V158Q166 170 154 170H74L66 186L62 170H16Q4 170 4 158V144Q4 132 16 132Z"/>
</g>
<text class="t-hand" x="132" y="222.5" text-anchor="middle" style="font-size:11px;">Books</text><text class="t-hand" x="85" y="156" text-anchor="middle" style="font-size:15px;">Treasure Island, please?</text>
<rect class="hit" x="150" y="100" width="300" height="100" rx="8" data-hot="infra"/><rect class="hit" x="150" y="322" width="296" height="98" rx="8" data-hot="database"/><rect class="hit" x="288" y="204" width="36" height="116" rx="8" data-hot="security"/><rect class="hit" x="324" y="204" width="122" height="116" rx="8" data-hot="logic"/><rect class="hit" x="156" y="204" width="140" height="116" rx="8" data-hot="server"/><rect class="hit" x="0" y="196" width="146" height="128" rx="8" data-hot="browser"/><g class="pin" data-hot="browser" transform="translate(34 248)"><circle class="pin-ring" r="11"/><circle class="pin-dot" r="11"/><text class="pin-num" y="4.2" text-anchor="middle">1</text></g><g class="pin" data-hot="server" transform="translate(262 232)"><circle class="pin-ring" r="11"/><circle class="pin-dot" r="11"/><text class="pin-num" y="4.2" text-anchor="middle">2</text></g><g class="pin" data-hot="logic" transform="translate(360 258)"><circle class="pin-ring" r="11"/><circle class="pin-dot" r="11"/><text class="pin-num" y="4.2" text-anchor="middle">3</text></g><g class="pin" data-hot="security" transform="translate(318 220)"><circle class="pin-ring" r="11"/><circle class="pin-dot" r="11"/><text class="pin-num" y="4.2" text-anchor="middle">4</text></g><g class="pin" data-hot="database" transform="translate(300 380)"><circle class="pin-ring" r="11"/><circle class="pin-dot" r="11"/><text class="pin-num" y="4.2" text-anchor="middle">5</text></g><g class="pin" data-hot="infra" transform="translate(336 140)"><circle class="pin-ring" r="11"/><circle class="pin-dot" r="11"/><text class="pin-num" y="4.2" text-anchor="middle">6</text></g>
</svg>
<div class="explore-dock">
<div class="explore-card" data-card="browser" data-chip="Browser"><p class="explore-title"><span class="explore-num">1</span>The user and their browser</p><p>Our customer. In real life it’s a browser, a phone app or even another program. It asks for things by sending a <strong>request</strong>.</p></div>
<div class="explore-card" data-card="server" data-chip="Server"><p class="explore-title"><span class="explore-num">2</span>The backend server</p><p>The shopkeeper at the counter. Every request arrives here. The server works out what’s wanted and coordinates everyone else to answer it. This is where <strong>Node.js</strong> runs.</p></div>
<div class="explore-card" data-card="logic" data-chip="Logic"><p class="explore-title"><span class="explore-num">3</span>Application logic</p><p>The back office: routes, controllers, services and validation. The rules of <em>this</em> business, like what counts as a valid order or what a member pays.</p></div>
<div class="explore-card" data-card="security" data-chip="Security"><p class="explore-title"><span class="explore-num">4</span>Security</p><p>The members-only door. <strong>Authentication</strong> checks who you are; <strong>authorization</strong> checks what you may do. Nothing reaches the back office without passing it.</p></div>
<div class="explore-card" data-card="database" data-chip="Database"><p class="explore-title"><span class="explore-num">5</span>The database</p><p>The stockroom in the cellar. Books, customers and orders are kept here, so nothing is forgotten when the lights go out. This course uses <strong>PostgreSQL</strong> and <strong>MongoDB</strong>.</p></div>
<div class="explore-card" data-card="infra" data-chip="Infrastructure"><p class="explore-title"><span class="explore-num">6</span>Infrastructure</p><p>The building itself, its power and its address. For software that means <strong>Docker</strong>, deployment and cloud services: everything that keeps the shop open to the world.</p></div>
</div>
<figcaption>A backend is a whole building, not one person behind a counter.</figcaption>
</figure>

Each room has a counterpart in software:

- **The customer** is the client: a browser, a mobile app, or even another program.
- **The shopkeeper at the counter** is the **backend server**. Every request arrives there, and the server coordinates whatever is needed to answer it. This is where Node.js runs.
- **The back office** is the **application logic**: the routes, controllers, services and validation that encode this particular business’s rules.
- **The members-only door** is **security**: checking who you are (authentication) and what you are allowed to do (authorization).
- **The stockroom** is the **database**, where books, customers and orders are kept safely, whatever happens to the lights upstairs. This course uses PostgreSQL and MongoDB.
- **The building itself** — its foundations, power and address — is the **infrastructure**: Docker, deployment and cloud services.

Now follow one request through the building. You search for “treasure”:

<figure class="sketch stepper ">
<svg viewBox="0 0 440 484" role="img" aria-label="Step-through diagram: You type “treasure” and press search. Your browser sends a request. The Node.js server receives it and works out what’s being asked. Security checks come first: is this person allowed to do this? The application logic decides what’s needed: books matching “treasure”. The database is asked, and finds the matching books. The server packs the answer into a response, and your screen fills with results.">
<g class="washes">
<g data-only="1"><rect class="w-yellow" x="237" y="89.7" width="26" height="16.6" rx="2"/></g>
<g data-step="1"><rect class="w-sky" x="50" y="20" width="300" height="60" rx="14"/><rect class="w-sky" x="66" y="38" width="32" height="24" rx="6"/></g>
<g data-step="2"><rect class="w-grey" x="50" y="116" width="300" height="60" rx="14"/><rect class="w-grey" x="71" y="131" width="22" height="30" rx="4"/></g>
<g data-only="2"><rect class="w-yellow" x="217" y="89.7" width="26" height="16.6" rx="2"/></g>
<g data-step="3"><rect class="w-yellow" x="50" y="212" width="300" height="60" rx="14"/><rect class="w-yellow" x="71.5" y="240.9" width="21" height="15.8" rx="3.2"/></g>
<g data-only="3"><rect class="w-yellow" x="217" y="185.7" width="26" height="16.6" rx="2"/></g>
<g data-step="4"><rect class="w-green" x="50" y="308" width="300" height="60" rx="14"/><circle class="w-orange" cx="82" cy="338" r="11"/></g>
<g data-only="4"><rect class="w-yellow" x="217" y="281.7" width="26" height="16.6" rx="2"/></g>
<g data-step="5"><rect class="w-ochre" x="50" y="404" width="300" height="60" rx="14"/><path class="w-ochre" d="M69 424.4V443.6A13 4.4 0 0 0 95 443.6V424.4A13 4.4 0 0 0 69 424.4Z"/></g>
<g data-only="5"><rect class="w-yellow" x="217" y="377.7" width="26" height="16.6" rx="2"/></g>
<g data-only="6"><rect class="w-green" x="391" y="240.6" width="26" height="18.7" rx="2"/></g>
</g>
<g class="ink">
<g data-only="1"><rect x="237" y="89.7" width="26" height="16.6" rx="2"/><path class="thin" d="M237 89.7L250 100L263 89.7"/></g>
<g data-step="1"><rect x="50" y="20" width="300" height="60" rx="14"/><rect x="66" y="38" width="32" height="24" rx="6"/><path d="M66 49H98"/><circle cx="74" cy="43.5" r="1.8"/><circle cx="81" cy="43.5" r="1.8"/><circle cx="88" cy="43.5" r="1.8"/></g>
<g data-step="2"><path d="M200 85 Q200 98 200 111M200 111L197 104.7M200 111L203 104.7"/><rect x="50" y="116" width="300" height="60" rx="14"/><rect x="71" y="131" width="22" height="30" rx="4"/><rect class="thin" x="76" y="138" width="12" height="1.3" rx="2"/><circle class="solid" cx="84" cy="138.7" r="1.6"/><path class="thin" d="M80 138.7h7.7"/><rect class="thin" x="76" y="143.3" width="12" height="1.3" rx="2"/><circle class="solid" cx="84" cy="144" r="1.6"/><path class="thin" d="M80 144h7.7"/><rect class="thin" x="76" y="148.7" width="12" height="1.3" rx="2"/><circle class="solid" cx="84" cy="149.3" r="1.6"/><path class="thin" d="M80 149.3h7.7"/><path d="M75 161v3M89 161v3"/></g>
<g data-only="2"><rect x="217" y="89.7" width="26" height="16.6" rx="2"/><path class="thin" d="M217 89.7L230 100L243 89.7"/></g>
<g data-step="3"><path d="M200 181 Q200 194 200 207M200 207L197 200.7M200 207L203 200.7"/><rect x="50" y="212" width="300" height="60" rx="14"/><rect x="71.5" y="240.9" width="21" height="15.8" rx="3.2"/><path d="M75.7 240.9V235.7a6.3 6.3 0 0 1 12.6 0V240.9"/><circle class="solid" cx="82" cy="247.7" r="1.7"/></g>
<g data-only="3"><rect x="217" y="185.7" width="26" height="16.6" rx="2"/><path class="thin" d="M217 185.7L230 196L243 185.7"/></g>
<g data-step="4"><path d="M200 277 Q200 290 200 303M200 303L197 296.7M200 303L203 296.7"/><rect x="50" y="308" width="300" height="60" rx="14"/><circle cx="82" cy="338" r="9"/><circle cx="82" cy="338" r="3.1"/><path class="thick" d="M91 338L95.5 338M88.4 344.4L91.5 347.5M82 347L82 351.5M75.6 344.4L72.5 347.5M73 338L68.5 338M75.6 331.6L72.5 328.5M82 329L82 324.5M88.4 331.6L91.5 328.5"/></g>
<g data-only="4"><rect x="217" y="281.7" width="26" height="16.6" rx="2"/><path class="thin" d="M217 281.7L230 292L243 281.7"/></g>
<g data-step="5"><path d="M200 373 Q200 386 200 399M200 399L197 392.7M200 399L203 392.7"/><rect x="50" y="404" width="300" height="60" rx="14"/><ellipse cx="82" cy="424.4" rx="13" ry="4.4"/><path d="M69 424.4V443.6A13 4.4 0 0 0 95 443.6V424.4"/><path class="thin" d="M69 434A13 4.4 0 0 0 95 434"/></g>
<g data-only="5"><rect x="217" y="377.7" width="26" height="16.6" rx="2"/><path class="thin" d="M217 377.7L230 388L243 377.7"/></g>
<g data-step="6"><path d="M352 434 Q300 242 352 50M352 50L353.7 58.8M352 50L346.1 56.8"/></g>
<g data-only="6"><rect x="391" y="240.6" width="26" height="18.7" rx="2"/><path class="thin" d="M404 240.6V259.4M391 250H417"/></g>
</g>
<g data-step="1"><text class="t-title" x="112" y="47" text-anchor="start">Your browser</text><text class="t-sub" x="112" y="65" text-anchor="start">searches for “treasure”</text></g>
<g data-step="2"><text class="t-title" x="112" y="143" text-anchor="start">The server</text><text class="t-sub" x="112" y="161" text-anchor="start">Node.js receives the request</text></g>
<g data-step="3"><text class="t-title" x="112" y="239" text-anchor="start">Security</text><text class="t-sub" x="112" y="257" text-anchor="start">may this person do this?</text></g>
<g data-step="4"><text class="t-title" x="112" y="335" text-anchor="start">Application logic</text><text class="t-sub" x="112" y="353" text-anchor="start">what exactly is needed?</text></g>
<g data-step="5"><text class="t-title" x="112" y="431" text-anchor="start">The database</text><text class="t-sub" x="112" y="449" text-anchor="start">finds the matching books</text></g>
<g data-only="6"><text class="t-hand" x="404" y="280" text-anchor="middle" style="font-size:13px;">response</text></g>

</svg>
<ol class="stepper-steps"><li>You type “treasure” and press search. Your browser sends a <strong>request</strong>.</li><li>The <strong>Node.js server</strong> receives it and works out what’s being asked.</li><li><strong>Security</strong> checks come first: is this person allowed to do this?</li><li>The <strong>application logic</strong> decides what’s needed: books matching “treasure”.</li><li>The <strong>database</strong> is asked, and finds the matching books.</li><li>The server packs the answer into a <strong>response</strong>, and your screen fills with results.</li></ol>
<figcaption>One request, from the first click to the results on your screen.</figcaption>
</figure>

This is a simplified picture. In a real application the rooms also talk to each other, and a single request may pass through several separate services before an answer comes back. Making every one of these rooms understandable is the purpose of the course.

## JavaScript, the language underneath

Before we can build a backend, we need a way to give a computer instructions. A computer is completely literal: it does nothing we don’t spell out. A **programming language** is the bridge between what we mean and what a machine can execute, and the language used throughout this course is **JavaScript**.

<figure class="sketch">
<svg viewBox="0 0 440 272" role="img" aria-label="Every floor of this course stands on JavaScript. A shaky foundation makes for wobbly floors.">
<g class="washes">
<rect class="w-ochre" x="50" y="196" width="340" height="70"/><rect class="w-grey" x="100" y="200" width="240" height="44" rx="2"/><rect class="w-sky" x="120" y="146" width="200" height="50"/><rect class="w-green" x="140" y="104" width="160" height="42"/><path class="w-red" d="M128 106 L220 52 L312 106 Z"/><path class="w-yellow" d="M232.8 41.2Q230.4 31.6 220.8 32.2Q211.2 32.8 210.6 41.2Q212.4 48.4 222 48.4Q230.4 48.4 232.8 41.2Z"/><path class="w-orange" d="M225.6 38.8Q223.2 26.8 214.8 29.2Q220.8 34 219.6 42.4Q223.2 41.2 225.6 38.8Z"/><path class="w-orange" d="M232.2 40L240.6 34.6L239.4 44.2Z"/><circle class="w-green" cx="62" cy="172.6" r="13.5"/><circle class="w-green" cx="386" cy="175.2" r="12"/>
</g>
<g class="ink">
<path d="M30 196H410"/><rect x="100" y="200" width="240" height="44" rx="2"/><path class="thin" d="M160 200v44M220 200v44M280 200v44M100 222h240"/><path class="thin" d="M60 214l8-8M70 250l8-8M360 230l8-8M372 256l8-8M350 210l8-8"/><rect x="120" y="146" width="200" height="50"/><rect x="140" y="104" width="160" height="42"/><path d="M128 106 L220 52 L312 106 Z"/><rect class="thin" x="132" y="158" width="20" height="18" rx="1"/><rect class="thin" x="288" y="158" width="20" height="18" rx="1"/><rect class="thin" x="150" y="114" width="16" height="16" rx="1"/><rect class="thin" x="274" y="114" width="16" height="16" rx="1"/><path d="M232.8 41.2Q230.4 31.6 220.8 32.2Q211.2 32.8 210.6 41.2Q212.4 48.4 222 48.4Q230.4 48.4 232.8 41.2Z"/><path d="M225.6 38.8Q223.2 26.8 214.8 29.2Q220.8 34 219.6 42.4Q223.2 41.2 225.6 38.8Z"/><path d="M232.2 40L240.6 34.6L239.4 44.2Z"/><path d="M210.6 38.2L205.8 40L210.6 41.8"/><circle class="solid" cx="215.4" cy="37.6" r="1"/><path class="thin" d="M223.8 48.4v3.6M219 48.4v3.6"/><path d="M62 196V181.6M62 187l-4.5 -6M62 184.3l4.5 -5"/><path d="M49.4 176.2Q47.6 158.2 62 159.1Q77.3 160 74.6 176.2Q62 184.3 49.4 176.2Z"/><path d="M386 196V183.2M386 188l-4 -6M386 185.6l4 -5"/><path d="M374.8 178.4Q373.2 162.4 386 163.2Q399.6 164 397.2 178.4Q386 185.6 374.8 178.4Z"/>
</g>
<text class="t-num" x="220" y="229" text-anchor="middle" style="font-size:22px;">JavaScript</text><text class="t-title" x="220" y="178" text-anchor="middle">Node.js</text><text class="t-title" x="220" y="132" text-anchor="middle">Express</text><text class="t-hand" x="220" y="96" text-anchor="middle" style="font-size:14px;">your app</text>

</svg>
<figcaption>Every floor of this course stands on JavaScript. A shaky foundation makes for wobbly floors.</figcaption>
</figure>

JavaScript is best known as the language of web pages, but it isn’t confined to the browser, and Node.js — the next stop — exists precisely to run it elsewhere. Because everything later is written in JavaScript, the course opens with a section on its fundamentals: the basics, primitive values and higher-order functions. If you are already comfortable with these, you can move through that section quickly; if not, it is worth taking slowly, because every later topic leans on it.

### Values and their types

Every program works with information. A bookshop needs a book’s title, its price, whether it is available and how many copies are left. Each of these pieces of information is a **value**:

```js
"Treasure Island"   // text
350                 // a number
true                // a yes-or-no condition
```

Values come in different kinds, called **types**, and the type decides what you can do with a value. You can add one number to another. You can join one piece of text to another. You can use a true-or-false value to decide what happens next. To a person, `"25"` and `25` look almost identical; to JavaScript, the first is text made of the characters 2 and 5, and the second is a quantity you can do arithmetic with.

### Primitive types

JavaScript’s most basic values are its **primitive types**, the building blocks from which everything larger is made:

| Type | What it represents | Example |
|---|---|---|
| `number` | Numeric quantities: prices, counts, scores | `3.14` |
| `string` | Text: names, messages, addresses | `"Hello"` |
| `boolean` | One of two states: `true` or `false` | `true` |
| `undefined` | A value that hasn’t been assigned yet | `undefined` |
| `null` | A deliberate “no value here” | `null` |
| `bigint` | Whole numbers too large for `number` | `123n` |
| `symbol` | A unique identifier, for advanced code | `Symbol()` |

The distinction between `undefined` (nothing has been put here yet) and `null` (we have deliberately put “nothing” here) looks tiny. In a large program, knowing exactly what a value means becomes surprisingly important.

### Functions

Programs repeat the same work constantly. A shop might calculate the price of a cart many times a minute. Rather than write the same instructions everywhere, we group them, give the group a name, and reuse it. That named group is a **function**:

```js
function calculateTotal(price, quantity) {
  return price * quantity;
}

calculateTotal(350, 3); // 1050
```

The function receives two pieces of information, `price` and `quantity`, multiplies them, and **returns** the result. Write the logic once; use it whenever you need it.

This matters far beyond arithmetic. A backend is full of functions, each with one responsibility: create a user, check a password, fetch the products, validate an order, send an email. Dividing a large program into small named pieces is what makes it possible to understand, test, change and debug.

### Higher-order functions

In JavaScript, a function is itself a value. You can store one in a variable, pass one into another function, and return one from a function. A function that takes another function as an argument, or returns one, is called a **higher-order function**.

The familiar example is `map`, which builds a new array by running a function you give it on every item:

```js
const numbers = [1, 2, 3];

numbers.map(number => number * 2); // [2, 4, 6]
```

<figure class="sketch stepper ">
<svg viewBox="0 0 440 252" role="img" aria-label="Step-through diagram: map is a machine with an empty slot. On its own, it doesn’t know what to do with your items. You hand it a small recipe: the function n =&gt; n  2. The machine runs your recipe on each item in turn, and 1 comes out as 2… …until you have a brand-new array: [2, 4, 6]. The original is untouched.">
<g class="washes">
<rect class="w-blue" x="170" y="112" width="100" height="84" rx="8"/><rect class="w-slate" x="196" y="103" width="48" height="9" rx="2"/><circle class="w-orange" cx="254" cy="128" r="8"/>
<g data-only="1,2"><rect class="w-ochre" x="30" y="166" width="30" height="30" rx="3"/></g>
<g data-only="1,2,3"><rect class="w-ochre" x="72" y="166" width="30" height="30" rx="3"/><rect class="w-ochre" x="114" y="166" width="30" height="30" rx="3"/></g>
<g data-step="2"><rect class="w-paper" x="184" y="66" width="72" height="40" rx="4"/></g>
<g data-step="3"><rect class="w-green" x="296" y="166" width="30" height="30" rx="3"/></g>
<g data-step="4"><rect class="w-green" x="338" y="166" width="30" height="30" rx="3"/><rect class="w-green" x="380" y="166" width="30" height="30" rx="3"/></g>
</g>
<g class="ink">
<path d="M16 196H424M16 210H424"/><path class="thin" d="M40 210l-4 22M40 210l4 22M400 210l-4 22M400 210l4 22"/><circle class="thin" cx="30" cy="203" r="5.5"/><circle class="thin" cx="68" cy="203" r="5.5"/><circle class="thin" cx="106" cy="203" r="5.5"/><circle class="thin" cx="144" cy="203" r="5.5"/><circle class="thin" cx="182" cy="203" r="5.5"/><circle class="thin" cx="220" cy="203" r="5.5"/><circle class="thin" cx="258" cy="203" r="5.5"/><circle class="thin" cx="296" cy="203" r="5.5"/><circle class="thin" cx="334" cy="203" r="5.5"/><circle class="thin" cx="372" cy="203" r="5.5"/><circle class="thin" cx="410" cy="203" r="5.5"/><rect x="170" y="112" width="100" height="84" rx="8"/><rect x="196" y="103" width="48" height="9" rx="2"/><rect class="thin" x="182" y="176" width="76" height="14" rx="3"/><circle cx="254" cy="128" r="6"/><circle cx="254" cy="128" r="2"/><path class="thick" d="M260 128L264.5 128M257.7 132.7L260.5 136.2M252.7 133.8L251.7 138.2M248.6 130.6L244.5 132.6M248.6 125.4L244.5 123.4M252.7 122.2L251.7 117.8M257.7 123.3L260.5 119.8"/>
<g data-only="1,2"><rect x="30" y="166" width="30" height="30" rx="3"/></g>
<g data-only="1,2,3"><rect x="72" y="166" width="30" height="30" rx="3"/><rect x="114" y="166" width="30" height="30" rx="3"/></g>
<g data-only="1"><path class="thin" d="M300 82 Q269.3 81.9 248 104M248 104L249.9 98.3M248 104L253.6 101.9"/></g>
<g data-step="2"><rect x="184" y="66" width="72" height="40" rx="4"/><path class="thin" d="M190 66v-6h60v6"/></g>
<g data-step="3"><rect x="296" y="166" width="30" height="30" rx="3"/></g>
<g data-step="4"><rect x="338" y="166" width="30" height="30" rx="3"/><rect x="380" y="166" width="30" height="30" rx="3"/></g>
<g data-step="3"><path class="thin" d="M276 168l10-6M278 180h12M276 192l10 6"/></g>
</g>
<text class="t-num" x="212" y="160" text-anchor="middle" style="font-size:24px;">map</text>
<g data-only="1,2"><text class="t-num" x="45" y="188" text-anchor="middle" style="font-size:19px;">1</text></g>
<g data-only="1,2,3"><text class="t-num" x="87" y="188" text-anchor="middle" style="font-size:19px;">2</text><text class="t-num" x="129" y="188" text-anchor="middle" style="font-size:19px;">3</text></g>
<text class="t-code" x="87" y="236" text-anchor="middle" style="font-size:12px;">[1, 2, 3]</text>
<g data-only="1"><text class="t-hand" x="304" y="80" text-anchor="start" style="font-size:15px;">an empty slot</text></g>
<g data-step="2"><text class="t-code" x="220" y="91" text-anchor="middle" style="font-size:11.5px;">n =&gt; n * 2</text></g>
<g data-step="3"><text class="t-num" x="311" y="188" text-anchor="middle" style="font-size:19px;">2</text></g>
<g data-step="4"><text class="t-num" x="353" y="188" text-anchor="middle" style="font-size:19px;">4</text><text class="t-num" x="395" y="188" text-anchor="middle" style="font-size:19px;">6</text><text class="t-code" x="353" y="236" text-anchor="middle" style="font-size:12px;">[2, 4, 6]</text></g>

</svg>
<ol class="stepper-steps"><li><code>map</code> is a machine with an empty slot. On its own, it doesn’t know what to do with your items.</li><li>You hand it a small recipe: the function <code>n =&gt; n * 2</code>.</li><li>The machine runs your recipe on each item in turn, and 1 comes out as 2…</li><li>…until you have a brand-new array: <code>[2, 4, 6]</code>. The original is untouched.</li></ol>
<figcaption>A higher-order function is a machine that takes another function as one of its parts.</figcaption>
</figure>

Knowing the syntax is not the same as understanding what happens. To understand that line you need to know what a function is, what it means to pass one as an argument, how values are represented, what happens when a function runs — and, later, how JavaScript deals with work that finishes at some later moment.

The idea underneath is this: sometimes we don’t want to perform an action *now*. We want to hand some other piece of software the instructions, so it can carry them out at the right moment. That single idea reappears all through the course:

- `map`, `filter` and `reduce` take a function to apply to each item;
- **event listeners** take a function to run when something happens;
- **callbacks** take a function to run when slow work finishes;
- **middleware** is a chain of functions that a request passes through;
- **route handlers** are functions that answer requests to particular addresses.

> [!PREDICT]- In `numbers.map(number => number * 2)`, which part is the higher-order function?
> `map`. It is the function that receives another function. `number => number * 2` is an ordinary function — the instructions handed to `map`.

## Node.js: JavaScript outside the browser

For most of its history, JavaScript lived inside web browsers, making pages interactive: responding to clicks, changing what’s on screen, talking to servers. Inside a browser, a program is deliberately kept in a box. It cannot read your files or open arbitrary network connections, because a web page from a stranger shouldn’t be able to do those things.

A backend needs exactly those abilities. It must listen for network connections, read and write files, talk to databases and use the operating system. **Node.js** makes that possible.

> [!DEFINITION] Node.js
> A **runtime environment** that runs JavaScript outside the browser, and gives it access to the computer’s files, network and operating system.

A runtime environment is everything a program needs around it in order to run. Node.js takes a JavaScript engine (V8, the same one inside Google Chrome) and wraps it with the facilities a server needs.

<figure class="sketch is-wide">
<svg viewBox="0 0 460 252" role="img" aria-label="Node.js opens the cage. JavaScript can now reach files, servers, databases and the command line.">
<g class="washes">
<rect class="w-ochre" x="24" y="200" width="152" height="10" rx="2"/><path class="w-yellow" d="M236 94Q240 78 256 79Q272 80 273 94Q270 106 254 106Q240 106 236 94Z"/><path class="w-orange" d="M248 90Q252 70 266 74Q256 82 258 96Q252 94 248 90Z"/><path class="w-orange" d="M237 92L223 83L225 99Z"/><rect class="w-ochre" x="300" y="96" width="38" height="54" rx="2"/><rect class="w-grey" x="381" y="96" width="34" height="54" rx="4"/><path class="w-ochre" d="M300 188.5V219.5A19 6.5 0 0 0 338 219.5V188.5A19 6.5 0 0 0 300 188.5Z"/><rect class="w-slate" x="374" y="186" width="50" height="38" rx="4"/>
</g>
<g class="ink">
<rect x="30" y="50" width="140" height="150" rx="8"/><path d="M30 66H170"/><circle cx="40" cy="58" r="2"/><circle cx="48" cy="58" r="2"/><circle cx="56" cy="58" r="2"/><path class="thin" d="M44 66V200M58 66V200M72 66V200M86 66V200M100 66V200M114 66V200M128 66V200M142 66V200M156 66V200"/><rect x="24" y="200" width="152" height="10" rx="2"/><path class="thin" d="M170 112L198 100V160L170 170"/><path class="thin" d="M179 100.4V160.76M188 96.8V157.52"/><path class="dash" d="M186 140Q204 118 226 104"/><path d="M236 94Q240 78 256 79Q272 80 273 94Q270 106 254 106Q240 106 236 94Z"/><path d="M248 90Q252 70 266 74Q256 82 258 96Q252 94 248 90Z"/><path d="M237 92L223 83L225 99Z"/><path d="M273 89L281 92L273 95"/><circle class="solid" cx="265" cy="88" r="1.6"/><path class="thin" d="M251 106v6M259 106v6"/><rect x="300" y="96" width="38" height="54" rx="2"/><path class="thin" d="M300 114h38M300 132h38"/><path d="M314 105h10M314 123h10M314 141h10"/><rect x="381" y="96" width="34" height="54" rx="4"/><rect class="thin" x="386" y="103" width="24" height="9.3" rx="2"/><circle class="solid" cx="406" cy="107.7" r="1.6"/><path class="thin" d="M390 107.7h11.9"/><rect class="thin" x="386" y="116.3" width="24" height="9.3" rx="2"/><circle class="solid" cx="406" cy="121" r="1.6"/><path class="thin" d="M390 121h11.9"/><rect class="thin" x="386" y="129.7" width="24" height="9.3" rx="2"/><circle class="solid" cx="406" cy="134.3" r="1.6"/><path class="thin" d="M390 134.3h11.9"/><path d="M385 150v3M411 150v3"/><ellipse cx="319" cy="188.5" rx="19" ry="6.5"/><path d="M300 188.5V219.5A19 6.5 0 0 0 338 219.5V188.5"/><path class="thin" d="M300 204A19 6.5 0 0 0 338 204"/><rect x="374" y="186" width="50" height="38" rx="4"/>
</g>
<text class="t-hand" x="100" y="236" text-anchor="middle" style="font-size:15px;">the browser</text><text class="t-hand" x="254" y="64" text-anchor="middle" style="font-size:15px;">JavaScript</text><text class="t-hand" x="319" y="166" text-anchor="middle" style="font-size:13px;">files</text><text class="t-hand" x="398" y="166" text-anchor="middle" style="font-size:13px;">servers</text><text class="t-hand" x="319" y="242" text-anchor="middle" style="font-size:13px;">databases</text><text class="t-code t-chalk" x="388" y="210" text-anchor="start" style="font-size:13px;">&gt;_</text><text class="t-hand" x="399" y="242" text-anchor="middle" style="font-size:13px;">command line</text>

</svg>
<figcaption>Node.js opens the cage. JavaScript can now reach files, servers, databases and the command line.</figcaption>
</figure>

With Node.js, JavaScript can build servers, read and write files, communicate with databases, expose APIs, process data, handle network communication, and run as command-line tools. This course explains Node.js from its basic foundations all the way down to its internal architecture.

### Why Node.js for servers?

It would be easy to accept “Node.js is popular for backends” and move on. The better habit is to ask a more precise question.

> [!REMEMBER] The question to ask of any tool
> Not “Is it good?” but “What kind of problem is it suited to, and why?”

Node.js turns out to be particularly well suited to servers that spend most of their time *waiting* — for networks, databases and files — rather than calculating, for reasons the architecture section below makes clear. It is less suited to work that keeps the processor busy for long stretches. Understanding where a tool fits, and where it doesn’t, is the kind of reasoning this course is trying to build.

### Node.js and the browser

JavaScript can run in different environments, and it helps to keep three things apart:

- **JavaScript** is the language.
- **Node.js** is an environment in which that language runs, outside the browser.
- **A backend application** is something we build with that language, in that environment.

<figure class="sketch is-wide">
<svg viewBox="0 0 460 246" role="img" aria-label="Same actor, different stage. The language is JavaScript either way; what changes is what it can reach.">
<g class="washes">
<rect class="w-ochre" x="16" y="190" width="200" height="12"/><path class="w-red" d="M16 30H216V48Q203.5 62 191 48Q178.5 62 166 48Q153.5 62 141 48Q128.5 62 116 48Q103.5 62 91 48Q78.5 62 66 48Q53.5 62 41 48Q28.5 62 16 48Z"/><path class="w-red" d="M16 30H46Q38 120 46 190H16Z"/><path class="w-red" d="M216 30H186Q194 120 186 190H216Z"/><path class="w-blue" d="M77.6 139.2 Q90 132.2 102.4 139.2 L109.3 175.2 Q90 180.2 70.7 175.2 Z"/><rect class="w-sky" x="120" y="96" width="60" height="44" rx="6"/><rect class="w-ochre" x="244" y="190" width="200" height="12"/><path class="w-red" d="M244 30H444V48Q431.5 62 419 48Q406.5 62 394 48Q381.5 62 369 48Q356.5 62 344 48Q331.5 62 319 48Q306.5 62 294 48Q281.5 62 269 48Q256.5 62 244 48Z"/><path class="w-red" d="M244 30H274Q266 120 274 190H244Z"/><path class="w-red" d="M444 30H414Q422 120 414 190H444Z"/><path class="w-blue" d="M305.6 139.2 Q318 132.2 330.4 139.2 L337.3 175.2 Q318 180.2 298.7 175.2 Z"/><rect class="w-ochre" x="352" y="128" width="32" height="62" rx="2"/><rect class="w-grey" x="389" y="138" width="22" height="52" rx="4"/>
</g>
<g class="ink">
<rect x="16" y="30" width="200" height="172" rx="2"/><path d="M16 190H216"/><path d="M16 48Q28.5 62 41 48Q53.5 62 66 48Q78.5 62 91 48Q103.5 62 116 48Q128.5 62 141 48Q153.5 62 166 48Q178.5 62 191 48Q203.5 62 216 48"/><path d="M46 48Q38 120 46 190M186 48Q194 120 186 190"/><path class="thin" d="M36 196h30M96 196h40M166 196h30"/><circle cx="90" cy="125.6" r="9.6"/><path d="M77.6 139.2 Q90 132.2 102.4 139.2 L109.3 175.2 Q90 180.2 70.7 175.2 Z"/><path d="M83.8 177.2V190M96.2 177.2V190M83.8 190h5M96.2 190h5"/><circle class="solid" cx="94" cy="124.5" r="1.3"/><path class="thin" d="M99.1 126.1q2.6 1.6 0 3.4"/><rect x="120" y="96" width="60" height="44" rx="6"/><path d="M120 107H180"/><circle cx="128" cy="101.5" r="1.8"/><circle cx="135" cy="101.5" r="1.8"/><circle cx="142" cy="101.5" r="1.8"/><path class="thin" d="M128 118h40M128 126h30"/><path d="M166 150l0 16l4 -4l4 7l3 -1.5l-4 -7h6z"/><rect x="244" y="30" width="200" height="172" rx="2"/><path d="M244 190H444"/><path d="M244 48Q256.5 62 269 48Q281.5 62 294 48Q306.5 62 319 48Q331.5 62 344 48Q356.5 62 369 48Q381.5 62 394 48Q406.5 62 419 48Q431.5 62 444 48"/><path d="M274 48Q266 120 274 190M414 48Q422 120 414 190"/><path class="thin" d="M264 196h30M324 196h40M394 196h30"/><circle cx="318" cy="125.6" r="9.6"/><path d="M305.6 139.2 Q318 132.2 330.4 139.2 L337.3 175.2 Q318 180.2 298.7 175.2 Z"/><path d="M311.8 177.2V190M324.2 177.2V190M311.8 190h5M324.2 190h5"/><circle class="solid" cx="322" cy="124.5" r="1.3"/><path class="thin" d="M327.1 126.1q2.6 1.6 0 3.4"/><rect x="352" y="128" width="32" height="62" rx="2"/><path class="thin" d="M352 148h32M352 168h32"/><path d="M363 138h10M363 158h10M363 178h10"/><rect x="389" y="138" width="22" height="52" rx="4"/><rect class="thin" x="394" y="145" width="12" height="8.7" rx="2"/><circle class="solid" cx="402" cy="149.3" r="1.6"/><path class="thin" d="M398 149.3h7.7"/><rect class="thin" x="394" y="157.7" width="12" height="8.7" rx="2"/><circle class="solid" cx="402" cy="162" r="1.6"/><path class="thin" d="M398 162h7.7"/><rect class="thin" x="394" y="170.3" width="12" height="8.7" rx="2"/><circle class="solid" cx="402" cy="174.7" r="1.6"/><path class="thin" d="M398 174.7h7.7"/><path d="M393 190v3M407 190v3"/>
</g>
<text class="t-code" x="90" y="153" text-anchor="middle" style="font-size:9px;font-weight:700">JS</text><text class="t-hand" x="116" y="228" text-anchor="middle" style="font-size:16px;">in the browser</text><text class="t-code" x="318" y="153" text-anchor="middle" style="font-size:9px;font-weight:700">JS</text><text class="t-hand" x="344" y="228" text-anchor="middle" style="font-size:16px;">in Node.js</text>

</svg>
<figcaption>Same actor, different stage. The language is JavaScript either way; what changes is what it can reach.</figcaption>
</figure>

::: tabs
- **The browser**

  Designed for interacting with web pages. Provides **browser APIs**, such as the DOM for changing what a page shows. Runs inside the browser’s security sandbox. Mostly deals with pages and the person using them.
- **Node.js**

  Designed for running JavaScript outside browsers. Provides **Node.js APIs**, such as the filesystem and HTTP servers. Runs as an ordinary program, within the operating system’s permissions. Mostly deals with files, servers, databases and networks.
:::

The language is largely the same in both; the surrounding environment is very different. A browser has `document`, a handle on the current web page, which doesn’t exist in Node.js. Node.js has `fs`, for working with files, which doesn’t exist in browsers. Keeping “language” and “environment” separate in your head prevents a great deal of confusion later, when we meet modules, APIs and behaviour that only exists in one place.

> [!WARNING] A common confusion
> Node.js is not a programming language. Your code is JavaScript; Node.js is the place it runs.

### Third-party modules

Very few applications are written entirely from scratch. Developers publish reusable packages that solve common problems, and other developers install them into their own projects.

<figure class="sketch">
<svg viewBox="0 0 440 246" role="img" aria-label="Why make every part yourself? Most apps are assembled from good parts other people share.">
<g class="washes">
<rect class="w-paper" x="160" y="18" width="120" height="24" rx="4"/><rect class="w-red" x="40" y="60" width="62" height="32" rx="3"/><rect class="w-blue" x="112" y="60" width="62" height="32" rx="3"/><rect class="w-green" x="184" y="60" width="62" height="32" rx="3"/><rect class="w-ochre" x="256" y="60" width="62" height="32" rx="3"/><rect class="w-sky" x="328" y="60" width="62" height="32" rx="3"/><rect class="w-grey" x="74" y="120" width="62" height="32" rx="3"/><rect class="w-ochre" x="146" y="120" width="62" height="32" rx="3"/><rect class="w-red" x="218" y="120" width="62" height="32" rx="3"/><rect class="w-green" x="290" y="120" width="62" height="32" rx="3"/><rect class="w-ochre" x="288" y="196" width="120" height="42" rx="3"/><rect class="w-red" x="300" y="184" width="30" height="14" rx="2"/><rect class="w-green" x="336" y="186" width="30" height="12" rx="2"/><path class="w-green" d="M59.2 194.6 Q70 187.6 80.8 194.6 L86.7 225.2 Q70 230.2 53.3 225.2 Z"/>
</g>
<g class="ink">
<rect x="160" y="18" width="120" height="24" rx="4"/><path class="thin" d="M180 18L190 6H250L260 18"/><path d="M30 92H410"/><path class="thin" d="M44 92l-6 10M396 92l6 10"/><rect x="40" y="60" width="62" height="32" rx="3"/><path class="thin" d="M46 60l4 -5h42l4 5"/><rect x="112" y="60" width="62" height="32" rx="3"/><path class="thin" d="M118 60l4 -5h42l4 5"/><rect x="184" y="60" width="62" height="32" rx="3"/><path class="thin" d="M190 60l4 -5h42l4 5"/><rect x="256" y="60" width="62" height="32" rx="3"/><path class="thin" d="M262 60l4 -5h42l4 5"/><rect x="328" y="60" width="62" height="32" rx="3"/><path class="thin" d="M334 60l4 -5h42l4 5"/><path d="M30 152H410"/><path class="thin" d="M44 152l-6 10M396 152l6 10"/><rect x="74" y="120" width="62" height="32" rx="3"/><path class="thin" d="M80 120l4 -5h42l4 5"/><rect x="146" y="120" width="62" height="32" rx="3"/><path class="thin" d="M152 120l4 -5h42l4 5"/><rect x="218" y="120" width="62" height="32" rx="3"/><path class="thin" d="M224 120l4 -5h42l4 5"/><rect x="290" y="120" width="62" height="32" rx="3"/><path class="thin" d="M296 120l4 -5h42l4 5"/><rect x="288" y="196" width="120" height="42" rx="3"/><path class="thin" d="M288 210H408"/><rect x="300" y="184" width="30" height="14" rx="2"/><rect x="336" y="186" width="30" height="12" rx="2"/><path class="dash" d="M146 96 Q239.9 109.5 290 190M290 190L283.2 185.7M290 190L289.1 182"/><circle cx="70" cy="182.3" r="8.3"/><path d="M59.2 194.6 Q70 187.6 80.8 194.6 L86.7 225.2 Q70 230.2 53.3 225.2 Z"/><path d="M64.6 227.2V238M75.4 227.2V238M64.6 238h5M75.4 238h5"/><circle class="solid" cx="73.5" cy="181.3" r="1.3"/><path class="thin" d="M77.9 182.8q2.6 1.6 0 3.4"/><path d="M79.7 199.6L100.9 192.6"/><circle cx="100.9" cy="192.6" r="2.4"/>
</g>
<text class="t-hand" x="220" y="35" text-anchor="middle" style="font-size:14px;">shared packages</text><text class="t-hand" x="71" y="80" text-anchor="middle" style="font-size:13px;">routing</text><text class="t-hand" x="143" y="80" text-anchor="middle" style="font-size:13px;">validation</text><text class="t-hand" x="215" y="80" text-anchor="middle" style="font-size:13px;">auth</text><text class="t-hand" x="287" y="80" text-anchor="middle" style="font-size:13px;">logging</text><text class="t-hand" x="359" y="80" text-anchor="middle" style="font-size:13px;">testing</text><text class="t-hand" x="105" y="140" text-anchor="middle" style="font-size:13px;">database</text><text class="t-hand" x="177" y="140" text-anchor="middle" style="font-size:13px;">files</text><text class="t-hand" x="249" y="140" text-anchor="middle" style="font-size:13px;">security</text><text class="t-hand" x="321" y="140" text-anchor="middle" style="font-size:13px;">dates</text><text class="t-hand" x="348" y="230" text-anchor="middle" style="font-size:15px;">your app</text>

</svg>
<figcaption>Why make every part yourself? Most apps are assembled from good parts other people share.</figcaption>
</figure>

Packages exist for routing requests, accessing databases, validating data, authentication, logging, testing, processing files and security, among many others. The skill being taught isn’t just how to install one. It is how software is **assembled from smaller, reusable parts** — and, eventually, how to judge which parts deserve a place in your project.

### The filesystem

The **filesystem** is the part of the operating system that organises information into files and folders (also called directories). Node.js can work with it directly: read files, create them, write and modify them, delete them, and look inside directories.

<figure class="sketch">
<svg viewBox="0 0 440 246" role="img" aria-label="The filesystem is the computer’s filing cabinet, and Node.js can open every drawer.">
<g class="washes">
<rect class="w-grey" x="130" y="44" width="110" height="186" rx="4"/><rect class="w-grey" x="118" y="26" width="134" height="52" rx="3"/><rect class="w-ochre" x="132" y="12" width="22" height="20" rx="2"/><rect class="w-yellow" x="160" y="8" width="22" height="24" rx="2"/><rect class="w-ochre" x="190" y="14" width="22" height="18" rx="2"/><rect class="w-sky" x="218" y="10" width="22" height="22" rx="2"/><path class="w-yellow" d="M336 114Q332 98 316 99Q300 100 299 114Q302 126 318 126Q332 126 336 114Z"/><path class="w-orange" d="M324 110Q320 90 306 94Q316 102 314 116Q320 114 324 110Z"/><path class="w-orange" d="M335 112L349 103L347 119Z"/><path class="w-paper" d="M336 120H362L370 128V164H336Z"/>
</g>
<g class="ink">
<rect x="130" y="44" width="110" height="186" rx="4"/><rect x="118" y="26" width="134" height="52" rx="3"/><rect x="132" y="12" width="22" height="20" rx="2"/><rect x="160" y="8" width="22" height="24" rx="2"/><rect x="190" y="14" width="22" height="18" rx="2"/><rect x="218" y="10" width="22" height="22" rx="2"/><rect x="130" y="100" width="110" height="60" rx="2"/><rect x="130" y="166" width="110" height="60" rx="2"/><path class="thick" d="M170 56h30M170 128h30M170 194h30"/><path d="M140 230v6M230 230v6"/><path d="M336 114Q332 98 316 99Q300 100 299 114Q302 126 318 126Q332 126 336 114Z"/><path d="M324 110Q320 90 306 94Q316 102 314 116Q320 114 324 110Z"/><path d="M335 112L349 103L347 119Z"/><path d="M299 109L291 112L299 115"/><circle class="solid" cx="307" cy="108" r="1.6"/><path class="thin" d="M321 126v6M313 126v6"/><path d="M336 120H362L370 128V164H336Z"/><path class="thin" d="M362 120V128H370"/><path class="thin" d="M342 132h22"/><path class="thin" d="M342 140.7h16"/><path class="thin" d="M342 149.3h22"/><path class="thin" d="M342 158h16"/><path class="dash" d="M252 40 Q286.3 56.5 300 92M300 92L294.9 87.2M300 92L300.6 85"/>
</g>
<text class="t-hand" x="185" y="72" text-anchor="middle" style="font-size:13px;">config</text><text class="t-hand" x="185" y="146" text-anchor="middle" style="font-size:13px;">uploads</text><text class="t-hand" x="185" y="212" text-anchor="middle" style="font-size:13px;">logs</text><text class="t-hand" x="370" y="190" text-anchor="middle" style="font-size:14px;">read, write, create, delete</text>

</svg>
<figcaption>The filesystem is the computer’s filing cabinet, and Node.js can open every drawer.</figcaption>
</figure>

Servers do this all the time: reading configuration, handling uploaded files, writing logs, storing documents. Files and databases serve different purposes, though. A file is good for configuration, logs and certain kinds of data; a database is built to organise, search, update and protect structured data at scale. A backend usually needs both.

## Inside Node.js: the event loop and the thread pool

Running code is one thing. Running a server that must handle thousands of requests is another. Much of a server’s work involves waiting: for a database to reply, a file to be read, another service to answer over the network. If the program sat idle during every wait, it would waste nearly all its time.

Node.js is built around a different model, and understanding it is one of the real foundations of this course. The course examines Node’s internal architecture — the **event loop**, the **thread pool**, and what happens behind the scenes. Here is the first sketch of the layers involved:

<figure class="sketch stepper ">
<svg viewBox="0 0 440 470" role="img" aria-label="Step-through diagram: It all starts with your code: plain JavaScript you write. A JavaScript engine reads and runs it. Node uses V8, the same engine inside Google Chrome. The Node.js runtime wraps the engine and adds powers the language alone doesn’t have: files, networking, timers. The event loop keeps things moving, running each callback when its moment comes. And a small thread pool of helpers quietly does certain slow jobs off to the side.">
<g class="washes">
<g data-step="1"><rect class="w-paper" x="70" y="18" width="300" height="60" rx="14"/><path class="w-paper" d="M90 33H106L114 41V63H90Z"/></g>
<g data-step="2"><rect class="w-orange" x="70" y="112" width="300" height="60" rx="14"/><circle class="w-orange" cx="102" cy="142" r="14"/></g>
<g data-step="3"><rect class="w-sky" x="70" y="206" width="300" height="60" rx="14"/><rect class="w-red" x="87" y="230" width="30" height="18" rx="3"/></g>
<g data-step="4"><rect class="w-green" x="70" y="300" width="300" height="60" rx="14"/><circle class="w-sky" cx="102" cy="330" r="13"/></g>
<g data-step="5"><rect class="w-yellow" x="70" y="394" width="300" height="60" rx="14"/><circle class="w-green" cx="91" cy="417" r="4"/><circle class="w-green" cx="102" cy="417" r="4"/><circle class="w-green" cx="113" cy="417" r="4"/></g>
</g>
<g class="ink">
<g data-step="1"><rect x="70" y="18" width="300" height="60" rx="14"/><path d="M90 33H106L114 41V63H90Z"/><path class="thin" d="M106 33V41H114"/><path class="thin" d="M96 45h12"/><path class="thin" d="M96 51h6"/><path class="thin" d="M96 57h12"/></g>
<g data-step="2"><path d="M220 83 Q220 95 220 107M220 107L217 100.7M220 107L223 100.7"/><rect x="70" y="112" width="300" height="60" rx="14"/><circle cx="102" cy="142" r="14"/><path d="M104 133L97 143H103L100 151L108 140H102Z"/></g>
<g data-step="3"><path d="M220 177 Q220 189 220 201M220 201L217 194.7M220 201L223 194.7"/><rect x="70" y="206" width="300" height="60" rx="14"/><rect x="87" y="230" width="30" height="18" rx="3"/><path d="M96 230V225H108V230M87 237H117"/></g>
<g data-step="4"><path d="M220 271 Q220 283 220 295M220 295L217 288.7M220 295L223 288.7"/><rect x="70" y="300" width="300" height="60" rx="14"/><path d="M113 327A11 11 0 1 0 108 339M113 327l-6 -1M113 327l1.5 -6"/></g>
<g data-step="5"><path d="M220 365 Q220 377 220 389M220 389L217 382.7M220 389L223 382.7"/><rect x="70" y="394" width="300" height="60" rx="14"/><circle cx="91" cy="417" r="4"/><path d="M87 435Q91 418 95 435"/><circle cx="102" cy="417" r="4"/><path d="M98 435Q102 418 106 435"/><circle cx="113" cy="417" r="4"/><path d="M109 435Q113 418 117 435"/></g>
</g>
<g data-step="1"><text class="t-title" x="132" y="45" text-anchor="start">Your JavaScript code</text><text class="t-sub" x="132" y="63" text-anchor="start">what you write</text></g>
<g data-step="2"><text class="t-title" x="132" y="139" text-anchor="start">JavaScript engine</text><text class="t-sub" x="132" y="157" text-anchor="start">V8 reads and runs it</text></g>
<g data-step="3"><text class="t-title" x="132" y="233" text-anchor="start">Node.js runtime</text><text class="t-sub" x="132" y="251" text-anchor="start">adds files, network, timers</text></g>
<g data-step="4"><text class="t-title" x="132" y="327" text-anchor="start">Event loop</text><text class="t-sub" x="132" y="345" text-anchor="start">runs each callback in turn</text></g>
<g data-step="5"><text class="t-title" x="132" y="421" text-anchor="start">Thread pool</text><text class="t-sub" x="132" y="439" text-anchor="start">helpers for some slow jobs</text></g>

</svg>
<ol class="stepper-steps"><li>It all starts with <strong>your code</strong>: plain JavaScript you write.</li><li>A <strong>JavaScript engine</strong> reads and runs it. Node uses V8, the same engine inside Google Chrome.</li><li>The <strong>Node.js runtime</strong> wraps the engine and adds powers the language alone doesn’t have: files, networking, timers.</li><li>The <strong>event loop</strong> keeps things moving, running each callback when its moment comes.</li><li>And a small <strong>thread pool</strong> of helpers quietly does certain slow jobs off to the side.</li></ol>
<figcaption>The layers of Node.js, from your code down to the helpers. A first sketch; the architecture lectures fill in the detail.</figcaption>
</figure>

### A misleading sentence

You will often hear that “Node.js is single-threaded”. From that, it is tempting to conclude that Node.js can only do one thing at a time. That conclusion is wrong.

A **thread** is a single sequence of instructions being carried out by the processor. Your JavaScript does run on one main thread. But the slow work it starts — waiting on the network, reading a file — is not done by that thread. It is handed to the operating system, or to a small group of helper threads, while the main thread carries on with other work.

<figure class="sketch is-wide">
<svg viewBox="0 0 470 286" role="img" aria-label="The chef never stands waiting by an oven. Slow jobs go to helpers; when one is done, a ticket goes on the rail and the chef picks it up next.">
<g class="washes">
<rect class="w-ochre" x="20" y="214" width="430" height="12"/><rect class="w-paper" x="142" y="50" width="24" height="30" rx="1"/><rect class="w-paper" x="176" y="50" width="24" height="30" rx="1"/><rect class="w-paper" x="210" y="50" width="24" height="30" rx="1"/><rect class="w-paper" x="244" y="50" width="24" height="30" rx="1"/><rect class="w-paper" x="278" y="50" width="24" height="30" rx="1"/><rect class="w-paper" x="312" y="50" width="24" height="30" rx="1"/><path class="w-paper" d="M215.9 155.8 Q230 148.8 244.1 155.8 L251.9 197.2 Q230 202.2 208.1 197.2 Z"/><path class="w-paper" d="M220.7 134.4V124.5a6 6 0 0 1 3.8 -9.8a7.1 7.1 0 0 1 10.9 -2.2a6 6 0 0 1 3.8 12V134.4Z"/><rect class="w-grey" x="150" y="160" width="160" height="10" rx="2"/><ellipse class="w-green" cx="176" cy="156" rx="16" ry="4"/><rect class="w-sky" x="30" y="96" width="64" height="52" rx="3"/><rect class="w-paper" x="40" y="104" width="14" height="12" rx="1"/><rect class="w-paper" x="62" y="104" width="14" height="12" rx="1"/><rect class="w-grey" x="344" y="150" width="44" height="64" rx="3"/><rect class="w-orange" x="352" y="170" width="28" height="22" rx="2"/><rect class="w-grey" x="398" y="150" width="44" height="64" rx="3"/><rect class="w-orange" x="406" y="170" width="28" height="22" rx="2"/><path class="w-green" d="M384.3 120 Q392 113 399.7 120 L404 150 Q392 155 380 150 Z"/><path class="w-paper" d="M386.9 106.4V101a3.3 3.3 0 0 1 2.1 -5.4a3.9 3.9 0 0 1 6 -1.2a3.3 3.3 0 0 1 2.1 6.6V106.4Z"/>
</g>
<g class="ink">
<path d="M20 214H450"/><path class="thin" d="M20 226H450"/><path class="thick" d="M130 46H330"/><rect x="142" y="50" width="24" height="30" rx="1"/><path class="thin" d="M147 60h14M147 67h10"/><rect x="176" y="50" width="24" height="30" rx="1"/><path class="thin" d="M181 60h14M181 67h10"/><rect x="210" y="50" width="24" height="30" rx="1"/><path class="thin" d="M215 60h14M215 67h10"/><rect x="244" y="50" width="24" height="30" rx="1"/><path class="thin" d="M249 60h14M249 67h10"/><rect x="278" y="50" width="24" height="30" rx="1"/><path class="thin" d="M283 60h14M283 67h10"/><rect x="312" y="50" width="24" height="30" rx="1"/><path class="thin" d="M317 60h14M317 67h10"/><circle cx="230" cy="140.9" r="10.9"/><path d="M215.9 155.8 Q230 148.8 244.1 155.8 L251.9 197.2 Q230 202.2 208.1 197.2 Z"/><path d="M222.9 199.2V214M237.1 199.2V214M222.9 214h-5M237.1 214h-5"/><circle class="solid" cx="225.4" cy="139.6" r="1.3"/><path class="thin" d="M219.6 141.4q-2.6 1.6 0 3.4"/><path d="M220.7 134.4V124.5a6 6 0 0 1 3.8 -9.8a7.1 7.1 0 0 1 10.9 -2.2a6 6 0 0 1 3.8 12V134.4Z"/><path d="M217.3 160.8Q203.5 166.8 193 161.8"/><circle cx="193" cy="161.8" r="2.6"/><rect x="150" y="160" width="160" height="10" rx="2"/><ellipse cx="176" cy="156" rx="16" ry="4"/><path class="thin" d="M168 150q4-8 8 0q4-8 8 0"/><rect x="30" y="96" width="64" height="52" rx="3"/><path class="thin" d="M30 122h64"/><rect class="thin" x="40" y="104" width="14" height="12" rx="1"/><rect class="thin" x="62" y="104" width="14" height="12" rx="1"/><path class="dash" d="M96 112 Q109.7 82.3 140 70M140 70L136 74.5M140 70L134 69.6"/><rect x="344" y="150" width="44" height="64" rx="3"/><rect x="352" y="170" width="28" height="22" rx="2"/><circle cx="356" cy="160" r="2.5"/><circle cx="376" cy="160" r="2.5"/><rect x="398" y="150" width="44" height="64" rx="3"/><rect x="406" y="170" width="28" height="22" rx="2"/><circle cx="410" cy="160" r="2.5"/><circle cx="430" cy="160" r="2.5"/><circle cx="392" cy="110" r="6"/><path d="M384.3 120 Q392 113 399.7 120 L404 150 Q392 155 380 150 Z"/><circle class="solid" cx="389.5" cy="109.3" r="1.3"/><path class="thin" d="M386.3 110.5q-2.6 1.6 0 3.4"/><path d="M386.9 106.4V101a3.3 3.3 0 0 1 2.1 -5.4a3.9 3.9 0 0 1 6 -1.2a3.3 3.3 0 0 1 2.1 6.6V106.4Z"/><path class="dash" d="M344 108q-30-40-90-50"/><path class="thin" d="M254 58l9 -3M254 58l7 6"/>
</g>
<text class="t-hand" x="230" y="32" text-anchor="middle" style="font-size:15px;">the ticket rail</text><text class="t-hand" x="230" y="250" text-anchor="middle" style="font-size:16px;">one chef</text><text class="t-sub" x="230" y="268" text-anchor="middle" style="font-size:12.5px;">your JavaScript</text><text class="t-hand" x="62" y="176" text-anchor="middle" style="font-size:14px;">orders arrive</text><text class="t-hand" x="388" y="250" text-anchor="middle" style="font-size:16px;">helpers at the ovens</text><text class="t-sub" x="388" y="268" text-anchor="middle" style="font-size:12.5px;">OS and thread pool</text><text class="t-hand" x="318" y="116" text-anchor="start" style="font-size:15px;">ding!</text>

</svg>
<figcaption>The chef never stands waiting by an oven. Slow jobs go to helpers; when one is done, a ticket goes on the rail and the chef picks it up next.</figcaption>
</figure>

The kitchen is a useful picture: one chef cooks, and never stands waiting by an oven. Slow jobs go to the ovens and helpers; when one is ready, a ticket goes up on the rail, and the chef takes it next. Like all analogies, it simplifies. What actually happens is described below.

### The event loop

The **event loop** is the mechanism at the heart of Node.js. It repeatedly checks for work that is ready — a timer that has fired, data that has arrived, a file read that has finished — and runs the JavaScript function (the **callback**) that was registered to handle it, one at a time, on the main thread.

This lets a single Node.js process keep many operations in progress at once without you creating and managing threads by hand. It is central to how Node handles network requests, timers, callbacks, input and output, and many simultaneous requests. Later in the course we study it properly: what it is, why it exists, what it does — and, just as important, what it does not do.

### The thread pool

Not all slow work is handled the same way. Network operations are mostly handled directly by the operating system. Some other operations — many filesystem tasks, for example, along with some cryptography and compression — are passed to a **thread pool**: a small, fixed group of worker threads provided by **libuv**, the library underneath Node.js (four threads by default). They do that work away from the main thread, so your JavaScript isn’t blocked while it happens.

So Node.js is not simply one instruction after another, with everything frozen whenever something takes time. It is a cooperation between your JavaScript, the event loop, the operating system and the thread pool. The full picture is more nuanced, and needs its own lectures and diagrams.

> [!WARNING] Single-threaded does not mean one request at a time
> “Single-threaded” describes where your JavaScript runs. Serving many requests at once is precisely what Node.js is built to do well.

## Events, real-time communication and buffers

Two parts of Node.js show particularly clearly where it is powerful: **events** and **buffers**. Neither is a miscellaneous extra. Events are how Node deals with things *happening*; buffers are how it deals with raw data *arriving*.

### Events and event emitters

An **event** is a record that something has happened: a user registered, a payment succeeded, a file finished uploading, a connection opened, a message arrived, a task finished.

Suppose several parts of an application care when a user registers: one sends a welcome email, one updates records, one counts sign-ups. If the registration code had to call each of them directly, it would need to know every one of them, and every new feature would mean editing it. An event-based design avoids this. One part **announces** that something happened; any number of other parts **react**, without the announcer knowing who they are.

<figure class="sketch stepper ">
<svg viewBox="0 0 460 300" role="img" aria-label="Step-through diagram: Listeners sign up for the news they care about, with on(&quot;userRegistered&quot;). Something happens, and the crier announces it: emit(&quot;userRegistered&quot;). Every listener reacts in its own way: one sends a welcome email, one updates the records, one counts sign-ups. The crier never needs to know who they are.">
<g class="washes">
<rect class="w-ochre" x="52" y="236" width="76" height="22" rx="2"/><path class="w-red" d="M76.2 179.3 Q90 172.3 103.8 179.3 L111.4 219.6 Q90 224.6 68.6 219.6 Z"/><path class="w-slate" d="M74 160.4Q90 136.9 106 160.4Q90 155.1 74 160.4Z"/>
<g data-step="2"><path class="w-yellow" d="M108.55199999999999 157.32Q109.55199999999999 139.32 117.55199999999999 139.32Q125.55199999999999 139.32 126.55199999999999 157.32Z"/><rect class="w-paper" x="130" y="34" width="168" height="34" rx="6"/></g>
<path class="w-blue" d="M257.6 216.1 Q268 209.1 278.4 216.1 L284.1 245.6 Q268 250.6 251.9 245.6 Z"/><path class="w-green" d="M329.6 216.1 Q340 209.1 350.4 216.1 L356.1 245.6 Q340 250.6 323.9 245.6 Z"/><path class="w-ochre" d="M401.6 216.1 Q412 209.1 422.4 216.1 L428.1 245.6 Q412 250.6 395.9 245.6 Z"/>
<g data-step="3"><rect class="w-yellow" x="254" y="159" width="28" height="17.9" rx="2"/><rect class="w-paper" x="326" y="156" width="28" height="22" rx="1"/><rect class="w-paper" x="400" y="156" width="26" height="24" rx="1"/><rect class="w-blue" x="404" y="168" width="4" height="9"/><rect class="w-red" x="410" y="162" width="4" height="15"/><rect class="w-green" x="416" y="165" width="4" height="12"/></g>
</g>
<g class="ink">
<path d="M10 258H450"/><rect x="52" y="236" width="76" height="22" rx="2"/><path class="thin" d="M60 246h60"/><circle cx="90" cy="164.7" r="10.7"/><path d="M76.2 179.3 Q90 172.3 103.8 179.3 L111.4 219.6 Q90 224.6 68.6 219.6 Z"/><path d="M83.1 221.6V236M96.9 221.6V236M83.1 236h5M96.9 236h5"/><circle class="solid" cx="94.5" cy="163.4" r="1.3"/><path class="thin" d="M100.1 165.2q2.6 1.6 0 3.4"/><path d="M74 160.4Q90 136.9 106 160.4Q90 155.1 74 160.4Z"/><path d="M101.7 182.3Q115.8 175.3 117.6 161.3"/><circle cx="117.6" cy="161.3" r="2.6"/>
<g data-step="2"><path d="M108.55199999999999 157.32Q109.55199999999999 139.32 117.55199999999999 139.32Q125.55199999999999 139.32 126.55199999999999 157.32Z"/><path class="thin" d="M133.552 139.32q8 8 0 18M141.552 133.32q12 14 0 30M101.55199999999999 139.32q-8 8 0 18"/><path d="M130 40Q130 34 136 34H292Q298 34 298 40V62Q298 68 292 68H136Q130 68 130 62Z"/><path class="thin" d="M124 36q-6 14 6 30M304 36q6 14-6 30"/></g>
<circle cx="268" cy="204.1" r="8.1"/><path d="M257.6 216.1 Q268 209.1 278.4 216.1 L284.1 245.6 Q268 250.6 251.9 245.6 Z"/><path d="M262.8 247.6V258M273.2 247.6V258M262.8 258h-5M273.2 258h-5"/><circle class="solid" cx="264.6" cy="203.1" r="1.3"/><path class="thin" d="M260.3 204.6q-2.6 1.6 0 3.4"/>
<g data-only="1"><path class="dash" d="M254 214Q194.0 176 130 190"/></g>
<circle cx="340" cy="204.1" r="8.1"/><path d="M329.6 216.1 Q340 209.1 350.4 216.1 L356.1 245.6 Q340 250.6 323.9 245.6 Z"/><path d="M334.8 247.6V258M345.2 247.6V258M334.8 258h-5M345.2 258h-5"/><circle class="solid" cx="336.6" cy="203.1" r="1.3"/><path class="thin" d="M332.3 204.6q-2.6 1.6 0 3.4"/>
<g data-only="1"><path class="dash" d="M326 214Q230.0 176 130 190"/></g>
<circle cx="412" cy="204.1" r="8.1"/><path d="M401.6 216.1 Q412 209.1 422.4 216.1 L428.1 245.6 Q412 250.6 395.9 245.6 Z"/><path d="M406.8 247.6V258M417.2 247.6V258M406.8 258h-5M417.2 258h-5"/><circle class="solid" cx="408.6" cy="203.1" r="1.3"/><path class="thin" d="M404.3 204.6q-2.6 1.6 0 3.4"/>
<g data-only="1"><path class="dash" d="M398 214Q266.0 176 130 190"/></g>
<g data-step="3"><rect x="254" y="159" width="28" height="17.9" rx="2"/><path class="thin" d="M254 159L268 170.2L282 159"/><rect x="326" y="156" width="28" height="22" rx="1"/><path class="thin" d="M340 156v22M330 164h7M330 170h7M344 164h6"/><path class="thin" d="M343 171l3 3 6-7"/><rect x="400" y="156" width="26" height="24" rx="1"/></g>
</g>
<g data-step="2"><text class="t-num" x="214" y="57" text-anchor="middle" style="font-size:17px;">userRegistered!</text></g>
<text class="t-hand" x="268" y="284" text-anchor="middle" style="font-size:14px;">email</text><text class="t-hand" x="340" y="284" text-anchor="middle" style="font-size:14px;">records</text><text class="t-hand" x="412" y="284" text-anchor="middle" style="font-size:14px;">stats</text>
<g data-only="1"><text class="t-code" x="340" y="120" text-anchor="middle" style="font-size:12px;">on("userRegistered")</text></g>

</svg>
<ol class="stepper-steps"><li>Listeners sign up for the news they care about, with <code>on("userRegistered")</code>.</li><li>Something happens, and the crier announces it: <code>emit("userRegistered")</code>.</li><li>Every listener reacts in its own way: one sends a welcome email, one updates the records, one counts sign-ups. The crier never needs to know who they are.</li></ol>
<figcaption>An event emitter is a town crier: one announcement, any number of people reacting.</figcaption>
</figure>

Node.js provides this through **event emitters**. Conceptually, an emitter lets you register listeners for a named event, emit that event, and have every listener for it run:

```js
// A conceptual example
eventEmitter.on("userRegistered", () => {
  console.log("A new user has registered");
});

eventEmitter.emit("userRegistered");
```

`on` registers a listener: “when this happens, run this function”. `emit` announces that it has happened. The syntax is the easy part. What matters is the separation between the code that announces an occurrence and the code that reacts to it, which keeps parts of a system independent of one another.

### Real-time communication

Most web traffic follows a strict rhythm: the client sends a request, the server processes it, the server sends a response, and the exchange is over. A chat application needs something different.

<div class="sketch-row">
<figure class="sketch">
<svg viewBox="0 0 220 180" role="img" aria-label="A letter: one question, one answer, done. That’s ordinary request and response.">
<g class="washes">
<path class="w-red" d="M150 162V92a14 14 0 0 1 28 0v70Z"/><rect class="w-paper" x="30" y="70" width="70" height="46" rx="3"/>
</g>
<g class="ink">
<path d="M150 162V92a14 14 0 0 1 28 0v70Z"/><path class="thick" d="M156 104h16"/><path d="M10 162H210"/><rect x="30" y="70" width="70" height="46" rx="3"/><path class="thin" d="M30 70l35 26 35-26"/><path class="dash" d="M104 96 Q126.1 91.1 146 102M146 102L140 101.7M146 102L142.5 97.1"/>
</g>
<text class="t-hand" x="66" y="140" text-anchor="middle" style="font-size:15px;">ask</text><text class="t-hand" x="164" y="54" text-anchor="middle" style="font-size:14px;">answer, done</text>

</svg>
<figcaption>A letter: one question, one answer, done. That’s ordinary request and response.</figcaption>
</figure>
<figure class="sketch">
<svg viewBox="0 0 220 180" role="img" aria-label="A phone call: the line stays open and both sides can speak at any moment. That’s real-time.">
<g class="washes">
<path class="w-blue" d="M32.9 117.2 Q44 110.2 55.1 117.2 L61.2 148.8 Q44 153.8 26.8 148.8 Z"/><path class="w-green" d="M164.9 117.2 Q176 110.2 187.1 117.2 L193.2 148.8 Q176 153.8 158.8 148.8 Z"/><path class="w-grey" d="M60 104l10-6 6 10-10 6z"/><path class="w-grey" d="M160 104l-10-6-6 10 10 6z"/>
</g>
<g class="ink">
<circle cx="44" cy="104.6" r="8.6"/><path d="M32.9 117.2 Q44 110.2 55.1 117.2 L61.2 148.8 Q44 153.8 26.8 148.8 Z"/><path d="M38.5 150.8V162M49.5 150.8V162M38.5 162h5M49.5 162h5"/><circle class="solid" cx="47.6" cy="103.6" r="1.3"/><path class="thin" d="M52.2 105.1q2.6 1.6 0 3.4"/><circle cx="176" cy="104.6" r="8.6"/><path d="M164.9 117.2 Q176 110.2 187.1 117.2 L193.2 148.8 Q176 153.8 158.8 148.8 Z"/><path d="M170.5 150.8V162M181.5 150.8V162M170.5 162h-5M181.5 162h-5"/><circle class="solid" cx="172.4" cy="103.6" r="1.3"/><path class="thin" d="M167.8 105.1q-2.6 1.6 0 3.4"/><path d="M60 104l10-6 6 10-10 6zM160 104l-10-6-6 10 10 6z"/><path class="thin" d="M74 102Q110 130 146 102"/><path d="M10 162H210"/>
</g>
<text class="t-hand" x="110" y="50" text-anchor="middle" style="font-size:13px;">hello… hi!… still there?</text>

</svg>
<figcaption>A phone call: the line stays open and both sides can speak at any moment. That’s real-time.</figcaption>
</figure>
</div>

When you send a chat message, another person must receive it immediately, without having asked for it. Communication has to continue in both directions, over a connection that stays open. Systems like this are called **real-time systems**, and Node’s event model is the foundation for understanding how the core of a chat application works:

<figure class="sketch stepper ">
<svg viewBox="0 0 440 280" role="img" aria-label="Step-through diagram: User A types “Hello!” and sends it down their open connection. The server receives it as a message event and decides who should get it. It pushes the message straight on to User B, who never had to ask for it.">
<g class="washes">
<path class="w-blue" d="M47.6 179.2 Q60 172.2 72.4 179.2 L79.3 215.2 Q60 220.2 40.7 215.2 Z"/><path class="w-green" d="M367.6 179.2 Q380 172.2 392.4 179.2 L399.3 215.2 Q380 220.2 360.7 215.2 Z"/><rect class="w-grey" x="197" y="138" width="46" height="76" rx="4"/>
<g data-only="1"><rect class="w-yellow" x="32" y="84" width="76" height="28" rx="10"/></g>
<g data-only="2"><rect class="w-yellow" x="182" y="76" width="76" height="28" rx="10"/></g>
<g data-only="3"><rect class="w-yellow" x="332" y="84" width="76" height="28" rx="10"/></g>
</g>
<g class="ink">
<circle cx="60" cy="165.6" r="9.6"/><path d="M47.6 179.2 Q60 172.2 72.4 179.2 L79.3 215.2 Q60 220.2 40.7 215.2 Z"/><path d="M53.8 217.2V230M66.2 217.2V230M53.8 230h5M66.2 230h5"/><circle class="solid" cx="64" cy="164.5" r="1.3"/><path class="thin" d="M69.1 166.1q2.6 1.6 0 3.4"/><circle cx="380" cy="165.6" r="9.6"/><path d="M367.6 179.2 Q380 172.2 392.4 179.2 L399.3 215.2 Q380 220.2 360.7 215.2 Z"/><path d="M373.8 217.2V230M386.2 217.2V230M373.8 230h-5M386.2 230h-5"/><circle class="solid" cx="376" cy="164.5" r="1.3"/><path class="thin" d="M370.9 166.1q-2.6 1.6 0 3.4"/><rect x="197" y="138" width="46" height="76" rx="4"/><rect class="thin" x="202" y="145" width="36" height="16.7" rx="2"/><circle class="solid" cx="234" cy="153.3" r="1.6"/><path class="thin" d="M206 153.3h16.1"/><rect class="thin" x="202" y="165.7" width="36" height="16.7" rx="2"/><circle class="solid" cx="234" cy="174" r="1.6"/><path class="thin" d="M206 174h16.1"/><rect class="thin" x="202" y="186.3" width="36" height="16.7" rx="2"/><circle class="solid" cx="234" cy="194.7" r="1.6"/><path class="thin" d="M206 194.7h16.1"/><path d="M201 214v3M239 214v3"/><path d="M10 230H430"/><path class="thin" d="M92 176H190M92 182H190M250 176H348M250 182H348"/>
<g data-only="1"><path d="M42 84H98Q108 84 108 94V102Q108 112 98 112H74L66 122L64 112H42Q32 112 32 102V94Q32 84 42 84Z"/><path class="dash" d="M110 120 Q137.1 132.9 150 160M150 160L145.3 156.2M150 160L150 154"/></g>
<g data-only="2"><path d="M192 76H248Q258 76 258 86V94Q258 104 248 104H224L216 114L214 104H192Q182 104 182 94V86Q182 76 192 76Z"/></g>
<g data-only="3"><path d="M342 84H398Q408 84 408 94V102Q408 112 398 112H374L366 122L364 112H342Q332 112 332 102V94Q332 84 342 84Z"/><path class="dash" d="M290 160 Q302.9 132.9 330 120M330 120L326.2 124.7M330 120L324 120"/></g>
</g>
<text class="t-sub" x="141" y="170" text-anchor="middle" style="font-size:11.5px;">open connection</text><text class="t-sub" x="299" y="170" text-anchor="middle" style="font-size:11.5px;">open connection</text><text class="t-hand" x="60" y="256" text-anchor="middle" style="font-size:15px;">User A</text><text class="t-hand" x="220" y="256" text-anchor="middle" style="font-size:15px;">server</text><text class="t-hand" x="380" y="256" text-anchor="middle" style="font-size:15px;">User B</text>
<g data-only="1"><text class="t-hand" x="70" y="103" text-anchor="middle" style="font-size:15px;">Hello!</text></g>
<g data-only="2"><text class="t-hand" x="220" y="95" text-anchor="middle" style="font-size:15px;">Hello!</text><text class="t-code" x="220" y="54" text-anchor="middle" style="font-size:13px;">message event</text></g>
<g data-only="3"><text class="t-hand" x="370" y="103" text-anchor="middle" style="font-size:15px;">Hello!</text></g>

</svg>
<ol class="stepper-steps"><li>User A types “Hello!” and sends it down their open connection.</li><li>The server receives it as a <strong>message event</strong> and decides who should get it.</li><li>It pushes the message straight on to User B, who never had to ask for it.</li></ol>
<figcaption>A real-time chat in three beats. Real systems add more machinery, but the idea is this.</figcaption>
</figure>

This is a conceptual sketch rather than a complete chat architecture; real ones add networking technologies, message handling, storage and more. But the core is exactly this: messages arrive as events, and the server reacts by pushing them to whoever should receive them.

### Buffers

Not all data is tidy text. Images, audio, video, files, network packets and encoded data are all, underneath, sequences of **bytes** — the small numbers (0 to 255) that computers actually store and transmit. When data arrives at a server over the network, it doesn’t arrive as a neat JavaScript string. It arrives as bytes.

A **buffer** is Node’s way of holding a sequence of raw bytes in memory, so a program can work with data that isn’t simply text.

<figure class="sketch">
<svg viewBox="0 0 440 236" role="img" aria-label="A buffer is a tray of raw bytes. Read these five as text and they spell Hello.">
<g class="washes">
<rect class="w-ochre" x="20" y="78" width="290" height="62" rx="6"/><rect class="w-paper" x="28" y="86" width="46" height="46" rx="4"/><rect class="w-paper" x="84" y="86" width="46" height="46" rx="4"/><rect class="w-paper" x="140" y="86" width="46" height="46" rx="4"/><rect class="w-paper" x="196" y="86" width="46" height="46" rx="4"/><rect class="w-paper" x="252" y="86" width="46" height="46" rx="4"/><rect class="w-sky" x="42" y="202" width="30" height="22" rx="2"/>
</g>
<g class="ink">
<rect x="20" y="78" width="290" height="62" rx="6"/><rect x="28" y="86" width="46" height="46" rx="4"/><rect x="84" y="86" width="46" height="46" rx="4"/><path class="thin" d="M79 82V136"/><rect x="140" y="86" width="46" height="46" rx="4"/><path class="thin" d="M135 82V136"/><rect x="196" y="86" width="46" height="46" rx="4"/><path class="thin" d="M191 82V136"/><rect x="252" y="86" width="46" height="46" rx="4"/><path class="thin" d="M247 82V136"/><path d="M318 108 Q339 108 360 108M360 108L352.8 111.5M360 108L352.8 104.5"/><rect x="42" y="202" width="30" height="22" rx="2"/><path class="thin" d="M44 222l9-10 6 6 5-4 6 8"/><path class="thin" d="M100 213q4-10 8 0t8 0 8 0 8 0 8 0"/>
</g>
<text class="t-num" x="51" y="116" text-anchor="middle" style="font-size:19px;">72</text><text class="t-code" x="51" y="160" text-anchor="middle" style="font-size:12px;">48</text><text class="t-num" x="107" y="116" text-anchor="middle" style="font-size:19px;">101</text><text class="t-code" x="107" y="160" text-anchor="middle" style="font-size:12px;">65</text><text class="t-num" x="163" y="116" text-anchor="middle" style="font-size:19px;">108</text><text class="t-code" x="163" y="160" text-anchor="middle" style="font-size:12px;">6c</text><text class="t-num" x="219" y="116" text-anchor="middle" style="font-size:19px;">108</text><text class="t-code" x="219" y="160" text-anchor="middle" style="font-size:12px;">6c</text><text class="t-num" x="275" y="116" text-anchor="middle" style="font-size:19px;">111</text><text class="t-code" x="275" y="160" text-anchor="middle" style="font-size:12px;">6f</text><text class="t-hand" x="165" y="60" text-anchor="middle" style="font-size:15px;">five raw bytes</text><text class="t-sub" x="165" y="184" text-anchor="middle" style="font-size:12.5px;">the same bytes, in hexadecimal</text><text class="t-num" x="400" y="118" text-anchor="middle" style="font-size:30px;">Hello</text><text class="t-hand" x="400" y="76" text-anchor="middle" style="font-size:14px;">read as text</text><text class="t-hand" x="160" y="218" text-anchor="start" style="font-size:13px;">images, sound and video are bytes too</text>

</svg>
<figcaption>A buffer is a tray of raw bytes. Read these five as text and they spell Hello.</figcaption>
</figure>

```js
Buffer.from("Hello");
// <Buffer 48 65 6c 6c 6f>
```

Buffers are a topic many courses pass over quickly, but they bridge an important gap: between the data we think about (“an image”, “the word Hello”) and the way computers actually represent and move it. Uploads, files and network communication all depend on them.

## Web servers from first principles

Now the pieces start to combine. Before using any framework, the course builds web servers with Node’s own built-in `http` module. This is a deliberate choice: starting with a framework teaches you to make things work without knowing what is happening underneath. Doing the work by hand first means that, when a framework later takes it over, you know exactly what it is doing for you.

### What a server is

The word **server** is used for the computer that provides a service, and for the software running on it. In backend engineering we usually mean the software: a program that waits for requests from clients and sends responses. A client might be a web browser, a mobile app, another server, a command-line program, or a testing tool.

Whatever the client, the server has the same jobs: receive the incoming communication, understand what is being asked, decide what to do, produce a response, and send it back. The course builds each of these from the ground up.

### HTTP, the shared language

Two programs that have never met need agreed rules in order to understand each other. A set of such rules is called a **protocol**. On the web, clients and servers speak **HTTP** (Hypertext Transfer Protocol), which defines requests and responses, methods, headers, status codes and how data is transmitted.

<figure class="sketch stepper ">
<svg viewBox="0 0 460 272" role="img" aria-label="Step-through diagram: The client writes a request: what it wants (GET) and where (/books/42). It hands the request across the counter to the server. The server reads it, works out what’s being asked, and finds book 42. It sends back a response: a status (200 OK) and the book’s details. The exchange is complete.">
<g class="washes">
<rect class="w-paper" x="258" y="52" width="20" height="12" rx="1"/><rect class="w-paper" x="334" y="84" width="20" height="12" rx="1"/><rect class="w-yellow" x="374" y="52" width="20" height="12" rx="1"/><rect class="w-ochre" x="220" y="160" width="230" height="70" rx="3"/><path class="w-green" d="M329.6 118.1 Q340 111.1 350.4 118.1 L356.1 160 Q340 165 323.9 160 Z"/><path class="w-green" d="M331.9 103.2Q338.4 92.4 348.1 103.2Z"/><path class="w-blue" d="M106.6 174.8 Q120 167.8 133.4 174.8 L140.8 214 Q120 219 99.2 214 Z"/><rect class="w-red" x="107.9" y="171.8" width="24.2" height="5" rx="2"/>
<g data-only="1"><rect class="w-paper" x="144" y="118" width="70" height="44" rx="3"/></g>
<g data-only="2"><rect class="w-paper" x="226" y="126" width="70" height="44" rx="3"/></g>
<g data-only="4"><rect class="w-ochre" x="146" y="122" width="64" height="42" rx="2"/></g>
</g>
<g class="ink">
<rect class="thin" x="250" y="40" width="38" height="32"/><rect class="thin" x="288" y="40" width="38" height="32"/><rect class="thin" x="326" y="40" width="38" height="32"/><rect class="thin" x="364" y="40" width="38" height="32"/><rect class="thin" x="402" y="40" width="38" height="32"/><rect class="thin" x="250" y="72" width="38" height="32"/><rect class="thin" x="288" y="72" width="38" height="32"/><rect class="thin" x="326" y="72" width="38" height="32"/><rect class="thin" x="364" y="72" width="38" height="32"/><rect class="thin" x="402" y="72" width="38" height="32"/><rect x="220" y="160" width="230" height="70" rx="3"/><path class="thin" d="M220 176H450"/><path d="M10 230H450"/><circle cx="340" cy="106.1" r="8.1"/><path d="M329.6 118.1 Q340 111.1 350.4 118.1 L356.1 160 Q340 165 323.9 160 Z"/><circle class="solid" cx="336.6" cy="105.1" r="1.3"/><path class="thin" d="M332.3 106.6q-2.6 1.6 0 3.4"/><path d="M331.9 103.2Q338.4 92.4 348.1 103.2Z"/><path d="M338.4 102.8h-10.5"/><circle cx="120" cy="160.4" r="10.4"/><path d="M106.6 174.8 Q120 167.8 133.4 174.8 L140.8 214 Q120 219 99.2 214 Z"/><path d="M113.3 216V230M126.7 216V230M113.3 230h5M126.7 230h5"/><circle class="solid" cx="124.4" cy="159.2" r="1.3"/><path class="thin" d="M129.9 160.9q2.6 1.6 0 3.4"/><path class="thin" d="M108.6 172.8Q120 176.8 131.4 172.8"/>
<g data-only="1"><rect x="144" y="118" width="70" height="44" rx="3"/><path class="thin" d="M144 118l35 24 35-24"/></g>
<g data-only="2"><rect x="226" y="126" width="70" height="44" rx="3"/><path class="thin" d="M226 126l35 24 35-24"/></g>
<g data-only="3"><path class="dash" d="M330 86q16-30 40-34"/><circle class="thin" cx="380" cy="46" r="14"/></g>
<g data-only="4"><rect x="146" y="122" width="64" height="42" rx="2"/><path class="thin" d="M178 122V164M146 143H210"/><path class="dash" d="M300 140 Q260 148 220 140M220 140L225.8 138.5M220 140L224.8 143.6"/></g>
</g>
<text class="t-hand" x="120" y="256" text-anchor="middle" style="font-size:15px;">the client</text><text class="t-hand" x="340" y="256" text-anchor="middle" style="font-size:15px;">the server</text>
<g data-only="1"><text class="t-code" x="179" y="112" text-anchor="middle" style="font-size:12px;">GET /books/42</text></g>
<g data-only="2"><text class="t-code" x="261" y="120" text-anchor="middle" style="font-size:12px;">GET /books/42</text></g>
<g data-only="3"><text class="t-hand" x="392" y="24" text-anchor="middle" style="font-size:14px;">book 42… found it</text></g>
<g data-only="4"><text class="t-code" x="178" y="112" text-anchor="middle" style="font-size:12px;">200 OK</text></g>

</svg>
<ol class="stepper-steps"><li>The client writes a <strong>request</strong>: what it wants (<code>GET</code>) and where (<code>/books/42</code>).</li><li>It hands the request across the counter to the server.</li><li>The server reads it, works out what’s being asked, and finds book 42.</li><li>It sends back a <strong>response</strong>: a status (<code>200 OK</code>) and the book’s details. The exchange is complete.</li></ol>
<figcaption>HTTP is the counter between client and server: one request across, one response back.</figcaption>
</figure>

An HTTP exchange is just structured text. Here is a client asking for book 42, and the server’s reply:

```text title="The request"
GET /books/42 HTTP/1.1
Host: bookshop.example
Accept: application/json
```

```text title="The response"
HTTP/1.1 200 OK
Content-Type: application/json

{"id": 42, "title": "Treasure Island", "price": 350}
```

Reading it line by line: `GET` is the **method**, the kind of operation requested — here, reading something. `/books/42` is the **path**, which resource is wanted. `Host` and `Accept` are **headers**, extra information about the request; this one says the client would like JSON, a common text format for data. In the response, `200 OK` is the **status code** — 200 means success; you will also meet `201 Created`, `404 Not Found` and `500 Internal Server Error`. After the headers comes the **body**: the data itself.

### Handling requests

Receiving a request is only the beginning. A bookstore server might receive requests to list books, fetch one book, create a book, change one or delete one — all arriving at the same server. For each, the server must answer five questions: what request arrived, what information does it contain, what operation is being requested, what should happen, and what response should be returned. Answering them is called **request handling**, and it is the basis of all server-side logic.

### Routing

Requests are told apart by their characteristics — mainly the URL path and the HTTP method, but also parameters and other information. **Routing** is the process of directing each request to the code responsible for it.

<figure class="sketch">
<svg viewBox="0 0 440 250" role="img" aria-label="Routing is the sorting office: the method and the address decide which pigeonhole a request belongs in.">
<g class="washes">
<rect class="w-paper" x="160" y="30" width="128" height="88" rx="3"/><rect class="w-blue" x="170" y="60" width="108" height="50" rx="2"/><rect class="w-paper" x="296" y="30" width="128" height="88" rx="3"/><rect class="w-green" x="306" y="60" width="108" height="50" rx="2"/><rect class="w-paper" x="160" y="126" width="128" height="88" rx="3"/><rect class="w-ochre" x="170" y="156" width="108" height="50" rx="2"/><rect class="w-paper" x="296" y="126" width="128" height="88" rx="3"/><rect class="w-red" x="306" y="156" width="108" height="50" rx="2"/><rect class="w-blue" x="180" y="85" width="8" height="21" rx="1"/><rect class="w-ochre" x="189.5" y="82" width="10" height="24" rx="1"/><rect class="w-green" x="201" y="87" width="7" height="19" rx="1"/><rect class="w-orange" x="209.5" y="84" width="9" height="22" rx="1"/><rect class="w-sky" x="220" y="81" width="6" height="25" rx="1"/><rect class="w-red" x="227.5" y="86" width="8" height="20" rx="1"/><rect class="w-blue" x="237" y="83" width="10" height="23" rx="1"/><rect class="w-ochre" x="248.5" y="80" width="7" height="26" rx="1"/><rect class="w-red" x="352" y="78" width="14" height="28" rx="1"/><rect class="w-sky" x="214" y="172" width="16" height="28" rx="1"/><rect class="w-paper" x="352" y="172" width="14" height="28" rx="1"/><rect class="w-yellow" x="24" y="96" width="92" height="56" rx="3"/>
</g>
<g class="ink">
<rect x="160" y="30" width="128" height="88" rx="3"/><rect class="thin" x="170" y="60" width="108" height="50" rx="2"/><rect x="296" y="30" width="128" height="88" rx="3"/><rect class="thin" x="306" y="60" width="108" height="50" rx="2"/><rect x="160" y="126" width="128" height="88" rx="3"/><rect class="thin" x="170" y="156" width="108" height="50" rx="2"/><rect x="296" y="126" width="128" height="88" rx="3"/><rect class="thin" x="306" y="156" width="108" height="50" rx="2"/><rect class="thin" x="180" y="85" width="8" height="21" rx="1"/><rect class="thin" x="189.5" y="82" width="10" height="24" rx="1"/><rect class="thin" x="201" y="87" width="7" height="19" rx="1"/><rect class="thin" x="209.5" y="84" width="9" height="22" rx="1"/><rect class="thin" x="220" y="81" width="6" height="25" rx="1"/><rect class="thin" x="227.5" y="86" width="8" height="20" rx="1"/><rect class="thin" x="237" y="83" width="10" height="23" rx="1"/><rect class="thin" x="248.5" y="80" width="7" height="26" rx="1"/><path d="M177 106H263"/><rect class="thin" x="352" y="78" width="14" height="28" rx="1"/><rect class="thin" x="214" y="172" width="16" height="28" rx="1"/><path class="thick" d="M244 186h14M251 179v14"/><rect class="thin" x="352" y="172" width="14" height="28" rx="1"/><path class="thick" d="M378 180l10 10M388 180l-10 10"/><rect x="24" y="96" width="92" height="56" rx="3"/><path class="thin" d="M24 96l46 30 46-30"/><path class="dash" d="M118 108 Q209 78 300 108M300 108L292.1 109M300 108L294.2 102.4"/>
</g>
<text class="t-code" x="224" y="50" text-anchor="middle" style="font-size:11.5px;">GET /books</text><text class="t-code" x="360" y="50" text-anchor="middle" style="font-size:11.5px;">GET /books/42</text><text class="t-code" x="224" y="146" text-anchor="middle" style="font-size:11.5px;">POST /books</text><text class="t-code" x="360" y="146" text-anchor="middle" style="font-size:11.5px;">DELETE /books/42</text><text class="t-code" x="70" y="172" text-anchor="middle" style="font-size:12px;">GET /books/42</text><text class="t-hand" x="70" y="80" text-anchor="middle" style="font-size:15px;">a request</text>

</svg>
<figcaption>Routing is the sorting office: the method and the address decide which pigeonhole a request belongs in.</figcaption>
</figure>

| Request | Likely meaning |
|---|---|
| `GET /books` | Retrieve the list of books |
| `GET /books/42` | Retrieve one particular book |
| `POST /books` | Create a new book |
| `DELETE /books/42` | Delete one particular book |

These examples illustrate the idea rather than specifying a complete application. Without routing, a server would have to untangle the meaning of every request by hand; with it, an application can be organised around the operations it supports.

::: sort Route each request
- **GET /books** **GET /books/42** **POST /books** **DELETE /books/42**
- “Show me every book in the shop.” → GET /books: reading the whole collection.
- “Add this new book to the catalogue.” → POST /books: POST creates something new.
- “Remove book 42, it’s out of print.” → DELETE /books/42: DELETE, with the exact book’s address.
- “What’s the price of book 42?” → GET /books/42: reading one specific book.
:::

### Testing endpoints

An **endpoint** is one address on a server, together with the method used to reach it, such as `GET /books`. Once a server exists, we need to check that each endpoint behaves correctly — and writing code is not the same as knowing it works.

An **API client** is a tool for sending requests to a server directly, without building a website first. With one we can see exactly what we sent, what came back, the status code, the data, and whether the server behaved as expected — including what happens when a request is invalid or incomplete. Backend work often happens before, or independently of, any frontend, so testing endpoints directly is an everyday skill.

### A task application, by hand

This part of the course ends by building a task application on the native `http` module. It is more work than using a framework, and that is the point: it makes every responsibility of a server visible. Having felt that work, you will understand why frameworks exist — and what they make easier.

> [!REMEMBER] A principle worth keeping
> Understand the mechanism before you depend on an abstraction that hides it.

## Express and the bookstore

After building servers by hand, the course introduces **Express**, the first big step from raw machinery to a framework.

### Why frameworks exist

Building a large application directly on the `http` module means dealing with the same chores again and again: handling requests, routing them, parsing incoming data, organising handlers, managing shared processing steps, handling errors. As an application grows, repeating this low-level work becomes tedious and hard to maintain.

A **framework** is a structure and set of tools that handles these common tasks for you. **Express** is a web framework for Node.js.

<figure class="sketch is-wide">
<svg viewBox="0 0 480 256" role="img" aria-label="A framework isn’t magic. Look under Express’s casing and you’ll find the same gears you turned by hand.">
<g class="washes">
<circle class="w-orange" cx="70" cy="110" r="26"/><circle class="w-yellow" cx="118" cy="92" r="18"/><circle class="w-red" cx="112" cy="146" r="16"/><rect class="w-grey" x="30" y="172" width="130" height="14" rx="2"/><rect class="w-blue" x="266" y="56" width="186" height="130" rx="14"/><path d="M266 70Q266 56 280 56H340L300 186H280Q266 186 266 172Z" style="fill:#F3F2EE"/><circle class="w-orange" cx="290" cy="100" r="17"/><circle class="w-yellow" cx="304" cy="146" r="14"/><rect class="w-red" x="352" y="78" width="22" height="22" rx="11"/><rect class="w-green" x="352" y="112" width="22" height="22" rx="11"/><rect class="w-yellow" x="352" y="146" width="22" height="22" rx="11"/>
</g>
<g class="ink">
<circle cx="70" cy="110" r="24"/><circle cx="70" cy="110" r="8.2"/><path class="thick" d="M94 110L98.5 110M88.4 125.4L91.8 128.3M74.2 133.6L74.9 138.1M58 130.8L55.8 134.7M47.4 118.2L43.2 119.7M47.4 101.8L43.2 100.3M58 89.2L55.7 85.3M74.2 86.4L74.9 81.9M88.4 94.6L91.8 91.7"/><circle cx="118" cy="92" r="16"/><circle cx="118" cy="92" r="5.4"/><path class="thick" d="M134 92L138.5 92M128 104.5L130.8 108M114.4 107.6L113.4 112M103.6 98.9L99.5 100.9M103.6 85.1L99.5 83.1M114.4 76.4L113.4 72M128 79.5L130.8 76"/><circle cx="112" cy="146" r="14"/><circle cx="112" cy="146" r="4.8"/><path class="thick" d="M126 146L130.5 146M120.7 156.9L123.5 160.5M108.9 159.6L107.9 164M99.4 152.1L95.3 154M99.4 139.9L95.3 138M108.9 132.4L107.9 128M120.7 135.1L123.5 131.5"/><rect x="30" y="172" width="130" height="14" rx="2"/><path class="thin" d="M50 172V140M150 172V120"/><path class="thick" d="M150 120l20-30M170 90l8 4"/><path class="thin" d="M40 60l10 20M60 52l4 18"/><circle cx="178" cy="92" r="4"/><path d="M196 120 Q223 120 250 120M250 120L241.9 123.9M250 120L241.9 116.1"/><rect x="266" y="56" width="186" height="130" rx="14"/><path class="dash" d="M340 56L300 186"/><circle cx="290" cy="100" r="15"/><circle cx="290" cy="100" r="5.1"/><path class="thick" d="M305 100L309.5 100M300.6 110.6L303.8 113.8M290 115L290 119.5M279.4 110.6L276.2 113.8M275 100L270.5 100M279.4 89.4L276.2 86.2M290 85L290 80.5M300.6 89.4L303.8 86.2"/><circle cx="304" cy="146" r="12"/><circle cx="304" cy="146" r="4.1"/><path class="thick" d="M316 146L320.5 146M311.5 155.4L314.3 158.9M301.3 157.7L300.3 162.1M293.2 151.2L289.1 153.2M293.2 140.8L289.1 138.8M301.3 134.3L300.3 129.9M311.5 136.6L314.3 133.1"/><circle cx="363" cy="89" r="11"/><circle cx="363" cy="123" r="11"/><circle cx="363" cy="157" r="11"/>
</g>
<text class="t-hand" x="96" y="214" text-anchor="middle" style="font-size:16px;">native http</text><text class="t-sub" x="96" y="232" text-anchor="middle" style="font-size:12.5px;">every gear in view</text><text class="t-hand" x="382" y="94" text-anchor="start" style="font-size:13px;">routes</text><text class="t-hand" x="382" y="128" text-anchor="start" style="font-size:13px;">middleware</text><text class="t-hand" x="382" y="162" text-anchor="start" style="font-size:13px;">errors</text><text class="t-hand" x="360" y="214" text-anchor="middle" style="font-size:16px;">Express</text><text class="t-sub" x="360" y="232" text-anchor="middle" style="font-size:12.5px;">the same gears, neatly cased</text>

</svg>
<figcaption>A framework isn’t magic. Look under Express’s casing and you’ll find the same gears you turned by hand.</figcaption>
</figure>

It is important to be clear about what a framework is not. It doesn’t remove the underlying concepts; requests, responses and routes are all still there. It organises and simplifies how we work with them, so that more of our attention can go on the application itself. Express is built on exactly the Node.js capabilities you used by hand.

### Unopinionated

Express is often called **unopinionated**: it provides useful tools without imposing a rigid structure on how the whole application must be organised. That gives you freedom, and freedom has a price — you must make the architectural decisions yourself. This is why the course spends time on how an Express application’s files are organised. The question gradually shifts from “does my code work?” to “how should I divide the responsibilities of my software?”, and that question grows more important as applications grow.

### REST API design

An **API** (Application Programming Interface) is a defined way for one piece of software to interact with another. A backend API lets a website, a mobile app or another service use the server’s functionality. Designing one means deciding what operations exist, how resources are represented, which URLs to use, which HTTP methods fit each action, what data is sent and what comes back.

A common approach to web APIs is **REST**, an architectural style that organises an API around **resources** — the things the application manages, such as books, users and orders — rather than around arbitrary commands. The URL identifies the resource (`/books/42`); the HTTP method expresses what to do with it (`GET`, `POST`, `DELETE`…). The goal isn’t just endpoints that work. It is an interface between systems that is predictable and coherent.

### The bookstore project

This section is built around a bookstore project, because ideas that look simple on their own become interesting when they interact: routing, request handling, application logic, data, API design and code organisation all meet in one place. Learning here is meant to be active — write the code yourself alongside each lesson rather than only watching. Some lessons are short because they are tightly edited, not because their subject is trivial; expect to spend real time implementing and understanding each one.

## Middleware, modules and MVC

The next step moves from writing individual endpoints to organising whole applications systematically: middleware, modularisation, MVC, scalable API architecture, refactoring, custom modules, and integrating them together.

### Middleware

Almost every request needs some of the same processing before it reaches the code that answers it: log it, read its data, check whether the user is logged in, validate what was sent. Written separately in every route, that shared logic is duplicated everywhere, and duplication is expensive: changing the behaviour means changing many places, and one is always forgotten.

**Middleware** solves this. It is code that takes part in handling a request on its way to the final handler, organised as reusable steps that requests pass through in order.

<figure class="sketch stepper ">
<svg viewBox="0 0 440 568" role="img" aria-label="Step-through diagram: A request arrives, like a traveller with a ticket. Every traveller passes check-in: a middleware that, say, logs the request. Then security: a middleware that checks who you are. Fail here and you go no further. Then passport control: a middleware that checks the data is valid. Each station either waves you on with next() or stops you. At the gate, the route handler does the actual job, like fetching the books. And the response takes off, back to whoever asked.">
<g class="washes">
<g data-step="1"><rect class="w-sky" x="70" y="14" width="300" height="60" rx="14"/><rect class="w-yellow" x="87" y="34.4" width="30" height="19.2" rx="2"/></g>
<g data-step="2"><rect class="w-paper" x="70" y="106" width="300" height="60" rx="14"/><rect class="w-ochre" x="86" y="134" width="32" height="6" rx="1"/></g>
<g data-step="3"><rect class="w-yellow" x="70" y="198" width="300" height="60" rx="14"/><path class="w-grey" d="M88 241V224a14 14 0 0 1 28 0V241H110V228a8 8 0 0 0 -16 0V241Z"/></g>
<g data-step="4"><rect class="w-red" x="70" y="290" width="300" height="60" rx="14"/><rect class="w-red" x="91" y="306" width="22" height="28" rx="2"/></g>
<g data-step="5"><rect class="w-green" x="70" y="382" width="300" height="60" rx="14"/><rect class="w-sky" x="92" y="403" width="20" height="22" rx="1"/></g>
<g data-step="6"><rect class="w-blue" x="70" y="474" width="300" height="60" rx="14"/></g>
</g>
<g class="ink">
<g data-step="1"><rect x="70" y="14" width="300" height="60" rx="14"/><rect x="87" y="34.4" width="30" height="19.2" rx="2"/><path class="thin" d="M87 34.4L102 46.3L117 34.4"/></g>
<g data-step="2"><path d="M220 79 Q220 90 220 101M220 101L217 94.7M220 101L223 94.7"/><rect x="70" y="106" width="300" height="60" rx="14"/><rect x="86" y="134" width="32" height="6" rx="1"/><path d="M89 140V149M115 140V149"/><rect class="thin" x="95" y="124" width="14" height="10" rx="1"/></g>
<g data-step="3"><path d="M220 171 Q220 182 220 193M220 193L217 186.7M220 193L223 186.7"/><rect x="70" y="198" width="300" height="60" rx="14"/><path d="M88 241V224a14 14 0 0 1 28 0V241"/><path d="M94 241V228a8 8 0 0 1 16 0V241"/></g>
<g data-step="4"><path d="M220 263 Q220 274 220 285M220 285L217 278.7M220 285L223 278.7"/><rect x="70" y="290" width="300" height="60" rx="14"/><rect x="91" y="306" width="22" height="28" rx="2"/><circle class="thin" cx="102" cy="318" r="5"/><path class="thin" d="M96 328h12"/></g>
<g data-step="5"><path d="M220 355 Q220 366 220 377M220 377L217 370.7M220 377L223 370.7"/><rect x="70" y="382" width="300" height="60" rx="14"/><path d="M88 425V399M116 425V399M88 399H116"/><rect class="thin" x="92" y="403" width="20" height="22" rx="1"/><path class="thin" d="M98 407l8 0 0 0"/></g>
<g data-step="6"><path d="M220 447 Q220 458 220 469M220 469L217 462.7M220 469L223 462.7"/><rect x="70" y="474" width="300" height="60" rx="14"/><path class="thick" d="M88 512Q90 494 110 496l-5 -5M110 496l-5 5"/></g>
<g data-only="3,4"><path class="dash" d="M380 200 Q390 250 380 300M380 300L378.5 294.2M380 300L383.6 295.2"/></g>
</g>
<g data-step="1"><text class="t-title" x="132" y="41" text-anchor="start">A request arrives</text><text class="t-sub" x="132" y="59" text-anchor="start">a traveller with a ticket</text></g>
<g data-step="2"><text class="t-title" x="132" y="133" text-anchor="start">Check-in</text><text class="t-sub" x="132" y="151" text-anchor="start">middleware: log the request</text></g>
<g data-step="3"><text class="t-title" x="132" y="225" text-anchor="start">Security</text><text class="t-sub" x="132" y="243" text-anchor="start">middleware: who are you?</text></g>
<g data-step="4"><text class="t-title" x="132" y="317" text-anchor="start">Passport control</text><text class="t-sub" x="132" y="335" text-anchor="start">middleware: is the data valid?</text></g>
<g data-step="5"><text class="t-title" x="132" y="409" text-anchor="start">The gate</text><text class="t-sub" x="132" y="427" text-anchor="start">the route handler does the job</text></g>
<g data-step="6"><text class="t-title" x="132" y="501" text-anchor="start">Take-off</text><text class="t-sub" x="132" y="519" text-anchor="start">the response is sent</text></g>
<g data-only="3,4"><text class="t-code" x="400" y="230" text-anchor="middle" style="font-size:12px;">next()</text></g>

</svg>
<ol class="stepper-steps"><li>A <strong>request</strong> arrives, like a traveller with a ticket.</li><li>Every traveller passes <strong>check-in</strong>: a middleware that, say, logs the request.</li><li>Then <strong>security</strong>: a middleware that checks who you are. Fail here and you go no further.</li><li>Then <strong>passport control</strong>: a middleware that checks the data is valid. Each station either waves you on with <code>next()</code> or stops you.</li><li>At <strong>the gate</strong>, the route handler does the actual job, like fetching the books.</li><li>And the <strong>response</strong> takes off, back to whoever asked.</li></ol>
<figcaption>Middleware is the series of checks every request walks through before it reaches its gate.</figcaption>
</figure>

```js
app.use(logRequest);          // every request is logged…
app.use(checkLoggedIn);       // …then checked…
app.get("/books", listBooks); // …then handled
```

Each middleware either passes the request on to the next step (in Express, by calling `next()`) or finishes the journey itself by sending a response — the way an airport security check can stop a passenger before they reach the gate. The exact flow depends on how the middleware is configured, but the principle stays the same: shared behaviour lives in one place.

### Modularisation

As software grows, putting everything in one file makes it impossible to reason about. **Modularisation** divides a program into separate units — **modules** — each with a clearly defined responsibility: related functions, a particular component, one job.

<div class="sketch-row">
<figure class="sketch">
<svg viewBox="0 0 220 170" role="img" aria-label="Everything in one place: finding anything means rummaging.">
<g class="washes">
<rect class="w-ochre" x="20" y="40" width="180" height="100" rx="4"/>
</g>
<g class="ink">
<rect x="20" y="40" width="180" height="100" rx="4"/><path d="M20 56H200"/><path class="thin" d="M40 90q30-30 50 0t40 10 30-30M50 120q40-10 70 6t60-10M70 76l40 40M150 70l-20 50M40 110l30-20"/><circle class="thin" cx="150" cy="100" r="8"/><rect class="thin" x="96" y="104" width="20" height="10" rx="1"/><path class="thick" d="M170 120l12-8"/>
</g>
<text class="t-hand" x="110" y="160" text-anchor="middle" style="font-size:14px;">everything in one file</text>

</svg>
<figcaption>Everything in one place: finding anything means rummaging.</figcaption>
</figure>
<figure class="sketch">
<svg viewBox="0 0 220 170" role="img" aria-label="Modules with clear jobs: you can understand one without the others.">
<g class="washes">
<rect class="w-ochre" x="20" y="40" width="180" height="100" rx="4"/><rect class="w-blue" x="30" y="66" width="70" height="24" rx="3"/><rect class="w-green" x="120" y="66" width="70" height="24" rx="3"/><rect class="w-red" x="30" y="108" width="70" height="24" rx="3"/><rect class="w-yellow" x="120" y="108" width="70" height="24" rx="3"/>
</g>
<g class="ink">
<rect x="20" y="40" width="180" height="100" rx="4"/><path class="thin" d="M20 56H200M110 56V140M20 98H200"/><rect class="thin" x="30" y="66" width="70" height="24" rx="3"/><rect class="thin" x="120" y="66" width="70" height="24" rx="3"/><rect class="thin" x="30" y="108" width="70" height="24" rx="3"/><rect class="thin" x="120" y="108" width="70" height="24" rx="3"/>
</g>
<text class="t-hand" x="65" y="83" text-anchor="middle" style="font-size:12px;">routes</text><text class="t-hand" x="155" y="83" text-anchor="middle" style="font-size:12px;">models</text><text class="t-hand" x="65" y="125" text-anchor="middle" style="font-size:12px;">controllers</text><text class="t-hand" x="155" y="125" text-anchor="middle" style="font-size:12px;">services</text><text class="t-hand" x="110" y="160" text-anchor="middle" style="font-size:14px;">one job per module</text>

</svg>
<figcaption>Modules with clear jobs: you can understand one without the others.</figcaption>
</figure>
</div>

A project might keep users, products and orders in their own folders, beside the file that starts the server:

```text
application/
├── users/
│   └── user.js
├── products/
│   └── product.js
├── orders/
│   └── order.js
└── server.js
```

The exact structure varies. What matters is that responsibilities are separated, so that you can understand one part of the application without holding all of it in your head at once. That is one of the foundations of maintainable software.

### MVC

**MVC** — Model, View, Controller — is a pattern for organising an application’s responsibilities:

- the **model** represents the application’s data and the rules around it;
- the **view** is how information is presented;
- the **controller** receives an action, coordinates what should happen, and responds.

In a backend API there is usually no screen to draw, so the “view” is typically the data sent back (often JSON), and the pattern looks a little different from its original setting in graphical applications. The underlying idea is what matters: one piece of code should not handle every aspect of a request.

### Refactoring

**Refactoring** means improving a program’s internal structure without changing what it does from the outside. Suppose a route handler has grown to do request processing, validation, business logic, database operations and error handling all at once. Refactoring might move each of those into its own module. To users, nothing changes. To developers, the code becomes far clearer. Real software never stays tidy by itself; reorganising existing code is an everyday engineering skill.

## Storing data: relational databases

This is where a backend gains a long memory. Through a full-stack project, the course covers SQL and the wider NoSQL world, PostgreSQL, PostgreSQL running in Docker, the Drizzle ORM, indexes and foreign keys.

### Why applications need databases

When a user registers, closes the app and comes back tomorrow, their account must still exist. Information held only in a program’s memory disappears when the program stops.

<div class="sketch-row">
<figure class="sketch">
<svg viewBox="0 0 220 180" role="img" aria-label="Data kept only in memory is like a whiteboard: restart the program and it’s wiped.">
<g class="washes">
<rect class="w-paper" x="30" y="30" width="160" height="100" rx="4"/><rect class="w-blue" x="120" y="136" width="40" height="14" rx="3"/><path d="M120 46q30 10 60 0v70q-30 10-60 0z" style="fill:#F3F2EE"/>
</g>
<g class="ink">
<rect x="30" y="30" width="160" height="100" rx="4"/><path class="thin" d="M60 140l-10 26M160 140l10 26"/><rect x="120" y="136" width="40" height="14" rx="3"/><path class="thin" d="M50 60q30-6 60 0M50 82q40-6 90 0"/><path class="dash" d="M126 54l40 50M146 52l30 40"/>
</g>
<text class="t-hand" x="110" y="176" text-anchor="middle" style="font-size:14px;">memory: wiped on restart</text>

</svg>
<figcaption>Data kept only in memory is like a whiteboard: restart the program and it’s wiped.</figcaption>
</figure>
<figure class="sketch">
<svg viewBox="0 0 220 180" role="img" aria-label="A database is the ledger in the safe: still there tomorrow.">
<g class="washes">
<rect class="w-grey" x="40" y="30" width="140" height="120" rx="6"/><rect class="w-red" x="60" y="60" width="100" height="70" rx="3"/>
</g>
<g class="ink">
<rect x="40" y="30" width="140" height="120" rx="6"/><circle cx="160" cy="50" r="7"/><path class="thin" d="M160 43v14M153 50h14"/><rect x="60" y="60" width="100" height="70" rx="3"/><path class="thin" d="M110 60V130M70 76h30M70 88h30M70 100h24M120 76h30M120 88h30M120 100h22"/>
</g>
<text class="t-hand" x="110" y="176" text-anchor="middle" style="font-size:14px;">database: kept safe</text>

</svg>
<figcaption>A database is the ledger in the safe: still there tomorrow.</figcaption>
</figure>
</div>

A **database** is a system designed to store, organise, retrieve and manage information so that it **persists**. A bookstore stores books, authors, customers, orders, payments and reviews. And a database system does more than keep them: it helps answer how information should be organised, how to find exactly what is needed, how pieces of information relate, how to avoid duplication, how to keep data consistent, and how to stay fast as the data grows.

### Tables and SQL

A **relational database** organises information into **tables**. Each **row** is one record; each **column** is one kind of information:

| id | title | author_id | price |
|---|---|---|---|
| 1 | Book A | 4 | 500 |
| 2 | Book B | 7 | 350 |
| 3 | Book C | 4 | 700 |

Relational databases are usually used through **SQL** (Structured Query Language), a language for retrieving, inserting, updating and deleting data, and for defining tables and the relationships between them. A request such as “find every book cheaper than 500” is written in SQL, and the database works out how to answer it.

### Foreign keys

Notice that the books table doesn’t repeat each author’s details. It stores an `author_id` that **refers** to a row in a separate `authors` table:

<figure class="diagram fk-diagram">
<div class="fk-tables">
<div class="fk-table"><p class="fk-name">authors</p><table><thead><tr><th>id</th><th>name</th></tr></thead><tbody>
<tr><td><span class="fk fk-a">4</span></td><td>Author A</td></tr>
<tr><td><span class="fk fk-b">7</span></td><td>Author B</td></tr>
</tbody></table></div>
<div class="fk-table"><p class="fk-name">books</p><table><thead><tr><th>id</th><th>title</th><th>author_id</th><th>price</th></tr></thead><tbody>
<tr><td>1</td><td>Book A</td><td><span class="fk fk-a">4</span></td><td>500</td></tr>
<tr><td>2</td><td>Book B</td><td><span class="fk fk-b">7</span></td><td>350</td></tr>
<tr><td>3</td><td>Book C</td><td><span class="fk fk-a">4</span></td><td>700</td></tr>
</tbody></table></div>
</div>
<figcaption>Matching colours are the relationship. Books don’t copy their author’s details; <code>author_id</code> points at the author’s row.</figcaption>
</figure>

A **foreign key** is a rule in the database that makes this relationship explicit: every `author_id` in `books` must match a real `id` in `authors`. The database itself then protects the data’s integrity — it will refuse a book that points to an author who doesn’t exist, instead of relying entirely on application code to get it right. The same idea expresses that an order belongs to a customer, a review belongs to a user, or an order contains several products. A relational database doesn’t just store isolated facts; it stores how facts relate.

> [!PREDICT]- Author A publishes a new book. How many rows change in the `authors` table?
> None. A new row is added to `books` with `author_id` 4. The author already exists, so nothing about them is copied or changed.

### PostgreSQL

It helps to separate three related terms. A **relational database** is a category of database. **SQL** is the language used to work with relational databases. **PostgreSQL** is one particular relational database system — the one this course uses, and studies as part of a working backend rather than as abstract theory.

### PostgreSQL in Docker

Installing a database directly on your computer means dealing with versions, configuration and differences between machines — your PostgreSQL may not match a teammate’s. The course instead runs PostgreSQL inside **Docker**, which packages software into isolated, reproducible environments called containers. Docker gets its own section later; for now, the connection to notice is that an application needs a database, and Docker offers a cleaner, repeatable way to package and run that database.

### ORMs and Drizzle

Writing SQL directly is powerful, but as applications grow, developers often prefer to work with the database through the programming language they are already using. An **ORM** (Object-Relational Mapping tool) provides that layer: it connects constructs in your application code to structures in a relational database. This course uses **Drizzle ORM**.

<figure class="sketch is-wide">
<svg viewBox="0 0 470 250" role="img" aria-label="An ORM is a translator: you speak JavaScript, it speaks SQL to the database for you.">
<g class="washes">
<path class="w-blue" d="M47.2 167.8 Q60 160.8 72.8 167.8 L79.8 204.8 Q60 209.8 40.2 204.8 Z"/><path class="w-green" d="M224.2 172.2 Q236 165.2 247.8 172.2 L254.2 206 Q236 211 217.8 206 Z"/><rect class="w-red" x="224.2" y="157.1" width="5" height="8" rx="2"/><rect class="w-red" x="242.8" y="157.1" width="5" height="8" rx="2"/><path class="w-grey" d="M362 220V176Q358 140 396 136Q440 132 446 170V220Z"/><path class="w-grey" d="M370 150Q350 156 352 182Q354 202 344 212"/><rect class="w-red" x="330" y="196" width="34" height="24" rx="2"/><rect class="w-paper" x="16" y="70" width="160" height="36" rx="10"/><rect class="w-paper" x="196" y="40" width="200" height="36" rx="10"/>
</g>
<g class="ink">
<circle cx="60" cy="153.9" r="9.9"/><path d="M47.2 167.8 Q60 160.8 72.8 167.8 L79.8 204.8 Q60 209.8 40.2 204.8 Z"/><path d="M53.6 206.8V220M66.4 206.8V220M53.6 220h5M66.4 220h5"/><circle class="solid" cx="64.1" cy="152.7" r="1.3"/><path class="thin" d="M69.4 154.4q2.6 1.6 0 3.4"/><circle cx="236" cy="159.1" r="9.1"/><path d="M224.2 172.2 Q236 165.2 247.8 172.2 L254.2 206 Q236 211 217.8 206 Z"/><path d="M230.1 208V220M241.9 208V220M230.1 220h5M241.9 220h5"/><circle class="solid" cx="239.8" cy="158" r="1.3"/><path class="thin" d="M244.6 159.6q2.6 1.6 0 3.4"/><path class="thick" d="M226.4 160.1A10 10 0 0 1 245.6 160.1"/><path d="M362 220V176Q358 140 396 136Q440 132 446 170V220"/><path d="M372 150Q348 156 352 184Q354 202 342 214l8 4"/><path class="thin" d="M380 152q-14 6-10 26q10 6 20-4"/><circle class="solid" cx="376" cy="160" r="1.6"/><path class="thin" d="M396 220v-22M426 220v-22"/><rect x="330" y="196" width="34" height="24" rx="2"/><path class="thin" d="M347 196V220"/><path d="M10 220H460"/><path d="M26 70H166Q176 70 176 80V96Q176 106 166 106H80L66 122L68 106H26Q16 106 16 96V80Q16 70 26 70Z"/><path d="M206 40H386Q396 40 396 50V66Q396 76 386 76H300L270 98L280 76H206Q196 76 196 66V50Q196 40 206 40Z"/>
</g>
<text class="t-code" x="96" y="93" text-anchor="middle" style="font-size:11px;">db.select().from(books)</text><text class="t-code" x="296" y="63" text-anchor="middle" style="font-size:11.5px;">SELECT * FROM books;</text><text class="t-hand" x="60" y="244" text-anchor="middle" style="font-size:14px;">your JavaScript</text><text class="t-hand" x="236" y="244" text-anchor="middle" style="font-size:14px;">Drizzle</text><text class="t-hand" x="400" y="244" text-anchor="middle" style="font-size:14px;">PostgreSQL</text>

</svg>
<figcaption>An ORM is a translator: you speak JavaScript, it speaks SQL to the database for you.</figcaption>
</figure>

The chain looks like this: your JavaScript or TypeScript code calls the ORM; the ORM produces database operations (SQL); PostgreSQL stores and manages the data.

> [!WARNING] An ORM does not replace the database
> Tables, relationships, queries, SQL, indexes, constraints and database behaviour all still matter. The ORM is a layer you work through, not a substitute for understanding what lies beneath it.

The course also explains why Drizzle in particular was chosen and how it differs from other ORMs. Different ORMs have different philosophies and trade-offs, so the goal is to understand the problem ORMs solve first, and Drizzle’s approach to it second, rather than to memorise syntax.

### Indexes

Finding one topic in a thousand-page book by reading every page is slow. The index at the back takes you straight to the right page.

<figure class="sketch">
<svg viewBox="0 0 440 236" role="img" aria-label="An index takes you straight to the right page instead of reading the whole book. Database indexes do the same for rows.">
<g class="washes">
<path class="w-paper" d="M40 40Q130 28 220 44V204Q130 188 40 200Z"/><path class="w-paper" d="M220 44Q310 28 400 40V200Q310 188 220 204Z"/><rect class="w-yellow" x="66" y="98" width="136" height="14" rx="3"/><rect class="w-yellow" x="250" y="114" width="120" height="14" rx="2"/><path class="w-red" d="M370 30v34l8-6 8 6V30Z"/>
</g>
<g class="ink">
<path d="M40 40Q130 28 220 44V204Q130 188 40 200ZM220 44Q310 28 400 40V200Q310 188 220 204Z"/><path class="thin" d="M40 200q90-8 180 8q90-16 180-8"/><path class="dash" d="M110 88H176"/><path class="dash" d="M116 108H176"/><path class="dash" d="M116 128H176"/><path class="dash" d="M116 148H176"/><path class="dash" d="M116 168H176"/><path class="thin" d="M250 92h120M250 108h110M250 124h120M250 140h90M250 156h116M250 172h100"/><path class="dash" d="M204 104 Q229 101.5 248 118M248 118L241.2 116.2M248 118L245.2 111.6"/><path d="M370 30v34l8-6 8 6V30"/>
</g>
<text class="t-num" x="130" y="66" text-anchor="middle" style="font-size:18px;">Index</text><text class="t-hand" x="62" y="92" text-anchor="start" style="font-size:13.5px;">authors</text><text class="t-hand" x="198" y="92" text-anchor="end" style="font-size:13.5px;">12</text><text class="t-hand" x="62" y="112" text-anchor="start" style="font-size:13.5px;">books</text><text class="t-hand" x="198" y="112" text-anchor="end" style="font-size:13.5px;">87</text><text class="t-hand" x="62" y="132" text-anchor="start" style="font-size:13.5px;">orders</text><text class="t-hand" x="198" y="132" text-anchor="end" style="font-size:13.5px;">140</text><text class="t-hand" x="62" y="152" text-anchor="start" style="font-size:13.5px;">prices</text><text class="t-hand" x="198" y="152" text-anchor="end" style="font-size:13.5px;">62</text><text class="t-hand" x="62" y="172" text-anchor="start" style="font-size:13.5px;">reviews</text><text class="t-hand" x="198" y="172" text-anchor="end" style="font-size:13.5px;">203</text><text class="t-hand" x="310" y="66" text-anchor="middle" style="font-size:15px;">page 87</text>

</svg>
<figcaption>An index takes you straight to the right page instead of reading the whole book. Database indexes do the same for rows.</figcaption>
</figure>

A database faces the same problem. Without help, finding matching rows in a huge table may mean examining every row. An **index** is an extra data structure the database maintains so it can locate rows quickly without scanning everything.

Indexes are not free. They take up storage, and every time data is inserted, updated or deleted, the indexes must be updated too. So understanding indexes means understanding both sides: which searches they speed up, and what they cost. They are added for the ways an application actually reads its data, not everywhere.

## Authentication and authorization

Every learner should study this section, whatever kind of backend they plan to build, because almost every application must answer four questions: who is using it, whether they really are who they claim to be, what they are allowed to do, and which resources they may reach. Those questions split into two separate ideas.

<figure class="sketch is-wide">
<svg viewBox="0 0 470 270" role="img" aria-label="At the desk they check who you are. Your key card then decides which doors open.">
<g class="washes">
<rect class="w-ochre" x="110" y="166" width="100" height="70" rx="3"/><path class="w-green" d="M160.6 130.6 Q170 123.6 179.4 130.6 L184.6 168 Q170 173 155.4 168 Z"/><path class="w-blue" d="M53.2 183.8 Q66 176.8 78.8 183.8 L85.8 220.8 Q66 225.8 46.2 220.8 Z"/><rect class="w-red" x="54.5" y="180.8" width="23" height="5" rx="2"/><rect class="w-red" x="101.5" y="177.8" width="18" height="24" rx="2"/><rect class="w-blue" x="262" y="130" width="48" height="106" rx="2"/><rect class="w-green" x="326" y="130" width="48" height="106" rx="2"/><rect class="w-red" x="390" y="130" width="48" height="106" rx="2"/><rect class="w-yellow" x="222" y="196" width="22" height="14" rx="2"/>
</g>
<g class="ink">
<path d="M10 236H460"/><rect x="110" y="166" width="100" height="70" rx="3"/><path class="thin" d="M110 180H210"/><circle cx="170" cy="119.3" r="7.3"/><path d="M160.6 130.6 Q170 123.6 179.4 130.6 L184.6 168 Q170 173 155.4 168 Z"/><circle class="solid" cx="166.9" cy="118.4" r="1.3"/><path class="thin" d="M163.1 119.8q-2.6 1.6 0 3.4"/><circle cx="66" cy="169.9" r="9.9"/><path d="M53.2 183.8 Q66 176.8 78.8 183.8 L85.8 220.8 Q66 225.8 46.2 220.8 Z"/><path d="M59.6 222.8V236M72.4 222.8V236M59.6 236h5M72.4 236h5"/><circle class="solid" cx="70.1" cy="168.7" r="1.3"/><path class="thin" d="M75.4 170.4q2.6 1.6 0 3.4"/><path class="thin" d="M55.1 181.8Q66 185.8 76.9 181.8"/><path d="M77.5 188.8Q89.9 194.8 99.5 189.8"/><circle cx="99.5" cy="189.8" r="2.6"/><rect x="101.5" y="177.8" width="18" height="24" rx="2"/><circle class="thin" cx="110.5" cy="187.8" r="4"/><rect x="262" y="130" width="48" height="106" rx="2"/><circle class="solid" cx="302" cy="186" r="2"/><rect class="thin" x="272" y="140" width="28" height="12" rx="1"/><path class="c-green thick" d="M276 112l7 7 13-15"/><rect x="326" y="130" width="48" height="106" rx="2"/><circle class="solid" cx="366" cy="186" r="2"/><rect class="thin" x="336" y="140" width="28" height="12" rx="1"/><path class="c-green thick" d="M340 112l7 7 13-15"/><rect x="390" y="130" width="48" height="106" rx="2"/><circle class="solid" cx="430" cy="186" r="2"/><rect class="thin" x="400" y="140" width="28" height="12" rx="1"/><path class="c-red thick" d="M404 104l18 18M422 104l-18 18"/><rect x="222" y="196" width="22" height="14" rx="2"/><path class="thin" d="M226 203h10"/>
</g>
<text class="t-num" x="130" y="40" text-anchor="middle" style="font-size:20px;">Who are you?</text><text class="t-hand" x="130" y="62" text-anchor="middle" style="font-size:14px;">authentication</text><text class="t-code" x="286" y="150" text-anchor="middle" style="font-size:9.5px;">101</text><text class="t-code" x="350" y="150" text-anchor="middle" style="font-size:9.5px;">102</text><text class="t-code" x="414" y="150" text-anchor="middle" style="font-size:9.5px;">staff</text><text class="t-num" x="350" y="40" text-anchor="middle" style="font-size:20px;">What may you do?</text><text class="t-hand" x="350" y="62" text-anchor="middle" style="font-size:14px;">authorization</text><text class="t-sub" x="233" y="228" text-anchor="middle" style="font-size:11px;">key</text>

</svg>
<figcaption>At the desk they check who you are. Your key card then decides which doors open.</figcaption>
</figure>

**Authentication** is establishing identity. It answers *who are you?* — for example, by checking an email address and password against a stored account. **Authorization** is deciding permissions. It answers *what are you allowed to do?* Two people may both be authenticated, yet one may only view and edit their own content while the other may also delete other people’s content, manage accounts and use administrative features.

> [!REMEMBER]
> Authentication establishes identity. Authorization decides permissions. Logging in does not mean you may do everything.

::: sort Authentication or authorization?
- **Authentication** **Authorization**
- Typing your password to log in. → Authentication: you are proving who you are.
- Only the author of a post can edit it. → Authorization: the app knows who you are; this is about permission.
- Scanning your fingerprint to unlock the app. → Authentication: another way of proving identity.
- Admins can delete anyone’s comment. → Authorization: a permission that comes with a role.
- A free account can’t open the premium lessons. → Authorization: you are known, just not allowed in.
:::

### Sessions and JWTs

There is a complication. HTTP treats every request on its own: the server doesn’t automatically remember that the person sending this request is the one who logged in a minute ago. After logging in, an application needs a way to recognise that later requests belong to an authenticated user. The course builds the two main approaches.

<div class="sketch-row">
<figure class="sketch">
<svg viewBox="0 0 220 190" role="img" aria-label="Session: the server keeps your details and hands you a numbered ticket.">
<g class="washes">
<path class="w-blue" d="M28 60Q40 46 52 60L56 112H24Z"/><rect class="w-paper" x="33" y="64" width="14" height="10" rx="1"/><path class="w-green" d="M68 60Q80 46 92 60L96 112H64Z"/><rect class="w-paper" x="73" y="64" width="14" height="10" rx="1"/><path class="w-red" d="M108 60Q120 46 132 60L136 112H104Z"/><rect class="w-paper" x="113" y="64" width="14" height="10" rx="1"/><path class="w-ochre" d="M148 60Q160 46 172 60L176 112H144Z"/><rect class="w-paper" x="153" y="64" width="14" height="10" rx="1"/><rect class="w-ochre" x="20" y="120" width="180" height="14" rx="2"/><path class="w-yellow" d="M95 149H125V155a3 3 0 0 0 0 6V167H95V161a3 3 0 0 0 0 -6Z"/>
</g>
<g class="ink">
<path class="thick" d="M20 40H200"/><path d="M40 40v8"/><path d="M28 60Q40 46 52 60L56 112H24Z"/><rect class="thin" x="33" y="64" width="14" height="10" rx="1"/><path d="M80 40v8"/><path d="M68 60Q80 46 92 60L96 112H64Z"/><rect class="thin" x="73" y="64" width="14" height="10" rx="1"/><path d="M120 40v8"/><path d="M108 60Q120 46 132 60L136 112H104Z"/><rect class="thin" x="113" y="64" width="14" height="10" rx="1"/><path d="M160 40v8"/><path d="M148 60Q160 46 172 60L176 112H144Z"/><rect class="thin" x="153" y="64" width="14" height="10" rx="1"/><rect x="20" y="120" width="180" height="14" rx="2"/><path d="M95 149H125V155a3 3 0 0 0 0 6V167H95V161a3 3 0 0 0 0 -6Z"/><path class="thin" d="M102 156h14M102 161h9"/>
</g>
<text class="t-code" x="120" y="72" text-anchor="middle" style="font-size:8px;">47</text><text class="t-sub" x="110" y="186" text-anchor="middle" style="font-size:12px;">ticket No. 47</text>

</svg>
<figcaption>Session: the server keeps your details and hands you a numbered ticket.</figcaption>
</figure>
<figure class="sketch">
<svg viewBox="0 0 220 190" role="img" aria-label="JWT: your details travel on the pass itself, sealed so they can’t be altered.">
<g class="washes">
<rect class="w-yellow" x="20" y="84" width="180" height="42" rx="10"/><circle class="w-red" cx="170" cy="105" r="13"/>
</g>
<g class="ink">
<rect x="20" y="84" width="180" height="42" rx="10"/><circle cx="170" cy="105" r="13"/><circle class="thin" cx="170" cy="105" r="8"/><path class="thin" d="M170 118v18"/>
</g>
<text class="t-code" x="30" y="101" text-anchor="start" style="font-size:11px;">Ana · member</text><text class="t-code" x="30" y="117" text-anchor="start" style="font-size:10px;">until 9 pm</text><text class="t-hand" x="110" y="50" text-anchor="middle" style="font-size:13px;">the details travel with you</text><text class="t-sub" x="170" y="150" text-anchor="middle" style="font-size:12px;">the seal</text>

</svg>
<figcaption>JWT: your details travel on the pass itself, sealed so they can’t be altered.</figcaption>
</figure>
</div>

With **session-based authentication**, the server keeps a record of the logged-in user — the **session** — and gives the client an identifier for it, usually stored in a cookie. The client sends the identifier with each request, and the server looks up who it belongs to, like handing in a numbered cloakroom ticket.

With **JWT-based authentication**, the server gives the client a **JSON Web Token**: a compact token containing claims about the user, such as their id, and a cryptographic signature. The client sends the token with each request, and the server verifies the signature instead of looking anything up.

> [!WARNING] Signed is not secret
> A JWT’s contents are encoded, not encrypted: anyone holding one can read them. The signature prevents the token from being *altered*, not from being *read*.

Neither approach is universally better. The aim is to understand how each works, how it is implemented, what problems it addresses, and where it fits in an application’s architecture.

### Role-based access control

Assigning every permission to every user one by one quickly becomes unmanageable. **Role-based access control** (RBAC) instead grants permissions to **roles**, and gives each user a role.

<figure class="sketch">
<svg viewBox="0 0 440 210" role="img" aria-label="Role-based access control: hand people a keyring for their role, instead of cutting keys one by one.">
<g class="washes">
<rect class="w-ochre" x="30" y="30" width="380" height="14" rx="2"/><circle class="w-yellow" cx="100" cy="94.4" r="7"/><circle class="w-yellow" cx="226.6" cy="93.4" r="7"/><circle class="w-sky" cx="213.4" cy="93.4" r="7"/><circle class="w-yellow" cx="357.9" cy="86.5" r="7"/><circle class="w-sky" cx="346.6" cy="93.4" r="7"/><circle class="w-green" cx="333.4" cy="93.4" r="7"/><circle class="w-red" cx="322.1" cy="86.5" r="7"/>
</g>
<g class="ink">
<rect x="30" y="30" width="380" height="14" rx="2"/><path d="M100 44v10"/><circle cx="100" cy="70" r="16"/><circle cx="100" cy="94.4" r="7"/><path d="M100 100.4L100 124"/><path d="M220 44v10"/><circle cx="220" cy="70" r="16"/><circle cx="226.6" cy="93.4" r="7"/><path d="M228.3 99.3L234.7 122"/><circle cx="213.4" cy="93.4" r="7"/><path d="M211.7 99.3L205.3 122"/><path d="M340 44v10"/><circle cx="340" cy="70" r="16"/><circle cx="357.9" cy="86.5" r="7"/><path d="M362.4 90.7L379.7 106.6"/><circle cx="346.6" cy="93.4" r="7"/><path d="M348.3 99.3L354.7 122"/><circle cx="333.4" cy="93.4" r="7"/><path d="M331.7 99.3L325.3 122"/><circle cx="322.1" cy="86.5" r="7"/><path d="M317.6 90.7L300.3 106.6"/>
</g>
<text class="t-hand" x="100" y="172" text-anchor="middle" style="font-size:16px;">User</text><text class="t-sub" x="100" y="192" text-anchor="middle" style="font-size:12px;">1 key</text><text class="t-hand" x="220" y="172" text-anchor="middle" style="font-size:16px;">Moderator</text><text class="t-sub" x="220" y="192" text-anchor="middle" style="font-size:12px;">2 keys</text><text class="t-hand" x="340" y="172" text-anchor="middle" style="font-size:16px;">Administrator</text><text class="t-sub" x="340" y="192" text-anchor="middle" style="font-size:12px;">4 keys</text>

</svg>
<figcaption>Role-based access control: hand people a keyring for their role, instead of cutting keys one by one.</figcaption>
</figure>

| Role | Example permissions |
|---|---|
| User | Read and manage their own information |
| Moderator | Moderate content |
| Administrator | Manage application-wide resources |

This is an illustrative example; the point is that access control can be organised around roles rather than individuals.

## Documents and MongoDB

Relational databases are not the only way to store data. A broad family of databases, grouped under the name **NoSQL**, organise data in other ways. The course covers one of the most widely used: **MongoDB**.

### Documents and collections

MongoDB is **document-oriented**. Instead of rows in tables, it stores **documents** — records whose structure looks a lot like JSON — grouped into **collections**.

<figure class="sketch">
<svg viewBox="0 0 440 236" role="img" aria-label="MongoDB keeps documents in collections, like folders in a drawer. A document can even hold a smaller document inside it.">
<g class="washes">
<rect class="w-grey" x="30" y="120" width="170" height="96" rx="4"/><rect class="w-ochre" x="44" y="92" width="30" height="34" rx="2"/><rect class="w-yellow" x="80" y="92" width="30" height="34" rx="2"/><rect class="w-ochre" x="116" y="92" width="30" height="34" rx="2"/><rect class="w-sky" x="152" y="92" width="30" height="34" rx="2"/><rect class="w-paper" x="250" y="30" width="160" height="176" rx="4"/><rect class="w-sky" x="300" y="132" width="98" height="52" rx="3"/>
</g>
<g class="ink">
<rect x="30" y="120" width="170" height="96" rx="4"/><path class="thick" d="M100 168h30"/><rect x="44" y="92" width="30" height="34" rx="2"/><path class="thin" d="M48 92v-6h12v6"/><rect x="80" y="92" width="30" height="34" rx="2"/><path class="thin" d="M84 92v-6h12v6"/><rect x="116" y="92" width="30" height="34" rx="2"/><path class="thin" d="M120 92v-6h12v6"/><rect x="152" y="92" width="30" height="34" rx="2"/><path class="thin" d="M156 92v-6h12v6"/><rect x="250" y="30" width="160" height="176" rx="4"/><rect x="300" y="132" width="98" height="52" rx="3"/><path class="thin" d="M340 128v-8l6 4"/><path class="dash" d="M140 90 Q186.5 55.8 244 60M244 60L237.5 62.6M244 60L237.9 56.5"/>
</g>
<text class="t-hand" x="115" y="232" text-anchor="middle" style="font-size:14px;">a collection</text><text class="t-code" x="264" y="64" text-anchor="start" style="font-size:12px;">name</text><text class="t-code" x="396" y="64" text-anchor="end" style="font-size:12px;">"Alice"</text><text class="t-code" x="264" y="90" text-anchor="start" style="font-size:12px;">email</text><text class="t-code" x="396" y="90" text-anchor="end" style="font-size:12px;">"alice@…"</text><text class="t-code" x="264" y="118" text-anchor="start" style="font-size:12px;">preferences</text><text class="t-code" x="349" y="162" text-anchor="middle" style="font-size:11.5px;">theme: "dark"</text><text class="t-hand" x="330" y="228" text-anchor="middle" style="font-size:14px;">one document</text>

</svg>
<figcaption>MongoDB keeps documents in collections, like folders in a drawer. A document can even hold a smaller document inside it.</figcaption>
</figure>

```json
{
  "name": "Alice",
  "email": "alice@example.com",
  "preferences": {
    "theme": "dark"
  }
}
```

A document holds fields and values, and can contain smaller documents inside it, as `preferences` does here. MongoDB and PostgreSQL are not two names for the same thing: they represent different approaches to organising information, and the right choice depends on the structure and needs of an application. Learning both gives a broader understanding of data storage.

### CRUD

Whatever the database, applications perform four basic operations on data, known together as **CRUD**:

| Operation | Meaning | Usually sent as |
|---|---|---|
| **C**reate | Add new information | `POST` |
| **R**ead | Retrieve information | `GET` |
| **U**pdate | Modify existing information | `PUT` or `PATCH` |
| **D**elete | Remove information | `DELETE` |

A task application is CRUD in miniature: create a task, view your tasks, change one, delete one. Much of everyday backend development is creating, reading, updating and deleting information well.

### MongoDB in a real application

MongoDB isn’t studied in isolation. It is integrated with Node.js, Express, middleware and authentication, so you learn how an application and its database cooperate.

### A first look at aggregation

This section also introduces MongoDB’s **aggregation pipeline**, which has a dedicated section of its own later. That later section should be completed before the next major project, which relies on it heavily.

## Project: the URL shortener

The first major project is a **URL shortener**: give it a long link and it produces a short one.

| | |
|---|---|
| Original URL | `https://example.com/articles/technology/backend-development/an-extremely-long-article-url` |
| Shortened URL | `https://short.example/a7xK2` |

<figure class="sketch">
<svg viewBox="0 0 440 340" role="img" aria-label="A URL shortener is an iceberg: one small box on the surface, a great deal of engineering underneath.">
<g class="washes">
<rect class="w-sky" x="0" y="0" width="440" height="108"/><rect class="w-blue" x="0" y="108" width="440" height="232"/><path class="w-paper" d="M196 108L216 60L232 74L246 54L262 108Z"/><path class="w-paper" d="M150 108Q120 160 140 220Q170 300 230 318Q300 300 320 230Q340 160 300 108Z"/><rect class="w-paper" x="176" y="22" width="136" height="22" rx="3"/><path class="w-red" d="M62 104h50l-8 10H70Z"/>
</g>
<g class="ink">
<path class="thin" d="M0 108H440"/><path d="M196 108L216 60L232 74L246 54L262 108"/><path class="dash" d="M150 108Q120 160 140 220Q170 300 230 318Q300 300 320 230Q340 160 300 108"/><path class="thin" d="M30 100q10-6 20 0t20 0M380 98q10-6 20 0t20 0"/><rect x="176" y="22" width="136" height="22" rx="3"/><path class="thin" d="M232 44L228 60"/><path d="M62 104h50l-8 10H70Z"/><path class="thin" d="M86 104V78l16 20Z"/>
</g>
<text class="t-code" x="244" y="37" text-anchor="middle" style="font-size:11px;">short.link/a7xK2</text><text class="t-hand" x="190" y="140" text-anchor="middle" style="font-size:14px;">validation</text><text class="t-hand" x="270" y="150" text-anchor="middle" style="font-size:14px;">authentication</text><text class="t-hand" x="176" y="180" text-anchor="middle" style="font-size:14px;">the database</text><text class="t-hand" x="276" y="192" text-anchor="middle" style="font-size:14px;">redirects</text><text class="t-hand" x="196" y="226" text-anchor="middle" style="font-size:14px;">configuration</text><text class="t-hand" x="268" y="236" text-anchor="middle" style="font-size:14px;">error handling</text><text class="t-hand" x="232" y="276" text-anchor="middle" style="font-size:14px;">deployment</text><text class="t-hand" x="232" y="300" text-anchor="middle" style="font-size:14px;">security</text>

</svg>
<figcaption>A URL shortener is an iceberg: one small box on the surface, a great deal of engineering underneath.</figcaption>
</figure>

The feature looks almost trivial. Services such as Bitly and Dub show how much infrastructure actually lies behind it. A simple feature can require a surprisingly sophisticated backend.

### What it must do

<figure class="sketch stepper ">
<svg viewBox="0 0 440 568" role="img" aria-label="Step-through diagram: A user hands the service a long URL. The backend validates it: is it present, and is it really a URL? It generates or assigns a short identifier. It stores the relationship between the identifier and the original URL. Later, anyone can open the short link. The backend looks up the original URL and redirects the visitor there.">
<g class="washes">
<g data-step="1"><rect class="w-paper" x="70" y="14" width="300" height="60" rx="14"/><rect class="w-paper" x="86" y="36" width="32" height="16" rx="3"/></g>
<g data-step="2"><rect class="w-green" x="70" y="106" width="300" height="60" rx="14"/><path class="w-green" d="M102 122L114 127V136Q113 146 102 151Q91 146 90 136V127Z"/></g>
<g data-step="3"><rect class="w-yellow" x="70" y="198" width="300" height="60" rx="14"/><rect class="w-paper" x="90" y="216" width="24" height="24" rx="5"/></g>
<g data-step="4"><rect class="w-ochre" x="70" y="290" width="300" height="60" rx="14"/><path class="w-ochre" d="M89 310.4V329.6A13 4.4 0 0 0 115 329.6V310.4A13 4.4 0 0 0 89 310.4Z"/></g>
<g data-step="5"><rect class="w-sky" x="70" y="382" width="300" height="60" rx="14"/><rect class="w-sky" x="86" y="400" width="32" height="24" rx="6"/></g>
<g data-step="6"><rect class="w-blue" x="70" y="474" width="300" height="60" rx="14"/></g>
</g>
<g class="ink">
<g data-step="1"><rect x="70" y="14" width="300" height="60" rx="14"/><rect x="86" y="36" width="32" height="16" rx="3"/><circle cx="86" cy="44" r="4"/><circle cx="118" cy="44" r="4"/><path class="thin" d="M93 42h18M93 47h12"/></g>
<g data-step="2"><path d="M220 79 Q220 90 220 101M220 101L217 94.7M220 101L223 94.7"/><rect x="70" y="106" width="300" height="60" rx="14"/><path d="M102 122L114 127V136Q113 146 102 151Q91 146 90 136V127Z"/><path class="thin" d="M97 136l4 4 7-8"/></g>
<g data-step="3"><path d="M220 171 Q220 182 220 193M220 193L217 186.7M220 193L223 186.7"/><rect x="70" y="198" width="300" height="60" rx="14"/><rect x="90" y="216" width="24" height="24" rx="5"/><circle class="solid" cx="96" cy="222" r="1.8"/><circle class="solid" cx="108" cy="234" r="1.8"/><circle class="solid" cx="102" cy="228" r="1.8"/><circle class="solid" cx="108" cy="222" r="1.8"/><circle class="solid" cx="96" cy="234" r="1.8"/></g>
<g data-step="4"><path d="M220 263 Q220 274 220 285M220 285L217 278.7M220 285L223 278.7"/><rect x="70" y="290" width="300" height="60" rx="14"/><ellipse cx="102" cy="310.4" rx="13" ry="4.4"/><path d="M89 310.4V329.6A13 4.4 0 0 0 115 329.6V310.4"/><path class="thin" d="M89 320A13 4.4 0 0 0 115 320"/></g>
<g data-step="5"><path d="M220 355 Q220 366 220 377M220 377L217 370.7M220 377L223 370.7"/><rect x="70" y="382" width="300" height="60" rx="14"/><rect x="86" y="400" width="32" height="24" rx="6"/><path d="M86 411H118"/><circle cx="94" cy="405.5" r="1.8"/><circle cx="101" cy="405.5" r="1.8"/><circle cx="108" cy="405.5" r="1.8"/></g>
<g data-step="6"><path d="M220 447 Q220 458 220 469M220 469L217 462.7M220 469L223 462.7"/><rect x="70" y="474" width="300" height="60" rx="14"/><path class="thick" d="M88 512Q90 494 110 496l-5 -5M110 496l-5 5"/></g>
</g>
<g data-step="1"><text class="t-title" x="132" y="41" text-anchor="start">Receive a long URL</text><text class="t-sub" x="132" y="59" text-anchor="start">from a signed-in user</text></g>
<g data-step="2"><text class="t-title" x="132" y="133" text-anchor="start">Check it</text><text class="t-sub" x="132" y="151" text-anchor="start">is it really a valid URL?</text></g>
<g data-step="3"><text class="t-title" x="132" y="225" text-anchor="start">Pick a short code</text><text class="t-sub" x="132" y="243" text-anchor="start">for example a7xK2</text></g>
<g data-step="4"><text class="t-title" x="132" y="317" text-anchor="start">Store the pair</text><text class="t-sub" x="132" y="335" text-anchor="start">a7xK2 → the long URL</text></g>
<g data-step="5"><text class="t-title" x="132" y="409" text-anchor="start">Someone visits</text><text class="t-sub" x="132" y="427" text-anchor="start">short.link/a7xK2</text></g>
<g data-step="6"><text class="t-title" x="132" y="501" text-anchor="start">Look up and redirect</text><text class="t-sub" x="132" y="519" text-anchor="start">send them to the long URL</text></g>

</svg>
<ol class="stepper-steps"><li>A user hands the service a long URL.</li><li>The backend <strong>validates</strong> it: is it present, and is it really a URL?</li><li>It generates or assigns a short <strong>identifier</strong>.</li><li>It <strong>stores</strong> the relationship between the identifier and the original URL.</li><li>Later, anyone can open the short link.</li><li>The backend looks up the original URL and <strong>redirects</strong> the visitor there.</li></ol>
<figcaption>The six things every URL shortener must do. A production one does a great deal more.</figcaption>
</figure>

A production-grade shortener needs much more than those six steps: authentication, validation, database management, URL management, middleware, configuration, security, deployment, error handling, and managing users and their links.

### The technology stack

| Technology | Role in the project |
|---|---|
| Express | Backend framework |
| Drizzle ORM | Database interaction |
| PostgreSQL | Relational database |
| JWT | Authentication |
| Zod | Validation |
| Docker | Containerisation and environment management |

The purpose of combining these is to move beyond isolated tools and learn how they are integrated into one complete application.

### Validation with Zod

A backend must never assume that incoming information is correct. A value may be missing, in the wrong format, of the wrong type, far too long — or deliberately malicious. **Validation** is checking that incoming information meets the application’s requirements before it is used.

<figure class="sketch is-wide">
<svg viewBox="0 0 460 250" role="img" aria-label="Validation is the bouncer at the door: anything that doesn’t match the schema doesn’t get in.">
<g class="washes">
<rect class="w-red" x="180" y="40" width="110" height="176" rx="4"/><rect class="w-paper" x="196" y="18" width="78" height="18" rx="2"/><path class="w-slate" d="M124.5 151.9 Q140 144.9 155.5 151.9 L164 197.6 Q140 202.6 116 197.6 Z"/><path class="w-slate" d="M128 130.6Q140 107.3 152 130.6Z"/><rect class="w-paper" x="178.6" y="139.9" width="26" height="34" rx="2"/><rect class="w-green" x="317" y="182.3" width="38" height="27.4" rx="2"/><rect class="w-grey" x="393" y="182.3" width="38" height="27.4" rx="2"/>
</g>
<g class="ink">
<rect x="180" y="40" width="110" height="176" rx="4"/><rect class="thin" x="196" y="58" width="78" height="158" rx="2"/><circle class="solid" cx="262" cy="140" r="3"/><path d="M10 216H450"/><rect x="196" y="18" width="78" height="18" rx="2"/><circle cx="140" cy="136" r="12"/><path d="M124.5 151.9 Q140 144.9 155.5 151.9 L164 197.6 Q140 202.6 116 197.6 Z"/><path d="M132.3 199.6V216M147.7 199.6V216M132.3 216h5M147.7 216h5"/><circle class="solid" cx="145" cy="134.5" r="1.3"/><path class="thin" d="M151.4 136.5q2.6 1.6 0 3.4"/><path d="M128 130.6Q140 107.3 152 130.6"/><path d="M122.7 130.6H157.3"/><path d="M153.9 156.9Q169 162.9 180.6 157.9"/><circle cx="180.6" cy="157.9" r="2.6"/><rect x="178.6" y="139.9" width="26" height="34" rx="2"/><path class="thin" d="M183.572 148.92000000000002h16M183.572 155.92000000000002h16M183.572 162.92000000000002h10"/><rect x="317" y="182.3" width="38" height="27.4" rx="2"/><path class="thin" d="M336 182.3V209.7M317 196H355"/><path class="c-green thick" d="M326 160l7 7 13-15"/><rect x="393" y="182.3" width="38" height="27.4" rx="2"/><path class="thin" d="M412 182.3V209.7M393 196H431"/><path class="c-red thick" d="M404 154l16 16M420 154l-16 16"/>
</g>
<text class="t-hand" x="235" y="31" text-anchor="middle" style="font-size:12.5px;">your app</text><text class="t-hand" x="140" y="240" text-anchor="middle" style="font-size:14px;">the schema</text><text class="t-code" x="340" y="236" text-anchor="middle" style="font-size:12px;">url: ✓</text><text class="t-code" x="414" y="236" text-anchor="middle" style="font-size:12px;">url: ?</text>

</svg>
<figcaption>Validation is the bouncer at the door: anything that doesn’t match the schema doesn’t get in.</figcaption>
</figure>

**Zod** is a library for defining the expected shape of data, called a **schema**, and checking input against it:

```js
// A sketch of the idea
const shortenRequest = z.object({
  url: z.string().url(),
});
```

Think of validation as a boundary: information arriving from outside the application is not trustworthy simply because a client sent it.

### Configuration and authentication

Applications run in several **environments** — development on your own computer, testing, and production for real users — and each needs different settings: different databases, different secret keys. The project manages this **configuration** properly, alongside authentication and Docker, exposing the practical concerns that appear as soon as an application moves beyond the simplest examples.

### Why this project matters

The URL shortener is a foundational project because it is where separate ideas stop being separate. Node.js, Express, database interaction, authentication, validation, middleware, configuration, Docker and application structure all start to form one coherent system.

## Docker and deployment

Docker is a substantial subject — effectively a course within the course. It covers Docker fundamentals, networking, volumes, custom builds, Docker Compose, debugging, and deploying to AWS with ECR and ECS.

### The problem Docker solves

Software is more than source code. To run, an application may need a particular runtime, specific dependencies, configuration, other services and particular versions of all of them. A program that works perfectly on one computer can break on another simply because the environments differ — a different version installed, a setting missing, a dependency behaving differently.

<figure class="sketch is-wide">
<svg viewBox="0 0 470 260" role="img" aria-label="Docker packs each part of your system into a standard container that runs the same on any ship.">
<g class="washes">
<rect class="w-blue" x="0" y="196" width="470" height="64"/><path class="w-red" d="M40 174H400L372 214H72Z"/><rect class="w-ochre" x="70" y="132" width="76" height="42" rx="1.5"/><rect class="w-sky" x="152" y="132" width="76" height="42" rx="1.5"/><rect class="w-green" x="234" y="132" width="76" height="42" rx="1.5"/><rect class="w-yellow" x="316" y="132" width="76" height="42" rx="1.5"/><rect class="w-red" x="152" y="90" width="76" height="42" rx="1.5"/><rect class="w-yellow" x="408" y="120" width="22" height="30" rx="2"/>
</g>
<g class="ink">
<path class="thin" d="M0 196q20-6 40 0t40 0 40 0 40 0 40 0 40 0 40 0 40 0 40 0 40 0 40 0 40 0"/><path d="M40 174H400L372 214H72Z"/><path class="thin" d="M60 230q10-5 20 0t20 0M300 244q10-5 20 0t20 0"/><rect x="70" y="132" width="76" height="42" rx="1.5"/><path class="thin" d="M76 135V171"/><path class="thin" d="M83 135V171"/><path class="thin" d="M90 135V171"/><path class="thin" d="M97 135V171"/><path class="thin" d="M104 135V171"/><path class="thin" d="M111 135V171"/><path class="thin" d="M118 135V171"/><path class="thin" d="M125 135V171"/><path class="thin" d="M132 135V171"/><path class="thin" d="M139 135V171"/><rect x="152" y="132" width="76" height="42" rx="1.5"/><path class="thin" d="M158 135V171"/><path class="thin" d="M165 135V171"/><path class="thin" d="M172 135V171"/><path class="thin" d="M179 135V171"/><path class="thin" d="M186 135V171"/><path class="thin" d="M193 135V171"/><path class="thin" d="M200 135V171"/><path class="thin" d="M207 135V171"/><path class="thin" d="M214 135V171"/><path class="thin" d="M221 135V171"/><rect x="234" y="132" width="76" height="42" rx="1.5"/><path class="thin" d="M240 135V171"/><path class="thin" d="M247 135V171"/><path class="thin" d="M254 135V171"/><path class="thin" d="M261 135V171"/><path class="thin" d="M268 135V171"/><path class="thin" d="M275 135V171"/><path class="thin" d="M282 135V171"/><path class="thin" d="M289 135V171"/><path class="thin" d="M296 135V171"/><path class="thin" d="M303 135V171"/><rect x="316" y="132" width="76" height="42" rx="1.5"/><path class="thin" d="M322 135V171"/><path class="thin" d="M329 135V171"/><path class="thin" d="M336 135V171"/><path class="thin" d="M343 135V171"/><path class="thin" d="M350 135V171"/><path class="thin" d="M357 135V171"/><path class="thin" d="M364 135V171"/><path class="thin" d="M371 135V171"/><path class="thin" d="M378 135V171"/><path class="thin" d="M385 135V171"/><rect x="152" y="90" width="76" height="42" rx="1.5"/><path class="thin" d="M158 93V129"/><path class="thin" d="M165 93V129"/><path class="thin" d="M172 93V129"/><path class="thin" d="M179 93V129"/><path class="thin" d="M186 93V129"/><path class="thin" d="M193 93V129"/><path class="thin" d="M200 93V129"/><path class="thin" d="M207 93V129"/><path class="thin" d="M214 93V129"/><path class="thin" d="M221 93V129"/><path class="thick" d="M420 196V40H300M420 60l-20-20M330 40v20"/><path class="thin" d="M330 60v26"/><rect x="318" y="86" width="24" height="4" rx="1"/><rect x="408" y="120" width="22" height="30" rx="2"/>
</g>
<rect x="82" y="145" width="52" height="16" rx="2" style="fill:#FBFAF6;stroke:#2B2723;stroke-width:.8"/><text class="t-hand" x="108" y="157" text-anchor="middle" style="font-size:11px;">your app</text><rect x="164" y="145" width="52" height="16" rx="2" style="fill:#FBFAF6;stroke:#2B2723;stroke-width:.8"/><text class="t-hand" x="190" y="157" text-anchor="middle" style="font-size:11px;">database</text><rect x="246" y="145" width="52" height="16" rx="2" style="fill:#FBFAF6;stroke:#2B2723;stroke-width:.8"/><text class="t-hand" x="272" y="157" text-anchor="middle" style="font-size:11px;">cache</text><rect x="328" y="145" width="52" height="16" rx="2" style="fill:#FBFAF6;stroke:#2B2723;stroke-width:.8"/><text class="t-hand" x="354" y="157" text-anchor="middle" style="font-size:11px;">worker</text>

</svg>
<figcaption>Docker packs each part of your system into a standard container that runs the same on any ship.</figcaption>
</figure>

Docker packages an application together with the environment it needs, so that it runs the same way wherever it goes. The aim is environments that are **reproducible** and **manageable**.

### Images and containers

Two terms sit at the centre of Docker. An **image** is a packaged, unchanging definition of an environment: the application, its dependencies and its configuration. A **container** is a running instance of an image. You can start many containers from the same image.

<figure class="sketch is-wide">
<svg viewBox="0 0 460 240" role="img" aria-label="An image is the recipe and the cutter. Each container is one cookie made from it: you can bake as many as you like.">
<g class="washes">
<rect class="w-paper" x="30" y="40" width="120" height="150" rx="4"/><path class="w-grey" d="M226 58l8 18 20 2-15 13 5 20-18-10-18 10 5-20-15-13 20-2z"/><path class="w-ochre" d="M330 70l8 18 20 2-15 13 5 20-18-10-18 10 5-20-15-13 20-2z"/><path class="w-orange" d="M390 82l8 18 20 2-15 13 5 20-18-10-18 10 5-20-15-13 20-2z"/><path class="w-ochre" d="M346 138l8 18 20 2-15 13 5 20-18-10-18 10 5-20-15-13 20-2z"/><path class="w-yellow" d="M408 150l8 18 20 2-15 13 5 20-18-10-18 10 5-20-15-13 20-2z"/>
</g>
<g class="ink">
<rect x="30" y="40" width="120" height="150" rx="4"/><path class="thin" d="M44 66h70M44 84h88M44 102h60M44 120h80M44 138h52"/><path d="M226 58l8 18 20 2-15 13 5 20-18-10-18 10 5-20-15-13 20-2z"/><path class="thin" d="M226 58v-14"/><path d="M156 110 Q176 110 196 110M196 110L188.8 113.5M196 110L188.8 106.5"/><path d="M262 110 Q281 110 300 110M300 110L292.8 113.5M300 110L292.8 106.5"/><path d="M330 70l8 18 20 2-15 13 5 20-18-10-18 10 5-20-15-13 20-2z"/><path d="M390 82l8 18 20 2-15 13 5 20-18-10-18 10 5-20-15-13 20-2z"/><path d="M346 138l8 18 20 2-15 13 5 20-18-10-18 10 5-20-15-13 20-2z"/><path d="M408 150l8 18 20 2-15 13 5 20-18-10-18 10 5-20-15-13 20-2z"/>
</g>
<text class="t-hand" x="90" y="214" text-anchor="middle" style="font-size:16px;">the image</text><text class="t-sub" x="90" y="232" text-anchor="middle" style="font-size:12.5px;">a frozen recipe</text><text class="t-hand" x="370" y="214" text-anchor="middle" style="font-size:16px;">containers</text><text class="t-sub" x="370" y="232" text-anchor="middle" style="font-size:12.5px;">running copies, made from it</text>

</svg>
<figcaption>An image is the recipe and the cutter. Each container is one cookie made from it: you can bake as many as you like.</figcaption>
</figure>

A container is isolated from other software on the machine, but it is not a whole separate computer. Containers share the host computer’s operating-system kernel rather than each running a complete operating system, which is a large part of why they start in seconds. How that differs from a virtual machine is explained in the Docker lectures.

### Networking

Applications made of several parts must communicate: a backend container with a database container, with other services, with external APIs, with the host machine. **Docker networking** provides the mechanisms for containers to reach each other and the outside world, which matters as soon as a system has more than one service.

### Volumes

Containers are designed to be disposable: you stop, remove and recreate them freely. But a database holds information that must not vanish when its container is replaced. A **volume** is storage that lives outside any single container’s lifecycle, so data persists while containers come and go.

<figure class="sketch stepper ">
<svg viewBox="0 0 440 236" role="img" aria-label="Step-through diagram: A database runs in a container, but its data lives in a volume outside it. Containers are disposable: you can stop, delete and rebuild them freely. A new container connects to the same volume, and every record is still there.">
<g class="washes">
<rect class="w-grey" x="300" y="110" width="90" height="90" rx="6"/><circle class="w-yellow" cx="345" cy="150" r="18"/>
<g data-only="1"><rect class="w-blue" x="60" y="120" width="120" height="80" rx="1.5"/><path class="w-ochre" d="M100 144.8V179.2A20 6.8 0 0 0 140 179.2V144.8A20 6.8 0 0 0 100 144.8Z"/></g>
<g data-only="2"><rect class="w-grey" x="60" y="120" width="120" height="80" rx="1.5"/></g>
<g data-only="3"><rect class="w-green" x="60" y="120" width="120" height="80" rx="1.5"/><path class="w-ochre" d="M100 144.8V179.2A20 6.8 0 0 0 140 179.2V144.8A20 6.8 0 0 0 100 144.8Z"/></g>
</g>
<g class="ink">
<path d="M10 200H430"/><rect x="300" y="110" width="90" height="90" rx="6"/><circle cx="345" cy="150" r="18"/><path class="thin" d="M345 138v24M333 150h24"/>
<g data-only="1"><rect x="60" y="120" width="120" height="80" rx="1.5"/><path class="thin" d="M66 123V197"/><path class="thin" d="M73 123V197"/><path class="thin" d="M80 123V197"/><path class="thin" d="M87 123V197"/><path class="thin" d="M94 123V197"/><path class="thin" d="M101 123V197"/><path class="thin" d="M108 123V197"/><path class="thin" d="M115 123V197"/><path class="thin" d="M122 123V197"/><path class="thin" d="M129 123V197"/><path class="thin" d="M136 123V197"/><path class="thin" d="M143 123V197"/><path class="thin" d="M150 123V197"/><path class="thin" d="M157 123V197"/><path class="thin" d="M164 123V197"/><path class="thin" d="M171 123V197"/><ellipse cx="120" cy="144.8" rx="20" ry="6.8"/><path d="M100 144.8V179.2A20 6.8 0 0 0 140 179.2V144.8"/><path class="thin" d="M100 162A20 6.8 0 0 0 140 162"/><path class="c-blue thick" d="M180 150H300"/></g>
<g data-only="2"><rect x="60" y="120" width="120" height="80" rx="1.5"/><path class="thin" d="M66 123V197"/><path class="thin" d="M73 123V197"/><path class="thin" d="M80 123V197"/><path class="thin" d="M87 123V197"/><path class="thin" d="M94 123V197"/><path class="thin" d="M101 123V197"/><path class="thin" d="M108 123V197"/><path class="thin" d="M115 123V197"/><path class="thin" d="M122 123V197"/><path class="thin" d="M129 123V197"/><path class="thin" d="M136 123V197"/><path class="thin" d="M143 123V197"/><path class="thin" d="M150 123V197"/><path class="thin" d="M157 123V197"/><path class="thin" d="M164 123V197"/><path class="thin" d="M171 123V197"/><path class="c-red thick" d="M50 110l140 100M190 110L50 210"/></g>
<g data-only="3"><rect x="60" y="120" width="120" height="80" rx="1.5"/><path class="thin" d="M66 123V197"/><path class="thin" d="M73 123V197"/><path class="thin" d="M80 123V197"/><path class="thin" d="M87 123V197"/><path class="thin" d="M94 123V197"/><path class="thin" d="M101 123V197"/><path class="thin" d="M108 123V197"/><path class="thin" d="M115 123V197"/><path class="thin" d="M122 123V197"/><path class="thin" d="M129 123V197"/><path class="thin" d="M136 123V197"/><path class="thin" d="M143 123V197"/><path class="thin" d="M150 123V197"/><path class="thin" d="M157 123V197"/><path class="thin" d="M164 123V197"/><path class="thin" d="M171 123V197"/><ellipse cx="120" cy="144.8" rx="20" ry="6.8"/><path d="M100 144.8V179.2A20 6.8 0 0 0 140 179.2V144.8"/><path class="thin" d="M100 162A20 6.8 0 0 0 140 162"/><path class="c-blue thick" d="M180 150H300"/></g>
</g>
<text class="t-hand" x="345" y="224" text-anchor="middle" style="font-size:15px;">the volume</text><text class="t-sub" x="345" y="98" text-anchor="middle" style="font-size:13px;">your data</text>
<g data-only="1"><text class="t-hand" x="120" y="224" text-anchor="middle" style="font-size:14px;">database container</text></g>
<g data-only="2"><text class="t-hand" x="120" y="224" text-anchor="middle" style="font-size:14px;">container replaced</text></g>
<g data-only="3"><text class="t-hand" x="120" y="224" text-anchor="middle" style="font-size:14px;">a brand-new container</text><text class="t-hand" x="240" y="140" text-anchor="middle" style="font-size:15px;">still there!</text></g>

</svg>
<ol class="stepper-steps"><li>A database runs in a container, but its data lives in a <strong>volume</strong> outside it.</li><li>Containers are disposable: you can stop, delete and rebuild them freely.</li><li>A new container connects to the same volume, and every record is still there.</li></ol>
<figcaption>Volumes keep data safe while the containers around it come and go.</figcaption>
</figure>

### Custom builds

Ready-made images exist for common software, but your own application needs an environment tailored to it: particular dependencies, configuration, your code, and instructions for starting it. Docker lets you build **custom images**, describing that environment so it can be recreated exactly — a central step in packaging applications for deployment.

### Docker Compose

A typical development environment might need a backend server, a database and another supporting service. Starting and configuring each container separately becomes tedious. **Docker Compose** lets you describe the whole multi-container setup in one configuration file and manage it as a unit.

### Debugging

Knowing a technology means more than making it work when everything goes right. It means investigating when it doesn’t: a container that won’t start, services that can’t reach each other, missing configuration, a volume not mounted, a broken image. Debugging works best as investigation rather than guessing: state what you expected, observe what actually happened, find where the two differ, gather evidence, and test the smallest experiment that could confirm or rule out your idea.

### Deploying to AWS

Eventually an application must run somewhere other than your own computer, so other people can use it. **Cloud platforms** rent out computing infrastructure for this; **AWS** (Amazon Web Services) is one of them. Two of its services matter here: **Amazon ECR** (Elastic Container Registry) stores container images, and **Amazon ECS** (Elastic Container Service) runs and manages containers.

<figure class="sketch stepper ">
<svg viewBox="0 0 440 380" role="img" aria-label="Step-through diagram: It starts as application code, with instructions for building its environment. A Docker build packs code and environment together into an image. The image is pushed to ECR, Amazon’s registry where images are stored. ECS pulls the image and runs it as containers in the cloud, keeping them running.">
<g class="washes">
<g data-step="1"><rect class="w-paper" x="60" y="14" width="320" height="62" rx="14"/><path class="w-paper" d="M80 30H96L104 38V60H80Z"/></g>
<g data-step="2"><rect class="w-ochre" x="60" y="108" width="320" height="62" rx="14"/><path class="w-ochre" d="M76 151V137l8 -6v6l8 -6v6l8 -6V125h6V151Z"/></g>
<g data-step="3"><rect class="w-sky" x="60" y="202" width="320" height="62" rx="14"/><rect class="w-red" x="79" y="222" width="7" height="9" rx="1"/><rect class="w-red" x="79" y="236" width="7" height="9" rx="1"/><rect class="w-blue" x="88" y="222" width="7" height="9" rx="1"/><rect class="w-blue" x="88" y="236" width="7" height="9" rx="1"/><rect class="w-green" x="97" y="222" width="7" height="9" rx="1"/><rect class="w-green" x="97" y="236" width="7" height="9" rx="1"/></g>
<g data-step="4"><rect class="w-blue" x="60" y="296" width="320" height="62" rx="14"/><path class="w-blue" d="M75 329H109L103 339H81Z"/><rect class="w-red" x="80" y="319" width="9" height="9" rx="1"/><rect class="w-green" x="90" y="319" width="9" height="9" rx="1"/><rect class="w-yellow" x="95" y="311" width="9" height="8" rx="1"/></g>
</g>
<g class="ink">
<g data-step="1"><rect x="60" y="14" width="320" height="62" rx="14"/><path d="M80 30H96L104 38V60H80Z"/><path class="thin" d="M96 30V38H104"/><path class="thin" d="M86 42h12"/><path class="thin" d="M86 48h6"/><path class="thin" d="M86 54h12"/></g>
<g data-step="2"><path d="M220 81 Q220 92 220 103M220 103L217 96.7M220 103L223 96.7"/><rect x="60" y="108" width="320" height="62" rx="14"/><path d="M76 151V137l8 -6v6l8 -6v6l8 -6V125h6V151Z"/></g>
<g data-step="3"><path d="M220 175 Q220 186 220 197M220 197L217 190.7M220 197L223 190.7"/><rect x="60" y="202" width="320" height="62" rx="14"/><rect x="76" y="219" width="32" height="28" rx="2"/><path d="M76 233H108"/></g>
<g data-step="4"><path d="M220 269 Q220 280 220 291M220 291L217 284.7M220 291L223 284.7"/><rect x="60" y="296" width="320" height="62" rx="14"/><path d="M75 329H109L103 339H81Z"/><rect x="80" y="319" width="9" height="9" rx="1"/><rect x="90" y="319" width="9" height="9" rx="1"/><rect x="95" y="311" width="9" height="8" rx="1"/></g>
</g>
<g data-step="1"><text class="t-title" x="122" y="42" text-anchor="start">Your application code</text><text class="t-sub" x="122" y="60" text-anchor="start">plus a Dockerfile</text></g>
<g data-step="2"><text class="t-title" x="122" y="136" text-anchor="start">Docker build</text><text class="t-sub" x="122" y="154" text-anchor="start">bakes code and environment into an image</text></g>
<g data-step="3"><text class="t-title" x="122" y="230" text-anchor="start">ECR</text><text class="t-sub" x="122" y="248" text-anchor="start">Amazon’s warehouse for images</text></g>
<g data-step="4"><text class="t-title" x="122" y="324" text-anchor="start">ECS</text><text class="t-sub" x="122" y="342" text-anchor="start">runs and manages the containers</text></g>

</svg>
<ol class="stepper-steps"><li>It starts as <strong>application code</strong>, with instructions for building its environment.</li><li>A <strong>Docker build</strong> packs code and environment together into an <strong>image</strong>.</li><li>The image is pushed to <strong>ECR</strong>, Amazon’s registry where images are stored.</li><li><strong>ECS</strong> pulls the image and runs it as containers in the cloud, keeping them running.</li></ol>
<figcaption>From your laptop to the cloud, simplified. Real deployments add networking, permissions and configuration.</figcaption>
</figure>

This is the simplified path. A real deployment also involves networking, permissions, configuration and other infrastructure. What matters now is the connection the course makes: from building an application to the infrastructure where it actually runs.

## The aggregation pipeline

MongoDB’s aggregation pipeline gets its own dedicated section, and it deserves careful attention, even from someone who already knows basic MongoDB — knowing how to store and fetch documents is not the same as understanding what MongoDB can really do. The next project uses it extensively, so it should be understood properly before moving on.

### Beyond basic operations

CRUD works on individual records. Real questions often concern many records at once: how much revenue came in, which books sold most, how many orders each customer placed, what the average order is worth. Answering them means filtering, transforming, grouping, calculating, combining, restructuring and summarising data. Doing this inside the database, close to the data, is called **aggregation**.

### The pipeline

The word **pipeline** describes the idea well. Documents enter at one end and pass through a sequence of **stages**; each stage performs one operation and passes its result to the next.

<figure class="sketch stepper ">
<svg viewBox="0 0 440 470" role="img" aria-label="Step-through diagram: Documents go in at the top: say, every order the bookshop has ever taken. Stage 1 filters them, keeping only this month’s orders. Stage 2 groups what’s left, one pile per book. Stage 3 calculates: copies sold per book, sorted from most to least. Out comes a small, useful result: this month’s best-sellers. All inside the database.">
<g class="washes">
<g data-step="1"><rect class="w-paper" x="70" y="14" width="300" height="62" rx="14"/><path class="w-paper" d="M90 30H106L114 38V60H90Z"/></g>
<g data-step="2"><rect class="w-sky" x="70" y="108" width="300" height="62" rx="14"/><path class="w-sky" d="M87 127H117L105 140V152L99 149V140Z"/></g>
<g data-step="3"><rect class="w-green" x="70" y="202" width="300" height="62" rx="14"/><rect class="w-red" x="86" y="229" width="9" height="16" rx="1"/><rect class="w-blue" x="97" y="229" width="9" height="16" rx="1"/><rect class="w-green" x="108" y="229" width="9" height="16" rx="1"/></g>
<g data-step="4"><rect class="w-ochre" x="70" y="296" width="300" height="62" rx="14"/><rect class="w-ochre" x="87" y="315" width="30" height="24" rx="3"/></g>
<g data-step="5"><rect class="w-yellow" x="70" y="390" width="300" height="62" rx="14"/><path class="w-paper" d="M90 406H106L114 414V436H90Z"/><rect class="w-blue" x="95" y="423" width="4" height="8"/><rect class="w-red" x="101" y="417" width="4" height="14"/><rect class="w-green" x="107" y="421" width="4" height="10"/></g>
</g>
<g class="ink">
<g data-step="1"><rect x="70" y="14" width="300" height="62" rx="14"/><path d="M90 30H106L114 38V60H90Z"/><path class="thin" d="M106 30V38H114"/><path class="thin" d="M96 42h12"/><path class="thin" d="M96 48h6"/><path class="thin" d="M96 54h12"/></g>
<g data-step="2"><path d="M220 81 Q220 92 220 103M220 103L217 96.7M220 103L223 96.7"/><rect x="70" y="108" width="300" height="62" rx="14"/><path d="M87 127H117L105 140V152L99 149V140Z"/></g>
<g data-step="3"><path d="M220 175 Q220 186 220 197M220 197L217 190.7M220 197L223 190.7"/><rect x="70" y="202" width="300" height="62" rx="14"/><rect x="86" y="229" width="9" height="16" rx="1"/><rect x="97" y="229" width="9" height="16" rx="1"/><rect x="108" y="229" width="9" height="16" rx="1"/><circle cx="91" cy="223" r="2.5"/><circle cx="102" cy="221" r="2.5"/><circle cx="113" cy="224" r="2.5"/></g>
<g data-step="4"><path d="M220 269 Q220 280 220 291M220 291L217 284.7M220 291L223 284.7"/><rect x="70" y="296" width="300" height="62" rx="14"/><rect x="87" y="315" width="30" height="24" rx="3"/><path class="thin" d="M87 321H117"/><circle class="solid" cx="97" cy="321" r="2.2"/><circle class="solid" cx="91" cy="321" r="2.2"/><path class="thin" d="M87 327H117"/><circle class="solid" cx="104" cy="327" r="2.2"/><circle class="solid" cx="98" cy="327" r="2.2"/><path class="thin" d="M87 333H117"/><circle class="solid" cx="110" cy="333" r="2.2"/><circle class="solid" cx="104" cy="333" r="2.2"/></g>
<g data-step="5"><path d="M220 363 Q220 374 220 385M220 385L217 378.7M220 385L223 378.7"/><rect x="70" y="390" width="300" height="62" rx="14"/><path d="M90 406H106L114 414V436H90Z"/><path class="thin" d="M106 406V414H114"/><path class="thin" d="M94 431H111"/></g>
</g>
<g data-step="1"><text class="t-title" x="132" y="42" text-anchor="start">All the orders</text><text class="t-sub" x="132" y="60" text-anchor="start">thousands of documents</text></g>
<g data-step="2"><text class="t-title" x="132" y="136" text-anchor="start">Stage 1: filter</text><text class="t-sub" x="132" y="154" text-anchor="start">keep only this month’s ($match)</text></g>
<g data-step="3"><text class="t-title" x="132" y="230" text-anchor="start">Stage 2: group</text><text class="t-sub" x="132" y="248" text-anchor="start">gather them by book ($group)</text></g>
<g data-step="4"><text class="t-title" x="132" y="324" text-anchor="start">Stage 3: calculate</text><text class="t-sub" x="132" y="342" text-anchor="start">total copies sold, then sort</text></g>
<g data-step="5"><text class="t-title" x="132" y="418" text-anchor="start">The result</text><text class="t-sub" x="132" y="436" text-anchor="start">this month’s best-sellers</text></g>

</svg>
<ol class="stepper-steps"><li>Documents go in at the top: say, every order the bookshop has ever taken.</li><li><strong>Stage 1</strong> filters them, keeping only this month’s orders.</li><li><strong>Stage 2</strong> groups what’s left, one pile per book.</li><li><strong>Stage 3</strong> calculates: copies sold per book, sorted from most to least.</li><li>Out comes a small, useful result: this month’s best-sellers. All inside the database.</li></ol>
<figcaption>The aggregation pipeline: each stage does one job and passes its result to the next.</figcaption>
</figure>

Each stage has a name beginning with `$`: `$match` filters, `$group` groups, `$sort` orders results, `$project` reshapes them, and `$lookup` brings in matching documents from another collection. This is an introductory mental model; the actual pipeline has many stages, each with its own behaviour, and the dedicated section covers them in depth.

> [!TIP] Study building blocks before combining them
> A project is far easier when its underlying concepts have been studied first. The course builds prerequisites deliberately; following its order pays off.

## Project: a project-management application

The largest project is a project-management application inspired by **Basecamp**, a platform where teams organise projects and work together. It runs to about six hours of material, with more being added. This is not a small CRUD exercise; it shows what it takes to build a substantial, production-oriented application.

### Requirements before code

The project begins not with code but with **PRDs** — Product Requirements Documents.

<figure class="sketch">
<svg viewBox="0 0 440 236" role="img" aria-label="Before any code, the plan. A PRD says what the product must do, for whom, and within what limits.">
<g class="washes">
<rect class="w-blue" x="40" y="30" width="250" height="180" rx="3"/><path class="w-ochre" d="M345.9 155.8 Q360 148.8 374.1 155.8 L381.9 197.2 Q360 202.2 338.1 197.2 Z"/>
</g>
<g class="ink">
<rect x="40" y="30" width="250" height="180" rx="3"/><circle class="solid" cx="52" cy="42" r="3"/><circle class="solid" cx="278" cy="42" r="3"/><rect class="thin" x="70" y="70" width="110" height="80"/><path class="dash" d="M70 110H180M120 70V150M150 110v40"/><path class="thin" d="M200 74h70M200 92h60M200 110h66M200 128h50"/><path class="thin" d="M196 74m-6 -4l3 3 5-6"/><path class="thin" d="M196 92m-6 -4l3 3 5-6"/><path class="thin" d="M196 110m-6 -4l3 3 5-6"/><circle cx="360" cy="140.9" r="10.9"/><path d="M345.9 155.8 Q360 148.8 374.1 155.8 L381.9 197.2 Q360 202.2 338.1 197.2 Z"/><path d="M352.9 199.2V214M367.1 199.2V214M352.9 214h-5M367.1 214h-5"/><circle class="solid" cx="355.4" cy="139.6" r="1.3"/><path class="thin" d="M349.6 141.4q-2.6 1.6 0 3.4"/><path d="M347.3 160.8L319.4 153.8"/><circle cx="319.4" cy="153.8" r="2.4"/><path d="M10 214H430"/>
</g>
<text class="t-hand" x="165" y="190" text-anchor="middle" style="font-size:14px;">what we’re building, and for whom</text>

</svg>
<figcaption>Before any code, the plan. A PRD says what the product must do, for whom, and within what limits.</figcaption>
</figure>

A PRD describes what a product or feature must achieve: the problem it solves, who will use it, the functionality required, how it should behave, and the constraints it must respect. Starting here marks a shift in perspective. The question is no longer only “what code should I write?” but “what are we trying to build, and what must the software do?”

### Projects, teams and their data

The application has many projects and teams, with users participating in them, collaborating, and holding different responsibilities. That immediately raises data-modelling questions: what exactly is a project, a team, a user? How are users connected to projects? Can one user belong to several projects, or one project contain several teams? What should be stored about each of those connections?

<figure class="sketch">
<svg viewBox="0 0 440 300" role="img" aria-label="Nothing in a real app stands alone. Users, teams, projects and tasks form a web of relationships, and modelling it well is half the job.">
<g class="washes">
<rect class="w-ochre" x="20" y="20" width="400" height="260" rx="6"/><rect class="w-paper" x="24" y="52" width="92" height="36" rx="2"/><rect class="w-yellow" x="174" y="38" width="92" height="36" rx="2"/><rect class="w-paper" x="314" y="62" width="92" height="36" rx="2"/><rect class="w-sky" x="74" y="162" width="92" height="36" rx="2"/><rect class="w-paper" x="254" y="172" width="92" height="36" rx="2"/><rect class="w-green" x="154" y="232" width="92" height="36" rx="2"/>
</g>
<g class="ink">
<rect x="20" y="20" width="400" height="260" rx="6"/><path class="c-red thin" d="M70 56Q95.0 129.0 120 166"/><path class="c-red thin" d="M220 42Q170.0 122.0 120 166"/><path class="c-red thin" d="M220 42Q290.0 72.0 360 66"/><path class="c-red thin" d="M360 66Q330.0 139.0 300 176"/><path class="c-red thin" d="M300 176Q250.0 224.0 200 236"/><path class="c-red thin" d="M70 56Q135.0 164.0 200 236"/><path class="c-red thin" d="M70 56Q185.0 134.0 300 176"/><rect x="24" y="52" width="92" height="36" rx="2"/><circle class="solid" cx="70" cy="56" r="3"/><rect x="174" y="38" width="92" height="36" rx="2"/><circle class="solid" cx="220" cy="42" r="3"/><rect x="314" y="62" width="92" height="36" rx="2"/><circle class="solid" cx="360" cy="66" r="3"/><rect x="74" y="162" width="92" height="36" rx="2"/><circle class="solid" cx="120" cy="166" r="3"/><rect x="254" y="172" width="92" height="36" rx="2"/><circle class="solid" cx="300" cy="176" r="3"/><rect x="154" y="232" width="92" height="36" rx="2"/><circle class="solid" cx="200" cy="236" r="3"/>
</g>
<text class="t-hand" x="70" y="80" text-anchor="middle" style="font-size:15px;">Users</text><text class="t-hand" x="220" y="66" text-anchor="middle" style="font-size:15px;">Teams</text><text class="t-hand" x="360" y="90" text-anchor="middle" style="font-size:15px;">Projects</text><text class="t-hand" x="120" y="190" text-anchor="middle" style="font-size:15px;">Memberships</text><text class="t-hand" x="300" y="200" text-anchor="middle" style="font-size:15px;">Tasks</text><text class="t-hand" x="200" y="260" text-anchor="middle" style="font-size:15px;">Comments</text>

</svg>
<figcaption>Nothing in a real app stands alone. Users, teams, projects and tasks form a web of relationships, and modelling it well is half the job.</figcaption>
</figure>

Answering them leads straight back to database models, relationships and foreign keys. Entities in a real application do not exist independently; they form a web of relationships, and representing it well is one of the central challenges of backend development.

### What the project covers

The project is backend-focused, and covers a broad set of real responsibilities:

- **Environment files**, which hold configuration such as database connection details and credentials outside the code, so the same application can run in different environments.
- **Database models** for users, projects, teams and tasks.
- **User registration**: receiving a new user’s information, validating it, checking requirements such as whether the account already exists, storing the user securely, and possibly starting email verification.
- **Sending email** for account verification, password recovery and notifications — the application now depends on an external service, a common feature of modern systems.
- **Access tokens and refresh tokens**, and the difference between them.
- **Secure logout.**
- **Forgot-password and reset-password** flows.
- **Relationships between models**, **foreign keys**, and **aggregation pipelines** to turn related data into useful answers.
- **Route testing** throughout.

### Two kinds of token

Authentication systems often use two different tokens for two different jobs.

<div class="sketch-row">
<figure class="sketch">
<svg viewBox="0 0 220 170" role="img" aria-label="Access token: a day pass you show with every request. It expires quickly.">
<g class="washes">
<path class="w-sky" d="M95 71H125V77a3 3 0 0 0 0 6V89H95V83a3 3 0 0 0 0 -6Z"/><circle class="w-paper" cx="170" cy="40" r="16"/>
</g>
<g class="ink">
<path d="M95 71H125V77a3 3 0 0 0 0 6V89H95V83a3 3 0 0 0 0 -6Z"/><path class="thin" d="M102 78h14M102 83h9"/><path class="thin" d="M50 52L170 52M50 110H170"/><circle cx="170" cy="40" r="16"/><path class="thin" d="M170 30v10l7 5"/>
</g>
<text class="t-hand" x="110" y="136" text-anchor="middle" style="font-size:14px;">short-lived</text><text class="t-sub" x="110" y="154" text-anchor="middle" style="font-size:12px;">shown at every door</text>

</svg>
<figcaption>Access token: a day pass you show with every request. It expires quickly.</figcaption>
</figure>
<figure class="sketch">
<svg viewBox="0 0 220 170" role="img" aria-label="Refresh token: the membership card that gets you a fresh day pass.">
<g class="washes">
<rect class="w-yellow" x="50" y="50" width="120" height="72" rx="8"/><rect class="w-paper" x="62" y="64" width="30" height="34" rx="3"/>
</g>
<g class="ink">
<rect x="50" y="50" width="120" height="72" rx="8"/><rect x="62" y="64" width="30" height="34" rx="3"/><circle class="thin" cx="77" cy="76" r="6"/><path class="thin" d="M102 70h56M102 84h46M102 98h52"/>
</g>
<text class="t-hand" x="110" y="144" text-anchor="middle" style="font-size:14px;">long-lived</text><text class="t-sub" x="110" y="162" text-anchor="middle" style="font-size:12px;">used only at the front desk</text>

</svg>
<figcaption>Refresh token: the membership card that gets you a fresh day pass.</figcaption>
</figure>
</div>

An **access token** is presented with requests to protected operations, and is deliberately short-lived, so that a stolen one is only useful briefly. A **refresh token** is longer-lived and used only to obtain a new access token, so users aren’t forced to log in again every few minutes. Each token’s validity, storage, expiry, renewal and revocation are part of designing authentication — which is why the difference between them is taught explicitly.

### Secure logout

Logging out sounds like pressing a button. But in a system built on tokens and sessions, the real question is what happens to the user’s credentials: can they keep being used? For a session, the server can delete it. For tokens, it takes more thought, because a valid signed token remains valid until it expires unless the system has a way to revoke it. Logout is a security operation, not a change of screen.

### Forgot password, reset password

When users forget their passwords, they need a way back in — but the application must not let anyone who types an email address choose a new password for that account. A safe recovery flow identifies the account, establishes that the person asking controls it (typically by emailing a one-time, expiring link to the address on file), lets them set a new password, and ensures the link cannot be reused. The project implements both the forgot-password and reset-password sides of this.

### Why it matters

All of the course’s ideas meet here: users and registration, projects and their structure, the database and its relationships, security through tokens and permissions, communication through email, and an API that ties them together and is tested throughout. We stop learning what a database, authentication or middleware *is*, and start learning how they must cooperate to create a working application that behaves correctly when real people use it.

## System design

After the large project, the view widens from one application to whole systems. **System design** is about how the components of a software system are organised and how they interact to achieve a goal. It is a foundational section that continues to grow as new material is added, drawing on experience from real jobs and startups.

### From an application to a system

A system design asks questions that individual functions and files never raise: what components are needed, what each is responsible for, how they communicate, where information is stored, how the system copes with growing demand, what happens when a component fails, how it is deployed, and how it stays maintainable.

These questions usually arrive with success. A simple backend starts on one machine, which receives requests, runs the application and talks to the database. Then demand grows. Too many requests arrive, the server is overloaded, the database becomes a bottleneck, responses slow down, and a single failure affects everyone. At that point the architecture itself has to change.

### Vertical and horizontal scaling

There are two broad ways to add capacity.

<div class="sketch-row">
<figure class="sketch">
<svg viewBox="0 0 220 200" role="img" aria-label="Vertical scaling: give one machine more CPU and memory.">
<g class="washes">
<rect class="w-sky" x="80" y="70" width="60" height="110" rx="2"/>
</g>
<g class="ink">
<path class="dash" d="M70 40H150V180H70Z"/><rect x="80" y="70" width="60" height="110" rx="2"/><path d="M10 180H210"/><rect class="thin" x="90" y="80" width="12" height="10" rx="1"/><rect class="thin" x="118" y="80" width="12" height="10" rx="1"/><rect class="thin" x="90" y="98" width="12" height="10" rx="1"/><rect class="thin" x="118" y="98" width="12" height="10" rx="1"/><rect class="thin" x="90" y="116" width="12" height="10" rx="1"/><rect class="thin" x="118" y="116" width="12" height="10" rx="1"/><rect class="thin" x="90" y="134" width="12" height="10" rx="1"/><rect class="thin" x="118" y="134" width="12" height="10" rx="1"/><rect class="thin" x="90" y="152" width="12" height="10" rx="1"/><rect class="thin" x="118" y="152" width="12" height="10" rx="1"/><path d="M168 140 Q168 100 168 60M168 60L171 66.3M168 60L165 66.3"/>
</g>
<text class="t-hand" x="110" y="196" text-anchor="middle" style="font-size:14px;">a bigger machine</text>

</svg>
<figcaption>Vertical scaling: give one machine more CPU and memory.</figcaption>
</figure>
<figure class="sketch">
<svg viewBox="0 0 220 200" role="img" aria-label="Horizontal scaling: add more machines and share the work.">
<g class="washes">
<rect class="w-sky" x="24" y="116" width="48" height="64" rx="2"/><path class="w-red" d="M20 118 L48 96 L76 118 Z"/><rect class="w-sky" x="86" y="116" width="48" height="64" rx="2"/><path class="w-red" d="M82 118 L110 96 L138 118 Z"/><rect class="w-sky" x="148" y="116" width="48" height="64" rx="2"/><path class="w-red" d="M144 118 L172 96 L200 118 Z"/>
</g>
<g class="ink">
<rect x="24" y="116" width="48" height="64" rx="2"/><path d="M20 118 L48 96 L76 118 Z"/><rect class="thin" x="40" y="154" width="16" height="26" rx="1"/><rect x="86" y="116" width="48" height="64" rx="2"/><path d="M82 118 L110 96 L138 118 Z"/><rect class="thin" x="102" y="154" width="16" height="26" rx="1"/><rect x="148" y="116" width="48" height="64" rx="2"/><path d="M144 118 L172 96 L200 118 Z"/><rect class="thin" x="164" y="154" width="16" height="26" rx="1"/><path d="M10 180H210"/>
</g>
<text class="t-hand" x="110" y="196" text-anchor="middle" style="font-size:14px;">more machines</text>

</svg>
<figcaption>Horizontal scaling: add more machines and share the work.</figcaption>
</figure>
</div>

**Vertical scaling** gives one machine more resources: more processing power, more memory, faster storage. It is simple, but one machine can only grow so far, and it remains a single point of failure. **Horizontal scaling** adds more machines, or instances, and distributes the work among them.

<figure class="sketch stepper ">
<svg viewBox="0 0 440 300" role="img" aria-label="Step-through diagram: Everything runs on one machine. As requests pile up, it slows down. Scale horizontally: run the same app on several machines. A load balancer sends each request to a machine that has room for it.">
<g class="washes">
<path class="w-blue" d="M33.3 54.4 Q40 47.4 46.7 54.4 L50.4 80 Q40 85 29.6 80 Z"/><path class="w-green" d="M55.3 54.4 Q62 47.4 68.7 54.4 L72.4 80 Q62 85 51.6 80 Z"/><path class="w-red" d="M77.3 54.4 Q84 47.4 90.7 54.4 L94.4 80 Q84 85 73.6 80 Z"/><path class="w-ochre" d="M99.3 54.4 Q106 47.4 112.7 54.4 L116.4 80 Q106 85 95.6 80 Z"/><path class="w-sky" d="M121.3 54.4 Q128 47.4 134.7 54.4 L138.4 80 Q128 85 117.6 80 Z"/><path class="w-yellow" d="M143.3 54.4 Q150 47.4 156.7 54.4 L160.4 80 Q150 85 139.6 80 Z"/>
<g data-only="1"><rect class="w-red" x="270" y="154" width="60" height="96" rx="4"/></g>
<g data-only="2,3"><rect class="w-grey" x="178" y="174" width="44" height="76" rx="4"/><rect class="w-grey" x="278" y="174" width="44" height="76" rx="4"/><rect class="w-grey" x="378" y="174" width="44" height="76" rx="4"/></g>
<g data-only="3"><path class="w-yellow" d="M290.9 104 Q300 97 309.1 104 L314.1 140 Q300 145 285.9 140 Z"/><path class="w-yellow" d="M293 90.6Q298.6 81.1 307 90.6Z"/></g>
</g>
<g class="ink">
<circle cx="40" cy="45.2" r="5.2"/><path d="M33.3 54.4 Q40 47.4 46.7 54.4 L50.4 80 Q40 85 29.6 80 Z"/><circle class="solid" cx="42.2" cy="44.6" r="1.3"/><path class="thin" d="M44.9 45.7q2.6 1.6 0 3.4"/><circle cx="62" cy="45.2" r="5.2"/><path d="M55.3 54.4 Q62 47.4 68.7 54.4 L72.4 80 Q62 85 51.6 80 Z"/><circle class="solid" cx="64.2" cy="44.6" r="1.3"/><path class="thin" d="M66.9 45.7q2.6 1.6 0 3.4"/><circle cx="84" cy="45.2" r="5.2"/><path d="M77.3 54.4 Q84 47.4 90.7 54.4 L94.4 80 Q84 85 73.6 80 Z"/><circle class="solid" cx="86.2" cy="44.6" r="1.3"/><path class="thin" d="M88.9 45.7q2.6 1.6 0 3.4"/><circle cx="106" cy="45.2" r="5.2"/><path d="M99.3 54.4 Q106 47.4 112.7 54.4 L116.4 80 Q106 85 95.6 80 Z"/><circle class="solid" cx="108.2" cy="44.6" r="1.3"/><path class="thin" d="M110.9 45.7q2.6 1.6 0 3.4"/><circle cx="128" cy="45.2" r="5.2"/><path d="M121.3 54.4 Q128 47.4 134.7 54.4 L138.4 80 Q128 85 117.6 80 Z"/><circle class="solid" cx="130.2" cy="44.6" r="1.3"/><path class="thin" d="M132.9 45.7q2.6 1.6 0 3.4"/><circle cx="150" cy="45.2" r="5.2"/><path d="M143.3 54.4 Q150 47.4 156.7 54.4 L160.4 80 Q150 85 139.6 80 Z"/><circle class="solid" cx="152.2" cy="44.6" r="1.3"/><path class="thin" d="M154.9 45.7q2.6 1.6 0 3.4"/>
<g data-only="1"><rect x="270" y="154" width="60" height="96" rx="4"/><rect class="thin" x="275" y="161" width="50" height="23.3" rx="2"/><circle class="solid" cx="321" cy="172.7" r="1.6"/><path class="thin" d="M279 172.7h21"/><rect class="thin" x="275" y="188.3" width="50" height="23.3" rx="2"/><circle class="solid" cx="321" cy="200" r="1.6"/><path class="thin" d="M279 200h21"/><rect class="thin" x="275" y="215.7" width="50" height="23.3" rx="2"/><circle class="solid" cx="321" cy="227.3" r="1.6"/><path class="thin" d="M279 227.3h21"/><path d="M274 250v3M326 250v3"/><path class="thin" d="M290 140q-4-12 4-20M314 136q4-12-4-22"/><path class="dash" d="M160 70 Q231.1 93.4 280 150M280 150L273.6 147.2M280 150L278.2 143.2"/></g>
<g data-only="2,3"><rect x="178" y="174" width="44" height="76" rx="4"/><rect class="thin" x="183" y="181" width="34" height="16.7" rx="2"/><circle class="solid" cx="213" cy="189.3" r="1.6"/><path class="thin" d="M187 189.3h15.4"/><rect class="thin" x="183" y="201.7" width="34" height="16.7" rx="2"/><circle class="solid" cx="213" cy="210" r="1.6"/><path class="thin" d="M187 210h15.4"/><rect class="thin" x="183" y="222.3" width="34" height="16.7" rx="2"/><circle class="solid" cx="213" cy="230.7" r="1.6"/><path class="thin" d="M187 230.7h15.4"/><path d="M182 250v3M218 250v3"/><rect x="278" y="174" width="44" height="76" rx="4"/><rect class="thin" x="283" y="181" width="34" height="16.7" rx="2"/><circle class="solid" cx="313" cy="189.3" r="1.6"/><path class="thin" d="M287 189.3h15.4"/><rect class="thin" x="283" y="201.7" width="34" height="16.7" rx="2"/><circle class="solid" cx="313" cy="210" r="1.6"/><path class="thin" d="M287 210h15.4"/><rect class="thin" x="283" y="222.3" width="34" height="16.7" rx="2"/><circle class="solid" cx="313" cy="230.7" r="1.6"/><path class="thin" d="M287 230.7h15.4"/><path d="M282 250v3M318 250v3"/><rect x="378" y="174" width="44" height="76" rx="4"/><rect class="thin" x="383" y="181" width="34" height="16.7" rx="2"/><circle class="solid" cx="413" cy="189.3" r="1.6"/><path class="thin" d="M387 189.3h15.4"/><rect class="thin" x="383" y="201.7" width="34" height="16.7" rx="2"/><circle class="solid" cx="413" cy="210" r="1.6"/><path class="thin" d="M387 210h15.4"/><rect class="thin" x="383" y="222.3" width="34" height="16.7" rx="2"/><circle class="solid" cx="413" cy="230.7" r="1.6"/><path class="thin" d="M387 230.7h15.4"/><path d="M382 250v3M418 250v3"/></g>
<g data-only="3"><circle cx="300" cy="93" r="7"/><path d="M290.9 104 Q300 97 309.1 104 L314.1 140 Q300 145 285.9 140 Z"/><circle class="solid" cx="297.1" cy="92.2" r="1.3"/><path class="thin" d="M293.3 93.5q-2.6 1.6 0 3.4"/><path d="M293 90.6Q298.6 81.1 307 90.6Z"/><path d="M298.6 90.2h-9.1"/><path class="dash" d="M300 148 Q250 159 200 170M200 170L204.7 166.3M200 170L205.8 171.4"/><path class="dash" d="M300 148 Q300 159 300 170M300 170L297.4 164.6M300 170L302.6 164.6"/><path class="dash" d="M300 148 Q350 159 400 170M400 170L394.2 171.4M400 170L395.3 166.3"/><path class="dash" d="M160 70 Q217.6 75.4 270 100M270 100L263 100.1M270 100L265.6 94.6"/></g>
</g>
<text class="t-hand" x="95" y="102" text-anchor="middle" style="font-size:14px;">requests</text>
<g data-only="1"><text class="t-hand" x="300" y="274" text-anchor="middle" style="font-size:14px;">one server, overloaded</text></g>
<g data-only="2,3"><text class="t-hand" x="300" y="274" text-anchor="middle" style="font-size:14px;">more servers</text></g>
<g data-only="3"><text class="t-hand" x="300" y="50" text-anchor="middle" style="font-size:15px;">load balancer</text></g>

</svg>
<ol class="stepper-steps"><li>Everything runs on one machine. As requests pile up, it slows down.</li><li>Scale horizontally: run the same app on several machines.</li><li>A <strong>load balancer</strong> sends each request to a machine that has room for it.</li></ol>
<figcaption>Horizontal scaling spreads the work. It also raises new questions, like where shared data should live.</figcaption>
</figure>

Horizontal scaling is powerful, but it introduces new problems: work must be distributed, often by a **load balancer**; machines may need to communicate; data may need to be shared; failures must be handled. Adding servers does not automatically solve performance problems — it changes the architecture and creates new engineering questions.

> [!PREDICT]- You logged in on Server 1, which keeps your session in its own memory. Your next request lands on Server 2. What happens?
> Server 2 has never seen your session, so you appear logged out. Horizontal scaling forces questions like where shared state should live — exactly the trade-offs system design is about.

### Architecture and patterns

An **architecture** is the overall organisation of a system. **Patterns** are recurring approaches to recurring design problems. A design that works perfectly for a small application can become difficult to maintain or operate at a much larger scale, so the reasoning behind each choice matters more than its name. Learning a pattern means learning what problem it addresses, what structure it introduces, its advantages and limitations, and when it actually makes sense. System design is not drawing boxes and arrows; it is making decisions about structure and understanding their consequences.

## Git

Code changes constantly: features are added, bugs appear and are fixed, ideas are tried and abandoned. Developers need to know what changed, when, by whom and why; to return to an earlier version; and to work on the same project at the same time without overwriting each other.

<figure class="sketch">
<svg viewBox="0 0 440 210" role="img" aria-label="Git keeps a snapshot of your project at every step, so you can always look back, or go back.">
<g class="washes">
<rect class="w-paper" x="34" y="62" width="52" height="58" rx="2"/><rect class="w-sky" x="40" y="68" width="40" height="34" rx="1"/><rect class="w-paper" x="124" y="68" width="52" height="58" rx="2"/><rect class="w-green" x="130" y="74" width="40" height="34" rx="1"/><rect class="w-paper" x="214" y="70" width="52" height="58" rx="2"/><rect class="w-yellow" x="220" y="76" width="40" height="34" rx="1"/><rect class="w-paper" x="304" y="66" width="52" height="58" rx="2"/><rect class="w-blue" x="310" y="72" width="40" height="34" rx="1"/><rect class="w-paper" x="304" y="124" width="52" height="58" rx="2"/><rect class="w-red" x="310" y="130" width="40" height="34" rx="1"/>
</g>
<g class="ink">
<path class="thin" d="M10 52Q220 70 430 50"/><path class="thin" d="M240 64Q300 120 420 120"/><rect x="34" y="62" width="52" height="58" rx="2"/><rect x="40" y="68" width="40" height="34" rx="1"/><path class="thick" d="M57 54v10M63 54v10"/><path class="thin" d="M45 74h30"/><rect x="124" y="68" width="52" height="58" rx="2"/><rect x="130" y="74" width="40" height="34" rx="1"/><path class="thick" d="M147 60v10M153 60v10"/><path class="thin" d="M135 80h30"/><path class="thin" d="M135 87h26"/><rect x="214" y="70" width="52" height="58" rx="2"/><rect x="220" y="76" width="40" height="34" rx="1"/><path class="thick" d="M237 62v10M243 62v10"/><path class="thin" d="M225 82h30"/><path class="thin" d="M225 89h26"/><path class="thin" d="M225 96h22"/><rect x="304" y="66" width="52" height="58" rx="2"/><rect x="310" y="72" width="40" height="34" rx="1"/><path class="thick" d="M327 58v10M333 58v10"/><path class="thin" d="M315 78h30"/><path class="thin" d="M315 85h26"/><path class="thin" d="M315 92h22"/><path class="thin" d="M315 99h18"/><rect x="304" y="124" width="52" height="58" rx="2"/><rect x="310" y="130" width="40" height="34" rx="1"/><path class="thick" d="M327 116v10M333 116v10"/><path class="thin" d="M315 136h30"/><path class="thin" d="M315 143h26"/><path class="thin" d="M315 150h22"/>
</g>
<text class="t-hand" x="60" y="140" text-anchor="middle" style="font-size:13px;">first draft</text><text class="t-hand" x="330" y="138" text-anchor="middle" style="font-size:13px;">today</text><text class="t-hand" x="380" y="200" text-anchor="middle" style="font-size:13px;">a branch: try an idea safely</text>

</svg>
<figcaption>Git keeps a snapshot of your project at every step, so you can always look back, or go back.</figcaption>
</figure>

**Git** is a **version-control system**: it records the history of a project’s files, so changes can be compared, earlier versions recovered and separate lines of work combined. It is included as a bonus section rather than a main subject, but it is one of the fundamental tools of software development.

## How the pieces fit

Seen as a whole, the course is not a list of technologies. It builds understanding in layers, each resting on the one before:

1. **Language foundations** — JavaScript basics, primitive values, higher-order functions.
2. **Runtime foundations** — Node.js, its architecture, the event loop, the thread pool, the filesystem, modules, events and buffers.
3. **Web fundamentals** — HTTP, servers, requests and responses, routing, testing endpoints.
4. **Application development** — Express, REST APIs, middleware, modularisation, MVC, refactoring.
5. **Data management** — SQL, PostgreSQL, the ORM, indexes, foreign keys, MongoDB, CRUD, aggregation.
6. **Security** — authentication, authorization, sessions, JWTs, RBAC.
7. **Integration projects** — the URL shortener and the project-management application.
8. **Infrastructure** — Docker, networking, volumes, Compose, debugging, AWS ECR and ECS.
9. **Systems thinking** — system design, architecture, scaling and patterns.

Git, and material added over time, supports all of it.

The projects are the connective tissue. The bookstore grounds Express. The URL shortener brings several backend technologies together. The project-management application pushes towards a substantial, production-oriented system. Docker and the cloud show the environment where applications actually run, and system design asks how whole systems behave as they grow.

## What it means to become a backend engineer

There is a difference between finishing a course and being able to build software. Finishing a course can mean watching every lesson, copying the code, completing the projects and recognising the vocabulary. Being able to build software means looking at a problem you have never seen and reasoning your way to a system that solves it.

That reasoning has a recognisable shape. Faced with any new system, a backend engineer asks: what is it supposed to do? What components does it need, and what is each responsible for? How does information move through it, and where is it stored? What could fail, and how should errors be handled? How is it secured? How will it change as it grows?

A backend engineer understands how information moves through a system: what happens when a request arrives, where its logic belongs, where data lives and how it is found, how to tell valid input from invalid, authenticated users from strangers, and permitted actions from forbidden ones. They know that an application never stands alone — it depends on databases, other services, operating systems, networks and infrastructure — and that the real difficulty of software is keeping it understandable as it grows.

We begin with very small ideas: a value, a function, a request, a response, a table, a relationship, a token, a container. Each is simple on its own. Over time they connect, until an application stops looking like a mysterious collection of files and becomes a system you can understand, reason about, design, build, test and improve.

## Recap

> [!SUMMARY] The journey in brief
> - A **backend** is the system behind an application: it receives requests, applies rules, manages data and returns responses.
> - **Node.js** is where we start; **building software systems** is the real subject.
> - JavaScript is the **language**; Node.js is the **environment** that runs it outside the browser.
> - Node.js handles many operations at once through the **event loop**, the operating system and the **thread pool** — “single-threaded” doesn’t mean one request at a time.
> - We learn **HTTP and servers by hand** before **Express**, so we know what the framework does for us.
> - Data lives in **databases**: relational (PostgreSQL, with SQL, foreign keys, indexes and the Drizzle ORM) and document-based (MongoDB, with CRUD and aggregation).
> - **Authentication** asks who you are; **authorization** asks what you may do.
> - Two projects — a **URL shortener** and a **project-management app** — combine everything; **Docker** and **AWS** take it to the cloud; **system design** takes it to scale.

> [!PREDICT]- Why are web servers built with the raw `http` module before Express?
> To understand the mechanism before an abstraction hides it. After doing the work by hand, you know exactly what the framework is doing for you.

> [!PREDICT]- What is the difference between an image and a container?
> An image is the packaged, unchanging definition of an environment. A container is a running instance made from it — and many containers can come from one image.

> [!PREDICT]- Vertical versus horizontal scaling, in one line each?
> Vertical: make one machine more powerful. Horizontal: add more machines and share the work between them.
