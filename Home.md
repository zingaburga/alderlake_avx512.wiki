# Enabling AVX-512 on Alder Lake

Intel‘s 12th Gen Core processor lineup (aka Alder Lake) does not officially support the [AVX-512 instruction set](https://en.wikipedia.org/wiki/AVX-512), however it may be possible to enable it as the P-cores are functionally capable of doing so.

The feature was [initially rumoured](https://videocardz.com/newz/intel-hybrid-technology-big-and-small-cores-coming-to-alder-lake) to be present until Intel [declared otherwise](https://twitter.com/IanCutress/status/1428385827424542721).  Despite that, actual released chips [had the feature](https://www.anandtech.com/show/17047/the-intel-12th-gen-core-i912900k-review-hybrid-performance-brings-hybrid-complexity/2), which Intel [tried to rectify](https://www.pcgamer.com/intel-is-set-to-disable-avx-512-on-its-12th-gen-cpus/) via microcode updates, only to [be defied](https://www.guru3d.com/news-story/msi-reintroduces-support-for-avx-512-on-alder-lake-cpus.html) by motherboard manufacturers.  Finally, Intel decided to settle the matter by [fusing off the functionality](https://www.tomshardware.com/news/intel-nukes-alder-lake-avx-512-now-fuses-it-off-in-silicon) themselves (assuming their claim really is accurate).

This means that if you‘re one of the few people hoping to have an Alder Lake setup with AVX-512, there are a few things to look out for, and information regarding the matter is scattered around the place, so this page aims to collate all that around to hopefully make the process easier.
**If you have any new info available, please feel free to update this page.**

### Summary

You will need three things for AVX-512 functionality on Alder Lake:

1. Older Alder Lake CPU without AVX-512 functionality fused off
    * Check the CPU’s batch# starts with V149 or X149, or a lower number.  Those starting with V150/X150 to V201/X201 *may* support it, whilst V202/X202 or a higher number likely don’t.
2. Compatible BIOS with compatible CPU microcode
    * Asrock is likely good, whilst ASUS/Gigabyte/MSI may require staying on an older BIOS version.  Unknown for other vendors.
3. Disabling E-cores (if present) and enabling AVX-512 in BIOS

4. Alternative method: Check to see which version of the Intel logo is on the CPU's IHS. if the icon is an Oval, AVX512 is supported. Else if Square, the ports have been fused off.

The rest of the article contains more detailed info of the above.

## Compatible CPU

Reports of Intel fusing off AVX-512 on Alder Lake were [first published](https://www.tomshardware.com/news/intel-nukes-alder-lake-avx-512-now-fuses-it-off-in-silicon) at the beginning of March 2022.  Despite it claiming non-K chips were affected at the time, I can confirm that -K chips are also affected.  This means that you‘ll need a CPU manufactured before the change was made.

A rough guess on whether AVX-512 is available can be obtained by looking at the batch number.  This number is printed on the CPU box in the bottom-right corner of the info panel, or on the last line printed on the chip’s IHS.

![12600K CPU box](https://user-images.githubusercontent.com/430322/165034105-8bf87f4f-9c5b-4f1d-b47e-76770edb9706.jpg) ![12600K CPU IHS](https://user-images.githubusercontent.com/430322/165034140-9f303fca-2ef7-4560-b71e-0352c25f5388.jpg)  
<sup>(Pictured: Core i5 12600K CPU from batch X202J832, box and IHS shown; this CPU does not have AVX-512 enabled)</sup>

This number should start with a V or X, followed by three digits.  The first digit signifies the year (1 = 2021, 2 = 2022), whilst the next two indicate the week number.

CPUs produced during 2022 week 2 (i.e. batch# starting with X202 or V202) appear to have AVX-512 functionality fused off.  There is [a report](https://www.reddit.com/r/intel/comments/thgyek/b660_mobos_with_avx512/i1oebo8/) of a batch 201 12900K chip with AVX-512, whilst [here’s a report](https://www.win-raid.com/t9851f16-Problem-Intel-AlderLake-Rocketlake-AVX-Enable-Disable-1.html#msg160800) of a last week 2021 (batch 152?) 12400F lacking support, whilst a batch 201 12700 has it.  It seems like chips *prior* to batch 150 seem to be guaranteed to support AVX-512, whilst some SKUs between 150 and 201 *might* as well.

However, [this overclocker](https://videocardz.com/newz/overclocker-explains-how-to-quickly-distinguish-intel-alder-lake-cpu-with-avx512-support) shows a batch 202 G7400 not supporting AVX-512, whilst a batch 211 G7400 does.  He suggests that the logo above the text on the IHS might signify AVX-512 availability, with the halo meaning it's available, whilst the rectangle meaning it isn't.  However, this advice goes against the 12600K pictured above, which has a halo, but no AVX-512.  I'm not sure how to interpret this exactly, but perhaps later batches of CPUs have AVX-512 enabled again?

The first Alder Lake products were 12600K/KF, 12700K/KF and 12900K/KF desktop SKUs, so you‘re most likely going to find chips from older batches there.  Whilst [non-K desktop SKUs](https://wccftech.com/intel-alder-lake-core-i3-12100f-cpu-is-the-fastest-quad-core-ever-made-beats-ln2-overclocked-chips-at-stock-clocks-with-stock-cooler/) supporting AVX-512 exist, it‘s unlikely any 12900KS or later chip supports AVX-512.  Mobile Alder Lake is unknown, but I‘d expect it to not be present there either.
Intel’s upcoming 13th gen core (Raptor Lake) is rumoured to still use Gracemont for E-cores, so one would expect AVX-512 to be fused off there.

## Compatible BIOS

In addition to the CPU, the motherboard’s BIOS also needs to support the feature.  This includes the BIOS, as well as the CPU microcode supplied by the BIOS.  Z690 was the first Alder Lake compatible chipset released, so has the highest likelihood of supporting the feature, though there’s been reports of B660 chipset motherboards having the feature.

Across motherboard manufacturers:

* **Asrock**: can’t find much info, but [this post](https://hardforum.com/threads/b660-and-avx512.2017839/post-1045306228) suggests support on Z690 Phantom Gaming with the right BIOS.  [This post](https://www.win-raid.com/t9851f16-Problem-Intel-AlderLake-Rocketlake-AVX-Enable-Disable.html) also suggests support on Asrock boards in general, whilst this [H610M-HDV manual](https://download.asrock.com/Manual/H610M-HDV.pdf) lists it as an option, further confirming the likelihood.  [This post](https://www.reddit.com/r/rpcs3/comments/tqt1ko/clearing_up_some_avx512_misinformation_and_how_to/) does recommend against Asrock for AVX-512, so there may be conditions on getting it working.
* **ASUS**: there seems to be [many](https://pbs.twimg.com/media/FOj5nRaWUAIqoz9?format=jpg) [reports](https://www.overclock.net/cdn-cgi/image/format=auto,onerror=redirect,width=1920,height=1920,fit=scale-down/https://www.overclock.net/attachments/1646245757634-png.2550580/) of ASUS Z690 motherboards supporting AVX-512.  Microcode [may need to be patched](https://www.overclock.net/threads/12900k-patching-older-ucode-to-restore-avx512.1796070/) on newer BIOS.  [Suggestions of support on B660 exist](https://www.overclock.net/threads/12900k-patching-older-ucode-to-restore-avx512.1796070/post-28950016), but may be [removed from 1009 BIOS](https://www.reddit.com/r/intel/comments/sfdcs6/asus_bios_1009_for_b660_boards_removes_avx512/).  
AVX-512 [reportedly works](https://www.reddit.com/r/intel/comments/ubgv0r/enabling_avx512_on_alder_lake_help_appreciated/i6dl1lw/) on the *ROG Strix Z690-A Gaming Wifi D4* with BIOS 1404, so support may vary across all Z690 boards.
* **Biostar**: status unknown
* **EVGA**: [this screenshot](https://www.youtube.com/watch?v=uTnbBJ82d2Q&t=57s) shows the option for an EVGA BIOS; considering the limited EVGA LGA1700 lineup, my guess is it's available all on EVGA motherboards with the right BIOS version
* **Gigabyte**: [various](https://www.reddit.com/r/gigabyte/comments/qy2h4o/gigabyte_z690_and_avx512/) [reports](https://forum.gigabyte.us/thread/13761/support-z690-aorus-elite-motherboard) [suggesting](https://www.win-raid.com/t9851f16-Intel-AlderLake-Rocketlake-AVX-Enable-Disable.html) it’s unavailable, however [this poster](https://hardforum.com/threads/b660-and-avx512.2017839/post-1045302660) claims support on B660 Aorus Master if BIOS is older than F7, whilst [this post](https://www.reddit.com/r/intel/comments/snxg6q/avx512_on_b660m/) has it on B660M DS3H using BIOS F4.  Unknown if this is just a microcode issue, or BIOS lacking the option.  [This thread](https://www.win-raid.com/t9851f16-Problem-Intel-AlderLake-Rocketlake-AVX-Enable-Disable.html) suggests that the BIOS may need modding, even if an earlier microcode is supplied.    Also note that the [original AnandTech article](https://www.anandtech.com/show/17047/the-intel-12th-gen-core-i912900k-review-hybrid-performance-brings-hybrid-complexity/2) claims support; my guess is that it worked better on older BIOSes.
* **Maxsun**: B660m Challenger has AVX-512 support starting from BIOS version B2.2G. [official support page in Chinese](http://www.maxsun.com.cn/2022/0104/5648.html)
* **MSI**: AVX-512 is supported on BIOS v1.1 and v1.2 Z690 boards.  BIOS v1.2 includes an [option to toggle the CPU microcode for AVX-512](https://www.guru3d.com/news-story/msi-reintroduces-support-for-avx-512-on-alder-lake-cpus.html), however, this feature is missing in v1.3 (even though the other AVX-512 options are listed, which means that AVX-512 can be enabled if you [mod the BIOS with older microcode](https://www.reddit.com/r/intel/comments/ubgv0r/enabling_avx512_on_alder_lake_help_appreciated/i9715us/)).  [This video](https://www.youtube.com/watch?v=RquamPqwSQE&t=5m33s) shows a B660M Mortar with the option available, and [this post](https://www.reddit.com/r/intel/comments/s8xjsc/some_info_on_msi_pro_b660ma_ddr4_and_i512400f/) mentions it on Pro B660M-A, so it’s likely available across the B660 line.
* **Soyo**: status unknown

### CPU Microcode

AVX-512 support is present in microcode 0x16 and earlier, absent in 0x18 and later (0x17 is unknown). You‘ll need to make sure your BIOS is paired with the older microcode for the feature, or mod newer BIOSes with older microcode (unless it provides the option to switch it).

BIOSes may display which microcode is being used.  You can also check it from the OS:

* **Linux**: use the command `grep microcode /proc/cpuinfo`
* **Windows**: tools like [HWiNFO](https://www.hwinfo.com/) can show the microcode  
  ![HWiNFO system summary showing microcode revision](https://user-images.githubusercontent.com/430322/165034170-9f4121d0-f984-4761-83b6-39b52805154a.jpg)


## BIOS Configuration

If you have a compatible CPU and BIOS, all that‘s left to do is configure the BIOS correctly.  Generally the following needs to be set:

1. Disable all E-cores (if present on your SKU)

2. Enable AVX-512 (if not done automatically)

If your CPU has E-cores (12600K/KF SKU or higher), these will need to be disabled to enable AVX-512, as the E-cores do not support the instruction set.  All BIOSes should provide functionality to do this.

![Disabling E-cores in MSI BIOS](https://user-images.githubusercontent.com/430322/165034205-7f603044-ccf0-458e-a917-8e820cb53cd9.png)  
<sup>(Pictured: MSI BIOS, advanced mode, under OC \> Advanced \> Per E-Core Control)</sup>

After disabling E-cores, you may need to explicitly enable AVX-512 (if the ‘auto’ option doesn’t do it).

![Enable AVX-512 option in MSI BIOS](https://user-images.githubusercontent.com/430322/165034238-a691238b-d796-433d-9191-bfb837f492ae.png)  
<sup>(Pictured: MSI BIOS v1.1, advanced mode, under OC section)</sup>

If you are using a motherboard with a selectable CPU microcode (like some MSI boards on BIOS v1.2), you may also need to select the AVX-512 compatible microcode (again, if ‘auto’ doesn’t do it).

![Selecting microcode in MSI BIOS](https://user-images.githubusercontent.com/430322/165034259-bfe44ffa-d564-40a8-b804-bf60bcb36020.png)  
<sup>(Pictured: MSI BIOS v1.2, advanced mode, under OC \> Microcode Selection)</sup>

## Confirming Success

Under Linux, use the command `grep avx512 /proc/cpuinfo` - if you see a bunch of lines starting with `flags`, then it‘s enabled, whilst no output means it‘s disabled.

Under Windows, tools like [HWiNFO](https://www.hwinfo.com/), [CPU-Z](https://www.cpuid.com/softwares/cpu-z.html) and [AIDA64](https://www.aida64.com/) can show the presence of the functionality.

![CPU-Z showing AVX-512](https://www.slashcam.de/images/news/g600/Intel_AVX-16967_PIC1-600.jpg)

# Downsides of Enabling AVX-512

As AVX-512 isn‘t officially supported, it‘s possible that Alder Lake may have unexpected issues with AVX-512.  However I haven‘t seen any such reports so far, and I‘m doubtful that they‘ll ever arise.

Hence, the only downsides I can think of with enabling AVX-512 are largely what‘s noted above:

* Cannot have both AVX-512 and E-cores enabled at the same time
* Cannot update motherboard BIOS without modding it with older microcode (not an issue if your BIOS supports microcode selection)
  * If modding a BIOS, be sure that the motherboard supports dual BIOS or has BIOS flashback functionality, to be able to recover from a broken BIOS
* CPU microcode cannot be updated past 0x16, so if CPU bugs are found and patched in a later microcode, you won‘t get access to them
* [This post](https://linustechtips.com/topic/1386059-maximus-z690-and-alder-lake-modern-cpus-require-modern-overclocking-solutions/?do=findComment&comment=15083987) seems to suggest that AVX-512 may limit overclocking potential

There have been power usage/heat concerns with AVX-512 on earlier Intel processors, but there are also [reports that this is no longer an issue](https://www.youtube.com/watch?v=Qb7Wccozk9Y) on Alder Lake (unsure if this somehow differs with the overclocking scenario).

# Further Info About AVX-512 on Alder Lake

* [Clearing up some AVX-512 misinformation and how to get yourself a 12th Gen CPU with AVX-512](https://www.reddit.com/r/rpcs3/comments/tqt1ko/clearing_up_some_avx512_misinformation_and_how_to/)

* [P-core instruction timings](http://users.atw.hu/instlatx64/GenuineIntel/GenuineIntel0090672_AlderLake_BC_AVX512_InstLatX64.txt)

* [Enabling AVX-512 and E-cores simultaneously?](https://lkml.org/lkml/2021/12/2/1059)

* [Information on AVX512-FP16] (https://stackoverflow.com/questions/69651659/how-does-one-get-avx512-fp16-flag-support/71068755#71068755)

New info Courtesy of Overclocker "Luumi"
https://videocardz.com/newz/overclocker-explains-how-to-quickly-distinguish-intel-alder-lake-cpu-with-avx512-support
https://www.youtube.com/watch?v=uTnbBJ82d2Q

TLDW/R: Look for which intel logo is on the chip IHS. If it has the traditional oval Intel Logo, it has AVX512 support. If it has 2 Squares, it does not