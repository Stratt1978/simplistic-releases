# Simplistic changelog

What changed in each version, newest first. Downloads are on the [releases page](https://github.com/Stratt1978/simplistic-releases/releases).

## 1.72 (January 1, 2027)

### New

- **Hold Down to reach the weather and news ticker.** Watching full screen, hold Down (or Up, when no scores are showing along the top). In the tabs, keep holding until the list ends. OK on the weather opens the radar; OK on a headline opens the new News page. A single press still changes channel.
- **News page.** The latest headlines from the news services you picked, each with a short summary. On a TV, scan the code with your phone to read the full story.
- **Weather that follows you** (phones and tablets). Turn on Follow this device and the weather location becomes the town you're in, checked while the app is open. Off to start with, and it uses only your approximate location.
- **Send this town to your TV.** One button on the phone sets the TV's weather location.
- **Earthquake notices.** Once a weather location is set, a small silent notice tells you about an earthquake you might have felt there. It comes some minutes after the shaking: news, not a warning. Turn it off in Settings > Sports and alerts.
- **Event names in the guide.** When a channel has no guide, its row shows the event from the channel's name with its start time, so you can see what's on PPV and event channels. It stays in sight while you scroll.

### Fixed

- **Weather radar on phones held upright:** it could flicker and never show the map. The map now stays put, and shows each piece as it arrives.

## 1.71 (January 1, 2027)

### New

- **A fuller Pregame page.** It now shows each team's chance to win, top players side by side, team stats, and where the game is and who shows it. NBA, NFL and NHL games also list each team's usual starters, with injured players marked. The top is in the teams' colors.
- **Catch up to live.** After a pause or rewind, this button under the seek bar (also in the channel menu) plays the channel at 1.25× until it's live again, so nothing is missed. Press it again to stop. Dolby and DTS sound is converted by Simplistic while it catches up, because it can't be sped up on its way to a soundbar.

## 1.70 (December 31, 2026)

### New

- **Rain notices.** Once a weather location is set, a small silent notice says when rain or snow is about half an hour away, going by the radar. OK opens the radar. It's an estimate, for the US mainland only. Turn it off in Settings > Sports and alerts.

### Changed

- **Weather radar is always in the menus,** and asks for your city or ZIP if none is set. It used to stay hidden until you had set one.

### Fixed

- **Weather radar on TV boxes with older Android** (the Nvidia Shield, for one): it said "The radar couldn't be loaded". Those boxes don't know the newer security certificate of the radar's server, so the app now brings it along.

## 1.69 (December 31, 2026)

### New

- **Weather radar.** A moving rain map of your area, full screen, showing the last 50 minutes, with any storm warning at the top. Open it from the weather in the score ticker, a storm alert, the player's menu, or Settings > Sports and alerts. Set your Weather location first. US mainland only, and it shows what has happened, not a forecast.
- **Pregame page.** Pick a game that hasn't started and choose Pregame: a countdown, its channels, each team's last five games, injuries and players to watch, with Remind me and Record. Soccer and baseball lineups and hockey's expected goalies show once they're known.
- **Skip intro at the right moment** in your playlist's series (Android, ExoPlayer engine). Let the intro play in two episodes of a show; from the next one on, Skip intro knows where it starts and ends. It works by comparing the sound, on your device.
- **Open by itself on a TV** (Settings > Startup and remote): when the TV starts up, when it wakes up, or both. Off to start with. Not on phones or computers.

### Fixed

- **4K HDR channels on TV boxes:** the app could freeze for several seconds while the TV switched to HDR. It now waits for the picture to come back.

## 1.68 (December 31, 2026)

### New

- **Take titles out of Continue watching.** Hold a poster in the Continue watching row and choose Remove from Continue watching: in Movies, Series, Silo, Emby and Jellyfin. Your place is kept (except on Jellyfin, which can only clear it), and watching the title again brings it back.
- **Take shows off "Your shows"** above the guide: hold a tile and choose Remove from Your shows. For a channel you usually watch, it's Don't suggest this channel.
- **Screensaver sections** (Settings > Startup and remote): turn the screensaver off in the sections you pick, such as Radio. It used to be called the idle screen.
- **Hold Back in the guide** for a little under a second, and the channel in the preview goes full screen by itself. A short press works as before.

### Fixed

- **Silo collections open again.** They showed an error instead of their titles.
- **Resume last channel goes back to where you picked it.** A channel picked in Favorites opens in Favorites again, not in its own category.

## 1.67 (December 30, 2026)

### New

- **A channel's shows beside the mini guide.** On a live channel, press Left and rest on a channel: its shows open next to the list. Press Right to go in. Up goes back through earlier shows and days, Down goes ahead (3 days each way), and holding either goes fast. Right again jumps to the next day and onto the row of days. OK plays a show that's on, plays an aired one from the start on channels with catch-up, or offers Remind me and Record for one still to come. On TVs, computers and wide screens; phones keep the calendar button.

### Fixed

- **Earlier days stay in the guide.** When a provider's guide only starts today, each update used to clear what came before. Aired shows are now kept for 3 days, and the provider is asked for a channel's earlier shows when you open them.

## 1.66 (December 30, 2026)

### New

- **Song and album cover for SiriusXM stations** in a TV playlist. They send no song names themselves, so xmplaylist.com is asked what the station you're on is playing. The Album covers switch in Radio, Sources turns it off.
- **The station's logo** from your playlist sits in the upper right corner over an album cover, and fills the radio screen when there's no cover to show.
- **Delete a playlist** (Settings > Playlists and guide): every playlist has its own Delete button. It asks first, and the others stay as they are.

### Fixed

- **Translated captions read as sentences.** Live captions and closed captions were translated in the pieces that fit on screen, so many languages came out word for word. Each sentence is now translated whole.

## 1.64 (December 30, 2026)

### New

- **Album covers in the radio:** when a station sends the song's name, its cover shows in the bar at the bottom, on the lock screen, and over the whole radio screen (on a TV, the whole cover with a soft blur of it behind). Only the song's name is looked up, in Apple's iTunes search. Radio, Sources turns it off.
- **Choose what the idle screen shows** (Settings > Startup and remote, on TVs and computers): the clock, date, weather, today's games, news headlines, the radio's song, and your own background photos, each on or off.
- **Russian:** choose it in Settings > Look > Language, next to English, Spanish, French, Portuguese and Arabic.

### Fixed

- **Settings and back:** opening Settings while watching a channel now brings you back to that channel, not to Home.
- **Always start on the same channel:** picked in Favorites, it now opens in Favorites, and channel up and down go through your favorites. If you picked your channel before this version, pick it once more.
- **Live captions and translation on Android 17:** they couldn't start there.
- **Captions come sooner:** the caption engines load while the channel is still starting, and translated live captions keep up while someone talks.
- **Turning on live captions or translation** switches to the ExoPlayer engine by itself, right away.

## 1.63 (December 29, 2026)

### New

- **Comics from Silo:** CBZ comics open in the book reader. A wide screen shows two pages side by side, and a picture drawn over two pages gets the screen to itself. **Panel by panel** (press OK or tap the middle) fills the screen with one panel at a time; pages without clear gaps between the panels show whole. **Right to left** is for manga, is remembered for the whole series, and comes on by itself when the comic's file asks for it.
- **Comic and manga series:** a page with every volume and chapter and how far you are in each. After the last page, go straight on to the next one.
- CBR comics that are really zip files inside open too. True RAR ones don't.
- **Read aloud:** EPUB books are read to you by your device's own voice (press OK or tap the middle, then **Read aloud**). The sentence being read is highlighted, the pages turn by themselves, and turning one yourself takes the voice along. Choose the voice and the speed. On a phone it goes on with the screen off. Only voices that work without the internet are used, so nothing of the book leaves the device.
- **Radio** (left menu): thousands of free stations from all over the world, by popularity, country or kind of music, with one search over everything. It also finds the radio channels in your TV playlists, and you can add your own stations and station lists (M3U, PLS). It stays on while you go round the app, shows the song when the station sends it, and has a sleep timer. On a phone it goes on with the screen off. The stations come from Radio Browser, a public list; Sources turns each place on or off.
- **Search in Silo ebooks and audiobooks:** a search box over the whole library on your server.
- **Home cameras in multi-view:** watch the front door beside the game. Works with cameras that have a link (RTSP), such as Reolink, Tapo, Amcrest, Hikvision and some Eufy ones. Ring cameras work through go2rtc, a free helper program on a computer at home. Cameras use none of your provider's connections, and their passwords are kept encrypted.
- **Network check** (Settings > Network check): measures your download and upload speed and how steady the connection is, asks your TV providers and media servers how fast they answer, and says in plain words what's slow. It can also play a channel for 8 seconds, without picture or sound, to see if it comes in without pauses. The speed test is Cloudflare's.
- **Captions and translation** in the channel menu (hold OK while watching): turn the channel's own captions on or off, turn on live captions, and pick the language to translate into. The same choice is in the movie menu, and in Silo's subtitle menu on phone and TV. Translating works on Android with the ExoPlayer engine.

### Fixed

- **Translated closed captions:** a channel's own captions often stayed in the original language while someone was talking. They're now translated as they come, a moment behind.
- **Windows and Linux:** the window no longer opens partly behind the taskbar on smaller screens, which hid the bottom of the page.

## 1.62 (December 29, 2026)

### New

- **PDF books from Silo:** they open in the book reader now, next to EPUB. Turn pages the same way; a wide screen shows two side by side. Zoom in with two fingers or the **Zoom in** button (press OK or tap the middle), then move over the page with the arrows or a finger. Read it in its own colors, on warm paper or dark. Your place, bookmarks and downloads work as with other books. On Windows and Linux you can also jump to the PDF's chapters; on Android the list shows its pages. PDFs that need a password don't open.

### Fixed

- **Bookmarks made on Silo's website** now open at the right spot in ebooks, not at the start.

## 1.61 (December 27, 2026)

Read your Silo ebooks, on the TV too, and put movies and episodes in multi-view.

### New

- **Ebooks from Silo:** a new **Ebooks** button on the Silo page, next to Audiobooks. Read on your phone, tablet, computer or TV, where two pages show side by side and Left and Right turn them. Choose the text size, the page color and the font, jump to a chapter, and add bookmarks. Your place is kept in Silo, so you can go on reading on another device. Download a book to read without internet. EPUB books open, and Kindle ones when your Silo server converts them; PDFs, comics and copy-protected books don't.
- **Movies and episodes in multi-view:** from your playlist's Movies and Series, and from Silo, Emby or Jellyfin, next to your channels. The picker has a tab for each, and every movie, show and episode page has an **Add to multi-view** button. A title starts where you left off and your place is kept, also on the server. When an episode ends, the next one follows in the same picture. With the remote: press OK on the picture with sound, then Left and Right skip and OK pauses. Silo, Emby and Jellyfin don't use a connection of your TV provider; movies and series from your playlist do. **Add to multi-view** opens it straight away and asks what to put beside it.
- **Posters behind the page**, in your playlist's Movies and Series and in Silo and Emby / Jellyfin. Move onto a movie or show with the remote (or the mouse) and its poster fills the background.
- **TMDB scores on Silo posters**, and on each title's page. Emby and Jellyfin posters show the server's own score with a star.
- **New opening:** gold dust spins into a ring and falls into the S, then the ring opens and you fly through it into the app. Any button or tap still skips it, and it can be turned off in Settings, Look. Slower devices keep the simple one.
- **Release dates in Silo and Emby / Jellyfin:** movies and shows now show the full date under their poster and on their page, not only the year, and each episode shows when it was first on. Titles you can request in Silo have it too. When a server only knows the year, you see the year.

### Fixed

- **TV guide with several playlists:** each playlist's guide now updates on its own. Before, only the open playlist's guide was updated, so when that service had expired, no guide was. Settings → Playlists and guide → TV guide → Update guide does them all and shows how each one went.
- **Settings, Provider account:** shows every playlist's account, not only the one that's open: when it ends, its status and the connections in use.
- **Menu while watching** (Left again in the channel list): now has everything the home page's menu has. Silo, Emby and your profile were missing, and Remote on phones.
- **Silo, Skip credits:** OK now presses the lit-up button instead of pausing. It starts the next episode, or closes the movie when nothing comes after the credits. Skip intro and Skip recap work the same way.
- **Multi-view:** no more bluish tint over the picture the remote is on, only its border. With one picture open, Back leaves multi-view at once.
- **Silo:** going from one title straight to the next could cut off the new one, because both used the same private link. Each has its own now.

### Security

- **Phone pages:** the QR sign-in page and the browser remote follow stricter rules about what they may load.

## 1.60 (December 27, 2026)

Manage family and friends' playlists from your own web page, and a channel's past and coming days with the remote.

### New

- **Manage other people's playlists:** look after the TVs and phones of family and friends from your own web page. On their device: Settings → Accounts and backup → Let someone manage this device shows a code. You type it on your page under Add a person, and they press Allow. After that you can add, change and remove their playlists, also when they're away. They see who changed what, and can stop it at any time.
- **Send a playlist to several devices at once:** fill in the server, user name and password once, tick who gets it, and send. A device that's off gets it when it's next opened.
- **Always start on the same channel:** Settings → Startup and remote. Switch it on, pick the channel, and it plays every time the app starts, whatever you watched last.
- **TV home screen (Android TV, Google TV):** a **New movies** row, latest releases first, and a **Favorite series** row, both from your Silo, Emby or Jellyfin server. They take the place of the favorite channels row. Pick a title to open its page. Favorites are the ones you've marked in Silo, Emby or Jellyfin. Fire TV can't show these rows.

### Fixed

- **A channel's other days, with a remote:** in the channel list (Left while watching), Right on a channel now opens its shows from 3 days back to 3 days ahead. It used to close the list instead. Left and Right change the day; OK plays a show that has aired from catch-up, or offers Remind me and Record for one still to come.
- **Crash in the background:** on Android, the app could stop when the system woke it for a background job while it was closed.

## 1.59 (December 27, 2026)

Pick your VPN from a list, and manage your playlists from any web browser.

### New

- **Playlists from the web:** add, change, remove and reorder the playlists on your TVs and phones from a web page, hide categories, choose favorites, and refresh the channels and guide. Changes show up on the TV right away, with a small message. Your playlists are locked with your password before they're sent, so the site can't read them. Create an account in Settings → Accounts and backup → Playlists from the web.
- **Choose your VPN:** pick TorGuard, Private Internet Access, Surfshark, IPVanish or Mullvad from a list, sign in with the account you have there (for Mullvad, just your account number), and choose a country. No more looking for files. VPN Gate is in the list too: it's free and needs no account, but it's run by volunteers. It's in Settings → VPN.
- **Connect the VPN when Simplistic opens:** a new switch in Settings → VPN, off until you turn it on. Channels and everything else that uses the VPN wait until it's connected, so nothing goes out without it.
- **VPN in the left menu:** a shield below Sports that opens the VPN page and shows how it's going: green when connected, an amber dot while connecting, red when it stopped. You can hide it in Settings → Look → Left menu.
- **NewsNation headlines** in the weather and news ticker. Turn them on in Settings → Sports and alerts → News headlines.

### Removed

- **Even out the volume** is gone. Channels play as loud as your provider sends them. Night mode is still there if you want loud moments held back.

### Fixed

- **VPN files that didn't connect:** OpenVPN files with only a user name and password, and no certificate of your own, stopped with an error. Most VPN services make theirs that way. Files you already added work now too.

## 1.58 (December 26, 2026)

A VPN inside the app, with a choice of what uses it.

### New

- **VPN:** connect to the VPN service you already have, right inside Simplistic. It takes OpenVPN UDP (.ovpn) and WireGuard (.conf) files from your service's website, on phones, TVs, Windows and Linux. Add a file on the device, or scan a code and send it from your phone. It connects only when you press Connect. If it drops, everything that uses it waits and carries on when it's back. It's in Settings → VPN.
- **Split tunneling:** live channels always use the VPN while it's on. For everything else you choose: movies and series from each playlist, Silo, Emby and Jellyfin, downloads, the TV guide, scores and weather, and websites you list. On Android you can also let other apps use the VPN.
- **Hide all in Hide and reorder:** hide every category in one press, then turn on just the ones you watch. It's under Settings → Playlists and guide.

### Better

- **Other days in the TV guide:** moving left into yesterday or right into tomorrow with the remote goes show by show, instead of jumping to the channel name or skipping whole days.

## 1.57 (December 25, 2026)

Cast to any TV, severe weather alerts, a remote for iPhones, and four more languages.

### New

- **Cast to any TV:** send a channel, movie or episode from your phone or tablet to a Chromecast or a TV with Google Cast built in. The TV doesn't need Simplistic. Pause, skip and change the volume from the bar at the bottom of the phone. The phone passes the picture on unchanged, so keep it on and on Wi-Fi. If the TV can't play a format, it says so.
- **Severe weather alerts:** tornado, flash flood, severe thunderstorm and other dangerous warnings for your area pop up in red over whatever is on, with a chime, even with the ticker off. Press OK for the full text. Set your place in Settings → Sports and alerts → Weather location, and use Try it to see and hear a test. US places only, and only while Simplistic is open, so keep your phone's emergency alerts on too.
- **Remote for iPhones and guests:** scan a code on the TV and a remote opens in the phone's browser, with nothing to install. The TV asks first: Just today, or Always. It's in Settings → Startup and remote.
- **Spanish, French, Portuguese and Arabic:** choose in Settings → Look → Language. Arabic runs right to left. Silo's own screens and text from your provider stay as they are.

### Better

- **4K movies pause less:** movies keep more ready ahead of time, on Android boxes that have the memory for it and on Windows and Linux.
- **Left in the TV guide:** from a show that's on now, Left goes to the channel name and then to the categories, instead of back through every earlier show. Hold Left for earlier shows and yesterday. The Back button now reaches the categories even when that playlist is folded up or the category is hidden.
- **Smaller pop-ups:** reminders and alerts now sit in the upper right corner instead of covering the picture.
- **Rows on the TV's home screen:** if the TV is hiding your favorites row, Simplistic asks once whether to show it.
## 1.56 (December 22, 2026)

"Hey Google, play …", easier to see, and your provider's colours.

### New

- **"Hey Google, play ESPN on Simplistic":** on Android phones and TVs, Google Assistant plays the best working version of the channel straight away. "Play the Lakers game on Simplistic" plays a working channel showing the game.
- **High contrast and Bigger highlight:** two new switches in Settings → Look. High contrast gives white text on black with solid panels and stronger colours. Bigger highlight draws a thicker outline round whatever the remote is on.
- **Your provider's colours:** if you signed in with your provider's link and they picked a colour on their panel, Simplistic uses it while their playlist is open, with their logo at the top of the menu. Turn it off in Settings → Look → Use my provider's colours.
- **Notices for one service:** providers with more than one service can send a notice to the customers of just one of them.

### Better

- **Screen readers:** buttons that show only a picture now say what they do in TalkBack, including the menu on narrow screens.

## 1.55 (December 22, 2026)

Suggestions for what you watch, catch up on a game, and notices from your provider.

### New

- **Suggestions above the guide:** a row at the top of Live TV and Favorites with the channels you usually watch at this time and day ("You usually watch"), and the next airings of series you follow, record or have reminders for ("Your shows tonight"). Choose one to play it, or Remind me / Record for one still to come. Learned on the device only, never uploaded. Turn it off or clear it in Settings → Look.
- **Catch me up:** join a game more than 10 minutes in and a small note offers to catch you up. You get the score and the key plays so far; jump back to any of them, or play them all (20 seconds each), then go back to live. Also in the channel menu and on the phone's player buttons. Jumps reach as far back as the channel can rewind; a ±10 s nudge moves them if they land early or late. Turn the note off in Settings → Sports.
- **Notices from your provider:** if you signed in with your provider's link, they can post a notice when something is down ("Sports channels down, fixing now"). It shows once as a pop-up, and a channel it covers that won't play says "Known problem". You'll see when it's fixed. Simplistic checks every 15 minutes, and right away when a channel fails. Notices are signed by the provider panel, so they can't be faked.

### Better

- **Swipe away "Carry on here":** on a phone, swipe the "Playing on …" card sideways to put it away. It comes back only when that screen plays something else.

## 1.54 (December 22, 2026)

Sign in with a link from your provider.

### New

- **Provider sign-in links:** providers can now send a link or QR code instead of a server address. Opening it on a phone or tablet opens Simplistic's sign-in with the provider's name and logo and their server already filled in, so you only type your username and password. On a TV, paste the link into the Server box (on the TV, or on the phone page from the TV's sign-in code). Simplistic only accepts genuine links: a link that has been changed is ignored. "Not this provider? Use another server" is there if you need it.
## 1.53 (December 21, 2026)

Older Fire Sticks, other days in the guide, and a smaller download.

### New

- **Older Fire TV Sticks:** Simplistic now installs on Android 7.1 (Fire OS 6), such as the Fire TV Stick 2nd generation, the Basic Edition and many first 4K sticks. Before, they said "There was a problem parsing the package". On those boxes picture-in-picture, the TV home-screen rows and evening out VLC's sound aren't available (their Android doesn't have them).
- **Other days in the TV guide:** the guide now holds the next 3 days as well as the last 3. With a remote, keep pressing Right past midnight to go on to tomorrow, or Left past the start of the day to go back. On a phone, swipe on past the end of the day, or tap the arrows beside "Today". Set reminders and recordings days ahead.
- **A channel's days in the channel list:** while watching, press Left for the channel list, then Right on a channel (on a phone, its calendar button): its shows from 3 days back to 3 days ahead. OK plays what's on, plays an aired show from catch-up, or offers Remind me and Record for one still to come.
- **Translated subtitles in Silo:** a movie's or show's text subtitles in the Silo tab come in your caption language too (Settings, Playback, Translate captions).

### Better

- **Smaller download:** the caption translator isn't inside the app any more. It downloads once, the first time you pick a caption language (about 12-16 MB). The phone file is about 30 MB smaller.
- **Old guide files are cleared away:** guides of removed playlists and guide downloads that were cut short no longer stay on the device.

### Fixed

- Show times in the guide showed odd characters ("â€“") instead of a dash.
## 1.52 (December 20, 2026)

All your playlists down the left, favourites from every service, and recordings that keep going.

### New

- **Playlists on the left:** with more than one playlist, Live TV, Movies and Series list them all down the left, each with its categories underneath. OK (or a tap) on a playlist's name folds or opens it, and Simplistic remembers how you left each one. Down past the last one goes back to the top, and Up past the top goes to the bottom. On Live TV the playlist switch at the top isn't needed any more.
- **Settings, Playlists and guide, Playlists on the left:** change their order, hide one from the left (it still opens from the playlist screen), and Reset order.
- **Move a category to another provider:** hold OK (or a long touch) on a Live TV category and pick Move to, or use the Move to button in Settings, Hide and reorder. It then shows under that provider only, and you can put it anywhere in that provider's list with the arrows. Its channels still play from their own service. Move it back the same way.
- **Favourites from every service:** ★ Favorites (the Favorites tab and the category in Live TV) shows the channels you've starred in all your playlists, each with a small tag naming its service. CH + / CH − in the player go through all of them, switching service when needed.
- **Pick record times:** on a channel with no guide, Record asks from what time to what time (1:00 PM to 3:00 PM, say). A later start is scheduled; a start that's now or past records right away. The Record menu has Pick times too.
- **Messages from your provider:** when your provider sets a message in their panel, it shows once as a pop-up. OK closes it for good; it only shows again if they change it.
- **Sports:** holding Back on a game in the preview plays it full screen, as in the TV guide.

### Better

- **Recordings keep going when a stream stalls:** Simplistic keeps reconnecting until the show's end time instead of giving up after a few tries. For a game, if the channel stays down for a minute, the recording carries on from another channel showing the same game.

## 1.51 (December 20, 2026)

Recordings go straight onto your network share.

### New

- **No more "here or at home?"** when a device saves to a network share: Record puts it straight onto the share when it can reach it, so the PC with the share only needs to be on (Simplistic doesn't have to be open there). Away from home, where the share can't be reached, your device at home records it instead, as before.
## 1.50 (December 20, 2026)

Recording to a network share works now.

### Fixed

- **Network share said "file is a directory"** when you picked the share, so recordings couldn't go there. Downloads to a share failed the same way. Both work now, and recordings no longer leave an empty "x" folder on the share.

Tell us how recording to a share goes on your TV box.
## 1.49 (December 19, 2026)

Multi-view without the empty box, remote buttons in multi-view, and network share fixes.

### New

- **Multi-view menu:** the empty "Add channel" box is gone. Hold OK (or Menu, or a long touch) on a picture to add a channel, pick the layout (one big + small, or a grid), or close one or all. Opening an empty multi-view goes straight to picking a channel.
- **Remote buttons in multi-view:** CH + / CH − change the channel in the picture with the sound, from the TV remote or your phone's Remote. Buttons you've set in Settings, Remote buttons (previous channel, play / pause and the rest) work there too.

### Fixed

- **Holding Up onto the score ticker** did nothing when it showed only weather and news. Now the highlight lands on them.
- **Picking a network share's folder on a TV** threw the highlight back up to the user name box, and could fail with "Timeout expired". The folder is checked on a fresh connection now, and any problem shows right under it.

The network share fix and the multi-view remote buttons haven't been tried on a TV box yet, so tell us how they go.
## 1.48 (December 19, 2026)

Spoiler-free scores, your phone's guide changes the TV's channel, a weather and news ticker, and translated captions.

### New

- **Spoiler-free:** games you're recording, or recorded and haven't watched to the end, show no score anywhere: the ticker, the scores panel, Sports, game stats, guide titles and alerts. You still see the teams and the clock. Show or hide one game by hand on its page in the scores panel. On by default; Settings, Sports.
- **Your phone's guide changes the TV:** on the phone, Remote, Guide opens the guide, and tapping a channel switches the TV to it straight away. Or tap the TV button at the top of Live TV to do the same from the usual guide.
- **Weather and news ticker:** the weather where you live (type a city or ZIP), weather warnings (US) and headlines from BBC, NPR, ABC, CBS, NBC, Fox, CNN, CBC or Al Jazeera, along the bottom of every tab and over the video. Keep it on all the time, or put it in the score ticker so there's one bar at the top. Off until you turn it on in Settings, Sports.
- **Translate captions:** live captions and a channel's or movie's own subtitles in the language you pick, translated on the device. Settings, Playback.
- **Multi-view from more than one playlist:** pick channels from any of your playlists. Hold OK on a picture to close it or close them all.
- **Bigger scores panel** with each channel's picture size (4K, 1080p, 720p, SD).
- **Guide info follows the highlight:** moving up and down the guide shows that channel's show, not just the one playing.
- **Even out volume is on for everyone:** channels play at about the same loudness. Dolby sound is left alone.

### Fixed

- **No seek bar on some channels** (often on Fire Stick): channels the provider sends in short pieces now keep a pause-and-rewind buffer too.
- **Jittery tickers:** they slide smoothly now. On TV boxes too slow to move two bars, the weather and news join the score ticker at the top.
- **Open network shares** no longer need a user name and password: leave them blank.

Translated captions and the phone's guide haven't been tried on every kind of TV box yet, so tell us how they go.

## 1.47 (December 18, 2026)

Record at home from anywhere, recordings on a network share, steadier captions and text sizes that work on TV boxes.

### New

- **Record at home while you're away:** pick a device at home (a TV box or a Windows PC left on) in Settings, Recordings, Record at home. Record buttons then ask "On this device" or "At home". A note says when home has it, when it starts and when it's done, and what you sent is under At home in Recordings, with Cancel. It goes through a free relay (ntfy.sh), locked with a key only your phone and home device have.
- **Recordings and downloads on a network share:** Settings, Recordings, Save to, Network share. Find your NAS or PC, or type its address, and sign in (kept encrypted). Files go straight to the share, and every device with Simplistic lists and plays them.
- **Windows stays awake while recording:** the screen can still turn off, but the PC doesn't fall asleep in the middle of a show.

### Fixed

- **Live captions:** the top line sometimes froze. Captions now roll up, two lines at a time.
- **Some channels recorded only a few kilobytes:** providers that send a channel in short pieces (HLS) gave a file with no picture. Simplistic now fetches each piece and saves them in order.
- **Text size on TV boxes** (onn, Fire TV and others) hardly changed anything. Each size now changes all the text by the full amount, and on TVs the sizes are further apart.
- A recording that should start straight away while Simplistic is in the background now starts a few seconds later instead of failing.

The text size fix hasn't been tried on an onn or Fire TV yet, and the network share hasn't been tried against a real NAS, so tell us how they go.

## 1.46 (December 18, 2026)

Live captions on TV boxes, your own left menu, and a switch to turn recording off.

### New

- **Left menu, your way:** Settings, Look, Left menu. Tick what the menu shows and move items up or down with the arrows. Settings is always there, and As designed puts it all back. The menu in the player follows the same choices.
- **Turn recording off:** the new switch at the top of Settings, Recordings. Off, the Record buttons and Recordings in the menu go, and scheduled recordings don't run. Saved recordings stay, and pause and rewind on live TV still work.

### Fixed

- **Live captions on TV boxes** (onn, Fire TV and others) showed no words on channels with Dolby sound, because that sound went straight to the TV without passing through Simplistic. While captions are on, the sound is now converted by Simplistic so captions can hear it. Turning captions on during a channel restarts it once.

The captions fix hasn't been tried on an onn or Fire TV yet, so tell us how it goes.

## 1.45 (December 17, 2026)

Type answers to messages, carry on watching on another TV, the doorbell on your TV, time limits for children, close-game alerts, an idle screen and live captions.

### New

- **Type an answer to a message:** next to OK, Coming and 5 minutes there is now Type. It opens the keyboard while the show keeps playing, and the whole answer goes back to the phone.
- **Close-game alerts:** a notice over whatever is on when a game is close near the end, with Watch to switch to it on its best working channel. Starts with your own teams only; change it in Settings, Sports and alerts.
- **Follow me:** open Simplistic on another TV and it offers to carry on from the same spot, and the first TV stops. Settings, Startup and remote.
- **Time limits for children:** set minutes a day on a child's profile. A warning comes 5 minutes before the end, then a Time's up screen. The grown-ups' PIN or a paired phone adds 15 minutes.
- **Doorbell on the TV:** when someone rings, your phone passes the doorbell app's alert to the screens you pick, with a short chime, while the show keeps playing. Works with Ring, Google Nest, Reolink, Eufy and others. It's an alert, not live video. Settings, Doorbell on the phone.
- **Idle screen:** on TVs and computers, after 5 minutes with nothing playing and nothing pressed, the time and the day's games with live scores. Any button closes it.
- **Live captions (Android):** writes what's being said on channels with no captions of their own. English only, with the ExoPlayer engine. Off to start with; the first time it downloads about 65 MB. Settings, Playback, or the player's menu.

Messages, Follow me and the doorbell need Simplistic 1.45 on both devices, on the same home network. Typed answers have been tried between a phone and a tablet. The other new features have only been checked with made-up data so far, not yet on real TVs, real games or a real doorbell, so tell us how it goes.

## 1.44 (December 17, 2026)

Send a message from your phone to a TV, tablet or computer in the house, and get an answer back.

### New

- **Send a message to a screen:** in the phone's Remote screen, tap Send a message, type it, and choose one screen or all of them. It shows at the top for 15 seconds while the show keeps playing.
- **Quick answers:** the viewer picks OK, Coming or 5 minutes with the remote, a tap or a click. The answer comes back to your phone, even after you close the message window.
- **Tablets can be added in Remote** like a TV, for messages, Send to TV and remote buttons. A tablet only answers while Simplistic is on its screen. On Android 17, open Settings, Startup on the tablet first and tap Allow if it says phones can't reach it.
- **Neon cyan everywhere:** installs from before 1.42 that still have the old gold look change to neon cyan, once. A different color you picked stays, and so does a background you made yourself. To go back, choose Gold in Settings, Look, Theme.

Simplistic has to be open on the screen you're sending to, on the same home network, and both devices need 1.44. Sending between a phone and a tablet has been tried for real; TVs and the Windows app have not yet, so tell us how it goes.

## 1.43 (December 17, 2026)

A small fix for updating on Windows. New in 1.42: up to 9 channels at once and M3U sign-in.

### Fixed

- **Updating on Windows** left a command window open after the new version was installed. It now closes by itself, including one left by the version you're updating from.

Nothing else has changed since 1.42, so on other devices this update can wait.

## 1.42 (December 17, 2026)

Watch up to 9 channels at once, sign in with an M3U playlist, and a new starting look in neon cyan.

### New

- **Multi-view with up to 9 channels** (it was 4): one big picture and the rest small. Choose a small one and it trades places with the big one, sound included. The even grid is still there, behind the button at the top. Nine channels need a provider plan that allows nine connections, a fast connection and a strong device.
- **Sign in with an M3U playlist:** the first screen now asks how you want to sign in, with an Xtream Codes login or an M3U playlist. Paste a link or choose a file; on a TV or computer you can scan a code and type the link on your phone.
- **M3U links with your login in them** become a full login, so the guide, movies, series and catch-up work. Other lists are sorted into Live TV, Movies and Series, and use the list's own TV guide or one you add.
- **Neon cyan** is the starting look for new installs. If you already have Simplistic, your colors stay as they are, and Gold is still in Settings, Look, Theme.

### Better

- **Slimmer seek bar** on TVs, phones and tablets, in live TV and in movies and shows.
- **Smaller recent-channel tiles** on TVs, so they cover less of the picture.
- **Newer video player:** ExoPlayer 1.11.1, along with updates to other parts Simplistic is built from.

### Fixed

- **Silo, Emby and Jellyfin pages** cut off the top of the wide picture. The whole picture now shows, below the clock.

### Good to know

- A plain M3U list has no catch-up or account details. Its HLS channels (links ending in .m3u8) play, but can't be recorded or rewound.
- To copy an M3U playlist to another device, both need 1.42.

## 1.41 (December 16, 2026)

Record to an external drive, set a TV background from your phone, and Simplistic opens again after an update on a TV.

### New

- **Record to an external drive:** choose a USB drive, SD card or, on a computer, any folder in Settings, Recordings, Save to. New recordings and downloads go there first, with a storage limit of their own.
- **Never miss a show:** if the drive isn't there, fills up or is pulled out, the recording carries on in the device's own storage. Recordings cut off by the app closing also carry on when it opens again.
- **Add a background picture from your phone:** on a TV, scan a QR code, choose a photo, and it appears on the TV.

### Fixed

- **Adding a background picture** closed the app on TVs that have no photo picker.
- **After an update on a TV,** Simplistic closed and never came back. It now opens again by itself if you allow "Display over other apps", or the installer shows an Open button. This starts with the update after this one.
- **Recordings** stop before they fill up the device.

## 1.40 (December 16, 2026)

Evens out the volume, keeps your phone and TV in sync, opens faster on Windows, and closes security gaps.

### New

- **Even out the volume:** brings loud commercials and quiet voices closer together, on live TV, movies and shows. Off to start with; turn it on in Settings, Playback.
- **Night mode:** holds back explosions and loud music and lifts quiet voices. It's in the player's options menu too, and can go on a remote button.
- **Keep in sync:** your phone can keep favorites, watch progress, recent channels, teams, game alerts and hidden or reordered lists the same on your TV or computer. Turn it on in the phone's Remote screen. It works over your home Wi-Fi only, nothing is stored online, and both devices need 1.40.
- **TV home screen:** on Android TV and Google TV, what you're partway through and your favorite channels can show on the TV's own home screen. Fire TV doesn't have these rows.
- **Ask about your team:** in Search, say or type "when do the Leafs play next" or "NFL standings", as well as asking for a score.

### Better

- **Windows opens faster:** about a third less time from double-click to window on our test laptop. The download is a little bigger because of it.
- **Android and Linux:** less work at start-up, and quicker matching of channel names in voice search.
- **Security:** sign-ins for media servers stay with your own server, other apps on a TV can't read your channel names, update files and links are checked more strictly, and broken messages or backups can't harm the app.
- **Profiles with a PIN** only sync with a profile that has the same name and the same PIN.

## 1.39 (December 16, 2026)

Send a game to your TV from the phone, ask for any score, and fixes for Silo, Send to TV and the mini guide.

### New

- **Send a game to the TV:** on a phone or tablet, tap a game in Sports or on the score ticker. Each channel now has a Send to TV icon at the end.
- **Ask for a score:** in Search, say or type something like "what's the score of the Leafs game", "Leafs score" or "did the Bills win". The score and stats open on the right. It covers today's and yesterday's games.

### Fixed

- **Silo:** Start over now starts from the beginning instead of where you left off.
- **Send to TV:** the code box and keyboard no longer disappear while you type the TV's code.
- **Mini guide:** with the score ticker on, holding Up now stops on the category button instead of jumping past it to the scores.

## 1.38 (December 15, 2026)

One Android app for phones and TVs, actor pages, better Blu-ray movies, phone sign-in and ready-made themes.

### New

- **One Android file:** `-android.apk` works on phones, tablets, Android TV and Fire TV, and picks the right screens by itself. If a box opens with the wrong ones, change it in Settings, Startup and remote, Layout. The separate files are still here too.
- **Actor and director pages:** choose someone from a movie or series page to read about them and see what else they're in. You can also search by name.
- **Sign in with your phone:** when you add a playlist on a TV or computer, scan the code on the screen and type your login on your phone instead of with the remote. Your phone must be on the same Wi-Fi.
- **Ready-made themes:** eight looks, one press each, in Settings, Look, Theme.
- **Opening animation:** the two halves of the S lock together when the app starts. Any button or tap skips it, and you can turn it off in Settings, Look.

### Better movies

- **4K Blu-ray Dolby Vision:** on Android devices that can't play this type, you now get the HDR10 picture instead of a black screen.
- **Bigger head start:** movies load more before they begin and keep more ready, for fewer pauses.
- **Clearer sound and subtitle lists** on Android, such as "English · TrueHD 7.1" or "English · Forced".
- **Silo:** Simplistic now only plays the original file, never a converted one.

### Fixed

- Updating no longer freezes the app on slow TV sticks while the file is handed over, and Android's install permission is asked for before the download.
- The phone sign-in page used for media servers no longer sends your typed details back to the phone after a failed sign-in.
- The remote's highlight no longer disappears after you change colours.

There was no public 1.37. Its changes came out in this version.

## 1.36 (December 15, 2026)

A tidier Settings screen, and you can copy settings between your phone and TV.

### New

- **Settings:** now a short menu of 8 sections with one-line settings, so things are quicker to find. Nothing was removed.
- **Copy settings between devices:** from the phone's Remote screen (or Settings, Accounts and backup), send your setup to a paired TV or laptop, or bring its settings to your phone. Tick what you want: favourites, theme, playback and recordings, sports and alerts, startup and remote buttons, hidden and reordered lists. Both devices need 1.36.
- Playlist logins are never sent from a TV to a phone. Sound, frame rate and storage settings stay with each device.
- **TV guide:** the small video now has a clear frame when your remote is on it.

### Fixed

- Copying your theme to a TV now includes transparency and background colour strength.

## 1.35 (December 15, 2026)

Channel and category lists now go round: past the last one comes the first.

### New

- **Remote:** press Up on the first channel to jump to the last, or Down on the last to jump to the first. Holding Down stops at the bottom. Hold Up at the top to reach the buttons above the list.
- **Phones:** lists stop at the top and bottom, and your next swipe goes round.
- It works in the TV guide, categories, the Live TV list, the channel list in the player, Movies and Series.
- **Frames per second:** the info line in the player now shows how many fps the stream is running.

## 1.34 (December 14, 2026)

Fixes Windows crashing on start, and updates failing on some TV boxes.

### Fixed

- **Windows:** Simplistic could close by itself a few seconds after starting, on computers with certain sound devices. It now uses a different way to play sound through the same speakers. If 1.33 closes by itself on your computer, install a newer version by hand, because 1.33 can't update itself there.
- **TV boxes (Shield and others):** Update could fail with "Cannot automatically move com.simplistic.player … to internal storage" when Simplistic was on a USB drive or card used as extra storage. Updates now stay wherever the app is. This takes effect from the update after this one; if the message shows now, move Simplistic to internal storage in the device's settings (Apps → Simplistic → Storage) and press Update again.

## 1.33 (December 14, 2026)

Voice sync, better soundbar sound, and fixes for VLC and TV backups.

### New

- **Voice sync:** if voices come before or after the lips, open Player options → Adjust voice sync. A thin bar at the bottom lets you move the sound earlier or later in 50 ms steps while you watch. It's remembered for each channel (and each movie). The starting value is in Settings → Playback → Voice sync.
- **Soundbar sound (phone and TV):** Settings → Playback → Soundbar sound. Auto sends surround sound straight to a soundbar or receiver, and switches a channel to converted sound by itself if the soundbar can't play it. Always convert is for soundbars that stay silent.
- **More channels have sound:** Simplistic now plays AC-3, E-AC-3 and DTS sound itself, so channels that showed "no audio track" on some devices now play.

### Fixed

- Switching a channel to VLC could get stuck on a black screen and keep restarting.
- On TV boxes, Backup & restore said "You don't have an app for this". Backups now go in the Downloads folder there, and Restore lists them.
- "Channel stopped, no backup to offer" no longer shows when you come back to the app, or for a short hiccup on a channel with no game (only if it's still stopped after 20 seconds).
- Channels no longer restart by themselves while the phone's screen is off.

## 1.32 (December 14, 2026)

Check for updates any time from Settings.

### New

- **Check for updates:** at the bottom of Settings, under the version. It tells you if you're up to date, or lets you update straight away.

## 1.31 (December 14, 2026)

Sports preview, backup channels, expired-account screen and in-app updates.

### New

- **Update button:** from now on, new versions show a banner on the home screen. Choose Update to install, or Later.
- **Sports preview:** the Sports tab has a live preview. Choosing a game opens its channels on the right while the preview keeps playing.
- **Backup channels:** if a game's channel stops for 6 seconds, you get a list of that game's other channels (720p and up, best first) to pick from. You can change this in Settings → Sports.
- **Expired account:** if your provider account has run out, every channel, movie and episode says so, with the date it ended.
- Channels in the scores panel now say "Later" when the game hasn't started yet.

### Fixed

- Game stats close with one press of Back.
- The score ticker shows all of the day's games.

## 1.30 and earlier

These came out before the releases page, and no full notes were kept. Two highlights:

- **1.30:** the live scores panel, which slides in from the right while your channel keeps playing.
- **1.29:** choose what the remote's buttons do when pressed or held, in Settings.
