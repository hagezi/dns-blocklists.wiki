# FAQ

## <a name="sources"></a> Which sources are used for the lists and how are the lists compiled on the basis of these sources? 

My lists are not a blunt one-to-one copy from other sources. The versions are compiled individually using basic sources, own extensions, domain categories and Top 1M lists (Umbrella, Cloudflare, Tranco, Chrome, DomCop, ...).
False positives and dead domains are removed. Domains reported by the community have been added.                
Furthermore, I regularly analyse logs in several networks to find potentially blockable domains that have not yet been blocked.

Wherever possible, only native sources are used as basic sources, not lists that have already been combined.

The total base list from which the domains for the individual lists are extracted currently comprises ~30M domains. This also includes the domains from the top 1M lists of the last 12+ months. This merged top list is used, among other things, to identify popular domains.

The list of base sources used can be found here:            
https://github.com/hagezi/dns-blocklists/blob/main/sources.md

The statistics of the compilation of the lists can be viewed here:         
https://github.com/hagezi/dns-blocklists/blob/main/statistics.md

## <a name="whatshouldiuse"></a> Which version of the lists should I use? 

- Use [Light](https://github.com/hagezi/dns-blocklists#light) if you have to pay attention to the size of the list, because the AdBlocker does not support large lists, or light protection is sufficient for you.
- Use [Normal](https://github.com/hagezi/dns-blocklists#normal) if there is no admin nearby who can unblock something from time to time. E.g. for grandma and grandpa or the whole home or family network.
- Use [Pro](https://github.com/hagezi/dns-blocklists#pro) if an admin is available who could unblock something if necessary. My personal recommendation for almost problem-free adblocking.
- Use [Pro++](https://github.com/hagezi/dns-blocklists#proplus) if you are an experienced user, know what you are doing and privacy is important to you. This is an aggressive list and you may need to unblock things more often.
- Use [Ultimate](https://github.com/hagezi/dns-blocklists#ultimate) if Pro++ is not enough for you.

> [!IMPORTANT]
Another important recommendation is to combine the main lists with the [Threat Intelligence Feeds](https://github.com/hagezi/dns-blocklists#tif) list if possible. For Adblockers that have problems with the size of the full TIF list there is a smaller [medium](https://github.com/hagezi/dns-blocklists#tifmedium) and [mini](https://github.com/hagezi/dns-blocklists#tifmini) version. If you use AdGuard Home or AdGuard DNS, I also recommend using the [Dandelion Sprout's Anti-Malware List](https://raw.githubusercontent.com/DandelionSprout/adfilt/master/Alternate%20versions%20Anti-Malware%20List/AntiMalwareAdGuardHome.txt). There is also an [IPv4 list](https://github.com/hagezi/dns-blocklists#tifips) that can be used additionally to the TIF or TIF medium/mini list.
           
> [!TIP]
> **Only for NextDNS users:** The [Threat Intelligence Feeds](https://github.com/hagezi/dns-blocklists#tif) list is not available in NextDNS, the security features should be used instead. Furthermore, I recommend that NextDNS users also use the [OISD](https://oisd.nl/) list, which also contains some TIF sources that are not covered by the NextDNS security features.

***Further additional options to the main lists depending on the use case are:***
      
- ***Security:*** In addition to the [Threat Intelligence Feeds](https://github.com/hagezi/dns-blocklists#tif) list, use the [Dynamic DNS](https://github.com/hagezi/dns-blocklists#dyndns), [Badware Hoster](https://github.com/hagezi/dns-blocklists#hoster), [Most Abused TLDs](https://github.com/hagezi/dns-blocklists#tlds) and [Newly Registered Domains (NRDs)](https://github.com/hagezi/dns-blocklists#nrd) list to further protect yourself from malicious things.
- ***Protection of children:*** Use the [Gambling](https://github.com/hagezi/dns-blocklists#gambling), [Anti Piracy](https://github.com/hagezi/dns-blocklists#piracy), [Safesearch](https://github.com/hagezi/dns-blocklists#safesearch), [DoH/VPN/TOR/Proxy Bypass](https://github.com/hagezi/dns-blocklists#bypass) and [oisd NSFW](https://oisd.nl/setup) lists in addition to block gambling, piracy, no safesearch engines, DNS bypassing, porn, shock and adult sites.

---

## <a name="referral"></a> Why are referral domains (affiliate and tracking links) not blocked in the lists? 

Affiliate and tracking links (referral domains) that appear frequently on offer web pages like Slickdeals, in emails or in search results are allowed in my lists. These are mostly called only after manual clicking on a link and are not used to display advertising.
If these are blocked, the first hit links from search results, for example, no longer work. Furthermore, some of these domains are also used to unsubscribe from newsletters.
          
Referral domains have been removed from all lists. Only a few domains that also function as normal trackers are blocked in the aggressive lists.
         
The referral domain allowlist can be found here:

| Format | Links |
|:-------|:-----|
| Adblock | [Link](https://raw.githubusercontent.com/hagezi/dns-blocklists/main/adblock/whitelist-referral.txt) |
| Wildcard<br>Domains | [Link](https://raw.githubusercontent.com/hagezi/dns-blocklists/main/wildcard/whitelist-referral-onlydomains.txt) |
| Domains<br>Subdomains | [Link](https://raw.githubusercontent.com/hagezi/dns-blocklists/main/domains/whitelist-referral.txt) |
| ControlD<br>folder | [Link](https://github.com/hagezi/dns-blocklists/blob/main/controld/referral-allow-folder.json) |
---

## <a name="cmps"></a> Why are CMPs (Consent Management Platform/Provider) used for cookie consent solutions not blocked in the lists? 

Network-wide blocking of CMPs (Consent Management Plattform/Provider) used for cookie consent solutions breaks a lot of things and takes away the user's freedom to decide what he wants to allow and what not - blocking usually allows everything ([#1979](https://github.com/hagezi/dns-blocklists/issues/1979#issuecomment-1870498567)).

Blocking or automatic allow/deny is reserved for content blockers with corresponding filter lists. These can be used to decide which sites are excluded from blocking a specific CMP domain and which are not. You only have to look at the exclusions in the known cookie filter lists to see why network wide blocking via DNS is not a good idea.

---

## <a name="availablelists"></a> Which lists are available in the various online DNS services?

**Availability of the lists in the respective DNS services:** <a name="availablelists"></a>

| Service | Light | Nor<br>mal | Pro | Pro<br>++ | Ulti<br>mate | TIF | By<br>pass | Dyn<br>DNS | Hoster | TLDs | Anti<br>Piracy | Gam<br>bling |
| :----- | :-----: | :-----: | :-----: | :-----: | :-----: | :-----: | :-----: | :-----: | :-----: | :-----: | :-----: | :-----: |
| AdGuard<br>DNS         | :x:            | :green_circle: | :green_circle: | :green_circle: | :green_circle: | :green_circle: | :green_circle:   | :green_circle:   | :green_circle: | :green_circle: | :green_circle:   | :green_circle:   |
| ControlD            | :green_circle: | :green_circle: | :green_circle: | :green_circle: | :green_circle: | :green_circle: | :yellow_square:  | :yellow_square:  | :notebook:            | :notebook:            | :yellow_square:  | :yellow_square:  |
| NextDNS             | :green_circle: | :green_circle: | :green_circle: | :green_circle: | :green_circle: | :x:            | :x:              | :x:              | :x:            | :x:            | :x:              | :x:              |
| Rethink<br>DNS          | :green_circle: | :green_circle: | :green_circle: | :green_circle: | :green_circle: | :green_circle: | :x:              | :green_circle:   | :green_circle: | :x:            | :x:              | :x:              |
| DNS<br>warden           | :green_circle: | :green_circle: | :green_circle: | :green_circle: | :green_circle: | :green_circle: | :x:              | :x:              | :x:            | :x:            | :x:              | :x:              |

:yellow_square: Are included in the ControlD native lists of the respective category.                        
:notebook: Available as [ControlD folder](https://github.com/hagezi/dns-blocklists/tree/main/controld).