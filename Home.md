# Method 1: Github action
## Requirement:
A Github account.
A decrypted YouTube ipa. You must upload it to a cloud storage service (Dropbox, OneDrive, Google Drive or whatever you want). After that, get the direct download link to the IPA.
Step:
Fork this repository.
In your forked repository, go to the Actions tab > Select Build and Release uYouPlus action > Run workflow > Enter the direct link to the IPA._
Screenshot 2024-02-27 at 21 57 52
![](https://private-user-images.githubusercontent.com/52943116/308218494-1688dd42-4ff0-44a5-b1f0-c21476246312.png?jwt=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3MTAzNDQxMjcsIm5iZiI6MTcxMDM0MzgyNywicGF0aCI6Ii81Mjk0MzExNi8zMDgyMTg0OTQtMTY4OGRkNDItNGZmMC00NGE1LWIxZjAtYzIxNDc2MjQ2MzEyLnBuZz9YLUFtei1BbGdvcml0aG09QVdTNC1ITUFDLVNIQTI1NiZYLUFtei1DcmVkZW50aWFsPUFLSUFWQ09EWUxTQTUzUFFLNFpBJTJGMjAyNDAzMTMlMkZ1cy1lYXN0LTElMkZzMyUyRmF3czRfcmVxdWVzdCZYLUFtei1EYXRlPTIwMjQwMzEzVDE1MzAyN1omWC1BbXotRXhwaXJlcz0zMDAmWC1BbXotU2lnbmF0dXJlPTI4NjFkNTQ5YzYzNDU0Y2ZlNTU2MmU0OWQ2OTczMTc4OTBiOWY3Y2ZkZTYzMDMyNjYzM2M1MWQ3MWQ5ZDY4ZmYmWC1BbXotU2lnbmVkSGVhZGVycz1ob3N0JmFjdG9yX2lkPTAma2V5X2lkPTAmcmVwb19pZD0wIn0.W7EM7ivzCNfEEBS2VliKbWuqzVzvVy_78T5QNYWFqh4)

That's it! Grab a coffee ☕️ It will take a while. You will see the IPA in the Releases tab of your repository.
# Method 2: theos-jailed
## Requirement:
Xcode 13+ & Xcode Command Line Tools
theos & theos-jailed
A patched iOS 16.5 SDK (with Private Frameworks) in theos/sdks: https://github.com/theos/sdks
Step:
Clone this repo: git clone --recursive https://github.com/qnblackcat/uYouPlus.git
Update submodules: cd ./uYouPlus && git submodule update --remote --merge
Make the build.sh script executable: chmod +x ./build.sh
Optional: open Makefile and add or remove any tweaks you want. You can also edit the bundle ID / display name of the app. I highly recommend you take a look at the theos-jailed [wiki](https://github.com/kabiroberai/theos-jailed/wiki/Usage).
Run the buildapp script: ./build.sh, provide the decrypted YouTube IPA when asked.
$ git clone --recursive https://github.com/qnblackcat/uYouPlus.git
$ cd ./uYouPlus && git submodule update --remote --merge
$ chmod +x ./build.sh
$ ./build.sh
Screen Shot 2

✔︎ That's it! Grab a coffee ☕️ It will take a while. The IPA is stored in ./uYouPlus/packages