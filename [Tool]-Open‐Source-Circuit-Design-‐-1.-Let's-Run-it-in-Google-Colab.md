<p align="center"><img src='https://github.com/KwantaeKim/open-source-circuit/assets/62602486/2c2d18f3-82e7-4431-9f5e-929f2d739bca'></p>

Since 2023, the `Solid-State Circuit Society (SSCS)` has been on a mission to shake things up with their `Open-Source Ecosystem` initiative. We see, the chip design community has been a bit isolated compared to the AI algorithm development side.

Now, the chip design has a high barrier to entry for newcomers, as access to tools like Cadence and Synopsys is almost impossible for personal usage because of their license costs. Of course, if you're in a university or company, you have access, but what if not? This initiative encourages people to try designing circuits using open-source tools and open-source device libraries, namely Process Design Kit (PDK).

Here's the thing: if you're already a pro with `Cadence` or `Synopsys`, you're in for a treat. It is a really nice opportunity to take advantage of applying for a grant or enjoying international friendship opportunities through collaborations,
<p align="center"><img src='https://blog.kakaocdn.net/dn/dsdrnI/btsi2e7MnNY/auvc7LFLZYqRhlTYOcF9IK/img.gif' width='300'></p>
<p align="center" style="font-size: 24px"><code>With Open-Source Tools!!</code></p>

<br><br>

---

<br><br>

# 1. Regarding PDK

<p align="center"><img src='https://github.com/KwantaeKim/open-source-circuit/assets/62602486/f9c1136f-aa0a-4da0-aa84-d3640e131b8e' width='500'></p>

Okay, let's say: You've got these fancy open-source tools. But here's the thing - to play around with your design Legos, you need the Lego pieces (PDK). You might ask: "But just acquiring these Lego components can be incredibly expensive!"

For instance, obtaining a device library (or standard cell library), which can only be obtained through an NDA with a foundry like TSMC, raises questions about its feasibility.

Fortunately, thanks to a fantastic collaboration with Google, PDKs for `SkyWater 130nm` and `GlobalFoundries 180nm` have been made open-source up to this point.

<p align="center">
<img src='https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2Fejea6O%2FbtsjcVy6Koy%2F40vMqVkgFPA1fbhxkyN5bk%2Fimg.png' width='300'>
<img src='https://blog.kakaocdn.net/dn/dsdrnI/btsi2e7MnNY/auvc7LFLZYqRhlTYOcF9IK/img.gif' width='250'>
<img src='https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2FxN3Bd%2FbtsjcacawaU%2FmqzpCPgcql0PdQCFzS1bb0%2Fimg.png' width='300'>
</p>

So, having the library makes it possible to reach the tape-out ready GDS. You can even find an [SSC-L paper](https://ieeexplore.ieee.org/abstract/document/9816083) publication with a `Silicon-Verified` temperature sensor using SkyWater 130nm!

