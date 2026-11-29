While doing some maintenance recently, I realised we'd been missing considerable chunks of our
download count. Now that I've loaded the missing records into the database, we're past the one
billion mark — a huge milestone for piwheels.

<figure class="block-image">
<img src="images/downloads.webp" />
<figcaption>Stats from piwheels.org</figcaption>
</figure>

That's one billion wheel files served from piwheels.org since 2017!

<figure class="block-image">
<img src="images/downloads-cumulative-downloads.webp" />
<figcaption>Cumulative downloads (wheels)</figcaption>
</figure>

<figure class="block-image">
<img src="images/downloads-per-year.webp" />
<figcaption>Wheel downloads per year</figcaption>
</figure>

<figure class="block-image">
<img src="images/downloads-per-month.webp" />
<figcaption>Wheel downloads per month</figcaption>
</figure>

Since April, we've also been serving metadata files, and so far we've served over 75 million of
those too:

<figure class="block-image">
<img src="images/metadata-downloads-per-month.webp" />
<figcaption>Metadata downloads per month</figcaption>
</figure>

We also serve millions of HTML files, including simple index pages, project pages and more.
Everything is served from the Raspberry Pi 4 hosting the main website. We recently introduced
[tiered storage](/2025/07/notice-file-urls-subject-to-change/), moving less popular files to a
separate archive server, but the vast majority of downloads still come from the Pi. Static sites are
— to borrow a phrase from [the late great Tim
Peters](https://discuss.python.org/t/in-memoriam-tim-peters-1952-2026/110028) — [one honking great
idea](https://peps.python.org/pep-0020/)!

Writing this takes me back to the
[talk](https://speakerdeck.com/bennuttall/piwheels-campug) I gave at the Cambridge Python User Group
in August 2017, where I told the story of a series of chats with Pete from Mythic Beasts in various
Cambridge pubs, in which I asked whether I could use their Pi cloud for an idea.

<figure class="block-image">
<img src="images/pete.webp" />
<figcaption>Pete from Mythic Beasts. I don't have a recent picture, but I'm fairly sure he still looks like this.</figcaption>
</figure>

Thanks as ever to our amazing hosts, [Mythic Beasts](https://www.mythic-beasts.com/). While it's a
lot of work for Dave and me to keep piwheels going, we're hugely grateful to the team at Mythic, not
only for providing the servers and bandwidth for free, but for the expertise they bring to managing
the service and for dealing with my queries and requests. Whether you need [virtual
servers](https://www.mythic-beasts.com/servers/virtual) or [proper
ones](https://www.mythic-beasts.com/order/rpi/), we really can't recommend them enough.

Here's to the next billion...
