## Attendees:
* Becky Andressen
* Robert Stephan
* Andrew Woods
* Jennifer Gilbert
* Oliver Schoner
* Daniel Salwerowicz
* Arran Griffith

### Notes:
- Reset the meeting time to 10am Eastern

- ocfl version 1.1 is scheduled soon, but Peter is waiting on that spec to be 
  - Reach out to Andrew about changing the group name for the library

- Tom - needs to  talk to Neil about changing sono type stuff for the release
  - Related to who owns the domain for [ocfl.io](http://ocfl.io/)

- Need to create an agenda and what not going forward 

#### Usage of OCFL java?
- How can we as stakeholders act more like shepherds for the project going forward?
- Shortcomings? Or ideas for feature development?
    - Berlin - already using OCFL w/ Fedora in production 
    - Working much better than previous underlying structure
    - Would be nice to have an easy mechanism to side-load data into OCFL
        - As java implementation, if you had a storage root and you might be able to point to it
        - Arran to take this conversation to Fedora community
    - NLM - focused on migration testing to Fedora 6 then planning to do a deeper dive into OCFL after that
    - UW Madison - Becky planning to be the touch point for them and OCFL-java group
        - Potentially have the capacity to contribute if needed
    - Harvard - OCFL-java seems to be the most robust, most complete
        - Are using it as part of their digital preservation program
        - Run a layer on top of it (calling it “OCFL storage”)
        - Had some issues with large uploads(?)
            - Were able to make a fix to their abstracted layer on top of OCFL
            - Related to the AWS v1 transfer manager component
        - There is a question of whether oCFL-java wants that fix included into the ocfl layer?
            - Possibly discussion needed before investing work in a PR
            - Interest in this would be related to whether an institution is using dcfl as a file storage or…?
    - Oxford - wants to begin active development of an OCFL store
        - Clear on what they need/want but not entirely clear on the API layer they need
        - Want to remain 
        - Not a java shop, so this limits their ability to contribute directly, but there is a possibility they can help with some feature development
        - Do have interest in moving “big files” around
            - Nothing bigger and 256G
    - Fedora - rely heavily on and have a large vested interest in this java-implementation so have intention to be able to bring some resources in future
        - Arran here as a means of remaining connected in conversations across both communities
    - Rostock - only just started using the ocfl-java API
        - Small community of users in Germany
        - Have developed their own back end for using ocfl-java
        - S3 may become an issue for them in future
        - Currently repository is MyCORE - https://www.mycore.de/
        - Community meeting would be a good place to come speak about MyCore once development is ready

- UK/EU are less confident and have less trust with AWS - slow adoption than in the US
    - GDPR policies and review contribute to this because data location is important?

Action Items:
Migration of library to OCFL gitHub
Infrastructure with SonoType will be set up
Andrew's PR