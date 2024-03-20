## Call-in Details
* [Zoom](https://lyrasis.zoom.us/meeting/tZUsf-uurzgtGd2HAqeCrtVo5kV5iJ7zm3k3/ics?icsToken=98tyKuGprzMoHNWWtxqORpwcBYqga-7zmHZajacPtD70BgNBdjX5Y-l0Z7tVR8Ld)

## Attendees:
* Andrew Woods - Harvard
* Robert Stephan
* Peter Winckles
* Becky A
* Arran Griffith
* Dan Field

### Regrets:
* Birkin Diana
* Chris Vicary
* Rosalyn Metz

## Notes:

* Small bug fix by Peter has been released. Does not affect Fedora's implementation
* Another S3 related PR is almost ready to go out in a week or so but needs some documentation attention
* Becky to retest S3 tester implementation once merge available and update docs. 
* Robert asked about many versions being created and it was noted that the collapsing object version use case may answer this. 
* Use cases for 2.0 were shared from https://github.com/OCFL/spec/wiki/2024.02.29-Editors-Meeting
* Josh Westgard updated on their migration from Fedora 2(?) to 6 in the cloud which is likely to go via Fedora 5 
* Andrew noted that they are in the middle of replacing their 20 year old bespoke DAMS testing the theory of rehoming a new system on top of an existing OCFL file system without migrating content
* Andrew described how they wrap OCFL-java in an HTTP service to allow for language-agnostic use of the service 
* Peter explained how users should keep on top of their own dependency versions in their applications pom files and how ocfl-java will not include transitive dependencies 
### Outstanding Issues/PR's
* https://github.com/OCFL/ocfl-java/issues

### Implementer Updates

## Next Meeting: June 19 @ 10am Eastern - This is Juneteenth in the US/CAN
- Meetings occur quarterly on the 3rd Wednesday of the month