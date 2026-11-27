# [OhSINT](https://tryhackme.com/room/ohsint?utm_source=cio&utm_medium=email&utm_campaign=RecEngineTest2606xxML) - TryHackMe

 Platform: ![TryHackMe](https://img.shields.io/badge/TryHackMe-1abc9c?style=flat-square) | Perspective: Attacker | Phase: Reconnaissance

Image metadata analysis and open source intelligence (OSINT)


## Scenario

The room asks whether open source intelligence is enough to solve the challenge, and the only thing it hands over is one image, `WindowsXP.jpg`, also available on the AttackBox under `/Rooms/OhSINT`. The questions ask about the person behind the image: his avatar, the city he is in, the SSID of a wireless access point he connected to, his personal email and the site it appeared on, where he went on holiday, and his password.

## Starting with the image

The file opens in ImageMagick as the standard Windows XP wallpaper, so the picture itself had nothing to offer. The metadata was the useful part, which I read with exiftool:

```
exiftool WindowsXP.jpg
```

<img width="1568" height="664" alt="image" src="https://github.com/user-attachments/assets/c320f677-cbb6-4cea-8bb0-cf608e4691d5" />

The `Copyright` field read `OWoodflint`, which looks like a username. The file also carries GPS tags, but the copyright field was the lead I followed.

## Finding his accounts

Searching `OWoodflint` on google led to an X profile, a GitHub profile and a WordPress blog. The X profile picture is a cat, which answers the avatar question.


One of his posts says he can get free wifi from his house and includes a BSSID: `B4:5D:50:AA:86:41`. His other posts, replies, media and the six accounts he follows had nothing else useful.

<img width="766" height="771" alt="image" src="https://github.com/user-attachments/assets/55772f5c-421b-4629-8583-930e4bb6327b" />

## From BSSID to SSID and location

I had not come across a BSSID before this room. It is the hardware (MAC) address of a specific Wi-Fi access point, so it identifies one particular router or radio. That makes it searchable, and WiGLE is the tool for it.

WiGLE (Wireless Geographic Logging Engine) is a community-built database that maps wireless networks around the world, built from observations that users upload with GPS positions. It can be searched by location, SSID or BSSID.

I registered a free account, opened the advanced search, entered the BSSID in the Network Characteristics section and clicked Query. The result listed the SSID `UnileverWiFi`, and following the map link placed the access point in London.


## GitHub and the blog

His GitHub repository `people_finder` has a README that says he is from London, links his X handle, gives his email `OWoodflint@gmail.com`, and links his WordPress blog.

<img width="1568" height="769" alt="image" src="https://github.com/user-attachments/assets/34609045-23eb-47ea-a503-b2c0a1dc9fb1" />

The blog has a post dated 3rd March 2019 saying he is in New York right now, which answers the holiday question. A line of text under it, `pennYDr0pper.!` turned out to be the password.

<img width="1142" height="762" alt="image" src="https://github.com/user-attachments/assets/f17ec1c4-aacc-484d-b5d1-3dfe383259b9" />

## Answers

| Question | Answer | Found on |
|---|---|---|
| Avatar | Cat | X profile |
| City | London | GitHub README, WiGLE |
| SSID | UnileverWiFi | WiGLE |
| Personal email | OWoodflint@gmail.com | GitHub |
| Site the email was on | GitHub | |
| Holiday | New York | WordPress blog |
| Password | `pennYDr0pper.!` | WordPress blog |

## Why this worked

Everything came from things he published himself: a username in the image metadata, a BSSID in a post, contact details in a README and a password in a blog post. None of these is damaging alone, but each one led to the next, and because he used the same name on every platform, the accounts were easy to link.

## How this could have been avoided

- Strip metadata such as the copyright and GPS fields before sharing an image.
- Do not post a BSSID, since public databases like WiGLE can resolve it to a location.
- Keep a personal email and home town off public repositories.
- Never put a password in a public post, even a disguised one.

## What I learned

This was my first time using WiGLE, and I didn't know what a BSSID was before the room, so most of the learning was about what it is and why it can be traced. What surprised me is how quickly one small detail leads to the next and how it may eventually lead to exposing sensitive information without you realizing it. The copyright field in the image gave me a username, the username led to his X, GitHub, and blog accounts, and a single post on X gave me a hardware address that led to a location. Each piece looked harmless on its own, but once I had one, finding the next took very little effort.

## Q&A

**Q: What is OSINT, and why does it matter for security?**

A: OSINT is collecting information from publicly available sources. Attackers use it during reconnaissance to build a picture of a target for later social engineering, and defenders use the same techniques to see what an organisation or person is exposing.

**Q: What can a single image file reveal?**

A: If the metadata has not been stripped, it can include fields such as the author or copyright, GPS coordinates, timestamps and the software or device used. Here the copyright field gave a username that started the whole trail.

**Q: What is a BSSID, and why is posting one risky?**

A: It is the MAC address of a particular Wi-Fi access point. Databases such as WiGLE hold crowdsourced, geolocated observations of access points, so a BSSID can be looked up to find the network name and where it is.

**Q: How would you reduce this kind of exposure?**

A: Remove metadata before publishing images, avoid posting identifiers like BSSIDs, keep personal contact details off public profiles and repositories, and never share credentials in public.

**Q: How do you remove metadata from an image before sharing it?**

A: On Windows, right-click the file, open Properties, go to the Details tab, choose "Remove Properties and Personal Information" and create a copy with all possible properties removed. This may not clear everything, so check the copy afterwards. With exiftool, `exiftool -all= image.jpg` deletes all metadata and works best on JPEG files. For JPEGs, the exiftool FAQ suggests a variant that keeps the colour profile so the image looks the same: `exiftool -ext jpg -all= --icc_profile:all -tagsfromfile @ -colorspacetags DIR`. Running `exiftool image.jpg` again on the result confirms the GPS and copyright fields are gone.
