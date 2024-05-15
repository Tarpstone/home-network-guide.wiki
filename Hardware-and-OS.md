# tl;dr recommendations
- Start fresh with Ubuntu Server installed on an old, barely-used machine you have around the house
- Follow the Linux install instructions for whatever services you want to try
- **Do not** make the server your source-of-truth for anything until you are extremely comfortable. **Always** copy files in and keep backups elsewhere.
- When you're ready to work inside a dedicated box, a low-friction way to start is to buy a mini PC with low power draw and enough resources to run what you want to run (my choice is below).

# Proof-of-concept phase
If you're like me, at first you might be unsure at first. What if you spend a bunch of time and money on this and it doesn't pan out? But I've got good news:

- The time won't be wasted because you WILL learn something along the way
- The money won't be wasted because you'll use what you've got until you're ready to get serious and buy new hardware (or maybe what you've got is good enough already!)

In the total absence of any dedicated hardware lying around, you can start by renting a machine in the cloud...but I would wager that a lot of folks reading this have some sort of unused/barely-used machine in the house at this point, and there's value in learning on bare metal and not dealing with the cloud layer on top of all the other learning you'll be doing.

In my case, it was time to pull [Phenom Reborn](https://pcpartpicker.com/b/HBBcCJ) out of the closet, hook it up to my old 14" HP monitor, and do a fresh operating system install.

## But which OS?
An important question. My short answer is to **just pick one** and start trying things. Here's the path I stumbled down when doing exactly that:

- [Pop OS](https://pop.system76.com/) was the last Linux distribution I used heavily, and I quite liked its desktop/GUI features. It could absolutely be a daily driver for folks looking for an alternative to a typical Windows/macOS experience, and it's a great way to learn Linux as you go. But for the purposes of a home server, it has a ton of features we simply don't need. We're looking for something that can serve music files to anyone in the house in an OS-agnostic way.
- For a bit I thought Network Attached Storage was the solution I was looking for, so I was considering things like [OpenMediaVault](https://www.openmediavault.org/) and [TrueNAS](https://www.truenas.com/). This ended up being overkill in a different way: I don't see myself needing quite this level of drive space and redundancy anytime soon. These operating systems are file-focused, and also might lack the flexibility we want when we're in the experimentation phase. Case in point: I briefly installed OpenMediaVault from an ISO but was running into issues installing `ffmpeg`, which is absolutely critical to our music server. In other words, I was shopping in the wrong aisle (and will return to this aisle if I ever do go back down the NAS rabbit hole).
- I finally decided to go straight to the core and install vanilla [Ubuntu Server](https://ubuntu.com/download/server). Stable, widespread, tons of documentation, and a pretty pure flavor of Linux where we should just be able to `apt install` whatever we need. I was very happy to see that once I booted it up, it was utilizing <1% of my decade-old AMD CPU when idle. I finally had my sandbox ready to go.

## Try all the things you want to try
The modern approach to application infrastructure is to isolate your services, whether it's with [Docker containers](https://bluegoatcyber.com/blog/docker-containers-isolating-applications-for-security/) or some other form of virtualization. This is a lesson I've learned well both at work and during my degree, and something I wanted to accomplish once I was ready to get serious. But for the sake of experimentation, I decided this was an unnecessary complexity. So my process was something like:

- I'd like to try out Navidrome as a music server...time to follow the Linux install instructions.
- I'd like to try out Caddy as a reverse proxy to the music server...time to follow the Linux install instructions.
- I'd like to install Wireguard so I can access my home network from anywhere...time to follow the Linux install instructions.
- I'd like to try out Pi-hole as a network-level ad blocker that works in the whole house...you get the idea.

Don't put anything important in your sandbox yet. Make copies, keep your original files wherever they were before in a stable environment (hopefully you already had these backed up somewhere anyway with something like [Backblaze](https://www.backblaze.com/)). If you're like me, you WILL accidentally `rm -r` something (see Random Asides) and blow an hour+ re-copying it from where it came from.

Bottom line: the architecture of our server is important, but let's figure out everything we want to do first before we make any hard choices there. When you're ready to go deeper on server setup in terms of virtualization, [go here](Virtualization).

# "Gettin' serious now" phase
I'm intensely principled against waste, whether it's food or energy...so my major criterion for dedicated home server hardware was to buy something that would not make me feel guilty about leaving on 24/7. There are ample resources on the internet that will show you maximum power draw for PC components, but I've sadly found very little in the way of **minimum** power draw, which is much more interesting and important for a machine that will always be on and running relatively basic services (we're not running GPT at home here).

Before we go any further, we actually do need to discuss said services...because they could influence our choice of hardware. Again, lots of considerations here, but here's what I thought through as a starting point:

- I don't plan on doing any home ML anytime soon, so we don't need dedicated graphics in our build. (As such, we do need to make sure our processor has integrated graphics.)
- I do want a little flexibility to add drive space. One of the major features of this server is going to be music, I've got around ~150GB of music files, I will probably add more in the future, and if I ever take the plunge and start moving photos/videos/movies onto this thing, we're gonna need even more space.
- I could see a world in the future where I get ultra-nerdy and add more nodes to experiment with creating a cluster (we'll come back to this idea), so this first node probably doesn't need to be TOO powerful.

Note that here we touched a little bit on both vertical scaling (one machine, idea: "just add more resources when needed") and horizontal scaling (multiple machines, idea: "if one goes down, the other(s) can pick up the slack", a.k.a. "[high availability](https://en.wikipedia.org/wiki/High_availability)"). This is another one of those choices that just depends on what you want to do! If you want to build a multi-node compute cluster for data science, you're gonna need those multiple nodes. If you're a photographer with files in the 100s of TBs, it's time to figure out NAS.

I eventually narrowed the first "getting serious" hardware choice down to three major ideas:

- Go as tiny as possible and sacrifice vertical scaling flexibility with something like a [Raspberry Pi 5](https://www.raspberrypi.com/products/raspberry-pi-5/). If we need more compute or drive space in the future, we'll probably be adding nodes horizontally. Most affordable option.
- A used corporate PC, inspired by projects like [TinyMiniMicro](https://www.servethehome.com/introducing-project-tinyminimicro-home-lab-revolution/) and this Reddit comment, or something similar in the mini PC space. A little bit of breathing room to upgrade our RAM and drive space without buying a whole new node. Middle ground of affordability.
- A full custom build (probably mini-ITX form factor). We can use whatever parts we like now, but this will be the most expensive option.

I then weighed this against my wants:

- Since I'm more of a DevOps/infrastructure nerd and might want to add more nodes in the near future to experiment with clusters, let's rule out the full custom build for now.
- I want lots of memory overhead once I do end up virtualizing different applications, so let's go bigger than the Raspberry Pi.
- The smaller, the better (tired of lugging the old tower from room to room).

So the TinyMiniMicro route won out...until I checked the refurbished market and didn't find a lot of the great value that the aforementioned article talked about. (Maybe supply has dried up lately?)

Then I started searching at other options to buy a new mini PC. I looked into companies like Beelink and GMKtec, but was a little weirded out by the exceptionally cheap prices. I won't disparage them without actually trying the hardware, but the reports of [somewhat-high temps](https://www.reddit.com/r/BeelinkOfficial/comments/1cdbbos/s12_pro_high_temp_help) were enough to discourage me...then I finally ran into the Intel NUC concept, which I actually had never heard of before starting this project. I liked the idea of going straight to the source, and finally got comfortable with one particular NUC offering on Newegg.

# Finally, the hardware...
- [Intel NUC i5-10210U Frost Canyon](https://www.newegg.com/intel-bxnuc10i5fnhn1-nuc-10/p/N82E16856102300?Item=9SIBM9SK3U4442) (barebones, so we choose our own hard drives and RAM)
- [Mushkin Enhanced Redline 32GB (2 x 16GB) 260-Pin DDR4](https://www.newegg.com/mushkin-enhanced-32gb-260-pin-ddr4-so-dimm/p/N82E16820992008?Item=N82E16820992008) (if we somehow hit 32GB of RAM, it's time for a re-evaluation and/or new machine)
- [Samsung 512GB PM9A1](https://www.amazon.com/gp/product/B0BMT4GXGX/ref=ewc_pr_img_2?smid=A1Q67NLI2D5UNW&th=1) (OS installed here)
- [Samsung - 870 EVO 1TB Internal SSD SATA](https://www.bestbuy.com/site/samsung-870-evo-1tb-internal-ssd-sata/6447127.p?skuId=6447127) (to store everything else)

Once all parts arrived, assembly took less than an hour and we were on to installing an operating system. I'm also thrilled to report that when idle, it's consuming ~5.5W each hour (should be less than $1 on the monthly power bill), which means we're saving over 90% of the power consumed by the ~65W idle Phenom Reborn sandbox. No more guilt from leaving the server on all the time!

# References and Random Asides
The accidental `rm -r`