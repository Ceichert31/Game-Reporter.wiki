## Mission Statement
Games built in Unity and Godot can be easily decompiled with tools like [dnSpy](https://github.com/dnspy/dnspy) and [GDS Decomp](https://github.com/GDRETools/gdsdecomp). This makes securely storing API tokens for external services difficult. That is why I built this Java Spring Boot server that can hold bug-report-related API tokens securely. The goal is to make it as easy to setup as possible, so it is accessible to anyone making games. 

## Future Plans
Some plans for this API include: 
- Optional Google API integration into Google Sheets
- JWT or some other token verification
- API rate limiting to avoid spam 