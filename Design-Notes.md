Program Structure
=================

## Model ##
* graph of interconnected `DVDAsset` instances or subclasses thereof
* transform the graph so it serializes to the JSON payload for the JavaScript DVD virtual machine
* `NSOperation` instances visit the graph and manipulate it in multiple phases
* find an elegant way to perform pattern matching on the tree to find manipulation points
* `NSOperation` subclasses implement per-phase protocols
* `NSOperationQueue` collects visitors for processing and progress reporting during DVD reading (phase 1) and encoding (phase 4)

## Phases ##
1. create and connect model objects from [libdvdread](http://git.videolan.org/?p=libdvdread.git) data
2. beautify and optimize object graph and generate UI
3. manipulate the graph to reflect user input
4. encode assets and create JavaScript for iTunes Extras package

## User Interface ##
* user interaction happens between phases 2 and 3
* `NSDocument` window represents DVD
* implement autosave to remain persistent across restarts
* document window holds a scrollable vertical `NSStackView` on white background
* graph visitors can add new views in phase 2
* views are ordered in the stack view according to an internal priority
* to structure the UI, views can employ [disclosure](http://stackoverflow.com/questions/19687914), defaulting to either opened or closed depending on the likelihood of user interest
* graph visitors can generate notes, warnings, and errors in phases 1 and 2, which will be shown at the top of the stack view
* separated by a gray line from the scrollable stack view, the document window footer contains the button to start encoding
* during encoding, the document window collapses to a progress bar, a cancel button, and a disclosure button for details
* notes, warnings, and errors generated during phases 3 and 4 are added to the details view
* auto-open the details when an error occurs

Encoding the Assets
===================

## General ##
* follow PGC structures to access the MPEG program streams
* connect encoder tools using virtual files: intercept where they read data

## Video ##
* H.264 High Profile Level 4.1 using `libhb` from [Handbrake](http://handbrake.fr/)
* CRF 23 and the [slow speed preset](http://git.videolan.org/?p=x264.git;a=blob;f=common/common.c;hb=HEAD)
* video frame should be maximally cropped, do not encode any black borders (Handbrake’s heuristic can be heavy-handed)
* make sure x264 embeds a VUI header stating the correct color space (auto detect PAL vs. NTSC DVDs)
* always enable Handbrake's `decomb` deinterlacer with `comb-detect` option
* detect interlace content and use `decomb` mode `bob` and double frame rate

## Audio ##
* AAC-128 using Handbrake
* Handbrake uses the CoreAudio engine on the Mac for better quality
* include 5.1-AC3-streams for selected languages (auto-select current locale and original language, remember selection)
* optional [upmixing from Dolby Pro Logic to 5.1](https://github.com/mroi/video-tools/blob/5c3ad639322a7966fb20579bf2f86e04497cbd2c/dolby_decode.sh)
* only one AAC track for menu videos
* ignore DTS tracks entirely, they are rare and big and not supported by iTunes or iOS

## Muxing ##
* combine to M4V container using [Subler](https://bitbucket.org/galad87/subler)’s [MP42Foundation](https://bitbucket.org/galad87/mp42foundation) library
* MP42Foundation provides an Objective-C wrapper for [libmp4v2](https://github.com/sergiomb2/libmp4v2)
* insert chapters for PGs
* add a chapter picture track
* set language of video track according to movie titles

## Subtitles ##
* the standard MPV-way to do subtitles is as a text track
* MP42Foundation employs [Tesseract](https://github.com/tesseract-ocr) for OCR (uses an older version)
* superfluous subtitles for letterboxed or pan/scan display can be dropped, we only use widescreen mode
* some subtitles are mandatory, e.g. the elvish dialogs in Lord of the Rings
* DVD menus are also implemented with subtitle layers, but need to be translated to PNG overlays

## Metadata ##
* use [Subler](https://bitbucket.org/galad87/subler) for metadata lookup and manipulation
* pre-populate metadata and artwork from [TMDb](https://www.themoviedb.org/documentation/api)
* detect language of entered metadata and autocorrect to [title-style capitalization](https://github.com/mroi/dissertation/blob/master/Bibliography/TitleCase.pl) for English
* jacket picture as artwork (2:3 aspect ratio, at least 600x900 pixels)
* assets from one DVD package need to have the same album name
* extra videos not exposed as library assets also need a name to show in iTunes display: must be entered by user
* auto-complete metadata from a user-provided CSV file

## Open Problem: Multiangle ##
* multiangle and stories (multiple cuts of one film stored on DVD by reusing VOBUS from multiple PGCs) must be handled in multiple files
* in mixed-angle videos, video 1 is always there, but all other angles only sporadically
* one main file for the common case, mix in auxiliary files as needed
* patch together at playback time using iTunes' playlist feature (set startChapterIndex, stopChapterIndex, startTimeOffset, stopTimeOffset attributes in playback metadata)
* user has no control for changing the angle, make sure the menu allows access to everything

## Other Open Problems ##
* merge assets when movies are spread across two DVDs, e.g. the Special Edition of “The Lord of the Rings”
* some subtitles are non-textual, e.g. the animated commentary silhouettes on the Ghostbusters DVD
* use PNGs for animated subtitles and other non-textual subtitles?
* rare non-textual overlays done with subtitles could also be burned into the picture (clever heuristics needed)

Playback Logic
==============

## General ##
* implement a generic DVD virtual machine in JavaScript
* convert the command structure of the specifc DVD to JSON objects plugging into the generic VM
* three components: DVD JSON, VM logic, player view
* player should work in Safari (HTML5) and iTunes (Extras), later option for an iOS or tvOS app
* translate VTS to feature movies and VTSM/VMGM to menus with HTML5-video
* semi-broken DVDs might need manual tweaks: integrate a patching system to manipulate the `DVDAsset` graph at the start of phase 2
* option to upgrade older iTunes Extras packages with new VM logic and player files?

## Beautification ##
* ignore the VTS/TT/PTT superstructure completely and resolve all jumps through those at compile-time
* eliminate jump-pad PGCs with no content
* circumvent prohibition flags wherever possible
* drop copyright warnings and other stuff preceding the main menu and following the main feature (heuristic with manual patching)

## DVD Menus ##
* use an HTML5 video tag for the backdrop
* highlights are subtitles, translate to PNG overlays
* some DVDs allow menu control with number keys
* Do we want to support that? How is the number offset configured?
* some DVDs circumvent the hotspots-limit with multiple interwoven menus, we should aggregate this into one menu

## Playback Triggers ##
* NAV-packet menu configuration and cell-post-commands can trigger code execution during playback
* requires sub-second granularity, if interactive DVD games shall be supported
* in menus (VMGM/VTSM): use events from the video tag or timed metadata in the video stream
* in content (VTS): only things with no visual impact are possible
* stay in menu mode for features with interactive playback?
* when playing the feature, check if the interactivity is actually enabled (might be a bonus feature)

## Linking Library Assets ##
* iTunes Extras packages can expose multiple videos as library assets
* iTunes library assets are recognized by their XID tag
* the namespace is closed, only testing XIDs are available for public use
* I plan to hijack a DVD2ITE namespace, followed by the UUID XID-scheme
* adding a movie with a XID but without a content ID triggers a bug in iTunes (filed a [bug report](rdar://problem/8691996) with Apple)
* content ID scheme: 0x7??????? (with random nibbles for the '?'), iTunes Store currently assigns content IDs bottom up

## Open Problems ##
* upfront scanning of VTS content would take too long, NAV packets in VTS only detected during encoding
* accessibility for DVD menus
* iTunes' JavaScript interface cannot preselect an audio/subtitle track (filed an [enhancement request](rdar://problem/8587452) with Apple)
* overlay a note to the user? remove the audio and subtitle menus?
* iTunes findings: setVisibleHUDParts(), currentChapter, currentPlayingTrack
* unclear DVD features: VOBU pause, presentation conditions