Welcome to the fluentnit-parser wiki!

sample format -WebSphere err
* [21/05/10 10:06:22:772 BST] 0000002b SystemErr     R Warning: unable to load “pr3native” library (using path: /opt/IBM/WebSphere/AppServer/java/jre/bin:/opt/IBM/WebSphere/AppServer/bin::/usr/lib:/opt/IBM/WebSphere/AppServer/lib/WMQ/java/lib) Root cause: pr3native (Not found in java.library.path)

> ---(^\[)(?<timstamp>(.+))(\])(\s)(?<thread>[^ ]*)(\s)(?<shortname>[\S]*)(\s*)(?<EventType>[^ ]\s)(?<message>(.+))


* Today's date is jfpjwpejfw wpofjpweojfpojwe wfwfwefwe : 3/mar/2024. <?xml><test>sygfisgfiusd</test></xml>

> Parser ----> (?<text>(.+)\s*)(:\s*)(?<month>\d{1,2})\/(?<day>[a-z]{3})\/(?<year>\d{4})(.\s*)(?<message>(.+))  -
