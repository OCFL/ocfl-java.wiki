## Call-in Details
- https://lyrasis.zoom.us/j/86203054844?pwd=IdXWp2EV0aQkmPFpafpDhTCrteabNJ.1

### Attendees:
- Becky Andressen
- Rosalyn Metz
- Dan Field
- Arran Griffith
- RObert Stephan

### Regrets:

## Agenda and Notes:

### Updates:
- OCFL V2 Update (Rosalyn)
  - Editors have started working through some of the tickets - https://github.com/orgs/OCFL/projects/4
    - Many things listed don't have consensus on yet, so deeper discussion is needed
        - ie. unicode normalization (very challenging)
            - decisions made are being tracked within the tickets themselves
    - Recommendation on tighter integration with the implementation notes and the specification itself
        - help guide conversations about OCFL, and easier for people to see and understand the “how”
    - Everything listed in this project is scoped for V2 write
        - “In Progress” means that Editors need to discuss
        - “Ready” means it has been discussed and they need to start drafting language
    - Working on coordinating a new in-person meeting to write
**ACTION ITEM:**From this group - review (at minimum) these issues and add comment if desired
        - preference to review the “In Progress” because they have not yet been discussed by editors

- Rostock University (Robert)
  - Reaching the limits of their S3 buckets
      - 50 million objects, 100TB
  - Curious if the repo be split across multiple OCFL back ends?
      - OCFL-java can only be pointed at one single back end
      - maybe they can hash them and split across 10 bucket
      - should they work in the OCFL API or do it on top of the repository?
      - try posting in either of the OCFL channels on Slack - https://code4lib.slack.com/archives/C03G6125YD8/p1778836577760839

- Fedora (Arran)
  - Fedora 7.0.0 released and is using the most current OCFL-java version

### Outstanding Issues/PR's
- Issues: https://github.com/OCFL/ocfl-java/issues
- Open PR's: https://github.com/OCFL/ocfl-java/pulls
  - 4 open PR's for dependency bumps
  - Dan Field will merge and take a look at the com.mchange:c3p bump before merging
    - After, he will ping Peter to do a new point release to Maven

## Next Meeting: August 13, 2026 @ 10am Eastern
- Meetings occur quarterly