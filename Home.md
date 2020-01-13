Welcome to the Spire wiki!
For the second one, I think you already know the answer: It is not that you need faster hardware, it is that you need a lighter system.

If you want your system to boot super fast, do not use GNOME, because it is, albeit being the best in my opinion, the heaviest graphical desktop out there.

If you want faster boot times, then go with the bare command-line option. Anything will do, from CentOS to Ubuntu Server or even Debian. It does not matter, because then it will boot in under 5 seconds even on old machines.

Currently, for that kind of hardware, believe it or not, 20 seconds is super fast, especially counting the fact that you are running a really heavy OS like Ubuntu. 20 seconds is probably faster than 90% of Ubuntu GNOME PC-s out there.

If you do want a graphical interface but want it to boot faster (even though boot time has nothing to do with performance), I would suggest going with either LxQt or XFCE as your desktop environment.

Optimally, for a server, you would have no desktop environment at all.

As I said, the kernel and all of the services take a minuscule amount of time to load. Graphical environments take the most amount of time to load. And, the heavier the environment, the more time it takes to load it into memory.

Ideally, and I am not saying you should go this route, but ideally, you would have a very small core system installed on your server, and have the services take up most of the processing power and memory. That way your processing power would not be wasted on the OS itself, but rather on the services your server ought to provide.

My choice for that kind of OS would be either CentOS, Debian or Alpine, FreeBSD or Dragonfly BSD.

CentOS is based on Red Hat and is probably the best server distribution out there with 6 years of support. That means not having to upgrade for 6 years by default, and, because it is Red Hat based, means that the security and enterprise solutions are top-notch.

Debian is also rock-solid and has a support plan of 3 years for the stable releases. But, why bother telling you how great Debian is, when Ubuntu, and like 60% of all Linux distributions are based on it.

Alpine is a weird one. It is a Linux distribution, but also not really. It is super secure, small and runs extremely fast. What is notable about it is that it does not built with libc, but rather with a more secure musl c library. Not all software works on it because of the fact, but the software that works, works extremely well.

FreeBSD is not Linux, but it is a great UNIX distribution for servers and desktops. It is hard to work with, unless you know what you are doing, but it has it's own stack for everything and is much cleaner and smaller than Linux is in general.

Dragonfly is also a BSD UNIX distribution and is notable for two things: HAMMER2 filesystem and the fact that it a branch of FreeBSD. HAMMER2 is a topic on it's own, but lets just say it is like ZFS + btrfs on steroids. Not really a general purpose server distribution it is great for gargantuan systems and clusters.
When it comes to a daily-use desktop OS, the answer is much simpler: Use a lighter system.

For example: XFCE will boot twice as fast as GNOME. However, XFCE is not a "complete" desktop environment the same way GNOME is.

It all depends on your preferences. If boot times are all you care about, then having no graphical environment would be best. If you do want a graphical environment, then XFCE or LxQT would be the choice.

Again, I need to remind you that booting stock Ubuntu GNOME in ~20 seconds is close to a miracle considering how heavy it is.
If you want to switch hardware and are considering upgrading, then you should consider upgrading your storage. Boot times are bottlenecked by storage speed, not CPU or RAM speed. Consider getting an M.2 drive. It is a super fast drive, but is also more expensive than an SSD. And, also, not all SSD-s are the same, and do not have the same speeds.

Mainly, you should concern yourself with storage.