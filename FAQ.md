# FAQ

## <a name="sources"></a> Which sources are used for the lists and how are the lists compiled on the basis of these sources? 

My lists are not a blunt one-to-one copy from other sources. The versions are compiled individually using basic sources, own extensions, domain categories, newly registered domains (NRDs) and Top 1M lists (Umbrella, Cloudflare, Tranco, Chrome, DomCop, ...).
False positives and dead domains are removed. Domains reported by the community have been added.                
Furthermore, I regularly analyse logs in several networks to find potentially blockable domains that have not yet been blocked.

The total base list from which the domains for the individual lists are extracted currently comprises ~45M domains. This also includes the domains from the top 1M lists of the last 12+ months. This merged top list is used, among other things, to identify popular domains.

The list of base sources used can be found here:            
https://github.com/hagezi/dns-blocklists/blob/main/sources.md

The statistics of the compilation of the lists can be viewed here:         
https://github.com/hagezi/dns-blocklists/blob/main/statistics.md

## <a name="whatshouldiuse"></a> Which version of the lists should I use? 

- [Light](https://github.com/hagezi/dns-blocklists#light): Should not lead to any restrictions. It is particularly suitable for environments in which there is no admin nearby who can unblock something and if you have to pay attention to the size of the list, because the AdBlocker does not support large lists.
- [Normal](https://github.com/hagezi/dns-blocklists#normal): Should not lead to any restrictions for the most part. It is particularly suitable for environments in which there is no admin nearby who can unblock something.
- [Pro](https://github.com/hagezi/dns-blocklists#pro): Should only very rarely lead to restrictions. It is suitable for environments where there is an admin nearby who can unblock something. My personal recommendation for mostly problem-free adblocking with good privacy protection.
- [Pro++](https://github.com/hagezi/dns-blocklists#proplus): More aggressive version of the Pro list. It may contain a few false positive domains that limit functionality. Therefore it should only be used by experienced users. Furthermore, an admin should be available to unblock incorrectly blocked domains.
- [Ultimate](https://github.com/hagezi/dns-blocklists#ultimate): Stricter version of the Pro++ list. It contains domains that limit functionality in apps and on websites - some popular trackers, that lead to restrictions, are blocked in this list. Therefore it should only be used by very experienced users. Furthermore, an admin should be available to unblock incorrectly blocked domains.

> [!IMPORTANT]
Another important recommendation is to combine one main list with the [Threat Intelligence Feeds](https://github.com/hagezi/dns-blocklists#tif) list if possible. For Adblockers that have problems with the size of the full TIF list there is a smaller [medium](https://github.com/hagezi/dns-blocklists#tifmedium) and [mini](https://github.com/hagezi/dns-blocklists#tifmini) version. If you use AdGuard Home or AdGuard DNS, I also recommend using the [Dandelion Sprout's Anti-Malware List](https://raw.githubusercontent.com/DandelionSprout/adfilt/master/Alternate%20versions%20Anti-Malware%20List/AntiMalwareAdGuardHome.txt). There is also an [IPv4 list](https://github.com/hagezi/dns-blocklists#tifips) that can be used additionally to the TIF full/medium/mini list.
           
**Further additional options to the main lists depending on the use case are:**
      
- **Security:** In addition to the [Threat Intelligence Feeds](https://github.com/hagezi/dns-blocklists#tif) list, use the [Dynamic DNS](https://github.com/hagezi/dns-blocklists#dyndns), [Badware Hoster](https://github.com/hagezi/dns-blocklists#hoster), [Most Abused TLDs](https://github.com/hagezi/dns-blocklists#tlds) and [Newly Registered Domains (NRDs)](https://github.com/hagezi/dns-blocklists#nrd) list to further protect yourself from malicious things.
- **Protection of children:** Use the [Gambling](https://github.com/hagezi/dns-blocklists#gambling), [Anti Piracy](https://github.com/hagezi/dns-blocklists#piracy), [Safesearch](https://github.com/hagezi/dns-blocklists#safesearch), [DoH/VPN/TOR/Proxy Bypass](https://github.com/hagezi/dns-blocklists#bypass) and [NSFW](https://github.com/hagezi/dns-blocklists#nsfw) lists in addition to block gambling, piracy, no safesearch engines, DNS bypassing, porn, shock and adult sites.

---

## <a name="referral"></a> Why are referral domains (affiliate and tracking links) not blocked in the lists? 

Affiliate and tracking links (referral domains) that appear frequently on offer web pages like Slickdeals, in emails or in search results are allowed in my lists. These are mostly called only after manual clicking on a link and are not used to display advertising.
If these are blocked, the first hit links from search results, for example, no longer work. Furthermore, some of these domains are also used to unsubscribe from newsletters.
          
Referral domains have been removed from all lists. Only a few domains that also function as pure non link tracker are blocked in the aggressive lists (Pro++ and Ultimate). E.g. `ad.doubleclick.net`, `adservice.google.*`, `app.adjust.*`, `...`
         
The referral domain **allowlist** can be found here:

| Format | Links |
|:-------|:-----|
| Adblock (AdGuard, AdGuard Home, uBlock Origin, ...) | [Link](https://raw.githubusercontent.com/hagezi/dns-blocklists/main/adblock/whitelist-referral.txt) |
| Adblock (Pi-hole v6+, TechnitiumDNS, ...) | [Link](https://raw.githubusercontent.com/hagezi/dns-blocklists/main/adblock/whitelist-referral-native.txt) |
| Wildcard<br>Domains | [Link](https://raw.githubusercontent.com/hagezi/dns-blocklists/main/wildcard/whitelist-referral-onlydomains.txt) |
| Domains<br>Subdomains | [Link](https://raw.githubusercontent.com/hagezi/dns-blocklists/main/domains/whitelist-referral.txt) |
| ControlD<br>folder | [Link](https://github.com/hagezi/dns-blocklists/blob/main/controld/referral-allow-folder.json) |

If you wish to block referral domains in your environment (**not recommended**), you can use the blocklists below. I recommend applying these lists in browser content blockers like uBlock Origin, rather than implementing them network-wide at the DNS level.

| Format | Links |
|:-------|:-----|
| Adblock | [Link](https://raw.githubusercontent.com/hagezi/dns-blocklists/main/adblock/blocklist-referral-native.txt) |
| Wildcard<br>Domains | [Link](https://raw.githubusercontent.com/hagezi/dns-blocklists/main/wildcard/blocklist-referral-onlydomains.txt) |
| Domains<br>Subdomains | [Link](https://raw.githubusercontent.com/hagezi/dns-blocklists/main/domains/blocklist-referral.txt) |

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
| Rethink<br>DNS          | :green_circle: | :green_circle: | :green_circle: | :green_circle: | :green_circle: | :green_circle: | :x:              | :green_circle:   | :green_circle: | :x:            | :x:              | :x:              |
| DNS<br>warden           | :green_circle: | :green_circle: | :green_circle: | :green_circle: | :green_circle: | :green_circle: | :x:              | :x:              | :x:            | :x:            | :x:              | :x:              |

:yellow_square: Are included in the ControlD native lists of the respective category.                        
:notebook: Available as [ControlD folder](https://github.com/hagezi/dns-blocklists/tree/main/controld).

## <a name="usedblocklists"></a> What blocklists do I use?

For the family (for my devices I use the Ultimate instead of the Pro++):

![grafik](https://github.com/user-attachments/assets/8a4c645b-d451-4a5e-ab09-e172a19ed6d8)

