---
layout: post
title: "My Linux Kernel Mentorship Experience"
date: 2026-12-06
---

I always liked computers, but at 16 I was still unsure what to study in college, and my main choice was physics. Then, while browsing Reddit, I saw a post about a customized Arch Linux setup. I was so impressed by how it looked and how much you could customize it that I installed Linux on my own machine. I spent so much time tweaking and "ricing" it (Linux slang for customizing how it looks) that I ended up choosing computer science, hoping to understand Linux and computers much better. Over time that turned into a wish to contribute to the kernel itself. The [Linux Kernel Mentorship Program](https://mentorship.linuxfoundation.org/programs/ffc2a0e1-2675-433b-84a7-4b66669eec27) gave me a chance to do that. During the program I got five bug fixes accepted. This post covers how I got there and the things that I learned.

## Picking a subsystem

The mentors advised us to pick two subsystems and focus on them instead of skimming many. I decided to go with drm and net. While I did get 3 patches in drm, in net most bugs I looked at were either too difficult for me, or they were solved by someone else before me. So, net is my future goal. My other 2 patches were in md, which I hadn't planned on at all.

## My first patch

My first accepted patch in this program came from a [KTODO](https://lore.kernel.org/all/ajJF2wKYWRk4GGCK@stanley.mountain/), small bugs maintainers leave on the mailing list for newcomers. Dan Carpenter's Smatch static checker had flagged a possible use-after-free in `ppl_do_flush()`, in the RAID5 partial parity log code: `io` was used after `ppl_io_unit_finished()` freed it. His report said a break statement was probably missing after that call, and that the counter could be converted from `atomic_t` to `refcount_t` so an underflow would at least print a warning. I went ahead with the conversion and made the counter start at 1 instead of 0. That also let me delete the second loop, so a `break` wasn't needed.

I was trying to write the perfect patch, and what I wrote was an invasive one that I hadn't tested (¬_¬"). Dan fairly asked whether I had tested it at all. He had imagined two patches, the `break` first and the `refcount_t` change after, and said my approach was the right direction but would need real testing. My mentor Brigham Campbell, who had already helped me fix my commit tags, suggested a way to test it: a RAID5 array with PPL enabled, plus a tracepoint to check the code path. Dan's comment on that was that it didn't sound easy at all.

So I sent a v2 with only the `break` change. Dan pointed out that it can't break anything that isn't already broken, so it didn't need testing, and Yu Kuai reviewed and applied it. Looking back, that exchange is the biggest thing I learned in the program. How much testing a patch needs depends on how big and risky the change is, and you should always say exactly what you did and didn't test.

## Fixing syzbot bugs

The most helpful resource by far was Javier Carrasco's post, [Fixing bugs in the Linux kernel with Syzbot, Qemu and GDB](https://hackerbikepacker.com/syzbot). Before it, a syzbot report just looked like a wall of text to me. Following it step by step, I built a Debian image with Syzkaller's `create-image.sh`, downloaded a bug's C reproducer, `vmlinux` and `bzImage`, booted the kernel in QEMU with `-s`, copied the reproducer into the VM, and attached GDB to step through the code. Once I had done it for one bug, I could do it for most of the others.

Reproducing bugs got easier with practice, but beating other people to the fix was still very hard. More often than not, by the time I had a bug reproduced, someone had already posted a patch. That was frustrating, but I still learned a lot from it. I would compare my own fix with the submitted one, or read their patch until I understood why they had done it that way.

## One bug led to three

The three drm/gud patches came as a chain. The first was a [syzbot report](https://syzkaller.appspot.com/bug?extid=efe2810681f1b065d3a8): a device that leaves `GUD_ROTATION_0` out of its supported rotations triggers a `WARN_ON` in `drm_plane_create_rotation_property()`. I made the driver skip creating the rotation property in that case, and syzbot's `#syz test` confirmed the fix.

Sashiko, an automated patch reviewer, then looked at that patch and found a [second bug](https://sashiko.dev/#/patchset/20260821071812.16500-1-sajal2005gupta%40gmail.com?part=1). A loop in `gud_plane_atomic_check()` advanced its write index by two each iteration, so a USB device advertising the maximum number of properties wrote one slot past the end of the array. Reviewing that fix, Sashiko found a [third](https://sashiko.dev/#/patchset/20260902123254.36987-1-sajal2005gupta@gmail.com?part=1): `connector_state` could be left pointing at a connector with no CRTC.

There was no reproducer for the Sashiko bugs, so I wrote a small C program that simulates a GUD USB display and ran it inside the QEMU VM. With it I confirmed each bug before writing a fix and tested the patch afterwards. The same review also raised a possible race on `connector->state`. It looked like a real bug, but I couldn't reproduce it, so I left it alone.

## The last patch

The last patch was a [syzbot report](https://syzkaller.appspot.com/bug?extid=dcad997ed2b5bd95cc5e) in `md_attr_store()`, the md code that handles writes to a RAID array's sysfs files. When you write "clear" to `array_state`, it called `sysfs_break_active_protection()` before `mddev_get()`. The first one takes a reference on the array's kobject, and if the array is being deleted at that moment, the refcount can already be zero, which is a use-after-free. The fix was to swap the order and call `mddev_get()` first. If the array is going away, it fails with `-EBUSY` before anything is touched, and if it succeeds, the array can't be freed until `mddev_put()`. It was a tiny diff, and there isn't any real story to talk about. I'm including it because it being the only patch not on the blog felt awkward. Syzbot ran my patch against the reproducer and gave me the OK, and Yu Kuai applied it.

## Conclusion

The mentorship gave me a chance to contribute to the kernel. Five patches isn't a huge number, but I learned a lot working on them, from reading a crash report and reproducing it in QEMU and GDB to building my own fake USB device, and how to test a change before sending it. I still want to land something in the net subsystem, so I'll learn more about it and also keep looking at bugs on syzbot.

If you are thinking of applying, my advice is to start with simple fixes, like [Coccinelle](https://docs.kernel.org/dev-tools/coccinelle.html) or [checkpatch](https://docs.kernel.org/dev-tools/checkpatch.html) warning. That's how I got in: a checkpatch warning and a `simple_strtoul` replacement. They won't count toward graduation, but they teach you the workflow. Then you can move on to syzbot bugs that come with a reproducer. Test your fix before you send it, and keep each patch small.

I also want to thank the people who made this possible. Thank you to the Linux Foundation for running the program, and to my mentors Shuah Khan, Brigham Campbell and Jori Koolstra. Dan Carpenter gave me a bug report to work on and an honest review. Ruben Wauters acked and committed all three of my drm/gud patches, and Yu Kuai reviewed and applied my md ones. Javier Carrasco's blog post taught me how to reproduce and debug syzbot bugs. And thank you for reading this. I hope it helps if you're thinking of applying.

