<p align="center"><img src='https://github.com/KwantaeKim/open-source-circuit/assets/62602486/2c2d18f3-82e7-4431-9f5e-929f2d739bca'></p>

Since 2023, the `Solid-State Circuit Society (SSCS)` has been on a mission to take actions with their `Open-Source Ecosystem` initiative. We see that the chip design community has been a bit isolated compared to the AI algorithm development side.

Now, the chip design has a high barrier to entry for newcomers, as access to tools like `Cadence` and `Synopsys` is almost impossible for personal usage because of their license costs. Of course, if you're in a university or company, you have access, but what if not? This initiative encourages people to try designing circuits using open-source tools and open-source device libraries, namely Process Design Kit (PDK).

Here's the thing: if you're already a pro with `Cadence` or `Synopsys`, you're in for a treat. It is a really nice opportunity to take advantage of applying for a grant or enjoying international friendship opportunities through collaborations,
<p align="center"><img src='https://blog.kakaocdn.net/dn/dsdrnI/btsi2e7MnNY/auvc7LFLZYqRhlTYOcF9IK/img.gif' width='300'></p>
<p align="center" style="font-size: 24px"><code>With Open-Source Tools!!</code></p>

<br><br>

---

<br><br>

# 1. Regarding PDK

<p align="center"><img src='https://github.com/KwantaeKim/open-source-circuit/assets/62602486/f9c1136f-aa0a-4da0-aa84-d3640e131b8e' width='500'></p>

Okay, let's say: You've got these fancy open-source tools. But here's the thing - to play around with your design `Lego`s, you need the `Lego` pieces (PDK). You might ask: "Well, even acquiring these Lego components is super-expensive!"

For instance, obtaining a device library (or standard cell library), which can only be obtained through an NDA with a foundry like TSMC, raises questions about its feasibility.

Fortunately, thanks to a fantastic collaboration with Google, PDKs for `SkyWater 130nm` and `GlobalFoundries 180nm` have been made open-source up to this point.

<p align="center">
<img src='https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2Fejea6O%2FbtsjcVy6Koy%2F40vMqVkgFPA1fbhxkyN5bk%2Fimg.png' width='300'>
<img src='https://blog.kakaocdn.net/dn/dsdrnI/btsi2e7MnNY/auvc7LFLZYqRhlTYOcF9IK/img.gif' width='250'>
<img src='https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FxN3Bd%2FbtsjcacawaU%2FmqzpCPgcql0PdQCFzS1bb0%2Fimg.png' width='300'>
</p>

So, having the library makes it possible to reach the tape-out-ready GDS. You can even find an [SSC-L paper](https://ieeexplore.ieee.org/abstract/document/9816083) publication with a `Silicon-Verified` temperature sensor using SkyWater 130nm!

![image](https://github.com/KwantaeKim/open-source-circuit/assets/62602486/04752961-7424-4b58-b758-0ee399e113ef)

<br><br>

---

<br><br>

# 2. SSCS Program

At SSCS, they're going to offer various activities in this regard. There are two big ones:

- "PICO" Open-Source Chipathon
- "Code-a-Chip" Travel Grant Awards

led by Boris Murmann (University of Hawaii) and Mehdi Saligane (University of Michigan)

## 2.1. PICO Chipathon

PICO Chipathon is a program supported by SSCS, taking you from tape-out to PCB creation. If you're a student looking to make your CV fancier, I would like to suggest forming a team and diving into this. It's an SSCS-supported activity and even paper-worthy.

But there's a thing to note – it's all about building the open-source ecosystem. You've got to use open-source tools and PDKs and share your chip design on GitHub.

Round up a team of about ~3 members (note: only yourself as a team is also possible) and submit your proposal before the deadline, then you'll be in the review process. Selected teams meet regularly through Zoom, sometimes get some useful circuit lectures from experts, share circuit thoughts, and work together until the tape-out deadline.

Up until now, we've had teams in 2021 and 2022, and 2023 too, they've opened the doors for aspiring chip adventurers. (In 2023, the deadline was May 8st)

[SSCS PICO Chipathon Link](https://sscs.ieee.org/about/tc-ose/sscs-pico-design-contest)

## 2.2. Code-a-Chip

The Code-a-Chip grant applications are made with the Jupyter Notebook. The Jupyter Notebook is a popular Python editor. The procedure is: you design your circuit, you make your design runnable within the Jupyter Notebook environment, you make your design public on Github, and submit it to the grant.

Prior grantees were invited to the `IEEE ISSCC` in `San Francisco (USA)` and the `IEEE VLSI Symposium` in `Kyoto (Japan)`. The SSCS covers expenses like conference registration, flight, and accommodation within specified limits. There will be a separate session for the open-source code-a-chip presentation, which means, you will get the chance to showcase your design at these prestigious IEEE chip design conferences! This is actually a very nice opportunity to add an SSCS award to your CV and make your profile special.

Note: The `IEEE VLSI Symposium` is always shifting the conference place bi-annually, between `Kyoto` and `Hawaii`. The VLSI Symposium will be happening in Hawaii in 2024!

[SSCS Code-a-Chip Link](https://sscs.ieee.org/membership/awards/ieee-sscs-code-a-chip-travel-grant-awards)

<br><br>

---

<br><br>

# 3. Why do I Write This Post

Well, you might feel tricky as you encounter open-source tools for the first time. To share my experience, I was familiar with `Cadence Virtuoso` only, what I knew about Linux-related commands were just a few like `cd, rm, ls`, etc. In addition, I knew what was Github but didn't have a chance to use Github even until my 3rd-year Ph.D. course.

But if you want to use all of these open-source chip design tools, it is better to be familiar with Git and terminal-based commands. This post series is supposed to help those people like me who do not know much about open-source tools.

<br><br>

---

**Kwantae Kim**<br>
<img src='https://github.com/KwantaeKim/open-source-circuit/blob/main/images/graduation-cap-solid-2.png?raw=true' width='2%'>
<a href='https://scholar.google.com/citations?user=YcWEaGIAAAAJ&hl=en' target='_blank'>Google Scholar</a>
<br>
<img src='https://github.com/KwantaeKim/open-source-circuit/blob/main/images/linkedin-brands-2.png?raw=true' width='2%'> [Linkedin](https://www.linkedin.com/in/kwantae-kim-930365141/)<br>
<img src='https://github.com/KwantaeKim/open-source-circuit/blob/main/images/house-user-solid-2.png?raw=true' width='2%'> [Web Page](https://circuit.ee.ethz.ch)<br>

<br>

_Acknowledgments_

**Sheng Zhou**<br>
<img src='https://github.com/KwantaeKim/open-source-circuit/blob/main/images/linkedin-brands-2.png?raw=true' width='2%'> [Linkedin](https://www.linkedin.com/in/sheng-zhou-796681204/)
