Importing the Assets
====================

## General ##
* use [libdvdread](http://www.dtek.chalmers.se/groups/dvd/downloads.shtml)
* follow PGC structures to access the MPEG program streams
* convert to H.264 video and AAC/AC3 audio in an M4V container
* use [Handbrake](http://handbrake.fr/) for encoding
* use [Subler](https://bitbucket.org/galad87/subler) for muxing and metadata manipulation
* merge into one feature if the movie is split across two DVDs

## Video ##
* H.264 High Profile Level 4.1 using Handbrake
* CFR 23 and the [slow speed preset](http://git.videolan.org/?p=x264.git;a=blob;f=common/common.c;hb=HEAD)
* video frame should be maximally cropped, do not encode any black borders (done by Handbrake)
* make sure x264 embeds a VUI header stating the correct color space (auto detect PAL vs. NTSC DVDs)
* always enable Handbrake's [decomb](https://trac.handbrake.fr/wiki/Decomb) deinterlacer
* stills should be converted to JPEG instead of M4V
* multiangle and stories (multiple cuts of one film stored on DVD by reusing VOBUS from multiple PGCs) must be handled in multiple files
* in mixed-angle videos, video 1 is always there, but all other angles only sporadically
* one main file for the common case, mix in auxiliary files as needed
* patch together at playback time using iTunes' playlist feature (set startChapterIndex, stopChapterIndex, startTimeOffset, stopTimeOffset attributes in playback metadata)
* user has no control for changing the angle, make sure the menu allows access to everything

## Audio ##
* AAC-128 using Handbrake
* Handbrake uses the CoreAudio engine on the Mac for better quality
* include 5.1-AC3-streams for selected languages
* only one AAC track for menu videos, either standalone (still menus) or as part of the menu video (animated menus)
* ignore DTS tracks entirely, they are rare and big and not supported by iTunes or iOS
* display a message overlay if a missing audio track is selected in the DVD audio menu

## Subtitles ##
* some subtitles are mandatory, e.g. the elvish dialogs in Lord of the Rings
* some subtitles are non-textual, e.g. the animated commentary silhouettes on the Ghostbusters DVD
* DVD menus are also implemented with subtitle layers
* the standard iTunes-way to do subtitles is as a text track
* [Subler](https://bitbucket.org/galad87/subler) employs [Terreract](https://github.com/tesseract-ocr) for OCR
* superfluous subtitles for letterboxed or pan/scan display can be dropped, we only use widescreen mode
* use PNGs for animated subtitles and other non-textual subtitles
* rare non-textual overlays done with subtitles could also be burned into the picture (clever heuristics needed)

## Chapters ##
* insert chapters for PGs
* add a chapter picture track with Subler

Playback Logic
==============

## General ##
* implement a generic DVD virtual machine in JavaScript
* convert the command structure of the specifc DVD to JavaScript objects plugging into the generic VM
* semi-broken DVDs might need manual tweaking of the resulting JavaScript code (patches)
* translate VTS to feature movies and VTSM/VMGM to menus with HTML5-video
* ignore the VTS/TT/PTT superstructure completely and resolve all jumps through those at compile-time
* eliminate jump-pad PGCs with no content
* I would like to ignore prohibition flags wherever possible
* I also want to enable the user to drop copyright warnings and other stuff preceding the main menu and following the main feature (heuristic with manual override)
* iTunes' JavaScript interface cannot preselect an audio/subtitle track (filed an [enhancement request](rdar://problem/8587452) with Apple)
* intermediate solution: overlay a note to the user, which track to switch to

## DVD Menus ##
* use an HTML5 video tag for the backdrop
* some DVDs allow menu control with number keys
* Do we want to support that? How is the number offset configured?
* some DVDs circumvent the hotspots-limit with multiple interwoven menus, we should aggregate this into one menu

## Playback Triggers ##
* NAV-packet menu configuration and cell-post-commands can trigger code execution during playback
* requires sub-second granularity, if interactive DVD games shall be supported
* in menus (VMGM/VTSM): use events from the video tag or timed metadata in the video stream
* in content (VTS): only things with no visual impact are possible
* stay in menu mode for features with interactive playback
* when playing the feature, check if the interactivity is actually enabled (might be a bonus feature)

## Unclear DVD-Features ##
* VOBU pause
* presentation conditions

## iTunes Findings ##
* setVisibleHUDParts()
* currentChapter, currentPlayingTrack

Metadata
========

## Tagging ##
* assets are recognized by their XID tag
* the namespace is closed, only testing XIDs are available for public use
* I plan to hijack a DVD2ITE namespace, followed by the UUID XID-scheme
* adding a movie with a XID but without a content ID triggers a bug in iTunes (filed a [bug report](rdar://problem/8691996) with Apple)
* content ID scheme: 0x7??????? (with random nibbles for the '?'), iTunes Store currently assigns content IDs bottom up
* assets from one DVD package need to have the same album name
* call the extras package "&lt;movie name&gt; - iTunes Extras"
* extra videos not exposed as library assets also need a name to show in iTunes display: must be entered by user
* iTunes Extras packages can expose multiple videos as library assets

## Artwork ##
* jacket picture as primary artwork (600x900 pixels)