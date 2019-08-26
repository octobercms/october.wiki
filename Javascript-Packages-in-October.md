# List of Update Information for Future Ref / Updating

## Core Files

| JS Library Name | URI Location | Update Location | Version Number | Last Update Date |
|---|---|---|---|---|
| jQuery | See Github PR: https://github.com/octobercms/october/pull/4461 | https://github.com/jquery/jquery/releases | 3.4.1 | May 1, 2019 |
| jQuery October CMS Doc's | See Github PR: https://github.com/octobercms/docs/pull/390 |
| jQuery Migrate | See Github PR: https://github.com/octobercms/october/pull/4461 | https://github.com/jquery/jquery-migrate/releases | 3.1.0 | June 8, 2019 |

When updating the jQuery, you need to update the doc's version number as well, see here: https://octobercms.com/docs/markup/filter-theme#combiner-aliases

> Reference to the jQuery library (v3.4.0) used in the back-end. (JavaScript)

## Library Files

| JS Library Name | URI Location | Version Number | Update Location | Last Update Date |
|---|---|---|---|---|
| Modernizr | https://github.com/octobercms/october/tree/develop/modules/system/assets/ui/vendor/modernizr | 3.7.1 | https://github.com/Modernizr/Modernizr/releases | Mar 14 2019 |
| moment.js | https://github.com/octobercms/october/tree/develop/modules/system/assets/ui/vendor/moment | 2.22.2 | https://github.com/moment/moment/releases | Nov 2018 |
| moment-timezone | https://github.com/octobercms/october/tree/develop/modules/system/assets/ui/vendor/moment | 0.5.23 | https://github.com/moment/moment-timezone/releases | Nov 2018 |
| Raphaël | https://github.com/octobercms/october/blob/master/modules/system/assets/ui/vendor/raphael/raphael.js | 2.2.7 | https://github.com/DmitryBaranovskiy/raphael/releases | Nov 12, 2016 |
| Eve | https://github.com/octobercms/october/blob/master/modules/system/assets/ui/vendor/raphael/raphael.js | 0.5.4 | https://github.com/adobe-webplatform/eve/releases | Nov 12, 2016 |
| Ace Editor | https://github.com/octobercms/october/tree/develop/modules/backend/formwidgets/codeeditor/assets/vendor/ace | Package 21.11.18 master v1.4.2 | https://github.com/ajaxorg/ace-builds/tree/master/src | Nov 20, 2018 |
| Isotope | https://github.com/octobercms/october/tree/develop/modules/backend/widgets/reportcontainer/assets/vendor/isotope | 3.0.6 | https://github.com/metafizzy/isotope/releases | Apr 6, 2018 |
| emmet.js | https://github.com/octobercms/october/blob/master/modules/backend/formwidgets/codeeditor/assets/vendor/emmet | * see below | https://github.com/emmetio/emmet/releases | After 2017 |
| dropzone.js | https://github.com/octobercms/october/blob/master/modules/backend/assets/vendor/dropzone | 5.5.1 | * see below | Latest as of 2019 |
| jCrop | https://github.com/octobercms/october/tree/develop/modules/backend/assets/vendor/jcrop | 0.9.15 | https://github.com/tapmodo/Jcrop/releases | Aug 20, 2018 |
| Froala | https://github.com/octobercms/october/tree/develop/modules/backend/formwidgets/richeditor/assets/vendor | 2.9.3 | https://www.froala.com/wysiwyg-editor | Feb 13, 2019 |
| Split.js | https://github.com/octobercms/october/blob/80775e250451ad29eb7039fea35de3811a5a6a88/modules/backend/assets/js/october.dragbar.js | 1.5.11 | https://cdnjs.com/libraries/split.js | Aug 1, 2019 |
| Spectrum | https://github.com/octobercms/october/blob/develop/modules/backend/formwidgets/colorpicker/assets/vendor/spectrum/spectrum.js | 1.8.0 | https://github.com/bgrins/spectrum/releases | Aug 22, 2016 |
| jQuery Mouse Wheel Plugin | https://github.com/octobercms/october/blob/develop/modules/system/assets/ui/vendor/mousewheel/mousewheel.js | 3.2.0 | https://github.com/jquery/jquery-mousewheel/releases | Aug 22, 2019 |

## Notes

### Use the correct Branch to Check Updates

Please note the `developer` branch may have newer updates than the `master` branch when checking the current version numbers of the vendor files.

### jQuery Migrate

Please see here for any jQuery Migrate warnings and code updates: https://github.com/jquery/jquery-migrate/blob/master/warnings.md

### emmet.js

```
/*! This file has been taken from the ace editor Everything under the kitchen sink build
 *  which can be found at the following location: https://cloud9ide.github.io/emmet-core/emmet.js
 *  Could not find a version number but this version is after 2017 for future reference
 */
```

### Ace Editor

It needs to use RequireJS JavaScript library - either use an ace build or include RequireJS in your page.

Using Build "**src concatenated but not minified version**", which can be found here: https://github.com/ajaxorg/ace-builds/tree/master/src

October also uses a custom theme (there is no update for this file), found here: https://github.com/octobercms/october/blob/master/modules/backend/formwidgets/codeeditor/assets/vendor/ace/snippets/php-inline.js

Used the[ src-noconflict](https://github.com/ajaxorg/ace-builds/tree/master/src-noconflict) which uses ace.require instead of require.

### Moments.js

**Note**: `moment.js` if I remember correctly there was an issue with the `ar` lang pack and we switched it over to `ar-ly.js` as per issue: https://github.com/octobercms/october/issues/3808

Also moments we use TimeZone as well as per: https://github.com/octobercms/october/pull/3960

### Raphaël

From V2.2.8 onwards they changed the structure of Raphaël and Eve as the following:

- raphael.min.js (includes eve and it's minified)
- raphael.js (includes eve and it's not minified)
- raphael.no-deps.js (doesn't include eve it's not minified)
- raphael.no-deps.min.js (doesn't include eve it's minified)

We have decided to stay with V2.2.7 due to the build being unreadable because of webpack to run some Compatibility with October CMS. See here: https://github.com/octobercms/october/pull/4263

### Moderizr

We are using the custom URI for builds:

https://modernizr.com/download?-applicationcache-audio-audioloop-backgroundsize-bgsizecover-borderimage-borderradius-boxshadow-boxsizing-canvas-canvastext-cssanimations-csscalc-csscolumns-cssgradients-cssgrid_cssgridlegacy-cssreflections-csstransforms-csstransforms3d-csstransformslevel2-csstransitions-cssvhunit-cssvmaxunit-cssvminunit-cssvwunit-flexbox-flexboxlegacy-flexboxtweener-flexwrap-fontdisplay-fontface-forcetouch-generatedcontent-geolocation-hashchange-history-hsla-indexeddb-indexeddbblob-inlinesvg-input-inputformaction-inputformenctype-inputformmethod-inputformnovalidate-inputformtarget-inputsearchevent-inputtypes-localstorage-multiplebgs-opacity-postmessage-preserve3d-rgba-sessionstorage-smil-srcset-svg-svgasimg-svgclippaths-svgfilters-svgforeignobject-textshadow-touchevents-video-videocrossorigin-videoloop-videopreload-webaudio-webgl-webglextensions-websockets-websocketsbinary-websqldatabase-webworkers-domprefixes-hasevent-mq-prefixes-printshiv-setclasses-testallprops-testprop-teststyles-dontmin

### DropZone

Can't find a direct github Release list for dropzone.js instead the following web pages have the download files:

- https://www.dropzonejs.com
- https://cdnjs.com/libraries/dropzone
- https://www.jsdelivr.com/package/npm/dropzone

### jCrop

V0.9.15 onwards requires `jquery.color.js` to make things easier I have combined `jquery.color.js` and `jcrop` into a single file. The CSS min file is the non-minified version for testing.

## Polyfills

### Polyfill for `:focus-visible`

| Installed Version Number | Github Release Page |
|---|---|
| V5.0.0 | https://github.com/WICG/focus-visible/releases |

Based on the proposed CSS `:focus-visible` pseudo-selector, this prototype adds a `focus-visible` class to the focused element, in situations in which the `:focus-visible` pseudo-selector should match.

Polyfill Location: https://github.com/octobercms/october/blob/master/modules/system/assets/ui/vendor/focus-visible/focus-visible.js

Github Repo: https://github.com/WICG/focus-visible

### Polyfill for keyboardevent.key

| Installed Version Number | Github Release Page |
|---|---|
| V1.1.0 | https://github.com/cvan/keyboardevent-key-polyfill/releases |

Most major browsers now support `event.key`, however Edge has a bug issue here: https://developer.microsoft.com/en-us/microsoft-edge/platform/issues/11509049/ and IE11 doesn't support `event.key`. This polyfill fixes the Edge bug and also allows Browsers that do not support `evcent.key` to work properly.

Polyfill Location: https://github.com/octobercms/october/blob/master/modules/system/assets/ui/vendor/keyboardevent-key-polyfill/index.js

Github Repo: https://github.com/cvan/keyboardevent-key-polyfill

### Deprecated code warnings in October CMS


Doing some research I have come to a small conclusion of the following results:

1. Vanilla Javascript `event.keyCode` is deprecated, see here: https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent/keycode

2. jQuery `event.keyCode` is deprecated, see here: https://github.com/jquery/jquery/issues/2667

3. Vanilla Javascript `event.charCode` is deprecated, see here: https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent/charCode

4. jQuery `event.charCode` is deprecated, see here: https://github.com/jquery/jquery/issues/2667

5. Vanilla Javascript `event.which` is deprecated, see here: https://developer.mozilla.org/en-US/docs/Web/API/KeyboardEvent/which

6. jQuery `event.which` is deprecated, see here: https://github.com/jquery/api.jquery.com/issues/821

Therefore you should switch to using: `KeyboardEvent.key`

Browser Support: https://caniuse.com/#feat=keyboardevent-key

W3c Spec: https://www.w3.org/TR/uievents/#dom-keyboardevent-key
