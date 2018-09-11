## Introduction
<p>Jandig ARte is a Progressive Web App for augmented reality artworks. We make use of WebRTC getUserMedia to get access to the camera of the devices, we also use AR.js to detect augmented reality markers and show their contents.</p>

## Why a Progressive Web App?
<p>The first version of this app (named simply Jandig) was built as a native Android app a long time ago. We wanted that this new version could include much more users from others operating systems and devices. We decide to go for a PWA because we can develop once and run it in every device with a modern browser, we also noticed that PWA is a really cool technology that is getting bigger and can be the future of the apps.</p>

## Server
<p>We have a django server that is basically a CMS responsible for allow users to upload their artworks and create custom exhibitions. In resume a user upload an artwork and can make an exhibition by picking several existent artworks, when a user creates an exhibition we generate a unique url for that exhibition so everyone who access this url can interact with the exhibition, we also provide all artwork markers with that url so the user making the exhibition can print those markers.</p>

## Client
<p>The client side is reponsible to provide ARte as a PWA by caching the content of all exhibitions already visited, so users can use ARte even offline and also has a share content feature that allow image/video share on different social medias.</p>

## Diagram V1
[[images/architecture/server-client-diagram.png]]