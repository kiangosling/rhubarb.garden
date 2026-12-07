---
draft: false
title: Homelab
menus:
    main:
        parent: technology
---

## Homelab

---

### Why?

In early 2024, my level of concern about data privacy suddenly and inexplicably increased. Like everyone else, I had always felt uncomfortable with the knowledge that my every move online was being tracked, monitored, and used as a data point in an ever-expanding profile of myself, stored and replicated across Google's global cloud. Although Google wasn't presently using this profile for anything *too* nefarious (I use an ad-blocker anyway), I couldn't help but imagine what a highly accurate and personalized profile of myself could be used for in the future.

For this reason, I began divesting from as many you-are-the-product platforms and services as I could bear, most of which belonged to Google. Although most of their products could be replaced pretty easily with drop-in paid or open-source alternatives, finding a cross-platform Google Photos replacement with similar indexing and tagging capabilities was a bit trickier. 

This ultimately became my reason to begin self-hosting services for myself. In April 2024, I dusted off an old Mac Mini and spun it up as a home server to host [Immich](https://immich.app/), an open-source Google Photos clone with similar AI capabilites (so that you can search for people's faces and stuff). Since then, the self-hosting stack has expanded to include a few other essential services, as well as some others that are just for fun.

### The current configuration

My server consists of a 2014 Mac Mini running Debian and accessible via SSH, including from a cold restart using [Dropbear](https://github.com/mkj/dropbear). For security reasons, the server only has ports open on the home network, which can be accessed via WireGuard. 

For the sake of simplicity and ease of use, all of my services are running inside of Docker containers, orchestrated using compose files. The entire thing is managed with [Dockge](https://github.com/louislam/dockge), a GUI dashboard for managing container stacks. Speaking of the container stacks, my current services are Immich for photo storage and indexing, Nextcloud for file storage and sync, and [Forgejo](https://forgejo.org/) for syncronizing Markdown notes and config files between devices. In the future, I want to experiment with hosting a music server as well, so that I can stream to my devices with a client like [Jellyfin](https://jellyfin.org/) and ditch [Slaughtify](https://bdsmovement.net/boycott-spotify).

In current year, self hosting is really really super duper easy, and you {{< boldred >}}can{{< /boldred >}} and {{< boldred >}}should{{< /boldred >}} try it out as well! All you need is an old PC, which you might even have lying around already. 

### Privacy by default
