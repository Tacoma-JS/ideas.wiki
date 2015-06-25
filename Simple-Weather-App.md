## Introduction
The app is intended to be a [sandbox](http://en.wikipedia.org/wiki/Sandbox_%28software_development%29) promoting group member *particiation* in best practices in state-of-the-art project design, coding and code project management for the [Tacoma-JS meetup](http://www.meetup.com/Tacoma-JS/).  It is expected that members will suggest and implement features as part of personal growth in their topic interest area.

Files for the app can be found at [Tacoma-JS/weatherapp](https://github.com/Tacoma-JS/weatherapp).

### Lessons learned
* Multiple people working on the exact same section of code at the same time can be a bit confusing.  Managing with git, one persons fix is another persons bug.  For example if two persons add a property to the end of an object, the merge will not have separating commas in the correct place, which will break the code.  During a group code session it would be better for each person or team to work on a separate function to minimize the affects of the changes.