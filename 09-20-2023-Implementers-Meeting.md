## Call-in Details
* [Zoom](https://lyrasis.zoom.us/meeting/tZUsf-uurzgtGd2HAqeCrtVo5kV5iJ7zm3k3/ics?icsToken=98tyKuGprzMoHNWWtxqORpwcBYqga-7zmHZajacPtD70BgNBdjX5Y-l0Z7tVR8Ld)

## Attendees:
* Andrew Woods - Harvard
* Rosalyn Metz
* Birkin Diana
* Robert Stephan
* Peter Winckles
* Becky A
* Chris Vicary


### Regrets:
* Arran Griffith (attending iPres)
* Dan Field (NLW Committments)

## Notes:

### Outstanding Issues/PR's
* [Outstanding PRs](https://github.com/OCFL/ocfl-java/pulls)
  * [PR #88](https://github.com/OCFL/ocfl-java/pull/88) - this is still not working and in draft state; Peter Winckles to update the S3 tests to the latest libraries so that Becky can re-run the latest tests. if it seems like the transfer manager isn't going to work more broadly (i.e., outside of AWS) then we can perhaps have synchronous and the transfer manager for AWS folks.
  * Remaining PRs are from dependabot and should be updated.  Peter Winckles to take the lead on reviewing and merging.
* [Outstanding Issues](https://github.com/OCFL/ocfl-java/issues)
  * [Issue #95](https://github.com/OCFL/ocfl-java/issues/95) - hoping that the transfer manager wouldn't take this long to resolve, but it has, this is a next step
  * [Issue #56](https://github.com/OCFL/ocfl-java/issues/56) - has a plan and needs to be worked on.
  * remaining issues are enhancements and would need feedback from the community about Peter Winckles will label them to ensure that future conversations know what needs to happen.

### Implementer Updates
* Brown University - no real updates, largely because its working well and brown is still understaffed.  Brown is using this in production.  They have a thin http API on top of it. Brown University doesn't write to any cloud-storage, so have nothing to offer regarding those issues.
* Wisconsin Madison - reaching out to the folks at IBM to update the CRT and run the tests.
* Rostock - OCFL is live now in their repository. Currently it is just used for metadata, but content is next.  Colleagues of MyCoRe community  are still in the process of migrating.
* Harvard - working on their repository, and generally OCFL java is working quite well for Harvard at scale.  they intend to turn on OCFL java's caching ability. one thing that harvard is hoping to be able to do is at some point be able to change the application at the higher level without having to migrate the data.  they just put out an RFP.  Brown indicates that they have a similar need. [Harvard documents related to their repository](https://sites.harvard.edu/drs-futures/)

## Next Meeting: Dec 20 @ 10am Eastern
- Meetings occur quarterly on the 3rd Wednesday of the month
