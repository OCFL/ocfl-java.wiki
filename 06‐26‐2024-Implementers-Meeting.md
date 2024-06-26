## Call-in Details
* https://lyrasis.zoom.us/j/81182613739?pwd=YzBlVVlKdGhGWU9iaS9zcU1oRlJWZz09

## Attendees:
* Robert Stephan
* Peter Winckles
* Becky Andresen
* Arran Griffith
* Dan Field

### Regrets:
* Andrew Woods
* Birkin Diana
* Chris Vicary
* Rosalyn Metz

## Notes:
* Peter completed the newest release and has just been following along with testing and users feedback
* Becky Andresen hasn't yet updated to the newest version but will be shortly
* Fedora has done the work to upgrade to the latest release of OCFL, just waiting on a new F6 released to incorporate


### Outstanding Issues/PR's
* https://github.com/OCFL/ocfl-java/issues

### Implementer Updates
#### (Robert) Storing file size 
* details here: (Topic 1) https://pad.gwdg.de/yisaTsopRYm8L0GJ1qnG_g?both
** Want to store file size in OCFL infrastructure
*** Not sure how to go about this
*** Tom has a solution from the OCFL way of things - OCFL extension (held in the fixity?) with latest version but is it supported with the java library
**** Robert looking for a way within the java library to do it
**** Can be stored in the digest possibly
**** Seems reasonable to include this in the java library
**** Robert will submit a PR to have it included

#### (Robert) Efficient Range Requests
* details here: (Topic 2) https://pad.gwdg.de/yisaTsopRYm8L0GJ1qnG_g?both
** Peter will take a look at the code
*** Way it currently works is that you ca grab handles to lazy load the files you want, but maybe there is a way to modify the code to do a range request
*** Currently only supports input streams

* Peter’s recommendation is going forward to just create issues in GitHub so that Peter can take a look more deeply

## Next Meeting: September 18, 2024 @10am Eastern
- Meetings occur quarterly on the 3rd Wednesday of the month