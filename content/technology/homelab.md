---
draft: false
title: Homelab
menus:
    main:
        parent: technology
---

# Homelab

### Data Sovereignty is a Rigged Game

---

## Why?

In early 2024, I started thinking a lot more about the importance of digital privacy and sovereignty over one's own personal data. Like everyone else, I had always felt uncomfortable with the knowledge that my every move online was being tracked, monitored, and used as a data point in an ever-expanding profile of myself, stored and replicated across Google's global cloud. Although Google wasn't presently using this profile for anything *too* nefarious (I use an ad-blocker anyway), I couldn't help but imagine what a highly accurate and personalized profile of myself could be used for in the future.

For this reason, I began divesting from as many you-are-the-product platforms and services as I could bear, most of which belonged to Google. Although most of their products could be replaced pretty easily with drop-in paid or open-source alternatives, finding a cross-platform Google Photos replacement with similar indexing and tagging capabilities was a bit trickier. 

This ultimately became my reason to begin self-hosting services for myself. In April 2024, I dusted off an old Mac Mini and spun it up as a home server to host [Immich](https://immich.app/), an open-source Google Photos clone with similar AI capabilites (so that you can search for people's faces and stuff). Since then, the self-hosting stack has expanded to include a few other essential services, as well as some others that are just for fun.

## The current configuration

My server consists of a 2014 Mac Mini running Debian and accessible via SSH, including from a cold restart using [Dropbear](https://github.com/mkj/dropbear). For security reasons, the server only has ports open on the home network, which can be accessed via WireGuard. 

For the sake of simplicity and ease of use, all of my services are running inside of Docker containers, orchestrated using compose files. The entire thing is managed with [Dockge](https://github.com/louislam/dockge), a GUI dashboard for managing container stacks. Speaking of the container stacks, my current services are Immich for photo storage and indexing, Nextcloud for file storage and sync, and [Forgejo](https://forgejo.org/) for syncronizing Markdown notes and config files between devices. In the future, I want to experiment with hosting a {{< boldred >}}music server{{< /boldred >}} as well, so that I can stream to my devices with a client like [Jellyfin](https://jellyfin.org/) and ditch [Slaughtify](https://bdsmovement.net/boycott-spotify).

In current year, self hosting is really really super duper easy, and you {{< boldred >}}can{{< /boldred >}} and {{< boldred >}}should{{< /boldred >}} try it out as well! All you need is an old PC, which you might even have lying around already. 

## Privacy for whom?

So, happy ending right? Thanks to the tireless work of open-source developers, all I had to do to take back some control over my data was install my favorite Linux distribution, set up an OpenSSH server and distribute keys, sort out the necessary firewall rules on the server and router, set up and distribute WireGuard configs to all of my devices, select the desired Docker images and wrote a compose file for each...

Okay, I've just lost 95% of the population. It's not that deploying a home server is hard to do, it's not! But for the average person, they just don't know where to start, and don't have much background knowledge to lean on. And that's not to mention the up-front hardware cost--it's not like everyone has an old Dell lying around in the basement. For most people, the prospect of self-hosting feels tedious, challenging, perplexing, and {{< boldred >}}just plain not worth it{{< /boldred >}}. The average person doesn't have the time or patience to educate themselves about the technical underpinnings of the services they rely on; they want a drop in replacement that {{< boldred >}}just works™{{< /boldred >}}, with a seamless transition and minimal switching costs.

#### Who deserves privacy?

Wow, what a bunch of lazy bums, right?! I mean, if these people can't even be bothered to open a terminal for a second, then do they even deserve to have sovereignty over their own personal data? If you're going to be so indifferent about your own privacy, then why should you be protected?

While I wouldn't say that this is an attitude exhibited often in pro-privacy communities, these communities are often populated with technically-minded people who are happy to fiddle around with Docker containers and network configurations, and so regular people often get left behind. 

In most cases, there simply aren't open-source and privacy-respecting alternatives to popular proprietary digital services that can compete on cost, ease of use, or service level (i.e. uptime, availability, performance, etc.). This is further complicated by {{< boldred >}}network effects{{< /boldred >}} in many cases, as well as the fact that non-technically minded consumers are usually operating with very little information regarding privacy and surveillance. In fact, I would go so far as to guess that the average person who clicks on {{< boldred >}}"Accept all cookies"{{< /boldred >}} doesn't know what a cookie is or what they do.

Of course, this is of no fault of their own. In this complex world, nobody can reasonably be expected to be knowledgeable about all the ways in which they can be screwed over. That's why it's up to those who know a bit more about these things to try and look out for those who don't.

#### Technological vs. legislative solutions
