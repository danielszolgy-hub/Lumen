# Lumen
SwiftUI camera app with a custom Core Image processing pipeline (3 looks: Natural, Cinematic, Mono).

## Build on a Mac
brew install xcodegen && xcodegen generate && open Lumen.xcodeproj
Set your Team under Signing, pick your iPhone, Run. For an IPA: Product > Archive > Distribute.

## Build without a Mac
Push this folder to a GitHub repo. Actions > Build IPA produces an UNSIGNED Lumen.ipa.
Install it with Sideloadly or AltStore (they sign it with your Apple ID).
