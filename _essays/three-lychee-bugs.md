---
title: "Three Lychee bugs right next to older fixes"
series: secagents
part: 6
written: "2026-12-26"
summary: "I ran a normal hunt on 22 December. None of these three was in the report."
---

Hi again! On 26 December three of my GitHub advisories got published, and those are my first ones. All of them are in Lychee, so I can finally write about real bugs and use a real name.

Lychee is a photo gallery that you host yourself. It has over four thousand stars on GitHub and people really are looking at it. In 2025 it published 2 security advisories, and in 2026 it was 46, mine included. One of my goals is to check if I can still find something real in code like that, so it was a pretty good target.

And I did find something, but look where. Each of my three bugs was sitting right next to one that somebody else had already reported.

| My report | What was already public | When |
|---|---|---|
| [Album cover shows a private photo](https://github.com/LycheeOrg/Lychee/security/advisories/GHSA-jq4c-594q-qq36) | [Cover skips the moderation of new photos](https://github.com/LycheeOrg/Lychee/security/advisories/GHSA-84j4-g4pp-qv3p) | September 2026 |
| [Locked album still gives out originals](https://github.com/LycheeOrg/Lychee/security/advisories/GHSA-mr6w-52xv-mjr9) | [ZIP download skips the album password](https://github.com/LycheeOrg/Lychee/security/advisories/GHSA-735c-2wqc-x29r) | June 2026 |
| [Script in a GPX track runs on the map](https://github.com/LycheeOrg/Lychee/security/advisories/GHSA-x8cg-r9cp-94fr) | [Script in an SVG uploaded as a track](https://github.com/LycheeOrg/Lychee/security/advisories/GHSA-xc46-cv6w-m8q8) | September 2026 |

## First the tool, then me

I ran a normal hunt on 22 December. It took 23 minutes and went through the best 130 leads out of about a thousand. None of these three was in the report.

But with one of them it was really close. The tool sent the model to the code that takes GPX tracks and asked about the file name. The model said it's safe, and it also wrote that the upload is validated and that the map escapes the name. And for the file name that's true! But Lychee had two maps at that time, the new one and the old one, and the model looked only at the new one. The old one was the default. And that validation is exactly what my bug goes around.

So I went through the albums, the uploads and the map again by hand, the same evening, and that's where all three came from. Then I reproduced each of them live in my lab and sent the reports.

## Cover from somebody else's album

Let's start with the simplest one. When you set a photo as an album cover, Lychee checked this:

```php
return
    Gate::check(AlbumPolicy::CAN_EDIT, [AbstractAlbum::class, $this->album]) &&
    Gate::check(PhotoPolicy::CAN_EDIT, [Photo::class, $this->photo]);
```

So can you edit the album, and can you edit the photo. Looks fine, right? But nobody checks if this photo is in this album at all.

So basically you share a private album with me and you let me edit it. I take one of your photos, set it as the cover of my own public album, and now every guest can see it. In my lab the guest was getting a 403, then I changed the cover, and the same request came back with a JPEG. It's a smaller version and not the original, but it's still your private photo.

This check was missing at least since version 6, so since October 2024. And in August 2026 it got worse, because 7.8.0 added a new endpoint for images, and that endpoint believes that if a photo is the cover, then it belongs to the album.

What helped me a lot here was reading the older advisory to the end. The maintainers wrote there that they left this endpoint like that on purpose, because more checks would make it slower. So in my report I put the other fix first, in the place where you set the cover. And that's how they fixed it, the next day.

## Password that works only in some places

In Lychee you can make an album public and put a password on it. The album also has settings for visitors, like if they can get full size photos, and those should count only after you type the password.

In June somebody reported that the ZIP download doesn't ask for that password, and it got fixed. But the check for full size photos is in a different place, and there it was still missing. And one photo can be in many albums. So if a photo was in an open album and also in a locked one, the locked one was giving away the original to people who never typed any password. I got it from the search and from the timeline, using an account that couldn't even open the locked album, and it was the same file byte for byte.

I wasn't the only one there. Another researcher [reported the upload part of the same thing](https://github.com/LycheeOrg/Lychee/security/advisories/GHSA-x44m-3x32-jj4w), and it got fixed four days before I sent mine. They even wrote that full size photos may leak too, but that they didn't confirm it. So there were two of us in the same function in the same week, and this is what I mean by an oversaturated market.

And I was wrong about half of my report. I also wrote that if somebody shares an album with you, but without the right to download, you can still download it as a ZIP. I tested it live and it worked. But it turned out that it's by design, because if the album is shared with you then you are already in, and the settings for visitors count for you as well. So testing live is not everything. You also need to know how it was supposed to work.

## GPX that is also JavaScript

This one is a bit like a CTF task.

In September somebody reported that instead of a GPX track you can upload an SVG with a script inside. So Lychee started to check if the track is really a GPX. But it didn't look into the XML comments, and you can write a file that is a valid GPX and valid JavaScript at the same time. So now I have my script on the gallery's own address, and the CSP is fine with it.

But something still needs to load it, and here comes the old map. When you click on a photo there, its title goes into the popup as raw HTML, at least since version 6. The new map got the escaping in September and the old one was left as it was. So the title of my photo loads my track, and the script runs as the person who clicked. I tested it with a normal user as the attacker and an admin as the victim, and it worked.

To be fair, the map is off by default, you need an account that can upload, and somebody has to click on that photo. So it's not like every Lychee out there was wide open.

## Effects

I filed all three as high and all three got published as medium. I didn't argue, because each of them really needs something to be in place first, like an album shared with edit rights, the same photo in two albums, or the map turned on.

And it went really fast. I sent the reports on the evening of 22 December, the cover got fixed on the 23rd, the password on the 24th, and version 8.0.0 was out that same evening. On Christmas Eve! Big thanks to the maintainers for that.

If you run Lychee, update to 8.0.0 and stay on the new interface, it's the default there.

## Human in the loop

So if I had to take one thing from it: when you see a fix, check where else the same rule should be. Somebody fixed the ZIP download and the full size photos were forgotten, and it was the same story with the two maps. It's not rocket science, but you need to know that this second place exists.

I tried to teach that to my tool. The first version worked a lot worse than I hoped, and the second one is better but still needs a lot of checking. More about it in [What still goes wrong]({{ '/what-still-goes-wrong/' | relative_url }}). The tool is good at reading code, but for now it needs me next to it, and as a pair we are doing better than I expected.

Back to the list: [Real findings]({{ '/real-findings/' | relative_url }})
