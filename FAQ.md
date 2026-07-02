# FAQ

## <a name="sources"></a> Which sources are used for the lists and how are the lists compiled on the basis of these sources? 

My lists are not simple one-to-one copies from other sources. Each version is individually compiled using a combination of foundational sources, custom extensions, domain categories, newly registered domains (NRDs), and various Top 1M lists (including Umbrella, Cloudflare, Tranco, Chrome, DomCop, and others). I actively remove false positives and dead domains, and incorporate domains reported by the community.

Additionally, I regularly analyze network logs to identify potentially blockable domains that have not yet been listed. The comprehensive base list currently contains approximately 45 million domains, including entries from the Top 1M lists spanning the past 24+ months. This aggregated list is also leveraged to identify and track popular domains.

The list of base sources used can be found here:            
https://github.com/hagezi/dns-blocklists/blob/main/sources.md

---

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
- **Protection of children:** Use the [Gambling](https://github.com/hagezi/dns-blocklists#gambling), [Anti Piracy](https://github.com/hagezi/dns-blocklists#piracy), [Safesearch](https://github.com/hagezi/dns-blocklists#safesearch), [DoH/VPN/TOR/Proxy Bypass](https://github.com/hagezi/dns-blocklists#bypass), [Social Networks](https://github.com/hagezi/dns-blocklists#social) and [NSFW](https://github.com/hagezi/dns-blocklists#nsfw) lists in addition to block gambling, piracy, no safesearch engines, DNS bypassing, porn, shock and adult sites.

---

## <a name="referral"></a> Why are referral domains (affiliate and tracking links) not blocked in the lists? 

Affiliate and tracking links (referral domains) that appear frequently on offer web pages like Slickdeals, in emails or in search results are allowed in my lists. These are mostly called only after manual clicking on a link and are not used to display advertising.
If these are blocked, the first hit links from search results, for example, no longer work. Furthermore, some of these domains are also used to unsubscribe from newsletters.
          
All referral domains have been removed from the Light and Normal lists. Starting with the Pro list, some referral domains remain blocked if, although they can theoretically be used for link tracking, they are primarily used for other forms of tracking or are commonly associated with scam or spam links. Starting with the Pro++ list, all referral domains that are not used exclusively for link tracking are also blocked, including `ad.doubleclick.net`, `adservice.google.*`, `app.adjust.*`, `analytics.adjust.*` and others.
         
The referral domain **allowlist** containing all known link trackers can be found here.

| Format | Links |
|:-------|:-----|
| Adblock (AdGuard, AdGuard Home, uBlock Origin, ...) | [Link](https://raw.githubusercontent.com/hagezi/dns-blocklists/main/adblock/whitelist-referral.txt) |
| Adblock (Pi-hole v6+, TechnitiumDNS, ...) | [Link](https://raw.githubusercontent.com/hagezi/dns-blocklists/main/adblock/whitelist-referral-native.txt) |
| Wildcard<br>Domains | [Link](https://raw.githubusercontent.com/hagezi/dns-blocklists/main/wildcard/whitelist-referral-onlydomains.txt) |
| ControlD<br>folder | [Link](https://github.com/hagezi/dns-blocklists/blob/main/controld/referral-allow-folder.json) |

If you wish to block referral domains in your environment (**not recommended**), you can use the blocklists below. I recommend applying these lists in browser content blockers like uBlock Origin, rather than implementing them network-wide at the DNS level.

| Format | Links |
|:-------|:-----|
| Adblock | [Link](https://raw.githubusercontent.com/hagezi/dns-blocklists/main/adblock/blocklist-referral-native.txt) |
| Wildcard<br>Domains | [Link](https://raw.githubusercontent.com/hagezi/dns-blocklists/main/wildcard/blocklist-referral-onlydomains.txt) |

---

## <a name="cmps"></a> Why are CMPs (Consent Management Platform/Provider) used for cookie consent solutions not blocked in the lists? 

Network-wide blocking of CMPs (Consent Management Plattform/Provider) used for cookie consent solutions breaks a lot of things and takes away the user's freedom to decide what he wants to allow and what not - blocking usually allows everything ([#1979](https://github.com/hagezi/dns-blocklists/issues/1979#issuecomment-1870498567)).

Blocking or automatic allow/deny is reserved for content blockers with corresponding filter lists. These can be used to decide which sites are excluded from blocking a specific CMP domain and which are not. You only have to look at the exclusions in the known cookie filter lists to see why network wide blocking via DNS is not a good idea.

---

## <a name="availablelists"></a> Which lists are available in the various online DNS services?

**Availability of the lists in the respective DNS services:** <a name="availablelists"></a>

| Service | Light | Nor<br>mal | Pro | Pro<br>++ | Ulti<br>mate | TIF | By<br>pass | Dyn<br>DNS | Hoster | TLDs | Anti<br>Piracy | Gam<br>bling | ... |
| :----- | :-----: | :-----: | :-----: | :-----: | :-----: | :-----: | :-----: | :-----: | :-----: | :-----: | :-----: | :-----: | :-----: |
| AdGuard<br>DNS         | :x:            | :green_circle: | :green_circle: | :green_circle: | :green_circle: | :green_circle: | :green_circle:   | :green_circle:   | :green_circle: | :green_circle: | :green_circle:   | :green_circle:   | :green_circle: |
| ControlD            | :green_circle: | :green_circle: | :green_circle: | :green_circle: | :green_circle: | :green_circle: | :yellow_square:  | :yellow_square:  | :notebook:            | :notebook:            | :yellow_square:  | :yellow_square:  | :x: |
| Rethink<br>DNS          | :green_circle: | :green_circle: | :green_circle: | :green_circle: | :green_circle: | :green_circle: | :green_circle: | :green_circle:   | :green_circle: | :x:            | :x:              | :x: | :x: |
| DNS<br>warden           | :green_circle: | :green_circle: | :green_circle: | :green_circle: | :green_circle: | :green_circle: | :x:              | :x:              | :x:            | :x:            | :x:              | :x:              | :x: |

:yellow_square: Are included in the ControlD native lists of the respective category.                        
:notebook: Available as [ControlD folder](https://github.com/hagezi/dns-blocklists/tree/main/controld).

---

## <a name="usedblocklists"></a> What blocklists do I use?

<img width="687" height="1192" alt="grafik" src="https://github.com/user-attachments/assets/9fddd4c8-d5a1-4692-8e7e-0753615c3f30" />
                
Used DNS: https://adguard-dns.io
