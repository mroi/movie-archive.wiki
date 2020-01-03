Program Structure
=================

## Model ##
* graph of interconnected `DVDAsset` instances or subclasses thereof
* transform the graph so it serializes to JSONP payload for players
* goal is a reduced player in the style of modern Extras, not the full DVD feature set
* represent the model functionality in a library to be explored from a Swift playground
* `Operation` instances visit the graph and manipulate it in multiple phases
* find an elegant way to perform pattern matching on the tree to find manipulation points
* `Operation` subclasses implement per-phase protocols
* `OperationQueue` collects visitors for processing and progress reporting during DVD reading (phase 1) and encoding (phase 4)

## Phases ##
1. create and connect model objects from [libdvdread](http://git.videolan.org/?p=libdvdread.git) data
2. beautify and reduce the object graph and generate UI
3. update the graph to reflect user input
4. encode assets and create JSONP for Extras player

## User Interface ##
* user interaction happens between phases 2 and 3
* `NSDocument` window represents DVD
* implement autosave to remain persistent across restarts
* two panes: vertical stack of property views and preview image for focussed view
* graph visitors can add new property views in phase 2
* graph visitors can generate notes, warnings, and errors in phases 1 and 2, which will be shown at the top of the stack view
* in the bottom right of the preview is a button to start encoding
* during encoding, the document window collapses to a progress bar, a cancel button, and a details view
* notes, warnings, and errors generated during phases 3 and 4 are added to the details view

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
* include 5.1-AC3-streams
* optional [upmixing from Dolby Pro Logic to 5.1](https://github.com/mroi/video-tools/blob/5c3ad639322a7966fb20579bf2f86e04497cbd2c/dolby_decode.sh)?
* only one AAC track for menu videos
* ignore DTS tracks entirely, they are rare and big and not supported by Apple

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

## Metadata ##
* use [Subler](https://bitbucket.org/galad87/subler) for metadata lookup and manipulation
* pre-populate metadata and artwork from [TMDb](https://www.themoviedb.org/documentation/api)
* detect language of entered metadata and autocorrect to [title-style capitalization](https://github.com/mroi/dissertation/blob/master/Bibliography/TitleCase.pl) for English
* jacket picture as artwork (2:3 aspect ratio, at least 600x900 pixels)
* all assets within one archive package should have the same album name
* extra videos not exposed as library assets also need a name to show during playback
* auto-complete metadata from a user-provided CSV file

## Open Problem: Multiangle ##
* multiangle and stories (multiple cuts of one film stored on DVD by reusing VOBUS from multiple PGCs) must be handled in multiple files
* in mixed-angle videos, video 1 is always there, but all other angles only sporadically
* one main file for the common case, mix in auxiliary files as needed?

## Other Open Problems ##
* merging of movies spread across two DVDs, e.g. the Special Edition of “The Lord of the Rings”
* non-textual subtitles, e.g. the animated commentary silhouettes on the Ghostbusters DVD
* use PNGs for animated subtitles or burn into the picture (clever heuristics needed)?

Playback Logic
==============

## General ##
* implement a generic HTML5-based Extras player in JavaScript
* currently no need to be TV.app compatible, because support for local Extras was dropped
* simplified menu structure, focused on playing auxiliary videos and showing image galleries
* DVD menu images or videos used only as backdrop, actionable menu implemented by player
* JSONP-metadata represents Extras package, generic player consumes this
* some interactive or state-based DVD-features can use embedded JavaScript
* option to later add an iOS or tvOS app (using [JavaScriptCore](https://developer.apple.com/documentation/javascriptcore))
* translate VTS to library movies and use VTSM/VMGM for menus

## Simplifications ##
* ignore the VTS/TT/PTT superstructure completely and resolve all jumps through those at compile-time
* no implementation of prohibition flags
* drop copyright warnings and other stuff preceding the main menu and following the main feature

## Open Problems ##
* NAV-packet menu configuration and cell-post-commands can trigger code execution during playback
* requires sub-second granularity, if interactive DVD games shall be supported
* upfront scanning of VTS content would take too long, NAV packets in VTS only detected during encoding
* unclear DVD features: VOBU pause, presentation conditions

## TV.app Integration ##
* feature videos exposed as library assets, can be imported into TV.app media library
* Extras currently not supported, see if this comes back
* iTunes used to recognize library assets by their XID tag
* the namespace is closed, only testing XIDs are available for public use
* I planned to hijack a DVD2ITE namespace, followed by the UUID XID-scheme
* adding a movie with a XID but without a content ID triggers a bug in iTunes (filed a [bug report](rdar://problem/8691996) with Apple)
* content ID scheme: 0x7??????? (with random nibbles for the '?'), iTunes Store currently assigns content IDs bottom up