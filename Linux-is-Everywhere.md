As a free and open source software project started by hackers in the 90s and picked up by major corporations in the 2000s, it should come as no surprise that as of 2023 Linux has been ported to every platform imaginable. While this has led to development being fragmented among many branches, some of these branches have seen widespread adoption.

## In the cloud
As of 2017 [90% of the world's public cloud infrastructure](https://www.cbtnuggets.com/blog/certifications/open-source/why-linux-runs-90-percent-of-the-public-cloud-workload) runs Linux. 

## In mobile and embedded devices
While originally designed for x86 processors, the Linux kernel has been ported to a [variety of architectures](https://en.wikipedia.org/wiki/Linux_on_embedded_systems#History). The low cost and customizability of operating systems based on the Linux kernel has encouraged its widespread adoption by embedded device manufacturers despite its relatively large memory footprint. In some cases, such as [RTLinux](https://en.wikipedia.org/wiki/RTLinux), developers have modified Linux to meet real-time operating system requirements for safety-critical applications.

### On smartphones and tablets
[Android](https://en.wikipedia.org/wiki/Android_(operating_system)), a Linux-based operating system created by Google, largely dominates the mobile market with [87.5% global market share on smartphones](https://web.archive.org/web/20171011232456/https://www.greenbot.com/article/3138394/android/report-nearly-90-percent-of-smartphones-worldwide-run-android.html) by the third quarter of of 2016. Though Android is the most widely used Linux distribution used on smartphones and tablets by far, it is [hardly the only](https://en.wikipedia.org/wiki/Linux_for_mobile_devices#Operating_systems) Linux operating system directly targeting the mobile market.

### In cars
As cars have evolved to feature sophisticated heads-up display and infotainment systems [major automobile manufacturers](https://www.zdnet.com/article/the-linux-in-your-car-movement-gains-momentum/) have adopted Linux to run in their vehicles. Software companies have also teamed up to form the [Automotive Grade Linux](https://www.automotivelinux.org/announcements/oracle-qualcomm-innovation-center-texas-instruments-and-others-support-the-connected-car-by-joining-automotive-grade-linux/) project: a joint effort to develop "a common, Linux-based software stack for the connected car." As Dan Cauchy, General Manager of Automotive at The Linux Foundation said in a 2016 announcement:
> Our membership base is not only growing rapidly, but it is also diversifying across various business interests, from semiconductors and in-vehicle software to IoT and connected cloud services. This is a clear indication that the connected car revolution has broad implications across many industry verticals.

At CES 2016 AGL announced a Unified Code Base distribution built specifically for automobiles. It "is supported by a broad community of [participants](https://www.automotivelinux.org/about/members) from the automotive, communications, and semiconductor Industries as well as individual developers." 

### In space
Since 2008 NASA has used the SUSE Linux Enterprise Server operating system on it's [Pleiades supercomputer cluster](https://www.nas.nasa.gov/hecc/resources/pleiades.html). It has also used a computer running Linux to [control the Curiosity rover on Mars](https://linux.softpedia.com/blog/curiosity-rover-controlled-with-a-linux-computer-by-nasa-495914.shtml), though the rover itself runs the [proprietary VxWorks real-time operating system](https://www.internetnews.com/news/mars-curiosity-where-is-linux/). However, NASA's use of Linux hasn't been limited to operations on the ground. Ingenuity, a small drone which traveled with Curiosity, [runs Linux and was the first aircraft to fly on Mars](https://spectrum.ieee.org/nasa-designed-perseverance-helicopter-rover-fly-autonomously-mars). 
  
In 2013 the United Space Alliance, which along with NASA manages computers aboard the International Space Station, [migrated "key functions" on the dozens of laptops](https://www.extremetech.com/extreme/155392-international-space-station-switches-from-windows-to-linux-for-improved-reliability) on board the space station from Windows XP to Linux "because we needed an operating system that was stable and reliable." In addition, Keith Chuvala of the United Space Alliance said they wanted an operating system that "would give us in-house control. So if we needed to patch, adjust or adapt, we could."

Also aboard the ISS, the [Astrobee free-flying robots run the Ubuntu Linux distribution](https://ntrs.nasa.gov/citations/20180003515), selected for its widespread use and the variety of software available through its package manager, Apt.

## On the desktop
The desktop PC is one market where Linux hasn't gained much of a foothold, despite being originally developed on and for personal computers. However, in the decades since it was created Linux has grown in the consumer PC market space, [in part due to a variety of desktop environments](https://www.linuxandubuntu.com/home/future-of-linux-operating-systems-on-desktop-computers) available to install independent of the distribution. These range from more "traditional" (Windows-like) such as Cinnamon or Mate, to radically different ones like Budgie and GNOME 3.

Installing software on Linux PCs has also become easier with the development of Flatpaks, Snaps, and AppImages, though many users still prefer to install packages through included package managers like Apt and Pacman.

### In schools
"The Year of the Linux Desktop" has for decades been a sort of running joke among the operating systems' enthusiasts, but that year may have already arrived, at least in US schools. During the Covid-19 pandemic [schools have largely relied on Chromebooks](https://www.cnbc.com/2020/10/25/chromebook-shipment-growth-accelerates-during-coronavirus-pandemic.html), which run the Linux-based ChromeOS, as a cost-effective solution to the problem of remote learning. This was in part due to the chip shortage which affected Intel hardware more than the componenents used for Chromebooks provided by AMD. The low price, ease of use and administration, and access to free web-based apps have allowed Chromebooks [to exceed 51% of the US K-12 market](https://www.usatoday.com/story/tech/news/2016/01/11/apple-loses-more-ground-googles-chromebook-education-market/78323158/) according to a report by Futuresource Consulting.  

### Gaming with Linux
While Windows still dominates the PC gaming market, smaller companies like Loki have been porting popular Windows games to Linux for years. As developer Ryan "icculus" Gordon stated [in a 2013 interview with Game Developer](https://www.gamedeveloper.com/programming/q-a-understanding-the-future-of-linux-game-development):

> I'm not a flag-waving Free Software fanatic, but I do think that Linux shows what happens when we all decide to work together and build something beautiful, instead of going off into our corners and building lesser things to fight other people building competing lesser things. 
> ...
>  Developing for Linux used to be much harder. Now we have better tools (like the newly-shipped SDL 2.0.0) to make game porting (and game development) much easier, and we're probably benefiting from the success of iOS here, too; finding people that know how OpenGL works, or even a generic Unix system works, is much easier than it used to be.  

More recently, game distributor Valve decided to build its [Steam Deck handheld game console](https://arstechnica.com/gaming/2022/02/linux-on-steam-deck-what-you-need-to-know-what-currently-works/) around a fork of the Arch Linux operating system it calls SteamOS. In addition to running Linux-native games, SteamOS uses a Windows compatibility layer it calls [Steam Play](https://arstechnica.com/gaming/2018/08/valves-steam-play-uses-vulkan-to-bring-more-windows-games-to-linux/), which combines Proton, a customized version of the Wine Windows compatibility layer, with Linux-native implementations of Direct3d 12 and 11 called Vulkan. This allows the Valve to round out the Steam Deck's library of available games to include Windows games that haven't yet been ported to Linux. SteamOS even offers an override switch to allow players to test games in their library which haven't yet been marked as compatible.

## Future development

The growth of Linux in market share across platforms has been in large part due to its customizability, which individual hackers, corporations, and research institutions alike have taken advantage of to branch its development in countless directions. 

Though end users in 2023 still tend to be more familiar with Microsoft and Apple's operating systems, applications which use Linux as a base which the user doesn't directly interact with are becoming more popular. As Mark Coggin, senior director of product marketing for Red Hat Enterprise Linux [puts it](https://www.infoworld.com/article/2611057/the-future-of-linux--evolving-everywhere.html):

> Linux is emerging beyond that of a packaged or flexible operating system to become more of an infrastructure platform. With this, we see developers and architects using Linux to build next-generation solutions, and creating next-generation enterprise architectures.

The last of the most significant legal challenge to Linux, [SCO v. IBM](https://en.wikipedia.org/wiki/SCO_Group,_Inc._v._International_Business_Machines_Corp.), [has been settled](https://www.zdnet.com/article/last-of-original-sco-v-ibm-linux-lawsuit-settled/) as of November 5, 2021. While Xinuos filed a new suit against IBM in March 31, 2021, [this court order](https://www.scribd.com/document/538148598/IBM-1182#) marks the end of a 20 year campaign that spread fear, uncertainty, and doubt among Linux developers.

In the 2020s, Covid-19 hasn't affected kernel development, though the developers as a group have aged and moved on to maintenance and management. The project still attracts new developers, but finding new maintainers has been a challenge [According to Linus Torvalds](https://www.zdnet.com/article/linus-torvalds-looks-at-the-future-of-linux-kernel-developers-and-development/):

> The new people are the ones who are often doing the [programming] work. We have managers and retainers who are old and starting to gray, that's, I think, a completely different issue. But we do we have a generation of people in their 30s who are moving up through the ranks of maintainers so that we have that next wave of people to take over eventually, I mean, look, we've been doing this for almost 30 years so we need to start thinking, the next 20 to 30 years. And so we need to have that next generation.

Now that Apple has switched its Macs to the ARM architecture, the Linux kernel may see more development in that direction. For now, at least in Torvalds' opinion "you want to have a machine in front of you, you want to feel like eating your own dog food. I refuse to basically develop for anything that I can't use as my desktop portal."
